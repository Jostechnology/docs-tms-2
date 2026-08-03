# Integration — Pricing Console × Cost Ledger

#integration #module/pricing-console #module/cost-ledger #status/active

> How [[Pricing Console — Overview|Pricing Console]] reads cost primitives to compose per-trip cost stacks and scenario totals. **Read-only.** The console never writes a CostRule, never emits a CostEvent, never updates a vehicle/driver rate. All compute is in-memory; all source data is unchanged regardless of how many scenarios run.

## Purpose

The console needs cost numbers for two layers:

- **Per-trip direct cost** — `fixed_cost_share + variable_cost + driver_cost + incidentals` for each trip in a scenario.
- **Scenario overhead block** — `monthly_operational_cost` + `burden_uplift` for the chosen window, applied to the scenario's total direct cost.

Both layers compose existing Cost Ledger primitives. This doc fixes the read contract and the formula so the BE and FE can ship against a stable interface.

## Read-Only Contract

The console reads, never writes. Specifically:

| Source | Reads | Never writes |
|---|---|---|
| [[Cost Rule]] | `entity_type=vehicle, classification=fixed_time` (for `fixed_cost_share`); `entity_type=user/facility, classification=fixed_time` (for overhead snapshot, via Monthly Operational Cost service) | Anything |
| [[Cost Event]] | `entity_type=user/facility, classification=one_off` (for overhead snapshot, via Monthly Operational Cost service) | Anything |
| [[Cost Per Km]] | Active rate by `(vehicle_or_type, fuel_anchor)` for `variable_cost` | Anything |
| [[Driver Rate]] | Active rates (`per_trip`, `per_km`, monthly_salary) for `driver_cost` | Anything |
| [[Monthly Operational Cost]] | Via `/operations/overhead_snapshot` endpoint (window-scoped, computed at request time) | Anything |
| `t_operation_cost_burden_rule` ([[ADR-123]]) | The active burden rule per vehicle type / tenant default, via `burden_config_service.resolve_burden` (read-through) | Anything — burden rules are managed only under `OPERATION_COST` |
| `work_order.cost` | Nothing | Critically, nothing — preserves [[ADR-013]] |

The compute endpoint (`POST /pricing/scenarios/compute`) is idempotent and side-effect-free at the database layer. Idempotency is per-request — re-running with the same scenario payload produces the same result unless the underlying CostRules / rates / overhead snapshot has changed between calls (which is expected, not a bug).

## Inputs

### Per-trip — vehicle

When `vehicle_ref.mode = 'specific'`:

```
vehicle = Vehicle.get(vehicle_ref.vehicle_id)
active_cost_rules = CostRule.where(
    entity_type='vehicle',
    entity_id=vehicle.id,
    classification='fixed_time',
    effective_window_contains=today,
)
fixed_cost_per_day = Σ active_cost_rules with frequency=daily   .amount
                   + Σ active_cost_rules with frequency=monthly .amount / days_in_current_month
                   + Σ active_cost_rules with frequency=yearly  .amount / 365
```

When `vehicle_ref.mode = 'type'`:

```
type_average_fixed_cost_per_day = AVG(fixed_cost_per_day) over all vehicles of this type
                                  with at least one active fixed_time CostRule
```

(Implementation likely caches the per-type average; computation matches [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]].)

### Per-trip — variable cost

Cost Per Km is keyed by vehicle or vehicle type + fuel anchor:

```
cost_per_km = CostPerKm.active_for(
    vehicle_or_type = vehicle_ref,
    fuel_anchor = today's fuel price,
)
```

V1 uses today's fuel price as the anchor. V2 may allow the operator to pin a fuel price into the scenario.

### Per-trip — driver

```
driver_rate = DriverRate.active_for(driver_ref)

per_trip_amount = driver_rate.per_trip
per_km_amount  = driver_rate.per_km
monthly_salary  = sum of active CostRule(entity_type='driver', classification='fixed_time')
                   .amount for the driver
                  — or, when driver_ref.mode='pattern', the role-class average
```

Helpers contribute proportionally — each helper adds their own per_trip + per_km + salary share (V1 simplification: helpers use a single configurable pattern rate, not individual rates).

### Scenario — overhead block

```
GET /operations/overhead_snapshot?window={closed_month|trailing_3mo}
```

