# Spare Parts — Overview

#module/spare-parts #status/active

> Owns the inventory layer: catalog, stock-keeping units, goods receipts, picking, issues, returns, cycle counts, and the inventory log. Tires fold into this same chain; a separate [[Tire]] asset row preserves operational identity beyond issue.

## Context

Spare parts is the inventory module. It tracks what's on the shelf, what was received, what was picked for a maintenance order, what was returned, and what got counted at cycle-count time. Tires share this chain — a tire on the shelf is a [[Spare Part Detail]] like any other part. Once a tire is issued and mounted, it gains a parallel [[Tire]] asset identity (see [[ADR-037]]).

The module is a **producer of inventory facts** and a **consumer of maintenance demand**. Demand comes from [[Vehicle Maintenance — Overview]] via [[Picking Request]]. Inventory facts feed the [[Cost Ledger — Overview]] indirectly: parts cost lands on the [[Maintenance Order Item]] that consumed them, and the MO close emits the cost event.

## How It Works

### Layer 1 — Catalog

| Concept | Purpose |
|---|---|
| [[Spare Part Category]] | Top-level grouping. One category named `tire` (or per-tier subcategories) is forced to `stock_type = serial`. |
| [[Spare Part]] | One row per SKU. Carries name, code, unit, brand/model/size for tires. |

### Layer 2 — Stock-keeping units

| Concept | Purpose |
|---|---|
| [[Spare Part Detail]] | Stock-keeping unit. `stock_type = aggregate` for consumables (one row per SKU, `amount` is the count); `stock_type = serial` for serialised parts (one row per unit, `amount = 1`, `serial_number` set). Tires are always `serial`. |

A consumable like a brake pad has one `SparePartDetail` per SKU per lot; the `amount` field is decremented by issues. A tire has one `SparePartDetail` per physical tire; the row is consumed (status flips) when issued.

### Layer 3 — Inflows: goods receipt

| Concept | Purpose |
|---|---|
| [[Spare Part Goods Receipt]] | Header: receipt code, supplier, dealer, vehicle that brought parts, receiver. |
| [[Spare Part Goods Receipt Item]] | Line: SKU, amount, lot/serial. On confirm, creates or increments [[Spare Part Detail]] rows; logs to [[Spare Part Detail Log]] with `action = รับสินค้า`. |

PO-tracking via the existing `m_purchase_order` chain stays — receipts can reference a PO. PO modelling is unchanged by this redesign.

### Layer 4 — Outflows: picking and issue

Two-stage flow, locked by [[ADR-036 — Picking Request as Stage Before Spare Part Issue]].

```
Mechanic (catalog level)              Storeroom (detail level)
  │                                     │
  ▼                                     │
PickingRequest (status=requested)       │
  │                                     │
  │  storeroom approves                 │
  ▼                                     │
PickingRequest (status=approved) ───────┘
  │
  │  storeroom picks specific lots/serials
  ▼
PickingRequest (status=picked)  ──→  SparePartIssue + SparePartIssueItem
                                       │
                                       │  inventory decrement happens HERE
                                       ▼
                                     SparePartDetailLog (action=เบิกสินค้า)
```

Catalog-level requests speak in [[Spare Part]]; the storeroom resolves to [[Spare Part Detail]] at pick time. Inventory writes happen only at the `approved → picked` transition.

**Pick body is minimal** (per [[ADR-053]]): `{ picking_request_item_id, spare_part_detail_id, picked_amount }`. Storeroom does not enter `vehicle_id` or `position_index` for tire SKUs — those decisions were made by the mechanic and live on the linked [[Maintenance Order Item]] (`target_vehicle_id`, `target_position_index`). Backend reads them from the MO Item at MO close.

### Layer 5 — Returns

If a [[Maintenance Order]] is cancelled after parts have been issued, parts are returned. The return creates a [[Spare Part Detail Log]] entry with `action = คืนสินค้า` and reverses the issue. Cancellation is allowed up through `parts_picked`; once `fixing` begins, parts are presumed consumed and the MO closes with whatever was used ([[ADR-035]]).

### Layer 6 — Cycle count

| Concept | Purpose |
|---|---|
| [[Spare Part Stock Count]] | Header: type (`movement` \| `full`), filter window, status. |
| [[Spare Part Stock Count Item]] | Per-SKU expected vs counted; correctness % logged. |

Movement-only counts pull only SKUs with log activity in the window. Full counts pull everything. Discrepancies are recorded but the resolution policy (auto-adjust vs. require approval) is a config decision deferred to v2.

### Layer 7 — Audit log

[[Spare Part Detail Log]] is the append-only ledger of inventory deltas. Every receipt, issue, return, and stock-count adjustment writes one row with `before_amount`, `after_amount`, `ref_type`, `ref_code`, `price_per_unit`, `timestamp`. This is the source of truth for "where did this stock come from / go."

### Tire integration

Per [[ADR-037]] (inventory chain) and [[ADR-053]] (mount trigger moves to MO close):

- Tire receipt = standard goods receipt; one tire = one `SparePartDetail` with `stock_type = serial`, `amount = 1`.
- Tire issue = standard picking → issue. **Pick is purely inventory** — `SparePartDetail` is consumed and a `SparePartIssueItem` is written with `ma_order_item_id`. **No [[Tire]] row is created at pick.**
- The [[Tire]] row + [[Tire Position]] are created at **MO close**, using the `target_vehicle_id` and `target_position_index` stored on the [[Maintenance Order Item]] (set by the mechanic during inspecting).
- Tire rotate, repair, retread, dismount, scrap don't move inventory (no issue) — they're MO items only and effected at MO close.
- Cycle count covers tires the same way as serial parts.

## Key Design Principles

1. **Tire and non-tire share inventory mechanics.** No "tire is special" branches in goods receipt, picking, issue, return, or cycle count.
2. **Two stages: ask vs commit.** Mechanic asks at catalog; storeroom commits at detail. Inventory truth follows commit, not ask.
3. **Append-only inventory log.** [[Spare Part Detail Log]] is the audit trail. No silent mutations.
4. **Aggregate vs serial stock types.** Brake pads aggregate; tires serialize. The category enforces.
5. **Tire identity persists past issue.** A `SparePartDetail` is consumed at issue; the [[Tire]] row carries the rest of the lifecycle.

## Key Decisions

- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
- [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]]
- [[ADR-001 — Close and Replace, Never Mutate]] — applies to catalog renames (snapshot to detail at receipt)

## Connects To

- [[Vehicle Maintenance — Overview]] — internal-flow MOs drive demand
- [[Cost Ledger — Overview]] — parts cost reaches the ledger via the consuming [[Maintenance Order Item]]
- [[Integration — Maintenance × Spare Parts]] — picking → issue handoff
- [[Tire]] · [[Tire Position]] · [[Tire Depth Reading]]

## Open Questions #v2

- **Reservation semantics.** Should `approved` reserve stock against other concurrent picks? v1 says no — the storeroom serialises picks. Add soft-reserve when concurrency demands it.
- **Stock-count discrepancy resolution.** Auto-adjust on confirm vs. require manual approval for large variances. Defer.
- **Multi-warehouse / location.** Today's design assumes one inventory location per tenant. Multi-warehouse is a v2 schema extension (`location_id` on `SparePartDetail`).
- **Min/reorder level.** No `reorder_point` field today. Add when PO automation lands.
- **Supplier catalog vs internal catalog.** Today [[Spare Part]] is the internal SKU. Supplier-side catalog cross-walk (for receipts naming a different SKU) is a v2 feature.
