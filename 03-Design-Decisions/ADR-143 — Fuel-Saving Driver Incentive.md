# ADR-143 — Fuel-Saving Driver Incentive

#decision #module/billing #module/driver-mgmt #status/active

## Status

Accepted. The **first concrete earning source built under [[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]] §3**. It pays a driver a share of the fuel they save against an operator-set budget. Expected budget comes from [[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog|ADR-142]] (`FUEL_USAGE`); actual consumption and price come from [[Actual Cost]] (ADR-043 / ADR-097). No new measurement is introduced — this ADR wires existing data into a payout line.

## Context

[[ADR-141]] established that a new driver earning/deduction is a typed `DriverPayoutLine`, born compute-on-read at payout-draft time by reading its own source table, signed, append-only. It deliberately left `fuel_saving` unbuilt. This ADR builds it.

Grounding facts (verified against code):

- **Expected fuel is operator-entered, not computed.** Per [[ADR-142]], the operator types a flat **litre budget** per `(service, vehicle_type)` under code `FUEL_USAGE`. A system estimate (`distance / kmpl`) may prefill the field but is never authoritative — the business wants a human number.
- **Actual fuel already exists, as a projection.** `ActualCost` brackets a WO's driving window between two full-tank fuel logs, derives `actual_kmpl = odometer_diff / litres_burned`, and stores `estimated_liters = wo_distance / actual_kmpl` plus `avg_price_per_liter` (the realized pump price). There is **no** pure per-WO litre meter — `FuelLog` is per-vehicle — so `estimated_liters` is the best available actual.
- **Saving is real only because measured efficiency differs from the budget.** `saved_litres = FUEL_USAGE_budget − actual_litres`. Both-sides-same-formula would be zero; the measured actual is what makes it meaningful.

## Decision

### Line

Per [[ADR-141]] §3: add `DriverPayoutLineType.fuel_saving` (step 1) and `DriverPayoutSourceRefType.actual_cost` (step 2). The source record is the WO's `ActualCost` row — the system of record for *why* the amount is what it is. `work_order_id` is set; the line is signed (positive = earning).

### Computation (compute-on-read at payout draft; snapshot at issue per [[ADR-051]])

For each eligible WO (see gate) the driver worked in the period:

1. **Actual** — resolve litres + price from `ActualCost`, **tiered**, best first, and stamp which tier was used:
   - T1 `fuel_interval` — measured full-tank bracket (real data)
   - T2 `manual_kmpl` — operator-entered efficiency × distance
   - T3 `fuel_entries` — operator-entered ad-hoc refills
   - none / `manual_components` (no litres) → **no line**
   - `price = ActualCost.avg_price_per_liter` (realized pump price — **not** the `FuelPriceLog` market price, which is for pre-close projections).
2. **Expected** — `FUEL_USAGE` litre budget for `(wo.service, wo.vehicle_type)` via [[ADR-142]]. Not configured → **no line** (noted on the payout).
3. **Saving** — `saved_L = expected_L − actual_L`.
4. If `saved_L > 0`: `amount = round(saved_L × price × driver_share)`, emit a `fuel_saving` line. The `description` carries the math and the tier, e.g. `"Fuel saving WO-1234: budget 120 L − actual 104 L (measured bracket) × ฿38 × 50% = 304"`.
5. If `saved_L ≤ 0`: **loss handling** (see seam) — v1 floors at zero, emits nothing.

`driver_share` is a tenant [[System Setting]] `fuel_saving_driver_share` (default `0.5`), tunable without a deploy.

```mermaid
flowchart TD
  WO[Eligible WO] --> A["Actual: ActualCost (tiered)<br/>T1 bracket &gt; T2 manual_kmpl &gt; T3 fuel_entries"]
  WO --> E["Expected: FUEL_USAGE budget<br/>(service, vehicle_type) — ADR-142"]
  A --> S{saved_L = expected − actual}
  E --> S
  S -->|&gt; 0| PAY["fuel_saving line<br/>saved_L × avg_price_per_liter × driver_share<br/>source_ref = ActualCost, tier stamped"]
  S -->|&le; 0| LOSS{fuel_saving_loss_mode}
  LOSS -->|none v1| NIL[no line - floor at 0]
  LOSS -.->|percent / capped - future ADR| NEG[negative fuel_saving line]
  LOSS -.->|kpi - future| KPI[route to KPI module]
```

### Loss-recovery seam (designed now, off by default)

Collecting a driver's over-budget burn later must need no rework, so the branch and its knobs exist now; only `none` is live:

