# Fuel Price Log

#concept #module/cost-ledger #status/active

> Time-series of market prices per [[Fuel Type]]. Append-only by date. Read by nearest-prior at cost-compute time.

## Definition

A Fuel Price Log row records the price per litre for a given [[Fuel Type]] on a given effective date, with a provenance tag. The table is the price oracle for [[Work Order]] fuel-cost computation per [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]].

The daily `flask sync-fuel-prices` CLI inserts one row per [[Fuel Type]] per day from the Bangchak public API. Operators may also insert manual rows for off-API fuel grades or to correct a bad sync.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `fuel_price_log_id` | int | PK |
| `fuel_type_id` | int | FK to [[Fuel Type]] |
| `price_per_litre` | decimal(10,4) | Baht per litre. |
| `effective_from` | date | The date this price becomes valid. Resolution is nearest-prior on or before the lookup date. |
| `source` | enum | `bangchak` \| `manual` — where the row came from. |
| `notes` | string? | Free-text. Used by operators when manually overriding (e.g., "supplier discount, contract X"). |

**Indexes**

- `ix_fuel_price_log_lookup` on `(fuel_type_id, effective_from DESC)` — hot path for cost compute.

**Uniqueness**

- `uq_fuel_price_log_per_day` on `(fuel_type_id, effective_from, source)`. Same-day re-runs of the cron upsert by primary key after this match.

## Resolution

Cost compute on [[Work Order]] resolves the price for a `(resolved_fuel_type, wo.date)` pair as:

```
SELECT price_per_litre
FROM   t_fuel_price_log
WHERE  fuel_type_id = :resolved_fuel_type
AND    effective_from <= :wo_date
ORDER BY effective_from DESC
LIMIT 1
```

If no matching row exists, the cost service falls back to the most recent row available for that fuel type (any date) and surfaces a `fuel_price_warning` field on the cost breakdown response — the planner can still produce a number, but the operator is told that the price is stale.

If no row exists at all for the resolved fuel type, `finalize_wo_cost` raises `ValidationError("no fuel price seeded for fuel_type X")`. The operator must run the cron or insert a manual row before closing trips.

## Daily Cron

`flask sync-fuel-prices` runs once per day:

1. Calls `https://oil-price.bangchak.co.th/ApiOilPrice2/th`.
2. For each `OilList[i]`:
   - Resolves a [[Fuel Type]] by name match (creates if absent, `source = bangchak`).
   - Upserts a Fuel Price Log row for `(fuel_type_id, today, source=bangchak)` with `price_per_litre = OilList[i].PriceToday`.

Re-runs on the same day overwrite the day's row in place. Failures (network, 5xx) are logged and the next day's run picks up; the nearest-prior resolution rule means a single missed day has no compute-path impact.

## Manual Entry

Operators may POST to `/api/fuel-price/create` with `(fuel_type_id, price_per_litre, effective_from, notes?)`. The row is written with `source = manual`. Manual rows are never overwritten by the cron — the unique constraint on `(fuel_type_id, effective_from, source)` keeps them disjoint from the Bangchak rows.

When both a `manual` row and a `bangchak` row exist for the same `(fuel_type_id, effective_from)`, the resolver prefers `manual` (operator override beats market feed). Implementation: query orders by `effective_from DESC, (source = manual) DESC`.

## No Soft Delete, No Updates

Rows are append-only by design. To correct a bad price, insert a new row with a later `effective_from`. The audit trail stays intact.

The one exception is the same-day cron upsert, which overwrites the price on a row whose `(fuel_type_id, effective_from, source)` triple already exists — this is treated as the cron self-correcting before any consumer has read the row.

## Held for v2

| Field | Why deferred |
|---|---|
| `region` / `province` | Bangchak surfaces a single national price; regional differentiation is not in v1 scope. |
| `effective_until` | Nearest-prior makes a closing date unnecessary; adding it would require keeping it in sync on every insert. |

## Related

- [[Fuel Type]] — the catalog this row is keyed against
- [[Vehicle Type]] · [[Vehicle]] — declare which Fuel Type a given trip's fuel comes from
- [[Work Order]] — consumer at cost-compute time
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
