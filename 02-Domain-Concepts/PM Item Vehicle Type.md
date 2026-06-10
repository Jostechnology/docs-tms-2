# PM Item Vehicle Type

#concept #module/vehicle-maintenance #status/active

> Junction between [[PM Item]] and [[Vehicle Type]]. Carries the interval (km + months) and warning buffers for that combination. Drives the daily PM scan per [[ADR-041]].

## Definition

A PM Item Vehicle Type row says "for vehicles of type X, perform PM Item Y every N km or M months, and warn when within K km or L months of due." Same PM Item across different vehicle types may carry different intervals — engine oil change is shorter for a heavily loaded 18-wheel than for a 4-wheel.

The cron scanner reads this junction × every active [[Vehicle]] to compute overdue/warning state per [[ADR-041]] and writes [[Problem]] rows.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `pm_item_vehicle_type_id` | int | PK |
| `pm_item_id` | int | FK → [[PM Item]] |
| `vehicle_type_id` | int | FK → [[Vehicle Type]] |
| `interval_km` | decimal? | Mileage interval. Nullable when interval is purely time-based. |
| `interval_months` | int? | Time interval in months. Nullable when interval is purely mileage-based. |
| `warning_km` | decimal? | Buffer before mileage due — when remaining_km ≤ warning_km, severity = `warning`. |
| `warning_months` | int? | Buffer before time due — when remaining_months ≤ warning_months, severity = `warning`. |
| `is_active` | bool | Soft-disable. Default true. |
| `notes` | string? | |

## Constraints

- Unique on `(pm_item_id, vehicle_type_id)` — one rule per combination.
- At least one of `interval_km` / `interval_months` must be set.
- Buffers (`warning_km`, `warning_months`) optional. When NULL, no `warning` tier is raised — the row goes straight to `expired`/`overdue` on due.
- When buffer is set, it must be ≤ corresponding interval.

## Scanner Computation (per [[ADR-041]])

For each active [[Vehicle]] of `vehicle_type_id`, the scanner computes the **last reset point**:

```
last_reset = MAX(closed_at, odometer_at_close) for closed MaintenanceOrderItem
             where pm_item_id matches AND vehicle_id matches
```

If no prior MO, the reset point is the vehicle's `purchase_date` (owned) or earliest known service date.

Then:

```
remaining_km     = (last_reset_km + interval_km) - current_odometer
remaining_months = (last_reset_date + interval_months) - today

severity = expired   if remaining_km <= 0 OR remaining_months <= 0
         = warning   if remaining_km <= warning_km OR remaining_months <= warning_months
         = ok        otherwise
```

`severity = ok` → no Problem. `warning` or `expired` → write/update Problem row.

Either-or thresholds (km OR months) — the more restrictive triggers first.

## Sub-contract Carve-out

Sub-contracted [[Vehicle]]s ([[ADR-029]]) are excluded from the scan — the partner is responsible for their PM. The junction may exist for `sub_contracted` vehicles' types in catalog form, but the scanner skips those vehicle rows.

## Related

- [[PM Item]] — the catalog task
- [[Vehicle Type]] — the class this rule applies to
- [[Vehicle]] — the asset being scanned
- [[Maintenance Order Item]] — close event resets the clock
- [[Problem]] — output of the scanner
- [[Vehicle Maintenance — Overview]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]]