- `fuel_saving_loss_mode` — enum [[System Setting]], **`allowed_values = [none]` for now**. `percent` / `capped` / `kpi` are the documented extension points; each is activated by its own future ADR that implements the branch and widens `allowed_values` (an inert value in the dropdown would be a silent no-op, so it is not added before it works).
- Reserved param settings, seeded but unused until a mode goes live: `fuel_saving_loss_percent` (the "collect 50% of the loss"), `fuel_saving_loss_cap_thb` (the "max ฿500").
- When a non-`none` mode lands, a loss emits a **negative `fuel_saving` line** (ADR-141's signed convention — no new enum) or, for `kpi`, routes the overage to the future KPI module instead of a deduction.

### v1 eligibility gate

A flat-litre budget is a *whole-route* figure, so it is only sound when one WO maps cleanly to one route. A WO qualifies only when **all** hold:

- **main driver only** — the fuel saving is a single per-WO amount (one tank, one trip) and is paid to the WO's `main` driver. A `helper`'s payout gets no fuel_saving line for the WO; otherwise one physical saving would be paid in full to two drivers. (Helpers are still paid their own trip rates — this gate is specific to fuel saving.)
- single **service** — all its payable stops resolve to one `service_id` (multi-customer "milk run" WOs are ambiguous → skip);
- a resolvable **tractor vehicle_type** — the non-trailer tractor's type, taken as `COALESCE(Vehicle.vehicle_type_id, WorkOrderVehicle.vehicle_type_id)` (the bound vehicle's type is authoritative; `WorkOrderVehicle.vehicle_type_id` is only set on unbound typed slots, [[ADR-090 — Vehicle Type Snapshot on WorkOrderVehicle|ADR-090]]); must resolve to exactly one;
- `ActualCost` (the active row, ADR-043) populates both `estimated_liters` and `avg_price_per_liter` (`fuel_interval` / `manual_kmpl` / `fuel_entries`; `manual_components` has neither → skip);
- a `FUEL_USAGE` budget exists for `(service, vehicle_type)`;
- the WO is **not part of a split/merge chain** — `migrated_from_work_order_id IS NULL` and status is not `CLOSED_PARTIAL` ([[ADR-010 — Work Order Migration on Failure|ADR-010]]).

Anything ambiguous → no line, with a note on the payout. Cross-WO apportionment of a route budget across a split/merge is **deferred** (a flat budget cannot be cleanly divided; a per-km model would be required — a future ADR if needed).

## Consequences

- **Good:** first working source under the [[ADR-141]] contract; reuses existing data (`ActualCost`, [[ADR-142]] settings) — little new machinery beyond the enum values, the catalog seed, and one `_compute_fuel_saving_lines`.
- **Good:** operator owns the budget (a human litre number); the line is transparent — it names the tier its actual came from.
- **Good:** loss recovery is a documented seam, not a rebuild, when the business is ready.
- **Tradeoff — coverage:** the flat-litre budget is distance-blind and breaks on split/merge, so v1 pays only clean single-service single-WO routes; many WOs won't qualify. Accepted for v1; revisit with a per-km budget if coverage matters.
- **Tradeoff — duplication:** the budget is per `(service, vehicle_type)`, duplicated per customer (inherits [[ADR-142]] / [[ADR-020]]).
- **Tradeoff — actual is a projection:** `estimated_liters` (distance ÷ bracket kmpl), not a pure per-WO meter (`FuelLog` is per-vehicle). The incentive rewards measured-efficiency-vs-budget, which is the honest available signal.
- **Out of scope:** loss modes beyond `none` (seam only); KPI; any route-varying expectation other than the flat budget; cross-WO split/merge apportionment.

## Related

- [[ADR-141 — Driver Payout Line Taxonomy and Source Contract]] (parent — the line contract this fills)
- [[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog]] (expected-budget source — `FUEL_USAGE`)
- [[Actual Cost]] · [[Driver Payout]] · [[System Setting]]
- [[ADR-043 — Actual Cost Reconciliation]] · [[ADR-097 — Full-Tank Bracket Fuel Attribution]] · [[ADR-044 — Fuel Price Decoupling]] · [[ADR-109 — Unify Fuel Efficiency on km per Litre]]
- [[ADR-018 — Negative Amounts and Disposal]] (signed convention for a future loss line) · [[ADR-051 — Billing Documents Append-Only]]
- [[ADR-010 — Work Order Migration on Failure]] (split/merge, deferred) · [[ADR-090 — Vehicle Type Snapshot on WorkOrderVehicle]] · [[ADR-064 — Mass-Aware Fuel Efficiency]]
