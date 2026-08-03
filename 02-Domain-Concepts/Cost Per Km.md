# Cost Per Km

#concept #module/cost-ledger #module/vehicle-maintenance #status/active

> A derived per-kilometer rate per vehicle, split into buckets (`maintenance`, `tire`) so each cost component is independently visible. Smooths lumpy events into stable rates for per-WO variable cost. **Note**: per [[ADR-044]], the `fuel` bucket is **not stored** in `t_cost_per_km` — fuel cost on a WO is derived from `LPK × price_per_litre` directly, not from a per-km rate. The `FUEL` enum value is retained on `CostBucket` so the WO compute loop can invoke the fuel resolver, but the refresh job writes no FUEL row.

## Definition

Cost Per Km is a derived rate, computed per `(vehicle, bucket)`. It is **not stored as a fact** — computed from [[Cost Event]] data and odometer/trip records. Recalculated weekly or monthly per [[ADR-002 — Compute on Read, Cache When Needed]] and [[ADR-016 — Cost Per Km Buckets]].

## Buckets

| Bucket        | Sources                                        | Default lookback | Stored in `t_cost_per_km`? |
| ------------- | ---------------------------------------------- | ---------------- | -------------------------- |
| `fuel`        | derived: `LPK × price_per_litre` ([[ADR-044]]) | n/a              | No                         |
| `maintenance` | Repair events, scheduled service events, parts | 6 months         | Yes                        |
| `tire`        | Tire purchase events, tire-specific work       | 12 months        | Yes                        |

Buckets are extensible — new buckets (`lubricant`, `wash`) can be added without schema change. Each bucket has its own lookback window per its volatility profile.

Only events with `cost_classification = variable_usage` feed the buckets. `one_off` events (per-WO incidentals, vehicle purchase, disposal) are excluded.

## Calculation

```
Inputs:
  - vehicle_id
  - bucket (fuel | maintenance | tire | ...)
  - lookback_window (per bucket default, configurable per tenant)

Steps:
  1. Sum CostEvent.amount for this vehicle within the lookback window
     where cost_classification = variable_usage AND cost_type in bucket's types
  2. Sum km driven by this vehicle in the same window
     (Σ WorkOrder.total_distance_actual_km over COMPLETED / CLOSED_PARTIAL WOs
      — NOT the ADR-079 odometer ledger. See the note below.)
  3. cost_per_km(vehicle, bucket) = total_cost / total_km

Example (vehicle V1, last 6 months):
  maintenance events: 180,000 baht, 28,000 km → 6.43 baht/km
  tire events:         84,000 baht, 28,000 km → 3.00 baht/km

Variable cost rate fed to WO cost: 9.43 baht/km (maintenance + tire).
Fuel cost on a WO is computed separately as LPK × price_per_litre × distance per [[ADR-044]] and is not stored in `t_cost_per_km`.
```

> **Two notes — 2026-07-29.**
>
> **This doc is stale on storage.** [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]] dropped `t_cost_per_km` and the manual `refresh` button; CPK is computed on read and cached in `cost_cache`, credibility-weighted against the VehicleType prior. Read ADR-099 for the live model; the formulas above are still the right shape, the persistence and the refresh trigger are not. (Fuel efficiency is also km/L now, not LPK — [[ADR-109 — Unify Fuel Efficiency Metric on km per Litre]].)
>
> **Step 2's km base is the *billable* kilometre, and that is deliberate.** `WorkOrder.total_distance_actual_km` is `odometer_end − odometer_start`, where `odometer_end` is a free operator input at WO close — nothing pins it to the last customer stop, and how much empty running sits inside it varies per trip with where the driver decided the trip ended. (That discretion is the same reason a [[Yard]] is never a [[Work Order Stop]]; see [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] §6.) So the rate above is a **cost-recovery rate**: all spend, including empty running, divided by the kilometres actually billed. Deadhead is absorbed by division, not by being counted.
>
> [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] names this rate **`cpk_recovery`**, leaves it exactly as-is, and adds a second read-only rate **`cpk_true`** (same spend ÷ [[ADR-079 — Odometer Reading Ledger]] ledger km) for efficiency, benchmarking and deadhead-inclusive pricing views. See §The Two Bases below.

## The Two Bases

Per [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]], the same windowed spend is published over two different denominators. They answer different questions and are not interchangeable.

| | Denominator | Answers | Who reads it |
|---|---|---|---|
| **`cpk_recovery`** | `Σ WorkOrder.total_distance_actual_km` (billable km) | "what must I charge per km to get my money back?" | `wo_cost_service` at close, Pricing Console, Rate Cards, Spot Quote, VRP estimates, `vehicle_dashboard_service` rollup |
| **`cpk_true`** | ledger km ([[ADR-079 — Odometer Reading Ledger]]) | "what does a kilometre of wheel-turning actually cost?" | fleet efficiency, vehicle benchmarking, true km/L, [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]] deadhead delta |