The endpoint internally calls `monthly_operational_cost_service.compute(window)` per [[Monthly Operational Cost]]#Computation:

```
overhead_total =
    Σ active CostRule (entity_type ∈ {user, facility}, classification=fixed_time)
        day-prorated by effective window ∩ each month in window
  + Σ CostEvent (entity_type ∈ {user, facility}, classification=one_off)
        WHERE occurred_on ∈ window
```

The endpoint also returns `direct_cost_total_in_window` = Σ `work_order.cost` for WOs with `driving_started_at` in the window (status='done'), so that `burden_uplift = overhead_total / direct_cost_total_in_window` is a single payload field, not computed twice.

**Declared burden methods ([[ADR-123]]).** The above is the `computed` default. When the tenant has configured a declared burden rate, the console resolves burden **per trip's vehicle type** via `burden_config_service.resolve_burden(vehicle_type_id, window)` instead of applying the single `burden_uplift`. The overhead snapshot is still fetched (its pot / idle figures stay useful context and the FE still shows them), but for a declared method it does not drive the applied share — see the totals below. Each trip's vehicle type is already known to the console (from `vehicle_ref`), so no extra input is needed.

## Formulas

### Per-trip cost stack

```
fixed_cost_share = fixed_cost_per_day × (trip.duration_s / 86400)

variable_cost    = (trip.distance_m / 1000) × cost_per_km

driver_cost      = per_trip_amount
                 + per_km_amount × (trip.distance_m / 1000)
                 + driver_salary_share

driver_salary_share = monthly_salary × (trip.duration_s / month_seconds_in_current_month)
                      + Σ for each helper: helper_monthly_salary × (trip.duration_s / month_seconds)

incidentals      = scenario_input.trip.incidentals_estimate.{tolls + parking + port_fees + other}

direct_total     = fixed_cost_share + variable_cost + driver_cost + incidentals
```

