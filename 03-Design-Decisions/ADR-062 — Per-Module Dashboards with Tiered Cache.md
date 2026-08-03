# ADR-062 — Per-Module Dashboards with Tiered Cache

#decision #module/cross-cutting #status/proposed

## Status

Proposed. Establishes the architectural pattern for in-app analytics dashboards: one dashboard per module ([[01-Architecture/Module — Order Management|Order]], [[01-Architecture/Module — Work Order|Work Order]], [[01-Architecture/Module — Vehicle Maintenance|Maintenance]], [[01-Architecture/Module — Cost Ledger|Cost Ledger]], [[01-Architecture/Module — Spare Parts|Spare Parts]], Finance/Billing), each backed by a single `GET /api/{module}/dashboard` endpoint with a tiered Redis cache. Reports (parameterised, exportable, audit-trailed) are a separate later module and explicitly out of scope.

## Context

The system has six functional modules and growing operator demand for at-a-glance views — open maintenance orders, AR aging buckets, fleet utilisation, WO completion rate, cost-per-km trend. Two shapes of analytics are emerging that look superficially similar but have different access patterns and different cache economics:

1. **Dashboards.** Always-on KPI snapshot. Operator lands on a module, sees current state. Date range optional (default last 30 days), filters optional (specific vehicle, customer, vehicle type). Re-visited many times per day per operator.
2. **Reports.** On-demand, heavily parameterised, downloadable (CSV/PDF), often required for audit or external stakeholders. Run once, archived, occasionally re-run.

These are different products. Dashboards live inside the module page; reports live in a dedicated `/reports` module with their own definition table and run history. **This ADR scopes dashboards only.** Reports are deferred to a separate ADR when that module is built.

Three forces shape the dashboard design:

1. **Per-module ownership wins over a single mega-dashboard.** A "CEO view" that joins maintenance + finance + fleet + work into one screen sounds appealing but produces (a) a query that touches every transactional table, (b) one team owning everyone's KPIs, and (c) cache invalidation that fires on every write in the system. Splitting by module keeps each dashboard's blast radius equal to one module's writes. If a unified view is wanted later, build it client-side by fanning out to each module's endpoint — cheap and doesn't compromise the per-module contract.
2. **Filter cardinality breaks naive caching.** A dashboard with no filters has one cache key per day-bucket — trivial to cache. Add `vehicle_id`, `customer_id`, `vehicle_type_id`, free-form date range, and the key space explodes; cache hit rate collapses to near-zero on the filtered path. The default (no filter) view is what 80% of operators see 80% of the time; that path must be aggressively cached. The filtered path is a long tail of one-shot queries; caching it weakly or not at all is the right trade.
3. **Date-range queries on transactional history are slow at scale.** Aggregating cost events, work orders, or invoice lines across 12 months touches tens of thousands of rows. Without pre-aggregation, even a cached endpoint pays the heavy query on every cache expiry — and the first hit after expiry is what the operator feels. Pre-aggregated daily rollup tables, refreshed nightly, make long-range queries O(days in range) instead of O(transactions).

The existing cache layer (`app/services/cache_service.py`) provides `get/set/delete/delete_pattern` over Redis with JSON serialisation, graceful Redis-down degrade, and pattern-based invalidation via SCAN. It has no single-flight / lock primitive — multiple expired-key reads stampede the underlying query.

## Decision

**Each module owns a single dashboard endpoint backed by a service that composes existing repository queries. Caching is tiered by filter cardinality: aggressive on the default view, weak or absent on filtered views, and heavy historical queries are served from nightly daily-rollup tables. Reports are a separate module, not addressed here.**

### Module Coverage

One dashboard per module. Initial scope:

| Module | Dashboard sketch |
|---|---|
| [[01-Architecture/Module — Vehicle Maintenance\|Maintenance]] | Open MO count by status, MTTR trend, breakdown vs PM ratio, top failing parts, garage spend |
| [[01-Architecture/Module — Vehicle Maintenance\|Maintenance]] (fleet-health, added 2026-06-18) | Vehicles under repair, monthly maintenance cost by vehicle type, availability % by vehicle type, tire-tread wear, accident stats per driver, accident overview, driver safe-driving score |
| [[01-Architecture/Module — Cost Ledger\|Cost Ledger]] / Finance | AR aging buckets per [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes\|ADR-051]], AP aging, DSO/DPO, cash position, revenue vs cost month, overdue alerts |
| Vehicle / Fleet | Utilisation %, fuel cost per km trend per [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog\|ADR-044]], idle vehicles, upcoming PM |
| [[01-Architecture/Module — Order Management\|Order]] | Order count by status, revenue trend per [[ADR-006 — Revenue Lives on Order, Not Work Order\|ADR-006]], top customers, quote→order conversion |
| [[01-Architecture/Module — Work Order\|Work Order]] | WO completion rate, on-time %, stop checkin compliance per [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance\|ADR-060]], driver utilisation |
| [[01-Architecture/Module — Spare Parts\|Spare Parts]] | Inventory value, stockout risk, slow movers, cycle count variance |

