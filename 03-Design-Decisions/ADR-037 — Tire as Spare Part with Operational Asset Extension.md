# ADR-037 — Tire as Spare Part with Operational Asset Extension

#decision #module/spare-parts #module/vehicle-maintenance #module/cost-ledger #status/active

## Status

Accepted (refined by [[ADR-053]] for the **mount trigger** — Tire row + Tire Position are now created at [[Maintenance Order]] close, not at PR pick). Tires fold into the [[Spare Part]] inventory chain (PO, goods receipt, in/out, cycle count, log) while preserving their operational identity through a separate `Tire` asset row. The legacy `Tire` table that hybrid-modelled both inventory fields and operational fields is split.

**Further amended by [[ADR-110 — Vehicle-Supplied Tires Carry Zero Cost Basis]]:** `source_spare_part_detail_id` becomes **nullable** and a `Tire.origin` discriminator is added. A tire that arrives mounted on a vehicle (never passed through inventory) has no `SparePartDetail` origin. The "every tire has an inventory origin" invariant below holds only for `origin = goods_receipt` tires.

## Context

The legacy schema models `m_tire` as a free-standing entity. It has both inventory fields (`tire_serial`, `purchase_date`, `tire_price`, `tire_brand/model/size`, `max_mileage`) and operational fields (`vehicle_id`, `tire_position`, `tread_depth`, `mileage`). It does not flow through the spare parts inventory chain. Consequence:

- Tire purchases don't appear in any goods receipt.
- Tires-on-shelf are not visible alongside other parts.
- Cycle count covers spare parts but skips tires.
- A tire that's been received but not yet mounted has no consistent home.

A tire is also operationally distinct from a brake pad. A brake pad is consumed at install — once issued, it's gone from inventory and the next time it's seen is at disposal (which we don't track per-pad). A tire's lifecycle continues *after* issue: mounted to a vehicle at a position, swapped between positions, dismounted for retread, remounted, eventually scrapped. Cost-per-km per tire matters; movement history matters; depth history matters.

Three options:

- **Keep tires entirely separate.** Mirror the legacy schema. Simple but loses inventory uniformity.
- **Force tires into `SparePart` only.** Folds tires into the inventory pipeline but loses post-issue identity. A tire on a truck would be invisible to the system the way a brake pad is.
- **Split: tire inventory uses the spare part chain; tire operations use a separate `Tire` asset row.** Inventory uniformity from issue 1; operational identity from issue 2.

The third option matches how the operator thinks: "this tire is in stock" → "this tire is on truck V12 position 4" → "this tire is in the retread queue" → "this tire is scrapped." Each transition is a state change on a stable identity.

## Decision

**A tire's inventory life uses the [[Spare Part]] / [[Spare Part Detail]] chain. A `Tire` operational row is born at the moment of issue (mount) and persists for the life of the physical tire.**

### Layer 1 — Tire as inventory

| Concept | Tire mapping |
|---|---|
| [[Spare Part]] | Catalog row: brand, model, size, load index, load range. One row per SKU. |
| [[Spare Part Category]] | A category named `tire` (or per-tier subcategories). |
| [[Spare Part Detail]] | One row per **physical tire**. `stock_type = serial` is forced. `serial_number` = tire serial. `lot_number` = manufacturing batch (optional). `amount = 1`. |
| [[Spare Part Goods Receipt]] | Tire receipt. Each tire serial → one `SparePartGoodsReceiptItem` → one `SparePartDetail`. |
| [[Spare Part Issue]] | Tire issue. The mechanic requests one tire (via [[Picking Request]] then [[Spare Part Issue]]); inventory decrements; the matching `SparePartDetail` is marked `issued`. |
| [[Spare Part Detail Log]] | Standard inventory delta log. |
| Cycle count | Standard. Tires count as serialized stock. |

A tire SKU is a `SparePart`. A specific physical tire on the shelf is a `SparePartDetail` with `stock_type = serial` and `amount = 1`. Once issued to a maintenance order with `fix_type = tire`, the next layer kicks in.

### Layer 2 — Tire as operational asset

Born at issue. The `MaintenanceOrderItem` with `fix_type = tire`, `action = replace` (or first install) creates a `Tire` row.

| Field | Notes |
|---|---|
| `tire_id` | PK |
| `source_spare_part_detail_id` | FK to the [[Spare Part Detail]] row that this tire originated from. Back-pointer to inventory origin. |
| `serial_number` | Copied from `SparePartDetail.serial_number` for query convenience |
| `tire_brand`, `tire_model`, `tire_size`, `load_index`, `load_range` | Copied from the catalog [[Spare Part]] for snapshot. Catalog rename doesn't rewrite history. |
| `manufactured_date`, `purchase_date`, `purchase_price` | Snapshot at first mount. `purchase_price` from `SparePartDetail.price_per_unit`. |
| `max_mileage` | Manufacturer expected life (km). |
| `status` | enum: `mounted` \| `dismounted` \| `retread_queue` \| `retreaded` \| `scrapped` |
| `current_position_id` | FK to current open [[Tire Position]]; null when `dismounted` / `retread_queue` / `scrapped` |
| `retread_count` | Integer. 0 for new; +1 each retread. See [[ADR-038]]. |
| `notes` | |

Movement history: [[Tire Position]] (one row per mount span; closes on dismount). Depth history: [[Tire Depth Reading]]. Per-tire maintenance: rows on [[Maintenance Order Item]] with `fix_type = tire` carry the cost.

### Issue → Tire creation rule

When a `SparePartIssueItem` resolves to a `SparePartDetail` whose category is `tire`, and the parent issue's `MaintenanceOrderItem.action = replace`:

1. Create a `Tire` row, copying brand/model/size/serial/manufactured_date/purchase_price/max_mileage from the issued `SparePartDetail` and its parent `SparePart`.
2. Create a [[Tire Position]] row with `mounted_at`, `mounted_at_vehicle_km`, `tire_position` from the maintenance item.
3. Set `Tire.status = mounted`, `Tire.current_position_id = ...`.
4. Mark `SparePartDetail` as fully issued (consumed from inventory).

For `action = rotate`: no new Tire row, no new SparePartDetail consumption. The existing Tire row's [[Tire Position]] is closed and a new one opened at the new position.

For `action = retread` or `action = repair`: see [[ADR-038]].

### Scope: which vehicles get tire tracking

Per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]], sub-contract Vehicle slots have no maintenance — tire tracking is in-house only. Tire rows attach only to Vehicles with `ownership ∈ {owned, leased}`.

