# Fuel Type

#concept #module/cost-ledger #status/active

> Catalog of fuel grades recognised by the system. Carries no price — price lives on [[Fuel Price Log]].

## Definition

A Fuel Type is a row in the small reference catalog of fuel grades — `DIESEL`, `B7`, `GASOHOL_95`, `E20`, etc. Each [[Vehicle Type]] declares one as its `default_fuel_type_id`; each [[Vehicle]] may override. The catalog is the join key that connects a vehicle's consumption rate to a market price stream on [[Fuel Price Log]].

Introduced by [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]].

## Key Fields

| Field | Type | Description |
|---|---|---|
| `fuel_type_id` | int | PK |
| `name` | string | Display name. Matched against the Bangchak API `OilName` field on sync. |
| `code` | string | Short slug for UI / reports (`DIESEL`, `B7`, `GASOHOL_95`, ...). Unique. |
| `name_th` | string? | Thai display name. Optional. |
| `greenhouse_emission` | decimal? | kg CO₂ per litre. Used for ESG reporting. Seed values: diesel 2.68, gasoline 2.31, E20 2.15, E85 1.21, default 2.40. |
| `source` | enum | `bangchak` \| `manual` — provenance of the catalog row itself. Rows auto-created by the daily cron carry `bangchak`. Operator-created rows carry `manual`. |
| `notes` | string? | |

## Source of Truth

The Bangchak public API is the canonical source for the major Thai fuel grades. The daily `flask sync-fuel-prices` CLI:

1. Fetches `https://oil-price.bangchak.co.th/ApiOilPrice2/th`.
2. For each `OilList[i]`, finds a Fuel Type with `name LIKE %OilName%` — creates one with `source = bangchak` if absent.
3. Upserts a [[Fuel Price Log]] row for that fuel type for today.

Operators may create additional Fuel Types manually for grades not on the Bangchak list (e.g., specialty industrial diesel, off-road red diesel). These carry `source = manual`. Their prices must also be entered manually as [[Fuel Price Log]] rows — the cron does not touch them.

## Resolution at Cost Compute

Fuel cost on a [[Work Order]] resolves the fuel type through the override chain:

```
resolved_fuel_type = vehicle.fuel_type_id ?? vehicle_type.default_fuel_type_id
```

That id is then used to look up the price applicable on `wo.date` via [[Fuel Price Log]]. See [[ADR-044]] for the full formula.

## No Price on This Entity

Fuel Type intentionally **does not** carry a `current_price` cached column. Price always comes from [[Fuel Price Log]] keyed by `(fuel_type_id, effective_from)`. Caching the latest price on Fuel Type would invite drift between the cache and the log, and would still leave historical re-pricing broken.

## Held for v2

| Field | Why deferred |
|---|---|
| `density_kg_per_litre` | Needed for emissions reporting if we ever switch from per-litre to per-kg accounting. Not used by any v1 flow. |
| `octane_rating` | Operational nice-to-have for gasoline grades; no compute path consumes it. |

## Related

- [[Fuel Price Log]] — daily / manual price snapshots keyed by this entity
- [[Vehicle Type]] — declares default Fuel Type per class
- [[Vehicle]] — declares per-asset Fuel Type override
- [[Fuel Log]] — captures actual fill-up at the pump (price paid is on the log itself, independent of this catalog)
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