Each is independent. Adding a seventh module's dashboard does not touch any existing one.

**Amendment (2026-06-18) — Maintenance fleet-health widgets.** Seven widgets were added to the Maintenance dashboard payload under a `fleet_health` key (same single endpoint, same tiered cache). Six map directly onto existing models:

| Widget | Source |
|---|---|
| Vehicles under repair | [[Maintenance Order]] with an open status, joined to [[Vehicle]] / [[Vehicle Type]] / [[Garage]]; days-in-repair from `started_at`. |
| Monthly maintenance cost by vehicle type | [[Cost Event]] `source_type=maintenance`, `entity_type=vehicle`, grouped by month × `vehicle_type_id`. Cost-gated (`SENSITIVE_COST.view`). |
| Availability % by vehicle type | `COUNT(status=active) / COUNT(non-disposed)` per [[Vehicle Type]]. |
| Tire-tread wear | latest [[Tire Depth Reading]] per `mounted` [[Tire]]; bucketed critical `<3mm` / warning `<5mm`. |
| Accident stats per driver | [[Accident Detail]] grouped by [[Driver]], split by severity. |
| Accident overview | [[Accident Detail]] totals by severity + third-party share + monthly trend. |

The seventh, **driver safe-driving**, has no telematics/violation feed in the model, so it ships as a **v1 accident-based proxy**: `score = max(0, 100 − weighted_incident_points × 8)` with severity weights minor=1 / major=3 / total_loss=5, over trip exposure (distinct WOs driven as MAIN). A dedicated `DriverSafetyScore` entity (telematics, harsh-braking, speeding) is deferred to a future ADR; the widget carries a `method` string so the UI labels it a proxy. This is the only one of the seven that isn't a clean read of an existing domain concept.

**Amendment (2026-06-18) — Fleet Calendar.** Builds the "standalone Vehicle/Fleet dashboard" that was previously deferred as likely-redundant — it isn't, because it answers a *temporal* question the Maintenance and Work Order dashboards don't: per calendar day, how much of the fleet ran vs sat idle vs was in the shop. It lives **inside the Vehicle module** (sidebar sub-item under รถ, route `/vehicle/calendar`), not as a top-level module. Two endpoints, same tiered-cache pattern, gated with `FLEET_CALENDAR.view` — a sub-permission under `VEHICLE` (level 2, seeded in `seeds/permissions.yml`):

- `GET /api/fleet/calendar?from&to&vehicle_type_id&ownership` — a month grid. Per day: running tractors (distinct vehicles on a WO with status in_progress/completed/closed_partial), idle (`fleet − running − in_maintenance`, floored at 0), in-maintenance (open MO window overlapping the day), utilisation %, WO/completed/planned counts, drivers working, distance, cost, accidents. Plus a fleet snapshot (non-disposed, by ownership/type) and month summary (avg utilisation, peak day, totals).
- `GET /api/fleet/calendar/day?date` — click-through: the running vehicles (plate / type / driver / WO / distance), the in-maintenance list, and the idle list.

Fleet size is a **current** snapshot applied to every day in the window — an approximation for past days (a since-disposed vehicle that ran shows up in `running` but not the fleet denominator), hence the `idle` floor at 0. Range capped at 92 days. FE is a heat-shaded month calendar (utilisation → cell colour) with a day-detail modal; cost/revenue gated by `canSeeCost()`.

### Endpoint Shape

One endpoint per module: `GET /api/{module}/dashboard`. Query params:

- `from`, `to` — date range, **snapped to day boundary in the service** before any cache or query logic runs. Default: last 30 days.
- Module-specific filters — `vehicle_id`, `customer_id`, `vehicle_type_id`, etc. Each module declares its own filter whitelist; unknown params are dropped, not error'd.
- `permission_token` — standard auth, per [[Front End-Backend Permission Hand-Off]].