### Cost interaction

Two cost views coexist:

| View | Source | Use |
|---|---|---|
| **Vehicle CPK `tire` bucket** ([[ADR-016]]) | All `tire`-typed [[Cost Event]]s for the vehicle, smoothed over 12 months | Per-WO `variable_cost` term |
| **Per-tire CPK** | `(purchase_price + Σ tire-maintenance cost) ÷ Σ km mounted` | Brand/model performance, replacement decisions |

Both are computed-on-read per [[ADR-002]]. Per-tire CPK reads [[Tire Position]] spans against vehicle odometer to derive km-mounted.

## Consequences

- **Good:** Inventory uniformity. Tires count, receive, log, and cycle-count like everything else.
- **Good:** Operational identity preserved. Mount/swap/dismount/retread history is queryable.
- **Good:** Per-tire CPK is computable from existing data; no new cost plumbing needed.
- **Good:** Vehicle CPK `tire` bucket continues to work — fed by tire `Cost Event`s regardless of which physical tire was involved.
- **Good:** A tire received but not yet mounted has a single canonical home (`SparePartDetail`), not two.
- **Tradeoff:** Two tables for one tire (`SparePartDetail` for inventory, `Tire` for operations). Mitigated by FK back-pointer and snapshot semantics — they don't drift.
- **Tradeoff:** Tire-flagged categories must force `stock_type = serial`. Validation rule, not schema rule.
- **Tradeoff:** The legacy `m_tire` row no longer exists in the new design. Migration is out of scope ([[project_tms_redesign]]).

## Related

- [[Tire]]
- [[Tire Position]]
- [[Tire Depth Reading]]
- [[Spare Part]] · [[Spare Part Detail]] · [[Spare Part Issue]]
- [[Maintenance Order Item]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-002 — Compute on Read, Cache When Needed]]
- [[Spare Parts — Overview]]
- [[Vehicle Maintenance — Overview]]
- [[Integration — Maintenance × Spare Parts]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
