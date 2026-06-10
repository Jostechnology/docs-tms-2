# Report — Carbon Footprint

#module/reports #status/active

> CO2 emissions per vehicle, per transport leg, or per customer across a period. The ESG / sustainability lens. Combines the old system's `carbon-footprint-vehicle` and `carbon-footprint-transport` into one definition with a `group_by` param.

> **Schema alignment (2026-05-18):** This doc previously referenced an `m_emission_factor` lookup table keyed by `fuel_type_id`. Reality: the emission factor lives on `FuelType.greenhouse_emission` (a `Numeric(10, 4)` column on the FuelType row itself — kg CO₂ per litre). The compose function reads it directly from FuelType — no separate lookup table is needed or maintained. The `emission_factor_source` param is therefore a passthrough label only; future work could add per-vehicle override factors but is not in scope.

## Purpose

ESG disclosure and customer-facing sustainability reporting are a growing ask:

- "Our annual sustainability report needs Scope 1 emissions from the fleet."
- "Customer X wants us to certify CO2 per shipment for their own ESG filing."
- "Are emissions per ton-km improving year over year?"

The computation is cheap — emissions follow directly from litres burned and a fuel-type-specific emission factor. The work is in framing the question correctly and exposing it in a form the user can hand to a third party.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `carbon_footprint` |
| `name` | "Carbon Footprint" |
| `permission_scope` | `REPORT.carbon_footprint.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Period start |
| `to` | date | yes | — | Period end |
| `group_by` | enum | yes | — | `vehicle`, `transport` (per-WO), `customer`, or `vehicle_type` |
| `vehicle_id` | int | no | — | Drilldown |
| `customer_id` | int | no | — | Drilldown |
| `emission_factor_source` | enum | no | `default` | `default` (system-wide table) or `fuel_type_specific` (per `fuel_type` override) |

## Emission Factors

Default factors (kg CO2 per litre):

| Fuel | Factor |
|---|---|
| Diesel | 2.68 |
| Bio-diesel (B100) | 2.50 |
| Gasoline | 2.31 |
| LPG | 1.51 |
| CNG | 2.75 (per kg) |

Source: standard transport-sector emission factors, IPCC tier-1 defaults. Stored in a `m_emission_factor` lookup table keyed by `fuel_type_id`, editable by admin via system settings. The `definition_version` is bumped if the default factor table is revised.

`emission_factor_source=fuel_type_specific` reads per-fuel overrides set on `fuel_type` directly (when a supplier provides certified lower-emission fuel). `default` reads from `m_emission_factor`.

## Compute

Per group key, in window:

```
liters_total        = Σ fuel_log.liters for the group
co2_kg              = liters_total × emission_factor (per fuel type)
distance_km         = Σ effective distance (see [[Report — Vehicle Distance]])
co2_kg_per_km       = co2_kg / distance_km
weight_ton_km       = Σ (wo.actual_distance_km × order.weight_ton)   -- where weight is captured
co2_kg_per_ton_km   = co2_kg / weight_ton_km                          -- the proper logistics intensity metric
```

Group-by mapping:

- `vehicle` — aggregate by `vehicle_id`. Direct from fuel logs joined to vehicle.
- `transport` — aggregate by `wo_id`. Each WO bears the fuel it consumed (via odometer-bracketed log assignment per [[ADR-043]]).
- `customer` — aggregate by `customer_id`. Each WO's emissions allocated to the order's customer; for multi-stop multi-customer routes, allocated by `display_revenue` share.
- `vehicle_type` — aggregate up to type level.

## Edge Cases

**WO without captured weight.** `co2_kg_per_ton_km` null for that row; included in the absolute `co2_kg` total. Flagged `weight_captured=false`. Ton-km is the better intensity metric for logistics ESG; weight capture should be encouraged.

**Multi-customer route.** Per-customer allocation uses `display_revenue` share per [[Integration — Order × Work Order]] (the same allocation key used for per-customer revenue). Imperfect but defensible — alternative keys (weight share, stop count) have their own distortions.

**Fuel type without emission factor.** Rejected at run start with `ValidationError` listing the missing factor. We do not silently default to diesel for an unknown fuel.

**Cancelled / disputed fuel log.** Excluded.

**Empty pickup leg** (deadhead — no order weight). Emissions still counted; `weight_ton_km = 0`. The leg has real fuel cost.

## Output Schema

| Column | Type | Description |
|---|---|---|
| `group_key` | varies | id of vehicle / WO / customer / vehicle_type |
| `group_name` | string | human-readable |
| `liters_total` | decimal | Σ |
| `co2_kg` | decimal | Σ (litres × factor) |
| `distance_km` | decimal | Σ |
| `weight_ton_km` | decimal | Σ where weight captured |
| `co2_kg_per_km` | decimal | computed |
| `co2_kg_per_ton_km` | decimal | computed (null if no weight) |
| `weight_capture_pct` | decimal | share of distance with captured weight |
| `emission_factor_used` | decimal | the factor applied (audit) |

**Run metadata:** total CO2 across all rows (fleet total in window), average kg/km, weight-capture rate, factor table version used.

## Render

**XLSX layout** — single sheet sorted by `co2_kg` descending. Two derived intensity columns (kg/km, kg/ton-km) formatted to three decimals. Footer: fleet totals + factor source statement (e.g., `"Emission factors: IPCC tier-1 defaults, system settings v3, retrieved at run time."`) — important for external audit.

For external-customer distribution, a `format=pdf` with company letterhead is anticipated but **out of scope for v1** per [[ADR-069]] until a real ask lands.

## Related

- [[ADR-069 — Reports Module]]
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[Fuel Log]]
- [[Fuel Type]]
- [[Report — Vehicle Fuel Consumption]]
- [[Report — Vehicle Distance]]
- [[Integration — Fuel Log × Cost Ledger]]
