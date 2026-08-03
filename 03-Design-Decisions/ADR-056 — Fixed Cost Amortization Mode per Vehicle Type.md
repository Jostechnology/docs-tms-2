# ADR-056 — Fixed Cost Amortization Mode per Vehicle Type

#decision #module/cost-ledger #module/work-order #module/vrp #status/active

## Status

Accepted. Adds a per-[[Vehicle Type]] enum that selects how a vehicle's daily fixed cost (depreciation, lease, fixed insurance) is attributed to a single trip — for both planning-time estimates ([[ADR-054]] / [[ADR-055]] consumer) and actual WO close ([[ADR-023]] consumer). Replaces the implicit one-size-fits-all attribution that `wo_cost_service._compute_fixed_share` and `trip_cost_service.estimate_trip_cost` had been embedding silently.

## Context

A vehicle accrues fixed-time cost (depreciation per [[ADR-004]], lease, insurance) per calendar day regardless of how many trips it performs. Attributing that daily total to a single trip requires a denominator. The right denominator depends on how the fleet is operated — and that varies.

Three fleet shapes appear in real operations:

1. **Dedicated.** A long-haul 22-wheel runs one (or rarely two) trips per day. The vehicle "earns" its daily depreciation across those few trips; if there's only one, it absorbs the full amount.
2. **Working-hours fleet.** A standard 8-hour delivery fleet — multiple trips per day, mostly within an 8-hour window. Each trip should amortize against the working day, not the calendar day, so a typical day's trips sum to roughly the daily fixed total.
3. **Continuous fleet.** Taxi or 24/7 last-mile — the vehicle is in service across a 24-hour day. Each trip amortizes against the 24-hour calendar day; a fully booked day sums to exactly the daily fixed total.

The previous-system equivalent (and our v1 first cut) hardwired one formula:

- `wo_cost_service._compute_fixed_share` (actuals) used **distance-share across same-day sibling WOs** — the Dedicated shape, distance-weighted.
- `trip_cost_service._compute_fixed_share` (planning, just landed) used **`duration / 86400`** — a partial Continuous shape with no sibling awareness, which understates fixed share whenever the working day is shorter than 24 hours.

These two were inconsistent with each other and neither was generalizable to fleets with different shapes. A single mode is wrong for fleets that mix long-haul tractors and city 4-wheelers under one tenant.

[[Vehicle Type]] is the right scope for the choice. Truck class typically dictates how the asset earns its keep — a long-haul 22-wheel is operationally Dedicated regardless of which company owns it; a city scooter is Continuous regardless of company. Per-vehicle scoping is too granular (operators don't want to set this on every plate); system-wide is too coarse (mixed fleets are common).

## Decision

**[[Vehicle Type]] gains a new column `fixed_cost_amortization_mode` (enum). Both `wo_cost_service._compute_fixed_share` and `trip_cost_service._compute_fixed_share` branch on this value when computing the per-trip fixed share. Default is `dedicated` — preserves existing behavior for all existing rows.**

### VehicleType field

| Field | Type | Notes |
|---|---|---|
| `fixed_cost_amortization_mode` | enum: `dedicated` \| `working_hours` \| `continuous` | NOT NULL, default `dedicated` |

Backfill on migration: every existing row gets `dedicated`.

### Modes

```
DEDICATED
  Planning estimate:
    fixed_share = daily_fixed × (this_trip_distance_km / Σ same-day draft trip distance_km)
    If no other drafts → full daily_fixed.
    If all drafts have 0 distance → daily_fixed / count(drafts).

  Actual (WO close):
    fixed_share = daily_fixed × (this_wo_distance_km / Σ same-day sibling WO distance_km)
    Matches existing ADR-023 behavior.

WORKING_HOURS
  Planning estimate AND actual:
    fixed_share = daily_fixed × (duration_seconds / 28800)
    No sibling awareness — purely duration-based against an 8h day.

CONTINUOUS
  Planning estimate AND actual:
    fixed_share = daily_fixed × (duration_seconds / 86400)
    No sibling awareness — purely duration-based against a 24h day.
```

`daily_fixed` is the sum of active `fixed_time` [[Cost Rule]] amounts on the date, normalised to per-day per [[ADR-004]] (depreciation), lease rules, etc. — same as today.

### Where the mode is read

- **Actuals** — `wo_cost_service._compute_fixed_share` reads the mode from the WO's tractor's vehicle_type. Per [[ADR-030]] there can be a tractor + trailer; the tractor's mode wins. (If trailers ever carry independent fixed costs, that's a future ADR.)
- **Planning** — `trip_cost_service._compute_fixed_share` reads the mode the same way, via `cost_cache.get_vehicle_by_id` + `cost_cache.get_vehicle_type_by_id`. The Dedicated branch additionally needs sibling draft trips on the same date for the chosen vehicle — `planning_service.estimate_trip_costs` aggregates them and passes through.

The mode is **not** stored on the trip or WO. Read-through from VehicleType, exactly as today's `default_fuel_lpk` and capacity overrides work.

### Planning vs Actuals alignment

The two paths use the same denominator semantics in `working_hours` and `continuous` modes — planning and actuals can't diverge structurally. In `dedicated` mode they diverge by intent: planning uses *drafted* siblings, actuals use *committed* siblings. This is acceptable — planning is an estimate, and the planner sees the share decrease in real time as they add trips to the same vehicle on the same day, which is the useful UX.

### Cache impact

`fixed_cost_amortization_mode` is part of the [[Vehicle Type]] dict cached by `cost_cache.get_vehicle_type_by_id`. No new cache key, no new bust path — the existing `bust_vehicle_type` (in `vehicle_service.update_vehicle_type`) already covers it.

