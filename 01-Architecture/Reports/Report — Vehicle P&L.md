# Report — Vehicle P&L

#module/reports #status/active

> Per-vehicle P&L across a period. The asset-level lens — "is this specific truck earning its keep?" Drives retain/retire/replace decisions, not per-trip pricing.

## Purpose

Fleet managers and finance need:

- "Which vehicles are profitable on a 12-month rolling view?"
- "Truck X is in the shop a lot — is the maintenance burden eating its margin?"
- "Old trucks vs new trucks — what's the actual P&L gap?"

Per-trip P&L ([[Report — WO P&L]]) does not answer these — a profitable trip on an unprofitable vehicle is still a problem. This report aggregates trip economics up to the vehicle.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `vehicle_pl` |
| `name` | "Vehicle P&L" |
| `permission_scope` | `REPORT.vehicle_pl.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Period start (anchored on `wo.driving_started_at`) |
| `to` | date | yes | — | Period end |
| `vehicle_id` | int | no | — | Single-vehicle drilldown |
| `vehicle_type_id` | int | no | — | Restrict to one type |
| `include_idle` | bool | no | `true` | Include vehicles with zero WOs in window (shows the cost of an idle asset) |

## Compute

Per vehicle, in window:

```
wo_count          = COUNT(WOs with vehicle_id = v.id, driving_started_at ∈ window)
distance_km       = Σ wo.actual_distance_km
direct_cost       = Σ wo.cost
revenue           = Σ wo.display_revenue
fuel_cost         = Σ (wo.variable_cost.fuel) per [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
maintenance_cost  = Σ (wo.variable_cost.maintenance + tire) per CPK
depreciation      = Σ daily fixed_cost_share over active days in window
                    (vehicle fixed_time CostRules, depreciation per [[ADR-004 — Vehicle Purchase Depreciation Spread]])
events_cost       = Σ wo.events_cost (tolls, parking)
margin            = revenue − direct_cost
margin_pct        = margin / revenue (null if zero)
idle_days         = days in window with no WO touching this vehicle
```

Vehicles in `include_idle=true` and zero `wo_count` still accrue `depreciation` and any vehicle-scoped fixed rules — that's the point of including them. Idle vehicles aren't free.

## Edge Cases

**Vehicle disposed mid-window** per [[ADR-018 — Negative Amounts and Disposal]]. Active days end at disposal date; depreciation prorates accordingly. The disposal sale itself is a cash event ([[ADR-005 — Finance vs Operations Cost Views]]), not in this report — it lives in the accounting export.

**Vehicle purchased mid-window** per [[ADR-004]]. Active days start at purchase; depreciation spreads only from that date.

**Subcontractor vehicle.** If the WO ran on a subcontractor's truck (no fleet vehicle_id), it does not appear in this report. Subcontractor cost surfaces in [[Report — WO P&L]] only.

**Vehicle with revenue but no distance** (data quality issue — distance not captured). Row included; flagged in metadata as `data_quality_issue=true`. Don't silently drop.

**Margin sensitivity to ActualCost override.** Per [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]], `wo.cost` may be overridden after WO close. The report reads live `wo.cost`; rerunning after an override flip will change numbers. Summary notes "{n} WOs use ActualCost overrides."

## Output Schema

| Column | Type | Source |
|---|---|---|
| `vehicle_id` | int | `vehicle.id` |
| `vehicle_plate` | string | `vehicle.plate` |
| `vehicle_type` | string | `vehicle_type.name` |
| `wo_count` | int | count |
| `distance_km` | decimal | Σ |
| `revenue` | decimal | Σ display_revenue |
| `direct_cost` | decimal | Σ wo.cost |
| `fuel_cost` | decimal | Σ |
| `maintenance_cost` | decimal | Σ (maintenance + tire) |
| `depreciation_share` | decimal | Σ |
| `events_cost` | decimal | Σ |
| `contribution_margin` | decimal | revenue − direct_cost |
| `contribution_margin_pct` | decimal | computed |
| `active_days` | int | days vehicle was registered & not disposed |
| `idle_days` | int | active days with no WO |
| `utilisation_pct` | decimal | (active_days − idle_days) / active_days |
| `data_quality_issue` | bool | flagged when revenue > 0 but distance = 0, etc |

**Run metadata:** fleet totals, fleet average margin, count of idle vehicles, count of below-zero-margin vehicles.

## Render

**XLSX layout** — single sheet, sorted by margin descending. Negative-margin rows in red. Utilisation column conditional-formatted (green ≥80%, yellow 50-80%, red <50%). Summary footer.

For single-vehicle drilldown, second sheet lists the vehicle's WOs with per-trip P&L (same columns as [[Report — WO P&L]]).

## Related

- [[ADR-069 — Reports Module]]
- [[Report — Vehicle Type P&L]] — the type-aggregate sibling
- [[Report — WO P&L]] — drilldown to trip level
- [[ADR-004 — Vehicle Purchase Depreciation Spread]]
- [[ADR-018 — Negative Amounts and Disposal]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
- [[Cost Per Km]]
- [[Integration — Order × Cost Ledger]]
