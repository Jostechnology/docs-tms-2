# Report — Vehicle Type P&L

#module/reports #status/active

> Per-vehicle-type P&L aggregated across all vehicles of each type. The fleet-investment lens — "is the 10-wheeler class profitable as a category?" Used for buy-more / phase-out / rate-restructure decisions at the type level, not the individual asset.

## Purpose

Fleet investment decisions live at the type level, not the per-vehicle level:

- "Should we buy more 6-wheelers next quarter?"
- "Is the cold-chain trailer class earning enough to justify its share of fleet?"
- "Type X has wide margin variance across its vehicles — investigate; type Y is consistent — comfortable to scale."

Per-vehicle P&L ([[Report — Vehicle P&L]]) shows individual variation; this one normalises and asks the categorical question. Pair them when a type total looks good but masks an underperforming individual.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `vehicle_type_pl` |
| `name` | "Vehicle Type P&L" |
| `permission_scope` | `REPORT.vehicle_type_pl.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Period start |
| `to` | date | yes | — | Period end |
| `vehicle_type_id` | int | no | — | Single-type drilldown |
| `include_zero_activity_types` | bool | no | `false` | Include types with no WOs in window |

## Compute

Per vehicle type, in window:

```
vehicle_count        = count of vehicles of this type active any day in window
wo_count             = Σ across vehicles of this type
distance_km_total    = Σ
direct_cost_total    = Σ wo.cost
revenue_total        = Σ wo.display_revenue
contribution_margin  = revenue − direct_cost
margin_pct           = margin / revenue
margin_per_vehicle   = margin / vehicle_count
margin_per_km        = margin / distance_km_total (null if zero distance)
revenue_per_km       = revenue_total / distance_km_total
cost_per_km          = direct_cost_total / distance_km_total
utilisation_pct      = avg utilisation across the type's vehicles (per [[Report — Vehicle P&L]] formula)
```

`margin_per_vehicle` and `margin_per_km` are the headline normalisers. Type A might out-revenue Type B but earn less margin per dollar invested per vehicle.

## Edge Cases

**Mixed-age vehicles within a type.** New trucks with high depreciation and old trucks with low depreciation in the same type pool. The aggregate margin masks the spread. The summary footer flags "Type {x} margin std deviation {y}%" — when high (>15%), recommends drilldown via [[Report — Vehicle P&L]].

**Type with one vehicle.** `margin_per_vehicle` is the same as the vehicle's margin. Type-level statistical lens is moot but the row is still included for consistency.

**Type retired mid-window** (all vehicles of the type disposed). Included with the activity that occurred before disposal. Footer note: `"Type {x} fully disposed on {date}."`

**Newly introduced type.** Included with activity from introduction date forward. Vehicle count reflects active days.

## Output Schema

| Column | Type | Source |
|---|---|---|
| `vehicle_type_id` | int | `vehicle_type.id` |
| `vehicle_type` | string | `vehicle_type.name` |
| `vehicle_count` | int | active in window |
| `wo_count` | int | Σ |
| `distance_km_total` | decimal | Σ |
| `revenue_total` | decimal | Σ |
| `direct_cost_total` | decimal | Σ |
| `contribution_margin` | decimal | computed |
| `contribution_margin_pct` | decimal | computed |
| `margin_per_vehicle` | decimal | computed |
| `margin_per_km` | decimal | computed |
| `revenue_per_km` | decimal | computed |
| `cost_per_km` | decimal | computed |
| `utilisation_pct_avg` | decimal | avg across type's vehicles |
| `margin_pct_stddev` | decimal | spread indicator within the type |

**Run metadata:** fleet-wide totals, count of negative-margin types, "highest std deviation" flag.

## Render

**XLSX layout** — single sheet sorted by `contribution_margin` descending. Margin columns formatted as currency, % columns as percentage. High-stddev rows flagged in a side column.

For single-type drilldown, second sheet lists the type's individual vehicles (subset of [[Report — Vehicle P&L]] columns) so the spread is visible at a glance.

## Related

- [[ADR-069 — Reports Module]]
- [[Report — Vehicle P&L]] — drilldown to individual asset
- [[Vehicle Type]]
- [[Cost Per Km]]
- [[ADR-005 — Finance vs Operations Cost Views]]