## Consequences

- **Good:** Fits varied fleet shapes within one tenant (long-haul + city last-mile under one deployment).
- **Good:** Default `dedicated` preserves existing behavior for all current rows; no surprise migration.
- **Good:** `working_hours` and `continuous` are fully duration-based — no sibling lookups, no draft-vs-committed divergence.
- **Good:** Planning and actuals share the same formula in every mode (Dedicated diverges only in *which* siblings — drafted vs committed — not in shape).
- **Tradeoff:** Operators have a new dimension to configure on VehicleType. Mitigated by sensible default; UI can hide the field behind an "advanced" flag if needed.
- **Tradeoff:** The Dedicated planning path needs all draft trips for the same `(vehicle, date)` passed in. That's a small but real signature change to `trip_cost_service.estimate_trip_cost` and to the planning service helper.
- **Tradeoff:** Planning estimate in Dedicated mode shifts as the planner adds same-vehicle-same-date trips. This is the intended UX, but worth surfacing in the cost-pill tooltip ("share of N trips today") so the number isn't surprising.

## Amendment — 2026-07-24 — Sibling-set staleness in the Dedicated actuals branch

#status/proposed

The Dedicated actuals formula above is correct as written. Its **evaluation timing** is not, and the day's shares do not sum to `daily_fixed`.

`wo_cost_service._compute_fixed_share` resolves siblings via `get_completed_wos_for_vehicle_on_date`, which filters to `COMPLETED` / `CLOSED_PARTIAL`. But `finalize_wo_cost` persists at each WO's *own* close, and no later close revisits a sibling that already closed. The sibling set is therefore evaluated once, against whatever had closed at that instant.

One vehicle, two trips on the same date, `daily_fixed = 1,000`, 100 km each:

| Event | Sibling set seen | Charged |
|---|---|---|
| WO A closes first | empty — B is still in progress | **1,000** (full day) |
| WO B closes later | `[A]` — now COMPLETED | 1,000 × 100/200 = **500** |
| | | **1,500 against 1,000 incurred** |

Sequential closes mean the first WO of any multi-trip day always takes 100%. The error is one-directional: the day is **over**-charged, never under-charged.

Two further asymmetries in the same branch:

- Sibling distance reads `total_distance_actual_km or 0`, while this WO's distance goes through `_resolve_wo_distance` (actual → planned route → 0). A sibling without actual km yet contributes 0 to the denominator, handing this WO ~100% of the day.
- The `working_hours` and `continuous` branches are uncapped by design (this ADR specifies duration-only, no sibling awareness). A 20-hour WO therefore takes 20/28800 × 86400 = **2.5×** the vehicle's daily fixed cost. That is the documented consequence of a duration denominator, not a defect — recorded here so it is not "fixed" by accident.

### Blast radius

- `Σ wo.cost` is inflated on multi-trip days, which **deflates** `burden_uplift` (`overhead / direct`). The burden multiplier reads low exactly on the busiest periods.
- `resolve_wo_component_splits` recomputes the CPK model at read time, when all siblings *are* closed, so it returns the **correct** share while the persisted `wo.cost` holds the inflated one. `Σ components ≠ direct_cost` on the same report row, and nothing currently flags it.
- `ActualCost.fixed_cost_share` is taken from `compute_wo_cost` at derivation time (`actual_cost_service`), so ACTIVE snapshots have **frozen** whichever value was current then. Fixing the compute path does not retroactively correct existing rows; only re-derivation per [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] does.
- [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] measures absorbed fixed cost. Until this is fixed, absorbed is overstated and reported idle reads artificially low. This amendment is a prerequisite for that ADR.

### Correction

Keep committed siblings. This ADR's intent — actuals count trips that actually happened, planning counts drafts — is sound and is retained. The fix is to **re-evaluate the day, not to widen the set**:

1. When a WO closes or is cancelled, re-finalize the fixed share of every same-date, same-vehicle sibling, so the day rebalances as its composition changes.
2. Use `_resolve_wo_distance` for sibling distance, matching how this WO's own distance is resolved.

**Residual, accepted:** a sibling whose `wo.cost` is owned by an ACTIVE ActualCost must not be rewritten ([[ADR-043]] gives that row ownership). On such days the rebalance is partial. Emit a note rather than silently half-correcting; the reconciliation guard in [[ADR-122]] surfaces the residual drift.

Widening the sibling set to all non-cancelled WOs was considered as a cheaper alternative — it removes the ordering dependency without any re-finalize pass, and matches what the planning path already does. Rejected: it charges fixed cost to trips that may never run, and it contradicts this ADR's committed-vs-drafted distinction, which exists for a reason.

## Related

- [[ADR-004 — Vehicle Purchase Depreciation Spread]] — what feeds `daily_fixed`
- [[ADR-016 — Cost Per Km Buckets]] — variable cost (untouched by this ADR)
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — Dedicated mode preserves this; the other modes are an extension, not a replacement
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract trips bypass this entirely (no vehicle-side fixed cost; SubcontractorRate is the whole story)
- [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]] — tractor's mode wins on multi-asset WOs
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — mode rides on the cached VehicleType dict, no new cache scope
- [[ADR-055 — Vehicle-Type-Only Planning Draft Assignment]] — the in-house range preview applies this mode per candidate vehicle
- [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] — why frozen ActualCost snapshots need re-derivation, not just a compute-path fix
- [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] — depends on the amendment above; measures how much `fixed_cost_share` the fleet actually absorbs
- [[Vehicle Type]] · [[Vehicle]] · [[Cost Rule]] · [[Work Order]]
