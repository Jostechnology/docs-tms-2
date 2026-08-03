# ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog

#decision #module/work-order #module/cost-ledger #status/active

## Status

Accepted. **Amended by [[ADR-109 — Unify Fuel Efficiency Metric on km per Litre]]** — the consumption rate defined here as litres/km (`default_fuel_lpk` / `fuel_lpk`) is inverted to km/L (`default_fuel_kmpl` / `fuel_kmpl`); the `fuel_cost = distance × lpk × price` formula below becomes `distance / kmpl × price`. Read the §Decision formulas with that substitution.

## Context

Before this ADR, [[Vehicle Type]] carried a single `default_fuel_per_km` field — a baht/km figure used as the cold-start seed for the `fuel` bucket of [[Cost Per Km]]. The same shape (`baht/km`) was used as the per-vehicle history rate after enough events accumulated.

That representation conflates two independent variables:

1. **Fuel consumption** — litres burned per km. A property of the vehicle (engine, weight, tyres, driving profile). Stable for months at a time.
2. **Fuel price** — baht per litre. A property of the market. Changes daily. Drifts ~10–30% across a year.

Storing the product (`baht/km`) means every market price tick requires either re-seeding `default_fuel_per_km` on every [[Vehicle Type]] (operationally hostile — there are only a handful of vehicle types but the field is also used as a planning rate everywhere) or accepting that planned fuel cost is silently wrong by whatever the price has drifted by since the seed value was set.

The legacy codebase (`services/fuel_service.py` in `../jos-tms-api/`) had already split this:

- A `FuelType` table — `DIESEL`, `B7`, `GASOHOL_95`, `E20`, etc., with `fuel_price` carried inline.
- A daily cron polled the public Bangchak oil-price API (`https://oil-price.bangchak.co.th/ApiOilPrice2/th`) and updated `FuelType.fuel_price` in-place.

The legacy approach overwrote price each day, losing history — fine for displaying "today's price", useless for re-pricing a 60-day-old [[Work Order]] at the price that actually applied that day.

## Decision

**Fuel cost is decoupled into two entities and one external feed:**

1. **[[Fuel Type]]** — catalog row per fuel grade. No price column.
2. **[[Fuel Price Log]]** — append-only time-series row per `(fuel_type_id, effective_from)` carrying `price_per_litre` and `source`. Daily cron from Bangchak inserts/upserts one row per fuel type per day.
3. **`Vehicle Type.default_fuel_lpk`** — litres per km, class-level default consumption rate.
4. **`Vehicle Type.default_fuel_type_id`** — class-level default fuel grade.
5. **`Vehicle.fuel_lpk`** and **`Vehicle.fuel_type_id`** — per-vehicle nullable overrides. NULL inherits from type.

Fuel cost at compute time becomes:

```
resolved_lpk       = vehicle.fuel_lpk       ?? vehicle_type.default_fuel_lpk
resolved_fuel_type = vehicle.fuel_type_id   ?? vehicle_type.default_fuel_type_id
price_per_litre    = FuelPriceLog.get_price_at(resolved_fuel_type, wo.date)
fuel_cost          = wo.distance × resolved_lpk × price_per_litre
```

**The `default_fuel_per_km` field on [[Vehicle Type]] is dropped.** Maintenance and tire CPK columns (`default_maintenance_per_km`, `default_tire_per_km`) are unaffected — those costs do not have a clean decomposition into a market-priced unit and stay as baht/km cold-start seeds per [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]].