Response shape: flat dict of named metrics + chart series, returned in one call. The frontend never makes "dashboard sub-queries"; one endpoint, one round trip, one cache key.

### Three-Tier Cache Strategy

**Tier 1 — Overview (default view, no filters or only date range).** Hot path. 80%+ of traffic.

- Key shape: `dashboard:{module}:overview:{from_day}:{to_day}`
- TTL: 5 minutes (300 s), matching [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL\|ADR-054]]'s convention. Tunable per module via env var, but 5 min is the default and the documented behaviour.
- Cache aggressively. Hit rate near 100% during operator working hours.

**Tier 2 — Filtered (specific vehicle / customer / type chosen).** Cold tail. Cache key space explodes.

- Key shape: `dashboard:{module}:flt:{sha1(sorted_normalised_params)[:12]}`
- TTL: 60 s (short), or skip cache entirely if the module's filtered path is fast enough to need no cache (each module decides per-filter).
- Low hit rate is expected and acceptable. An operator who picks one specific vehicle looks at the screen once, then moves on. Caching for 60 s catches the page refresh + the back-and-forth, nothing more.

**Tier 3 — Historical pre-aggregation.** Date ranges longer than ~30 days, or queries that touch all transactional history.

- Nightly job materialises `t_daily_stat_{module}` tables. One row per (date, dimension key) with pre-summed metrics. Schema is module-specific (e.g. `t_daily_stat_maintenance(date, status, count, total_cost, total_labor_hours)`).
- Dashboard query for long ranges reads pre-agg rows for completed days + computes-on-read for today only. Cost goes from O(transactions) to O(days × dimension cardinality).
- Pre-agg tables are a read cache per [[ADR-002 — Compute on Read, Cache When Needed\|ADR-002]] — never the source of truth. Rebuildable from transactional data at any time.
- Skip pre-agg for any module whose total historical row count comfortably fits a single query. Add pre-agg lazily, only when a specific module's long-range dashboard call becomes slow.

### Parameter Normalisation

The cache key only works if equivalent requests produce identical keys. Normalisation is enforced in the service before key construction:

- **Date snap.** `2026-04-01T13:42:11Z` → `2026-04-01`. Hour and minute are dropped. Dashboards are day-granular by design.
- **Filter sort.** Sort param keys alphabetically before serialising. `{vehicle_id=5, customer_id=3}` and `{customer_id=3, vehicle_id=5}` produce the same key.
- **Empty drop.** Drop params with `None`, `''`, or empty-list values. A request with `customer_id=` (blank) is identical to a request without `customer_id`.
- **Whitelist.** Drop any param not in the module's declared filter set. Prevents query-string noise (utm tags, auth params) from forking the cache key.

Without all four rules, the cache is useless on the filtered path.

### Stampede Mitigation

`cache_service` has no single-flight primitive today. After a Tier 1 key expires, the next N concurrent dashboard loads will all execute the underlying query before the first one writes the new value back. At dashboard query weights (sub-second to a few seconds) this is annoying but not fatal.

**Acceptance.** Stampede is acceptable for the initial build. Mitigation deferred until measurement shows a real problem (specifically: a Tier 1 query that takes >2 seconds and serves a team of >10 concurrent operators).

**When mitigation is added**, the chosen pattern is a single-flight lock on the key being computed:

1. On cache miss, acquire a short Redis lock (`SET key:lock 1 NX EX 5`).
2. Lock holder computes, writes the value, releases the lock.
3. Non-holders poll the value key for up to 1 s; on hit, return; on continued miss, compute themselves (degrade gracefully to current behaviour).

This is a `cache_service` extension (`get_or_compute(key, ttl, fn, lock_ttl=5)`), not a per-dashboard concern. Out of scope for this ADR but anticipated.

### Invalidation

TTL is primary. Explicit busts are added only where same-operator-trips-on-staleness is plausible:

- Write a [[Cost Event]] → bust `dashboard:cost_ledger:*` and `dashboard:finance:*` patterns
- Close a [[Work Order]] → bust `dashboard:work:*`
- Issue / void a [[Customer Invoice]] or [[Subcontractor Bill]] → bust `dashboard:finance:*`
- Receive / pick / issue spare parts → bust `dashboard:spare_parts:*`
- Open / close / status-change a [[Maintenance Order]] → bust `dashboard:maintenance:*`

