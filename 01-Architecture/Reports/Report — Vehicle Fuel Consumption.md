# Report — Vehicle Fuel Consumption

#module/reports #status/active

> Fuel performance per vehicle across a period — litres burned, baht spent, km/litre, baht/km. The cost-lever lens on the biggest variable expense in the fleet. Drives "this truck's km/L dropped 15% — maintenance issue?" investigations.

## Purpose

Fuel is typically 30-50% of operational cost. A small drift in km/L compounds fast.

- "Which vehicles have degrading fuel efficiency?"
- "How does our fleet's km/L compare across vehicle types?"
- "Did the new diesel supplier change baht/km?"

This is the report-side surface of [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] data. Pair with [[Report — Vehicle Distance]] for the distance lens and [[Report — Vehicle P&L]] for the dollar lens.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `vehicle_fuel_consumption` |
| `name` | "Vehicle Fuel Consumption" |
| `permission_scope` | `REPORT.vehicle_fuel_consumption.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Fuel-log date lower bound |
| `to` | date | yes | — | Fuel-log date upper bound |
| `vehicle_id` | int | no | — | Single-vehicle drilldown |
| `vehicle_type_id` | int | no | — | Restrict to one type |
| `fuel_type_id` | int | no | — | Restrict to one fuel type per [[Fuel Type]] |
| `granularity` | enum | no | `total` | `total`, `monthly`, or `weekly` per-vehicle breakdown |

## Compute

Per vehicle, in window, from [[Fuel Log]] records:

```
liters_total        = Σ fuel_log.liters
fuel_cost_baht      = Σ fuel_log.amount
distance_km         = Σ wo.actual_distance_km for WOs in window
                      OR odometer-bracketed distance per [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
                      depending on which is more complete (prefer odometer-bracketed)
km_per_liter        = distance_km / liters_total
baht_per_km         = fuel_cost_baht / distance_km
baht_per_liter_avg  = fuel_cost_baht / liters_total
```

Distance source preference: odometer-bracketed (refill-to-refill diff in odometer reading) is more accurate than summed WO distance because it captures non-WO movement (deadhead, repositioning). When odometer data is incomplete (gap between refills, missing reading), fall back to summed WO distance and flag the row.

## Edge Cases

**Vehicle with refills but no captured odometer.** `km_per_liter` and `baht_per_km` null. Row included; flagged `distance_source=missing` in metadata. The user sees the cost but knows the efficiency calc is unavailable.

**Refill at the boundary** (refill on day 1 of window, no refill on day 30 to close the window). Distance calc uses last-refill-in-window to last-refill-in-window; tail distance after last refill is excluded. Summary footer notes total kg of "tail distance" not covered.

**Multi-fuel vehicle** (e.g., switches between diesel and bio-diesel). Each fuel type aggregated separately when `fuel_type_id` is not filtered; if a single vehicle uses two fuel types, two rows are emitted. Per-vehicle subtotal sums them.

**Fuel-card discount / rebate.** Applied at fuel-log creation per [[ADR-044]] — `fuel_log.amount` is post-discount. No double-counting.

**Cancelled / disputed fuel log.** Filtered out (status flag). Summary metadata shows excluded count.

**Vehicle disposed mid-window.** Window auto-truncated at disposal date.

## Output Schema

| Column | Type | Source |
|---|---|---|
| `vehicle_id` | int | `vehicle.id` |
| `vehicle_plate` | string | `vehicle.plate` |
| `vehicle_type` | string | `vehicle_type.name` |
| `fuel_type` | string | `fuel_type.name` |
| `refill_count` | int | count of fuel logs |
| `liters_total` | decimal | Σ |
| `fuel_cost_baht` | decimal | Σ |
| `distance_km` | decimal | Σ |
| `distance_source` | enum | `odometer` or `wo_sum` or `missing` |
| `km_per_liter` | decimal | computed (null if `missing`) |
| `baht_per_km` | decimal | computed |
| `baht_per_liter_avg` | decimal | computed |
| `delta_km_per_liter_vs_baseline` | decimal | optional — compares to vehicle's prior-period km/L if data available |

For `granularity=monthly|weekly`, a separate per-period breakdown sheet shows the trend per vehicle.

**Run metadata:** fleet-wide km/L average, fleet-wide baht/km average, count of rows with missing distance, fuel-price-log range (min/max baht/litre seen in window — flags supplier shifts).

## Render

**XLSX layout** — single sheet sorted by `km_per_liter` ascending (worst efficiency first — that's the action list). km/L formatted to two decimals. Rows where `delta_km_per_liter_vs_baseline < -5%` highlighted (degrading efficiency). Summary footer with fleet averages.

Trend sheet (when granularity != total) shows one row per vehicle per period, suitable for chart-pasting into a deck.

## Related

- [[ADR-069 — Reports Module]]
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[Fuel Log]]
- [[Fuel Type]]
- [[Report — Vehicle Distance]]
- [[Report — Vehicle P&L]]
- [[Integration — Fuel Log × Cost Ledger]]
