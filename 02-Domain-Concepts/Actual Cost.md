# Actual Cost

#concept #module/work-order #module/cost-ledger #status/active

> Per-WO snapshot of cost using fuel from real [[Fuel Log]] data instead of [[Cost Per Km]]. Created by daily cron when bracket fuel data exists. Overwrites `wo.cost` when persisted.

## Definition

An Actual Cost row is a snapshot of one [[Work Order]]'s cost computed at one moment, with fuel cost derived from real fuel-refill bracketing the WO and the other components recomputed from current Cost Ledger primitives. Per [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]], when an ActualCost is persisted, `wo.cost` is overwritten with the new total.

Rows are versioned: re-running the cron produces a new row and supersedes the prior. The current truth for a WO is its single `active` ActualCost row (if any).

## Key Fields

| Field | Type | Description |
|---|---|---|
| `actual_cost_id` | int | PK |
| `work_order_id` | int | FK → [[Work Order]] |
| `generated_at` | datetime | When this snapshot was computed |
| `generated_by` | string | `cron` \| `manual:<username>` \| `override:<username>` |
| `fuel_efficiency_kmpl` | decimal | km per litre derived from the bracket interval |
| `avg_price_per_liter` | decimal | THB per litre from the bracket refill |
| `estimated_liters` | decimal | `wo.distance / fuel_efficiency_kmpl` |
| `fuel_cost` | decimal | `estimated_liters × avg_price_per_liter` |
| `fuel_interval_from_log_id` | int? | FuelLog F1 — opens the interval (refill before driving) |
| `fuel_interval_to_log_id` | int? | FuelLog F2 — closes the interval (refill after work ended) |
| `fixed_cost_share` | decimal | Same formula as ADR-023 fixed share |
| `tire_cost` | decimal | `cpk_tire × wo.distance` |
| `maintenance_cost` | decimal | `cpk_maintenance × wo.distance` |
| `driver_cost` | decimal | Sum across [[Work Order Driver]]s, same as ADR-023 |
| `events_cost` | decimal | `Σ CostEvent.amount WHERE work_order_id = wo.id` |
| `total` | decimal | Sum of all components above |
| `status` | enum | `active` \| `superseded` |
| `superseded_by_id` | int? | FK to the ActualCost row that replaced this one |
| `notes` | string? | Operator note (used on manual variant) |

## Constraints

- One **active** row per `work_order_id` at any time. Generation closes the prior active (`status = superseded`, `superseded_by_id = new.id`).
- `fuel_interval_from_log_id` and `fuel_interval_to_log_id` required when `generated_by = 'cron'`. Optional for `manual:` variant where operator provides figures directly.
- `fuel_efficiency_kmpl > 0`, `avg_price_per_liter > 0`, `estimated_liters >= 0`.
- WO's tractor [[Vehicle]] must be in-house (`ownership ∈ {owned, leased}`); sub-contract excluded per [[ADR-029]].

## Cron Eligibility (per ADR-043)

```
Eligible WO when:
  wo.status IN (COMPLETED, CLOSED_PARTIAL)
  AND tractor vehicle is in-house
  AND no active ActualCost exists for this WO
  AND ∃ FuelLog F1 with odometer_km, vehicle = tractor, refilled_at ≤ wo.driving_started_at
  AND ∃ FuelLog F2 with odometer_km, vehicle = tractor, refilled_at ≥ wo.work_ended_at
```

The cron picks the **most recent** F1 before driving and the **earliest** F2 after work ended.

## Generation Path

1. Detect eligibility (above)
2. Compute `fuel_efficiency_kmpl`, `avg_price_per_liter`, `estimated_liters`, `fuel_cost`
3. Recompute `fixed_cost_share`, `tire_cost`, `maintenance_cost`, `driver_cost`, `events_cost` from current ledger state
4. Sum to `total`
5. If a prior active row exists for this WO → mark it `superseded`
6. Insert new row, `status = active`
7. Update `wo.cost = total`
8. Recompute and persist per-stop costs (fuel_share is distance-proportional; fixed/driver/events stay even per [[ADR-023]])

## wo.cost Overwrite

```
wo.cost ← ActualCost.total
for each WoS in wo.stops:
    wos.cost ← (cpk_tire + cpk_maint) × wos.distance
              + (ActualCost.fuel_cost × (wos.distance / wo.distance))   ← fuel proportional
              + ActualCost.fixed_cost_share / N
              + ActualCost.driver_cost      / N
              + ActualCost.events_cost      / N
```

This deviates from the pure-CPK breakdown in [[ADR-023]] by replacing the fuel bucket portion with the proportional share of the actual fuel cost. Tire and maintenance buckets remain CPK-derived per stop.

## Manual Override

When bracket FuelLogs do not exist (cash refills, missing receipts, pre-system trip), operator can call:

```
POST /api/work_orders/<id>/actual_costs/manual
{
  "fuel_efficiency_kmpl": 3.5,
  "avg_price_per_liter": 32.00,
  "notes": "estimated from driver report — receipt lost"
}
```

Same generation path, but `fuel_interval_from_log_id` and `fuel_interval_to_log_id` stay NULL, `generated_by = 'manual:<username>'`. Audit trail captures the operator who entered the figures.

## Recompute

To force regeneration with current ledger state (after corrected FuelLog odometer, late CostEvent, etc.):

```
POST /api/work_orders/<id>/actual_costs/recompute
```

Re-runs the eligibility check, generates a new row, supersedes the old. If conditions are no longer met (e.g. F2 was deleted), returns `409 Conflict` and the prior active row stays in place — `wo.cost` does not regress.

## Related

- [[Work Order]]
- [[Work Order Stop]]
- [[Fuel Log]] — source of bracket interval data
- [[Cost Per Km]] — supplies tire/maintenance cost
- [[Cost Event]] — supplies events_cost
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — the formula this overrides for fuel
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract exclusion
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[Integration — Fuel Log × Cost Ledger]]
- [[Cost Ledger — Overview]]
- [[Work Order — Overview]]
