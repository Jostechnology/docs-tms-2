# Integration — Fuel Log × Cost Ledger

#integration #module/driver-mgmt #module/vehicle #module/cost-ledger #status/active

> How [[Fuel Log]] entries become [[Cost Event]]s in the [[Cost Ledger]].

## Overview

Fuel cost is tied to vehicles, not Work Orders. A driver may refuel between trips, after hours, or partway through a multi-WO day; binding fuel to a specific WO would force artificial allocation. Instead, each Fuel Log inserts a Cost Event keyed to the **vehicle**. The cost flows through the vehicle pool and contributes to the vehicle's [[Cost Per Km]] over time.

## Data Flow

```
Driver submits Fuel Log via mobile app
  → INSERT FuelLog(vehicle_id, driver_id, refilled_at, liters, amount_thb, ...)
  → INSERT CostEvent(
        entity_type         = vehicle,
        entity_id           = fuel_log.vehicle_id,
        cost_type           = fuel,
        cost_classification = variable_usage,
        amount              = fuel_log.amount_thb,
        occurred_on         = fuel_log.refilled_at,
        source_type         = fuel_log,
        source_ref          = fuel_log.fuel_log_id
     )
```

The Cost Event is append-only per [[ADR-017 — Append-Only CostEvents]]. The `variable_usage` classification routes it to the `fuel` bucket of [[Cost Per Km]] per [[ADR-016 — Cost Per Km Buckets]].

## Why Vehicle, Not Work Order

A given fuel purchase fills the tank — not a single trip. Tying a 2,000-baht refill to one specific WO would either:

- Charge the entire 2,000 to that WO (wrong — fuel powers later trips too), or
- Force liter-based proration across future WOs (complex, brittle, hard to query).

Instead, fuel events accumulate at the vehicle level. The vehicle's variable cost rate ([[Cost Per Km]]) smooths fuel and maintenance into a per-km figure that gets applied to each WO's actual distance. See [[ADR-005 — Finance vs Operations Cost Views]].

## Two Questions, Two Sources

"How many litres" has two answers depending on **what you attribute to**. Picking the wrong source is the bug to avoid.

| The question is about… | Source | Why |
|---|---|---|
| A **unit of work** — a [[Work Order]], [[Order Line]], customer, per-trip P&L | **Derived**: `rate × that unit's distance`. For a WO this is `ActualCost.estimated_liters` (= `wo.distance / fuel_efficiency_kmpl`, the brim-to-brim rate per [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]]). | A refill fills the tank for *many* trips — it cannot be pinned to one. Per-work litres are unmeasurable, so they are derived from a rate, never summed from logs. |
| A **vehicle or fleet over a date window** — "how much fuel did truck V take on from X to Y" | **Fuel logs directly**: `Σ FuelLog.liters WHERE vehicle = V AND refilled_at ∈ [X, Y]`. | The vehicle genuinely bought that fuel — it is a measured fact. Do not synthesise it from a rate. |

The rule is **not** "never read litres from fuel logs." It is:

- **Never** source a *per-work-unit* litre from fuel logs — derive it from the rate.
- **Always** source a *vehicle/period* litre from fuel logs — it is the measured truth.

### Purchased vs burned

A vehicle-window sum is **fuel purchased** in the window, which equals **fuel burned** only when the tank level is identical at X and Y. Over an arbitrary window the endpoints don't align to full tanks, so there is a bounded tank-level error that washes out across many refills. This is acceptable for spend / procurement / CO₂ / [[Cost Per Km]] reporting — all of which legitimately use purchased litres. Label such figures **"purchased"**, not "used", so they are never confused with a WO's derived `estimated_liters`.

If a report genuinely needs *burned-doing-work* in a window, sum `ActualCost.estimated_liters` over the WOs that ran in `[X, Y]` (rate-derived, per-WO, then aggregated) — a narrower number that excludes deadhead and pre-ActualCost trips.

Reports that correctly read fuel logs directly (vehicle/fleet scope): `vehicle_fuel_consumption`, `carbon_footprint`, and the [[Cost Per Km]] refresh denominator.

### [[Actual Cost Fuel Entry]] is not in this ledger

[[ADR-118 — ActualCost Creation Methods and Re-Derivation]] adds `t_actual_cost_fuel_entry` — operator-typed refills attached to one [[Actual Cost]] snapshot. They look like Fuel Logs and are not: **no [[Cost Event]] is emitted, nothing reaches the vehicle cost pool or any [[Cost Per Km]] bucket, and no fuel report may read them.** They are often reconstructions or duplicates of already-logged receipts, so admitting them would double-count vehicle fuel spend. Every rule on this page — purchased-vs-burned, the two-questions-two-sources table, the CPK denominator — concerns [[Fuel Log]] rows exclusively.

## Edits and Reversals

Per [[ADR-017 — Append-Only CostEvents]], Cost Events are append-only. Editing or deleting a Fuel Log produces reversing/correcting events:

```
Edit fuel log: amount changed from 2,000 → 1,800
  1. INSERT CostEvent(amount=-2000, source_type=reversal,   source_ref=original_event_id)
  2. INSERT CostEvent(amount= 1800, source_type=correction, source_ref=original_event_id)

Delete fuel log:
  1. INSERT CostEvent(amount=-original_amount, source_type=reversal, source_ref=original_event_id)
  2. UPDATE FuelLog SET status=deleted
```

`SUM(amount)` over all events for the vehicle reconciles automatically. Negative amounts on reversals are valid per [[ADR-018 — Negative Amounts and Disposal]].

## Cost Per Km Refresh

[[Cost Per Km]] is a smoothed variable-cost rate per vehicle, recalculated weekly/monthly:

```
cost_per_km(vehicle, as_of_date) =
   Σ CostEvent(vehicle, cost_type IN [fuel, maintenance, ...]) over rolling window
   / Σ vehicle.total_distance_actual_km over same window
```

Fuel Log Cost Events feed directly into the numerator. No special handling needed — the formula already aggregates by `entity_type=vehicle`.

## Cost Ledger API

```
post_cost_event(entity_type=vehicle, entity_id=X, cost_type=fuel, amount=Y, event_date=Z, source_ref=fuel_log_id)
list_cost_events(entity_type=vehicle, entity_id=X, from, to)
get_cost_per_km(vehicle_id, as_of_date)
```

## Mobile API

```
POST /mobile/fuel_log
  { vehicle_id, refilled_at, liters, amount_thb, station_name, photo_url, payment_method }
  → driver_id taken from JWT (cannot spoof)
  → INSERT FuelLog
  → INSERT CostEvent
  → return { fuel_log_id }
```

The driver sees their submitted fuel logs in a personal history view. Editing past entries requires controller approval (deferred).

## Related

- [[Fuel Log]]
- [[Cost Event]]
- [[Cost Per Km]]
- [[Cost Ledger — Overview]]
- [[Driver]]
- [[Integration — Vehicle Maintenance × Cost Ledger]] — sibling integration for maintenance events
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-005 — Finance vs Operations Cost Views]]