`month_seconds_in_current_month` is `days_in_month × 86400`, picked from the month the scenario is being priced in (today's month). V2 may allow pinning a different month.

### Scenario totals

```
direct_cost_total     = Σ trips[].cost_stack.direct_total

overhead_block        = /operations/overhead_snapshot?window=<scenario.overhead_window>
```

**Method `computed`** (default — unchanged):

```
applied_overhead_share = direct_cost_total × overhead_block.burden_uplift
burdened_cost_total    = direct_cost_total + applied_overhead_share
```

**Declared methods ([[ADR-123]])** — resolved per trip, then summed. The `percent_of_direct` base is the trip's estimated `cost_stack.direct_total` (there is no `wo.cost` at pricing time — the estimate is its analogue), and `flat_per_km` uses the trip's route distance:

```
per trip, by resolve_burden(trip.vehicle_type_id):
    percent_of_direct → trip_share = trip.direct_total × rate
    flat_per_trip     → trip_share = rate
    flat_per_km       → trip_share = rate × (trip.distance_m / 1000)
    computed          → trip_share = trip.direct_total × overhead_block.burden_uplift

applied_overhead_share = Σ trip_share
burdened_cost_total    = direct_cost_total + applied_overhead_share
```

The scenario payload carries `burden_method` / `burden_source` per trip (and a `burden_methods_by_type` summary) so the operator sees which rate priced each trip. A scenario may legitimately mix methods when it spans vehicle types with different configs.

### Optional per-trip overhead share (display only)

For operator readability, each trip row in the UI may show:

```
trip_overhead_share_display = trip_share   (from the resolved method above; = direct_total × burden_uplift under `computed`)
trip_burdened_display       = trip.cost_stack.direct_total + trip_overhead_share_display
```

This is purely a render — not stored, not authoritative. Scenario totals are the truth.

## Compute Endpoint Contract

```
POST /pricing/scenarios/compute
Body:
{
  scenario: PricingScenario,   // full scenario shape per [[Pricing Scenario]]
}
→ 200
{
  trips: [
    {
      trip_id: "uuid",
      cost_stack: {
        fixed_cost_share: number,
        variable_cost: number,
        driver_cost: number,
        incidentals: number,
        direct_total: number,
      },
    },
    ...
  ],
  scenario_totals: {
    direct_cost_total: number,
    overhead_snapshot: { ...payload from /operations/overhead_snapshot... },
    applied_overhead_share: number,
    burdened_cost_total: number,
  },
}
```

Validation errors raise [[Exception Hierarchy|AppException]] subclasses:

- `ValidationError (400)` — missing required vehicle/driver ref, trip with no stops, trip with stops but no route computed, unknown vehicle/driver/type IDs.
- `NotFoundError (404)` — referenced entity (specific vehicle, specific driver) does not exist.
- `OuterServicesError (500)` — overhead snapshot endpoint unreachable (the snapshot endpoint itself depends on the Cost Ledger service).

## Edge Cases

**Vehicle with no active CostRule (fixed_time).** `fixed_cost_per_day = 0`. Trip's fixed_cost_share is 0; cost stack still computes. The scenario render adds a small inline warning "vehicle X has no fixed-cost rule active for today — fixed share = 0."

**Cost Per Km with no active rate for the chosen vehicle/type+fuel.** `variable_cost = 0` with a similar warning. The scenario does not fail; the operator can still see and quote, with the caveat surfaced.

**Driver pattern with no role-class average.** Same — `driver_cost = 0` with a warning. V1 expects role-class averages to be seeded; this is mostly a bootstrap-time issue, not a runtime one.

**Trip with no route computed yet** (user added stops, hasn't called `/route` for this trip). The compute endpoint returns `cost_stack = null` for that trip and includes it in a `pending_trips[]` array. Scenario totals exclude pending trips. FE shows the pending state.

**Scenario `overhead_window` is `closed_month` and no month has yet closed** (e.g., first month after tenant onboarding). The snapshot endpoint rejects with `ValidationError`. Compute propagates: scenario_totals.overhead_snapshot is set to an error sentinel and `applied_overhead_share = 0` with a flag. The direct cost remains valid.

**Scenario `overhead_window` is `trailing_3mo` and `direct_cost_total_in_window = 0`** (no WOs run in trailing 3 months). For the `computed` method the snapshot endpoint rejects with `ValidationError: "Cannot compute burden multiplier: direct cost in window is zero."` Compute propagates the error and the FE shows the message inline; the operator can switch windows. **Under a declared method ([[ADR-123]]) this is not an error** — the burden comes from the configured rate, not the window ratio, so a brand-new tenant with declared rates prices normally. The snapshot is still fetched for context but its zero-direct condition does not block the scenario.

**Overhead in window is 0.** `burden_uplift = 0`, `applied_overhead_share = 0`, `burdened_cost_total = direct_cost_total`. Footer flag "no overhead recorded in window."

**Compute called repeatedly on the same scenario shape.** Identical results unless underlying cost data changed. No caching at the compute layer (computes are cheap); the snapshot endpoint may cache internally per [[ADR-054]] but that is invisible to the console.

## What This Integration Does Not Do

- **Does not persist any cost figures.** Per-trip cost_stack and scenario_totals live only in the compute response and the FE state. Never written back to source data.
- **Does not modify per-WO cost.** `work_order.cost` is untouched — preserves [[ADR-013]] and the rejection-rationale of [[ADR-070]].
- **Does not bake overhead into Quotation pricing.** When the scenario is saved as a Quotation draft (per [[Integration — Pricing Console × Order Management]]), the quote's price is what the operator typed — overhead figures are stored alongside (in the serialised scenario payload) for audit, not as part of the price.
- **Does not feed dashboards.** Per [[ADR-062 — Per-Module Dashboards with Tiered Cache]], dashboards show direct cost only.
- **Does not adjust the Finance accounting export.** Per [[ADR-005]], overhead and per-WO cost stay disjoint there. The console reads both for pricing display; finance export logic is unchanged.

## Related

- [[Pricing Console — Overview]]
- [[Pricing Scenario]]
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]
- [[Integration — Pricing Console × Order Management]]
- [[Integration — Pricing Console × ORS]]
- [[Monthly Operational Cost]]
- [[Cost Rule]]
- [[Cost Event]]
- [[Cost Per Km]]
- [[Driver Rate]]
- [[Operation Cost Snapshot]]
- [[ADR-013 — Driver as Cost Entity, Not Employee]]
- [[ADR-005 — Finance vs Operations Cost Views]]
- [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] — the per-type declared burden the console resolves alongside the computed multiplier
- [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]]
- [[Report — WO Burdened P&L]] — uses identical overhead formula
