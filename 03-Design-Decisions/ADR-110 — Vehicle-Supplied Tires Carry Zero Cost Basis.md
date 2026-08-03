# ADR-110 — Vehicle-Supplied Tires Carry Zero Cost Basis

#decision #module/spare-parts #module/vehicle-maintenance #module/cost-ledger #status/active

## Status

Accepted. Code not started. Introduces a **non-purchasing tire-origin path** and pins the cost basis of tires that arrive already mounted on a vehicle — OEM tires on a newly-bought truck, or the fitted set on an onboarded used truck ([[ADR-111 — Fleet Onboarding Opening Balance]]) — to **zero by default**, because their capital is recovered through the vehicle, not through tire inventory.

Amends the "Tire row born at goods receipt" rule of [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]] §6a and the inventory-origin assumption of [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]. Builds on the per-tire amortization of [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]].

## Context

Every documented tire-birth path assumes a **supplier goods receipt**:

- [[ADR-053]] §6a: the `Tire` row is born at goods-receipt-confirm for a tire-category SKU.
- [[ADR-037]]: every tire carries `source_spare_part_detail_id` — a mandatory back-pointer to the inventory row it came from — and snapshots `purchase_price` from `SparePartDetail.price_per_unit`.

There is **no path for a tire that arrives already bolted to a vehicle**. Two real situations produce exactly that:

1. A **new vehicle bought with OEM tires fitted** (the showroom case).
2. An **existing used vehicle brought onto the platform** with its current set fitted (the migration case — see [[ADR-111]]).

Running a normal Spare Part Goods Receipt for those tires is wrong **twice**:

- **Phantom purchase.** The Spare Part GR header asserts supplier / dealer / PO and a parallel **AP obligation** (see [[Spare Parts — Overview]] Layer 3). No tire-supplier transaction occurred — the tires came *with* the truck. There is no honest supplier line to record.
- **Double count.** A vehicle's purchase price already capitalizes its tires and is recovered via the depreciation Cost Rule ([[ADR-004 — Vehicle Purchase Depreciation Spread]]). A GR would *also* snapshot `purchase_price` onto the `Tire` row → `current_cycle_cost` → per-km amortization on every trip ([[ADR-058]]). The same baht is expensed once through **vehicle depreciation** and again through **tire amortization**. This is exactly the double-count [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]] avoids by excluding `tire_replacement` / `tire_retread` from the repair add-on ("already captured by the amortization term").

So vehicle-supplied tires need (a) a way to exist as `Tire` rows **without** a GR, and (b) a cost basis that keeps their value in **exactly one** cost pipe.

### The two cost pipes

A vehicle's cost reaches trips through two independent channels:

| Pipe | Mechanism | Basis |
|---|---|---|
| **Depreciation** | Vehicle purchase price spread over life ([[ADR-004]]) | Time |
| **Per-tire amortization** | `(current_cycle_cost ÷ current_cycle_max_mileage) × distance_km` per mounted tire ([[ADR-058]]) | Distance |

A tire's value must travel down **one** pipe, never both. For a tire that came with the vehicle, its capital is already in the depreciation pipe.

## Decision

### 1. Non-purchasing tire origin ("vehicle-supplied")

A second tire-birth path mints a `Tire` row and opens its `TirePosition` **without** a Spare Part Goods Receipt, **without** a `SparePartDetail`, **without** a supplier / AP obligation, and **without** a `tire_replacement` [[Cost Event]].

- The path does **not** go through a [[Maintenance Order]]. It is a direct provisioning action, part of vehicle create / onboarding (see [[ADR-111]]) — analogous to the internal tire endpoints of [[ADR-053]] §3, but for creation. Permission-gated.