Pattern-bust via `cache_service.delete_pattern("dashboard:{module}:*")` — same SCAN+DEL primitive [[ADR-054]] already uses for cost lookups. Cheap at this keyspace size (dozens to low hundreds of keys per module, not thousands).

**Cross-module busts are explicit.** A cost event affects both Cost Ledger and Finance dashboards. The writing service busts both patterns; there is no implicit fan-out via tag-based invalidation.

### Service Layer Shape

Per [[CLAUDE.md]] three-layer architecture, dashboard logic lives in module-scoped service files:

```
app/services/dashboard/
  ├── maintenance_dashboard_service.py
  ├── finance_dashboard_service.py
  ├── vehicle_dashboard_service.py
  ├── order_dashboard_service.py
  ├── work_order_dashboard_service.py
  └── spare_parts_dashboard_service.py
app/controllers/dashboard/
  └── {module}_dashboard_controller.py
```

Each service exposes `get_dashboard(params: dict) -> dict`:

1. Normalise params (date snap, sort, empty-drop, whitelist).
2. Compute cache key (Tier 1 vs Tier 2 by filter presence).
3. Read-through cache lookup.
4. On miss: compose existing repository queries (no new DB primitives; dashboards are aggregators of work other modules already do).
5. Use pre-agg tables for date ranges over the per-module threshold (Tier 3).
6. Write back, return.

Pre-agg jobs live alongside other cron entries; one job per module's `t_daily_stat_*` table, idempotent on (date, dimension).

### Aggregation Discipline

Dashboard queries **must** push aggregation to SQL (`GROUP BY`, `SUM`, `COUNT`, `AVG`). No Python loops over full result sets. A dashboard endpoint that materialises 50 000 rows in Python to count them violates this ADR; fail review.

Repository methods used by dashboards return aggregate rows, not entity lists. New repository methods are added as needed (e.g. `count_by_status_grouped`, `sum_amount_by_month`); existing `get_list` methods are not reused for dashboard payloads.

### Out of Scope

- **Reports module.** Different access pattern (parameterised, exportable, audit-trailed via `m_report_definition` + `t_report_run`), different storage (run history), different cache shape (caching report runs makes little sense). Separate ADR when that module is scheduled.
- **Cross-module unified dashboard.** If a top-level `/dashboard` is wanted later, it fans out client-side to each module's endpoint and stitches. No back-end aggregation across modules; preserves the per-module ownership boundary.
- **Real-time / push updates.** Dashboards are pull-based with TTL. Live-updating widgets (websocket, SSE) are not in scope; can be revisited if operator demand emerges.
- **Per-operator personalisation.** Dashboard payload is the same for every operator with the same permission scope. Layout customisation is a frontend concern, not a backend one.

## Consequences

- **Good:** One module's dashboard work is independent of every other module's. Adding a module's dashboard is a contained PR.
- **Good:** Cache strategy matches access pattern — hot path cached aggressively, cold tail cached weakly, historical served from cheap pre-agg.
- **Good:** Default view stays fast under TTL'd Redis even at high concurrency (modulo deferred stampede mitigation).
- **Good:** Reuses existing `cache_service` and the Redis instance already provisioned for cost cache; no new infrastructure.
- **Good:** Parameter normalisation rules make the cache key predictable and the hit rate measurable.
- **Good:** Invalidation surface is small (one `delete_pattern` per writing service) and localised in the service that writes the affected entity.
- **Tradeoff:** Six dashboard services to build and maintain instead of one. Accepted; the one-mega-dashboard alternative collapses ownership and cache invalidation.
- **Tradeoff:** Filtered views are slow on cache miss and stay slow. Accepted; filtered traffic is a long tail and operators tolerate a second of latency on a one-shot drilldown.
- **Tradeoff:** Pre-agg tables are state that can drift from source if rebuild logic has a bug. Mitigation per [[ADR-002]] — rebuildable at any time, never source of truth.
- **Tradeoff:** Cache stampede on Tier 1 expiry is unmitigated at v1. Acceptable until measurement shows a real problem; mitigation path documented above.

## Related

- [[ADR-002 — Compute on Read, Cache When Needed]] — parent principle; pre-agg tables here are the same shape as the monthly summary table envisaged in ADR-002
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — sets the cache-layer conventions (Redis, JSON, TTL default, graceful degrade) this ADR reuses
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] — finance dashboard reads aging from billing documents and credit notes
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] — vehicle dashboard fuel-cost trend depends on fuel price log
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — work order dashboard checkin compliance metric
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — order dashboard revenue trend
