# Report — Vehicle Distance

#module/reports #status/active

> Distance per vehicle across a period, with optional time-bucket granularity. Feeds maintenance scheduling, tire amortisation review, driver payroll sanity checks, and inter-month utilisation comparisons.

## Purpose

Distance is the operational primitive. Several downstream processes depend on it:

- **Maintenance scheduling** — vehicles approaching PM thresholds ([[Maintenance — Overview]])
- **Tire amortisation** — tire wear is mileage-accrued per [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]]
- **Driver payroll** — per-km components of driver pay per [[Driver Rate]]
- **Utilisation comparison** — "vehicle X did 3500 km this month, 4800 last month — what's going on?"

Most of these are visible in their own contexts; this report consolidates the question into one exportable file for fleet-management review.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `vehicle_distance` |
| `name` | "Vehicle Distance" |
| `permission_scope` | `REPORT.vehicle_distance.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Period start |
| `to` | date | yes | — | Period end |
| `vehicle_id` | int | no | — | Single-vehicle drilldown |
| `vehicle_type_id` | int | no | — | Restrict to one type |
| `granularity` | enum | no | `total` | `total`, `monthly`, `weekly`, or `daily` |
| `distance_source` | enum | no | `prefer_odometer` | `prefer_odometer` (fallback to wo_sum), `odometer_only`, or `wo_sum_only` |

## Compute

Per vehicle, in window:

```
wo_distance_km     = Σ wo.actual_distance_km for WOs with vehicle_id, driving_started_at ∈ window
odometer_distance  = MAX(odometer_reading in window) − MIN(odometer_reading in window)
                     -- only if both readings exist; else null
```

When `distance_source=prefer_odometer`:

- If `odometer_distance` available and within 20% of `wo_distance_km` → use `odometer_distance`. Discrepancy is normal (deadhead, fuel runs, repositioning) and odometer captures it.
- If discrepancy >20% → flag row `discrepancy_high`; default to odometer but expose both numbers so the user can see the gap.
- If odometer missing → fall back to wo_sum, flag `distance_source=wo_sum`.

When `distance_source=odometer_only` and odometer missing: row excluded, listed in metadata as `excluded_no_odometer`.

When `distance_source=wo_sum_only`: skip odometer logic entirely.

## Edge Cases

**Vehicle with WOs but no odometer readings.** Common for vehicles where odometer capture is not enforced. `wo_sum` fallback. The discrepancy with reality (deadhead miles) is invisible — fleet manager should know.

**Odometer reset** (vehicle's odometer rolled over or was replaced). Reading discontinuity — single window may show negative distance. Detected when `max < min` for any consecutive readings; row flagged `odometer_anomaly=true`; falls back to wo_sum.

**Vehicle inactive in window** (no WOs, no odometer movement). Row included with zero distance. Useful for the "what did we pay for in idle" question.

**Subcontractor vehicle.** No fleet `vehicle_id`; not in this report. Subcontractor distance is in `wo.distance` but not aggregated here.

**Cross-month WO** with `driving_started_at` in window but distance accrues across window boundary. Anchored on start date per [[ADR-033 — Work Order Date Anchored on driving_started_at]] — full WO distance lands in the start-date's bucket. Acceptable; long WOs are rare.

## Output Schema

| Column | Type | Source |
|---|---|---|
| `vehicle_id` | int | |
| `vehicle_plate` | string | |
| `vehicle_type` | string | |
| `wo_distance_km` | decimal | Σ wo.actual_distance_km |
| `odometer_distance_km` | decimal | max-min (null if unavailable) |
| `effective_distance_km` | decimal | the value used per `distance_source` |
| `distance_source` | enum | `odometer`, `wo_sum`, or `missing` |
| `discrepancy_pct` | decimal | `(odometer - wo_sum) / wo_sum` when both available |
| `discrepancy_high` | bool | true if `|discrepancy_pct| > 20%` |
| `odometer_anomaly` | bool | flagged when odometer reset detected |
| `wo_count` | int | count of WOs in window |
| `active_days` | int | days vehicle was operational (not disposed) |
| `km_per_active_day` | decimal | effective_distance / active_days |

For `granularity != total`, an additional sheet shows per-bucket breakdown (one row per vehicle per bucket).

**Run metadata:** fleet-wide totals, fleet average km per vehicle, count of `discrepancy_high` rows, count of `missing` distance rows.

## Render

**XLSX layout** — single sheet sorted by `effective_distance_km` descending. Discrepancy flags as small-font side columns. Granularity sheet has rows-as-vehicles, columns-as-time-buckets (pivot-friendly).

## Related

- [[ADR-069 — Reports Module]]
- [[ADR-033 — Work Order Date Anchored on driving_started_at]]
- [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]]
- [[Report — Vehicle Fuel Consumption]]
- [[Report — Vehicle P&L]]
- [[Driver Rate]]
- [[Fuel Log]]