Tire tracking remains in-house only ([[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]): vehicle-supplied tires attach only to Vehicles with `ownership ∈ {owned, leased}`.

#### `Tire.origin` — one discriminator for three birth channels

A `Tire` row can be created by exactly one of three channels, and `Tire.origin` records which. It is the **single source of truth** for provenance:

| `origin` | Born via | Capital |
|---|---|---|
| `goods_receipt` | Spare-parts GR ([[ADR-053]] §6a; has `SparePartDetail`) | Entered our cost ledger as a `CostEvent` |
| `vehicle_supplied` | Per-vehicle provisioning (this ADR) — arrived mounted on a vehicle | In vehicle depreciation; zero basis (§2) |
| `imported` | Bulk import framework ([[ADR-072 — Bulk Import Framework]]) at tenant migration | Opening balance from prior records |

Only `goods_receipt` put capital in our ledger; the other two are opening balances (no `CostEvent`). The cost-relevant test is therefore the binary `origin == goods_receipt`.

**`origin` supersedes the legacy `source_spare_part_detail_id IS NULL` cue.** That column is still nullable (was the mandatory inventory back-pointer in [[ADR-037]]; `SET NULL` on delete), but NULL is an unreliable discriminator — a genuine `goods_receipt` tire whose `SparePartDetail` is deleted becomes NULL and would falsely read as migration-origin. The [[ADR-072]] tire importer historically used NULL to mean "migration-origin"; that convention is **retired** in favour of `origin`. The migration seeds it once (`UPDATE t_tire SET origin='imported' WHERE source_spare_part_detail_id IS NULL`) and nothing relies on NULL thereafter. `default = goods_receipt`; the importer explicitly stamps `imported`; provisioning stamps `vehicle_supplied`.

### 2. Zero cost basis for OEM tires on a newly-purchased vehicle

When a vehicle is bought **new** through the platform and comes with tires fitted, each fitted tire is minted with:

| Field | Value |
|---|---|
| `current_cycle_cost` | **0** |
| `current_cycle_max_mileage` | manufacturer expected life (mandatory per [[ADR-058]]) |
| `current_cycle_km` | 0 |
| `lifetime_km` | 0 |
| `purchase_price` (immutable origin) | 0 |
| `max_mileage` (immutable origin) | manufacturer life |

**Rationale.** The tire's capital is inside the vehicle price and recovered via the [[ADR-004]] depreciation rule. The amortization pipe contributes `0 ÷ max_mileage × distance = 0` → no double count. The **vehicle** carries depreciation (tires included) + maintenance + future replacement-tire cost; the **OEM tire** carries nothing until real money touches it.

### 3. Cost travels down one pipe, and follows the tire

`current_cycle_cost` lives on the `Tire` row ([[ADR-058]]), not on the vehicle. A **zero-basis tire rotated to another vehicle stays zero** — its capital is still being recovered through the *original* vehicle's depreciation, which is unaffected by where the rubber sits.

This is an **allocation nuance** (one truck's depreciation covers another's tire wear), not a double count: system-wide the value is counted exactly once. It **self-corrects** the moment real money touches the tire:

- **Retread** → `current_cycle_cost = retread_cost` (real spend); amortizes normally ([[ADR-058]] retread reset).
- **Replacement** → the old tire retires at 0; the new tire is a **real supplier GR** with real cost.

So zero is only ever the tire's **first (vehicle-supplied) life**.

### 4. No CostEvent at provisioning

Vehicle-supplied tire birth emits **no** `tire_replacement` CostEvent — that event means "we bought a tire," which we did not. Where the tire's basis is non-zero (the onboarded used-tire case, [[ADR-111]] §3), its value enters the ledger **only forward**, via per-km amortization ([[ADR-058]]). No historical cash event is fabricated.

### 5. Relationship to the bulk tire importer ([[ADR-072]])

The [[ADR-072 — Bulk Import Framework]] tire adapter and this per-vehicle provisioning path both create non-GR tires, and both were needed. They divide as:

| | Bulk import ([[ADR-072]]) | Per-vehicle provisioning (this ADR) |
|---|---|---|
| Trigger | One-time tenant migration | Ongoing — any vehicle that arrives with tires (new OEM truck, or a single used truck) |
| Input | Spreadsheet, whole tire population | Per-vehicle form, the fitted set |
| Scope | Mounted **and** spare / dismounted / retreaded stock | Mounted tires only |
| Creates | Bare `Tire` rows | `Tire` **+** open `TirePosition` **+** remaining-life economics |
| `origin` | `imported` | `vehicle_supplied` |

Rule of thumb: migrating an existing fleet's whole tire record → import; onboarding a specific vehicle's fitted tires (with positions + cost basis) → provisioning. Both are opening balances (no `CostEvent`); `origin` keeps them distinguishable.

**Resolved ([[ADR-072]] amendment):** the importer is now **unmounted-stock-only** — it rejects `status = mounted` (which would be a phantom mount with no `TirePosition`, invisible to cost/layout). Mounted onboarding goes through this ADR's per-vehicle provisioning; bulk mounted-fleet migration (import with `position_index` columns opening positions with these same economics) is a named deferred enhancement in [[ADR-072]].

## Consequences

- **Good:** No phantom AP, no double-counted tire capital. Books match reality for the overwhelmingly common "truck came with tires" case.
- **Good:** OEM tires stay fully tracked operationally (serial, position, wear, replacement scheduling) — they just cost 0 per km until first retread/replacement.
- **Good:** Reuses [[ADR-058]] amortization untouched; the only lever is the cost basis set at birth.
- **Good:** `origin` unifies three previously-ambiguous birth channels (GR / import / provisioning) under one queryable discriminator, and retires the fragile `source_spare_part_detail_id IS NULL` cue the importer used to rely on.
- **Tradeoff:** Nullable `source_spare_part_detail_id` weakens the "every tire has an inventory origin" invariant of [[ADR-037]]. Guarded by `Tire.origin`: `goods_receipt` tires still require the back-pointer; `vehicle_supplied` / `imported` tires legitimately have none.
- **Tradeoff:** Cross-vehicle rotation of a zero-basis tire leaves its wear cost on the original vehicle's depreciation. Accepted as immaterial for first-life tires; self-heals at retread.
- **Tradeoff:** A new provisioning path outside both GR and MO. Permission-gated and additive.

## Schema deltas

```sql
ALTER TABLE t_tire
    MODIFY COLUMN source_spare_part_detail_id INT NULL,   -- already nullable
    ADD COLUMN origin ENUM('goods_receipt','vehicle_supplied','imported')
        NOT NULL DEFAULT 'goods_receipt';

-- Seed the authoritative column from the deprecated NULL cue, one time:
UPDATE t_tire SET origin = 'imported' WHERE source_spare_part_detail_id IS NULL;
```

`current_cycle_*` columns already exist per [[ADR-058]]. No CostEvent, no SparePartDetail, no GR rows are created on this path. The [[ADR-072]] tire adapter overrides `build_instance` to stamp `origin = imported`.

## Related

- [[ADR-111 — Fleet Onboarding Opening Balance]] — the migration procedure that consumes this path with remaining-life economics
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]] — inventory-origin back-pointer now nullable
- [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]] — §6a "born at GR" gains a second path
- [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]] — the amortization pipe; cost basis lever
- [[ADR-004 — Vehicle Purchase Depreciation Spread]] — the depreciation pipe that carries OEM tire capital
- [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]] — the anti-double-count principle applied here
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — in-house-only tire scope
- [[ADR-072 — Bulk Import Framework]] — the other non-GR tire birth channel; `origin = imported`
- [[Tire]] · [[Tire Position]] · [[Spare Parts — Overview]]