**The rule: costing and pricing read `cpk_recovery`; efficiency and deadhead read `cpk_true`.** Never a bare `cpk` in a payload or a variable name.

`cpk_recovery` holds an exact absorption identity — `cpk_recovery × Σ WO_km = total spend` — so every baht of spend lands on some WO. Moving the costing basis to `cpk_true` would break it and strand the cost of non-WO running in the same way [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] describes for fixed cost. That is why ADR-126 adds a rate rather than replacing one.

`cpk_true` is suppressed — not silently backfilled from the WO sum — whenever the ledger cannot support it: sub-contracted vehicles (they write no readings), windows preceding ledger migration, and tenants whose drivers skip the odometer field. Those tenants keep `cpk_recovery` and lose nothing.

**For a vehicle TYPE** (ADR-126 §Phase 1a, added 2026-07-30) the same suppression logic applies one level up. A type publishes `cpk_true` only when its resolving vehicles carry enough of the type's ledger-window **km** (threshold `TYPE_CPK_TRUE_MIN_KM_COVERAGE`, proposed 0.80); the aggregate is the unweighted mean over resolvers only, never a mix of resolved and fallen-back vehicles; and the payload always states the coverage it was computed from. Below threshold the type's `cpk_true` is suppressed and consumers report `cost_basis: cpk_recovery`. This matters because `estimate_trip_cost_for_type` — every type-mode Pricing Console trip and every VRP unspecified slot — averages across a type rather than reading one vehicle.

**Which components actually change with the basis.** Only rates *derived* as spend ÷ km do: **maintenance CPK** and the **`tire_repair`** add-on. Fuel uses a configured `fuel_kmpl`, tire amortization is a lifecycle rate over a tire's rated mileage, and driver / subcontract per-km are contractual — all of them are already true unit rates and are correct on any distance, empty or loaded. Swapping basis does not touch them.

## Total Variable Cost on a Work Order

```
WO.variable_cost =
      (maintenance_cpk + tire_cpk) × wo.actual_distance_km
    + resolved_lpk × price_per_litre(wo.date) × wo.actual_distance_km
```

The first term comes from `t_cost_per_km` (maintenance + tire buckets, baht/km).
The fuel term is derived per [[ADR-044]] from `LPK × price_per_litre` — the fuel CPK bucket's litres/km value is **not** the same path used at WO compute (the WO path uses the resolved override-chain LPK directly, not the windowed observed LPK).

## Cold Start

Applies to maintenance and tire only — fuel does not use `t_cost_per_km`. Locked by [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]].

Resolution per `(vehicle, bucket)` for `maintenance` and `tire`:

```
events_in_window = CostEvents matching (vehicle, bucket) in lookback window
km_in_window     = km driven by vehicle in lookback window

IF events_in_window non-empty AND km_in_window > 0:
    cpk = Σ events.amount / km_in_window      (computed baht/km)
ELSE:
    cpk = vehicle.vehicle_type.default_<bucket>_per_km   (seed)
```

Cold-start mode is per-bucket — a new vehicle may have a stable tire signal after one wear cycle but no maintenance signal yet, in which case `tire` reads computed and `maintenance` still reads default.

Sub-contracted [[Vehicle]] rows do not consult CPK at all — sub-contract WO cost is shaped by [[Subcontractor Rate]] and the `subcontract_payout` event per [[ADR-029]].

## What Is NOT in Cost Per Km

| Cost | Where it lives instead |
|---|---|
| Depreciation, insurance, registration | `fixed_time` Cost Rules → per-WO `fixed_cost_share` |
| Vehicle purchase | One-off event, cash flow only |
| Tolls, parking, port fees | `one_off` events with `work_order_id` → per-WO `events_cost` ([[ADR-015 — Per-WO Cost Events]]) |
| Driver salary, per-trip, per-km | [[Driver Salary]] + [[Driver Rate]] |
| Office overhead | `fixed_time` rules with `entity_type=user` or `facility` → [[Monthly Operational Cost]] |

## Related

- [[Cost Event]] — source data
- [[Work Order]] — consumer of the rate via `variable_cost`
- [[Fuel Log]] — feeds the `fuel` bucket
- [[ADR-002 — Compute on Read, Cache When Needed]]
- [[ADR-014 — Cost Classification]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]]
- [[Integration — Order × Cost Ledger]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
- [[Integration — Fuel Log × Cost Ledger]]