**The `FUEL` bucket is no longer written to `t_cost_per_km`.** The enum value is retained (still used by the WO cost compute path's bucket loop to invoke the `LPK × price_per_litre` resolver), but the refresh job skips it — no row is created for FUEL. Reasons:

- A `cost_per_km` column carrying litres/km (a non-money unit) alongside maintenance and tire rows in baht/km is misleading. Two unit systems sharing one column invites bugs.
- The WO cost compute path never consults `t_cost_per_km` for fuel anyway — it derives fuel cost on the fly from `resolved_lpk × price_per_litre`. A stored FUEL row would be analytics-only with no consumer.
- Observed LPK can be derived later via a dedicated endpoint when needed; it does not need to live in the cost-per-km table.

Maintenance and tire buckets are unchanged — they still store baht/km per [[ADR-016]] and [[ADR-032]].

**The `fuel_rate` `cost_type` on [[Cost Rule]] is killed.** Fuel cost is no longer a rule-backed obligation — it is a per-compute derivation. A rule that needed close-and-replace ([[ADR-001 — Close-and-Replace Pattern for CostRule]]) on every market price tick is operationally untenable; the daily price tick now lives on [[Fuel Price Log]] without disturbing the rule ledger.

### Bangchak sync

A daily Flask CLI command `flask sync-fuel-prices` calls the Bangchak public API:

```
GET https://oil-price.bangchak.co.th/ApiOilPrice2/th
```

The response contains a JSON-encoded `OilList` keyed by fuel name. For each entry:

1. Find a [[Fuel Type]] whose `name` matches (case-insensitive `LIKE %OilName%`) — create if absent, marking `source = bangchak`.
2. Upsert a [[Fuel Price Log]] row for `(fuel_type_id, effective_date = today, source = bangchak)` with `price_per_litre = OilList[i].PriceToday`. Same-day re-runs overwrite the existing row.

Manual price entry by an operator (no API connectivity, custom fuel grade) creates a [[Fuel Price Log]] row with `source = manual`.

### Price resolution at compute

```
SELECT price_per_litre
FROM   t_fuel_price_log
WHERE  fuel_type_id = :resolved_fuel_type
AND    effective_from <= :wo_date
ORDER BY effective_from DESC
LIMIT 1
```

Nearest-prior wins. If no row exists at or before `wo.date`, the planner falls back to the most recent row available (any date) and surfaces a warning in the cost breakdown response. A WO computed before any price has been seeded raises a `ValidationError` at `finalize_wo_cost` time — the operator must seed at least one price before closing trips.

### What this does not change

- [[Fuel Log]] CostEvents (real refill spend, `cost_type = fuel`, `source_type = fuel_log`) are unchanged. FuelLog records actual baht spent at the pump — independent of the LPK × price planning rate.
- [[Actual Cost]] per [[ADR-043]] is unchanged. ActualCost is derived from raw FuelLog amounts and never consults LPK × price.
- Maintenance and tire variable cost computation. Those buckets keep using [[Cost Per Km]] with [[Vehicle Type]] cold-start fallback per [[ADR-032]].

## Consequences

### Positive

- Planned fuel cost reflects current market price automatically. No manual re-seeding needed when oil prices move.
- Backfilling the price for an arbitrary historical date is one nearest-prior lookup. Re-pricing old WOs becomes deterministic.
- Vehicle override path makes per-asset deviation (one truck on B7, rest on regular diesel) a one-row update, not a rate negotiation.
- LPK is a stable physical property — operators can reason about it without needing price-of-the-day in their head.
- One external API integration (Bangchak) replaces ad-hoc rate-card maintenance.

### Negative

- One additional table (`t_fuel_price_log`) and one additional master entity (`m_fuel_type`) — schema surface grows.
- Cost-compute path now does a per-WO date-bound lookup against `t_fuel_price_log` instead of a static column read. Hot path; needs index on `(fuel_type_id, effective_from DESC)`.
- External dependency on Bangchak's API uptime. If the daily cron fails for several days, planned fuel cost drifts from market — though the nearest-prior fallback keeps the system running.
- Operators must seed at least one price before they can close any WO. Bootstrap step.

### Migration

No production data exists yet. Schema is created fresh; no row-level migration is required. The `default_fuel_per_km` column drops cleanly.

## Alternatives Rejected

- **Keep `default_fuel_per_km` and update it daily via cron.** Same conflation problem — historical re-pricing breaks the moment the value is overwritten. Per-vehicle override would still require duplicating both LPK and price.
- **Store the latest price on [[Fuel Type]] as a cached column, no log table.** Faster reads but loses historical pricing. Re-computing an old WO would use today's price, not the price that applied on the trip date — defeats the point of decoupling.
- **One CostRule per `(vehicle, fuel_type)` with daily close-and-replace.** Audit-friendly but [[ADR-001]] close-and-replace was designed for human-driven changes (driver salary, lease terms) at most a few times a year. A daily forced rotation across every vehicle would dwarf the rest of the rule ledger.

## Related

- [[Fuel Type]] — catalog entity introduced by this ADR
- [[Fuel Price Log]] — time-series entity introduced by this ADR
- [[Vehicle Type]] — drops `default_fuel_per_km`, gains LPK + fuel-type defaults
- [[Vehicle]] — gains LPK + fuel-type overrides
- [[Fuel Log]] — unchanged; still drives real-spend CostEvents
- [[Actual Cost]] — unchanged; still derived from raw FuelLog amounts
- [[Cost Per Km]] — `FUEL` bucket no longer read by WO cost compute and no longer written to `t_cost_per_km`; maintenance / tire unchanged
- [[Cost Rule]] — `fuel_rate` cost_type retired
- [[ADR-001 — Close-and-Replace Pattern for CostRule]] — why daily price ticks cannot live on CostRule
- [[ADR-016 — Cost Per Km Buckets]] — bucket enum kept, FUEL slot demoted to analytics-only
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — fuel term now derived, not CPK-driven
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract still excluded from variable cost
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]] — applies only to maintenance / tire now
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — actual-cost path independent of LPK × price

## Amendment — SaaS Tenancy (2026-07-06)

[[Fuel Type]] and [[Fuel Price Log]] were written pre-SaaS as a single global catalog. On `saas-dev` both are now **GroupScopedMixin** tables: each tenant carries its own fuel grades and price history.

- `FuelType.code` uniqueness moves from global to `(group_id, code)` — every tenant gets the same clean slugs (`DIESEL_B7`, not `DIESEL_B7_2`).
- **Bangchak sync fans out per tenant.** The daily CLI cron (`flask sync-fuel-prices`, system context) fetches the price list once and upserts FuelType + FuelPriceLog rows for every *active, non-sentinel* group. The manual sync endpoint runs in a tenant request and touches only the caller's group.
- Migration `a109fuelgroupscope` backfills by **replication**: each existing row is claimed by its `created_by` user's group, every other real group gets a clone (catalog + full price history), and cross-group `vehicle_type.default_fuel_type_id` / `vehicle.fuel_type_id` references are re-pointed to the referencing group's clone. Claim-only backfill would have silently broken other tenants' fuel price resolution.
- Price resolution at compute (§ above) is unchanged — `fuel_type_id` is now a per-tenant row, and PK-based lookups remain correct even in system contexts where the auto-filter is off.
