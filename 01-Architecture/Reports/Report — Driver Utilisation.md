# Report — Driver Utilisation

#module/reports #status/active

> Hours allocated to Work Orders vs idle, per driver per period. The fleet-utilisation lens on driver capacity — operations metric, not a payroll calculation. Pairs with [[Report — Driver Revenue]] (revenue lens) and the driver-cost views in [[Integration — Driver × Cost Ledger]].

## Purpose

Operations and fleet managers need:

- "Are our drivers being well-used, or are we paying for idle hours?"
- "Which drivers have utilisation below threshold this month?"
- "How does utilisation trend across the team?"

Hours come from Work Order duration per [[ADR-019 — Driver Salary Allocation by Duration Share]]. Idle is computed as the residual of working-day capacity. This is **not** payroll — drivers are paid per [[Driver Rate]] regardless of utilisation. This is the operations diagnostic.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `driver_utilisation` |
| `name` | "Driver Utilisation" |
| `permission_scope` | `REPORT.driver_utilisation.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Period start |
| `to` | date | yes | — | Period end |
| `driver_id` | int | no | — | Single-driver drilldown |
| `working_hours_per_day` | int | no | `8` | Capacity assumption for utilisation %; from system settings if not set |
| `working_days_per_week` | int | no | `6` | Capacity assumption; from settings if not set |
| `min_utilisation_threshold` | decimal | no | — | If set, flag drivers below this % in the output |

## Compute

Per driver, in window:

```
hours_allocated      = Σ wo.duration_hours WHERE wo.main_driver_id = driver
                       OR driver in wo.helper_drivers (per [[ADR-012]])
working_days         = count of weekday-equivalents in window minus driver leave days
hours_available      = working_days × working_hours_per_day
hours_idle           = max(0, hours_available − hours_allocated)
utilisation_pct      = hours_allocated / hours_available
wo_count             = count of distinct WOs the driver participated in
average_hours_per_wo = hours_allocated / wo_count
```

Duration anchor per [[ADR-019]]: `wo.duration_hours = wo.driving_ended_at − wo.driving_started_at` for closed WOs. Open WOs (only if `include_open=true` — not yet supported here, deferred).

Multi-driver WOs ([[ADR-012 — Multi-Driver Work Order (Main + Helpers)]]): both main and helpers accrue full WO duration. This matches the duration-share salary allocation logic — every driver assigned to the WO is "occupied" for the trip.

## Edge Cases

**Driver hired mid-window.** `working_days` counts only days from `hired_date` onward. Utilisation % reflects the partial window honestly.

**Driver terminated mid-window.** Symmetric — `working_days` counts up to `terminated_date`.

**Driver leave days.** Subtracted from `working_days`. Leave records come from the Driver Mgmt module; if absent, no subtraction (assumes full availability).

**Utilisation > 100%.** Possible when a driver runs more hours than working-day capacity (overtime, weekend trips). Allowed; displayed honestly. Summary flags it: "Driver {x} ran {y}% — sustained overtime."

**Driver with zero allocated hours.** Included if they have any active days in window. Row shows 0% utilisation. Useful — that's the signal.

## Output Schema

| Column | Type | Source |
|---|---|---|
| `driver_id` | int | `driver.id` |
| `driver_name` | string | `driver.name` |
| `working_days` | int | computed (weekdays − leave) |
| `hours_available` | decimal | `working_days × working_hours_per_day` |
| `hours_allocated` | decimal | Σ WO duration |
| `hours_idle` | decimal | computed |
| `utilisation_pct` | decimal | computed |
| `wo_count` | int | count |
| `average_hours_per_wo` | decimal | computed |
| `below_threshold` | bool | true if `< min_utilisation_threshold` (when param set) |

**Run metadata:** capacity assumptions used, fleet-wide totals, fleet-wide average utilisation, count of below-threshold drivers.

## Render

**XLSX layout** — single sheet sorted by utilisation_pct descending. Below-threshold rows highlighted. Summary footer with fleet averages. Utilisation column formatted as percentage with one decimal.

For single-driver mode, a second sheet lists the driver's WOs in window: wo_code, date, duration_hours, distance, customer.

## Related

- [[ADR-069 — Reports Module]]
- [[ADR-019 — Driver Salary Allocation by Duration Share]] — duration as the allocation primitive
- [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]] — helpers count for utilisation
- [[Report — Driver Revenue]] — revenue lens; pair these two for full driver picture
- [[Integration — Driver × Cost Ledger]]
- [[Driver Management — Overview]]
