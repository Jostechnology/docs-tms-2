# ADR-120 — Create-Time Manual ActualCost for Dedicated Trips

#decision #module/work-order #module/cost-ledger #module/order-mgmt #status/active

## Status

Accepted — 2026-07-22 (owner-decided: immediate creation on the PLANNED WO, all six components flat THB, sub-contract exclusion upheld, snapshot protected from the cron).

**Amends [[ADR-118 — ActualCost Creation Methods and Re-Derivation]]** — the three-method enum opens to a fourth, `manual_components`, and the COMPLETED/CLOSED_PARTIAL status guard does not apply to this method's create-time path. ADR-118's core claim — *"non-fuel components are recomputed at generation time, identical for all three methods"* — now reads *"for the three derivation methods"*; `manual_components` is the named exception where every component is operator-typed.

**Amends [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]]** — its "no cost-model changes of any kind" consequence is revised: the dedicated instant-WO flow may now attach a create-time [[Actual Cost]].

**Amends [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]** — the `wo.cost` + per-stop overwrite can now happen from WO creation, not only after close. The active/superseded versioning, one-active-row invariant, and cron idempotency stand unchanged.

Relies on [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] (exclusion upheld) and [[ADR-114 — Dual-Locale User-Facing Messages]] (all new guards carry codes). Interacts with [[ADR-058]] (tire accrual — see Consequences).

## Context

เหมาคัน (FTL dedicated) trips are frequently priced *and costed* up front: the operator knows what the trip will actually cost at booking time — the agreed fuel money, the driver's trip rate, a fixed share — and does not want to wait for the WO to complete and the fuel ledger to catch up. ADR-112's instant-WO flow already lets the order form bind the vehicle, driver, and a driver-rate override at creation; the cost side had no equivalent. The only ActualCost entry points (ADR-118) require a COMPLETED/CLOSED_PARTIAL WO and recompute every non-fuel component from the ledger, discarding operator knowledge.

## Decision

### 1. Fourth method: `manual_components`

`ActualCost.method` gains `manual_components`: **all six components** (`fuel_cost`, `fixed_cost_share`, `tire_cost`, `maintenance_cost`, `driver_cost`, `events_cost`) are operator-typed flat THB; `total` = their sum, computed server-side. **No fuel derivation exists**: `fuel_efficiency_kmpl`, `avg_price_per_liter`, `estimated_liters` are NULL (the three columns are relaxed to nullable), `interval_*` and the FuelLog bracket ids stay NULL as in the other manual methods. `generated_by = manual:<user>`.

### 2. Created at WO creation, same transaction

The method is reachable **only** through the instant-WO flow: an optional `actual_cost` block on `POST /orders/<id>/create_work_orders` (and the `work_order` block of `POST /orders/direct_trip`). The row is inserted in the same transaction as the PLANNED WorkOrder — a rejected cost payload rolls the whole WO (and, on the direct-trip path, the order) back. There is no post-hoc endpoint to attach a `manual_components` row to an existing WO; after close, the ADR-118 methods are the way in.

### 3. Guards

- **Bound OWNED/LEASED tractor required.** A typed slot (ADR-090, no vehicle) cannot prove ownership, so the block is refused without a `vehicle_id` (`ACTUAL_COST_CREATE_REQUIRES_VEHICLE`). Sub-contracted vehicles are refused with the same code as every other path (`COST_RECOMPUTE_SUBCONTRACTED`, ADR-029 upheld).
- **Amounts**: each component optional, ≥ 0, defaulting to 0; at least one must be > 0 (`ACTUAL_COST_CREATE_INVALID_AMOUNT`, `ACTUAL_COST_CREATE_EMPTY`).
- **Exactly one WO.** The figures are per-trip; an order that would yield more than one WO refuses the block before creating anything (`ACTUAL_COST_CREATE_MULTI_WO`).
- The one-active-row invariant is enforced with the same lock + supersede discipline (trivially satisfied on a brand-new WO).
- New codes use the `ACTUAL_COST_CREATE_` prefix — deliberately **not** `COST_RECOMPUTE_`, which the FE keys on to offer the post-close manual fallback.

### 4. wo.cost from day 0

The ACTIVE row owns `wo.cost` from the moment it exists (ADR-043 semantics). Per-stop costs are overwritten with the **even split** — planned stops carry no actual distance, so the proportional split's fallback applies.

### 5. Snapshot protection and true-up

- The cron never sees the WO: the scan's eligibility predicate already excludes any WO with an ACTIVE ActualCost, so the create-time row is invisible to `scan-actual-costs` forever.
- `recompute_for_wo(replace=False)` conflicts (`COST_RECOMPUTE_ALREADY_EXISTS`, 409); an **explicit human** recompute-with-replace after close supersedes the snapshot with a derived row — that is the sanctioned true-up path.

## Consequences

- **Tire accrual gap (accepted).** ADR-058 tire-mileage accrual runs only inside the derivation persist path. A `manual_components` WO never enters the cron, so its tires accrue mileage **only** when someone runs recompute-with-replace after close. Mitigation: recompute after close to true-up tires and ledger components; revisit if fleets run mostly on create-time costs.
- **Permission tradeoff (accepted).** The BE accepts the block under `WORK_ORDER.create` (the permission the endpoint already carries; `verify_permission` is decorator-only). The FE additionally hides the entry panel without `WORK_ORDER_COST.create`. Revisit if a programmatic permission helper lands.
- The FE detail page suppresses the fuel-derivation tiles/formula for this method and states the provenance ("typed by the operator at WO creation").
- The FE entry panel does **not** let the operator type the driver component: it mirrors the ค่าเที่ยวเหมา driver-rate override from the instant-WO panel read-only and sends it as `driver_cost` (0 when no driver/override). The agreed trip rate IS the driver pay (ADR-112/115 override semantics), so the snapshot's driver figure matches what the ledger would accrue — one number, entered once. The API contract is unchanged; `driver_cost` remains an ordinary payload field.
- Migration `a124acmanual`: widens the `actualcostmethod` ENUM, relaxes the three fuel columns to NULLable.

## Related

- [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] — the three derivation methods this one sits beside
- [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] — the instant-WO flow that hosts the entry
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] · [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[Actual Cost]] — entity
