# Report — WO Burdened P&L

#module/reports #status/active

> Per-Work-Order direct P&L (revenue − direct cost) with a transparent overhead burden multiplier applied at report time. The multiplier and its inputs are stored on the run record; no number ever writes back to `work_order.cost`. This is the load-bearing example of "report-side allocation" in [[ADR-069 — Reports Module]].

## Purpose

Finance and pricing need an overhead-loaded per-WO view to answer:

- "If we layer overhead on top of direct cost, is this WO still profitable?"
- "What price floor would cover both direct and proportional overhead for a route of this size?"
- "Which customers/routes are underwater after overhead, even if they look fine on direct margin?"

The system **does not** allocate overhead to `work_order.cost` ([[ADR-013 — Driver as Cost Entity, Not Employee]], [[Monthly Operational Cost]]). The previous system did so via prev-month revenue-weighted vehicle-type allocation; rejected as dishonest (see [[ADR-069]] context for the full rationale). This report is the substitute — overhead is "applied" at the report level via a transparent multiplier, audited per run, never persisted.

> [!warning] "Burdened" means overhead-loaded, not fully loaded.
> `burdened_cost` absorbs the [[Monthly Operational Cost]] pot only — `entity_type ∈ {user, facility}`. **Vehicle fixed cost on days a vehicle did not run is in neither `direct_cost` nor `overhead_share`**, so no row here is a complete cost of ownership. That remainder is measured and reported separately per [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] and must never be folded into this report's totals — allocating it here would charge idle cost to the trips that did run. Treat `burdened_margin` as a floor test against overhead, not as a full absorption P&L.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `wo_burdened_pl` |
| `name` | "Work Order Burdened P&L" |
| `permission_scope` | `REPORT.wo_burdened_pl.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

Permission scope is finance-only by default — the report exposes overhead allocation that is not part of the operational view and can be misread by non-finance audiences.

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Inclusive lower bound on WO inclusion. Compared against `driving_started_at` per [[ADR-033 — Work Order Date Anchored on driving_started_at]] |
| `to` | date | yes | — | Inclusive upper bound. Same anchor |
| `multiplier_window` | enum | no | `closed_month` | Which window's overhead-to-direct ratio to use for the multiplier. See below |
| `customer_id` | int | no | — | Restrict to WOs belonging to orders for this customer |
| `vehicle_type_id` | int | no | — | Restrict to WOs run by this vehicle type |
| `include_open` | bool | no | `false` | If `true`, include WOs that are not yet `done` (uses computed `wo.cost` at request time per [[ADR-002 — Compute on Read, Cache When Needed]]) |

### `multiplier_window` options

| Value | What it means | When to use |
|---|---|---|
| `closed_month` | The most recently fully-closed month. Stable, audit-clean. | Monthly finance reporting, board packs |
| `trailing_3mo` | Average of the last 3 closed months (overhead summed / direct cost summed). Smooths lumpy months. | Pricing decisions, in-month estimates |
| `same_period` | The same `from`/`to` window the report covers. Only valid if `to` is a closed past month-end. | "Historical actuals" reports for a specific past period |

`same_period` is rejected with `ValidationError` if `to` is in the current month or future — partial-month overhead is meaningless because rent and salaries are monthly accrual ([[ADR-003 — Month-by-Month Proration]]).

## The Multiplier Formula

Per [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] the burden is **resolved per vehicle type**, not fixed fleet-wide. Each row calls `burden_config_service.resolve_burden(wo.vehicle_type_id, multiplier_window)`, which returns `{method, rate, source}` and falls back to the computed multiplier when the tenant has declared nothing (the default — behaviour below is unchanged for those tenants).

**Method `computed`** (default) — the historical fleet-wide multiplier:

```
burden_uplift = monthly_operational_cost(multiplier_window)
              / direct_cost_total(multiplier_window)

overhead_share = wo.cost × burden_uplift
```

Where:

- `monthly_operational_cost(window)` — sum of overhead in the window, computed per [[Monthly Operational Cost]] (fixed_time CostRules + one_off CostEvents on `entity_type ∈ {user, facility}`). Negative events (refunds, payouts) net out.
- `direct_cost_total(window)` — Σ `work_order.cost` for all WOs with `driving_started_at` in the window. This is the same `wo.cost` field updated by ADR-043 fuel-derived overrides where applicable; the report uses whatever is current, not historical compute paths.

**Declared methods** — the customer's own operating-cost rate, resolved per vehicle type (per-type override → tenant default):

```
percent_of_direct   overhead_share = wo.cost × rate          (rate a fraction, e.g. 0.15)
flat_per_trip       overhead_share = rate                    (baht per WO)
flat_per_km         overhead_share = rate × wo.distance_km   (baht per actual km)
```

`flat_per_km` uses `wo.total_distance_actual_km`; a WO with NULL/0 actual distance takes a 0 burden and is noted on the row, never dropped. The overhead pot / `burden_uplift` is not consulted for declared methods.

Then, in every method:

```
burdened_cost = wo.cost + overhead_share
```

Each row carries `burden_method` and `burden_source` (`vehicle_type` | `tenant` | `computed`) so the reader sees which rule produced its burden. When any declared rate is active the run footer lists the **method per vehicle type**; when every type resolves to `computed`, the footer shows the single fleet `burden_uplift` line exactly as before.

Contribution margin and burdened margin both reference [[Integration — Order × Work Order]] `wo.display_revenue` (= Σ `order_location.allocated_share` for completed drops):

```
contribution_margin = wo.display_revenue − wo.cost
burdened_margin     = wo.display_revenue − burdened_cost
```

## Edge Cases

**Multiplier window has zero direct cost** (e.g., new company, fleet was idle). Division by zero **for the `computed` method only**. The report fails with `ValidationError`: `"Cannot compute burden multiplier: direct cost in {window} is zero. Pick a window with active operations."` No silent fallback to 0% or 100% — both are wrong. Declared methods (`percent_of_direct`, `flat_*`) do not divide by the window's direct total, so a tenant running declared burden is unaffected — if every resolved row uses a declared method, the report runs even with zero window direct cost.

**Declared rate configured but the vehicle type is unknown / NULL on a row** (e.g., a sub-contracted leg with no own-fleet vehicle type). Resolution falls through per-type → tenant default → `computed`. If the tenant default is itself declared, that rate applies; otherwise the row uses the computed multiplier. The row's `burden_source` records which path won so the mix is auditable.

**Mixed methods in one run** (some types declared, others computed). Supported — each row resolves independently. The footer lists every distinct `(vehicle_type → method, rate)` pairing rather than a single uplift, and the summary XLSX sheet gains a "Burden method by type" block.

**Multiplier window has zero overhead** (overhead bucket is empty). Multiplier = 0; `burdened_cost == direct_cost` for every row. The report runs and labels the uplift as `0.0%`. Footer flags `"No overhead recorded in {window}; burdened cost equals direct cost."`

**No WOs in `from`/`to` window.** Report returns successfully with zero data rows. The footer still computes and shows the multiplier — useful as a sanity check.

**WO with `display_revenue = 0`** (e.g., subcontractor leg billed at the order level only, allocated_share = 0 per [[ADR-039 — VRP Pickup Split via OrderLocation Children]]). The row is included; contribution and burdened margins are negative by the full cost amount. Footer notes count of zero-revenue rows.

**WO with `wo.cost = 0`** (open WO with no actuals yet, and `include_open=true`). Row included but `overhead_share = 0`, `burdened_cost = 0`. Footnote on the row: `"Direct cost not yet computed."`

**Components disagree with `direct_cost` on the same row.** `direct_cost` reads the persisted `work_order.cost`; the six components come from `resolve_wo_component_splits`, which *recomputes*. Where the persisted value is stale — most commonly the multi-trip-day fixed-share defect in the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] amendment — the two disagree. The report compares `Σ components` against `direct_cost` per row and emits a row note past a tolerance rather than silently presenting both. This guard doubles as the acceptance check for that fix.

**`multiplier_window=closed_month` when no month has fully closed yet.** Rejected with `ValidationError`. Use `trailing_3mo` once any month closes; until then, only the operations view is available.

**Cross-month WO** (started before `from` or ended after `to`). `driving_started_at` is the anchor per [[ADR-033]] — a WO that started in the window is included regardless of when it ended. Mirrors how every other date-windowed view treats this.

## Output Schema

Each row represents one WO:

| Column | Type | Source |
|---|---|---|
| `wo_id` | int | `work_order.id` |
| `wo_code` | string | `work_order.code` |
| `driving_started_at` | datetime | `work_order.driving_started_at` |
| `vehicle_plate` | string | `vehicle.plate` |
| `vehicle_type` | string | `vehicle_type.name` |
| `main_driver` | string | `driver.name` (main) |
| `distance_km` | decimal | `work_order.actual_distance_km` |
| `customer_name` | string | `customer.name` (joined via Order) |
| `direct_cost` | decimal | `work_order.cost` |
| `vehicle_ownership` | string | `vehicle.ownership` — sub-contracted rows carry `events_cost` only per [[ADR-029]] |
| `fuel_cost`, `fixed_cost_share`, `tire_cost`, `maintenance_cost`, `driver_cost`, `events_cost` | decimal | Six-component split of `direct_cost` via `resolve_wo_component_splits` — the ACTIVE [[Actual Cost]] snapshot when one exists, else the [[ADR-023]] CPK recompute. All null for open WOs (no finalised direct cost to split) |
| `cost_is_actual` | bool | `true` = measured ActualCost snapshot, `false` = CPK estimate, `null` = open WO. Lets the FE badge each row's source |
| `revenue` | decimal | `work_order.display_revenue` |
| `contribution_margin` | decimal | `revenue − direct_cost` |
| `contribution_margin_pct` | decimal | `contribution_margin / revenue` (null when revenue is 0) |
| `overhead_share` | decimal | Per the row's resolved method ([[ADR-123]]): `direct_cost × burden_uplift` (computed), `direct_cost × rate` (percent), `rate` (flat_per_trip), or `rate × distance_km` (flat_per_km) |
| `burden_method` | string | `computed` \| `percent_of_direct` \| `flat_per_trip` \| `flat_per_km` — which method produced `overhead_share` |
| `burden_source` | string | `vehicle_type` \| `tenant` \| `computed` — which rule the resolver matched |
| `burdened_cost` | decimal | `direct_cost + overhead_share` |
| `burdened_margin` | decimal | `revenue − burdened_cost` |
| `burdened_margin_pct` | decimal | `burdened_margin / revenue` (null when revenue is 0) |

Run-level metadata (returned in `result_json` and printed as the XLSX summary sheet):

| Field | Description |
|---|---|
| `multiplier_window_label` | Human-readable label, e.g., `"trailing_3mo (2026-02, 2026-03, 2026-04)"` |
| `multiplier_window_from` | First date in the window |
| `multiplier_window_to` | Last date in the window |
| `monthly_operational_cost_total` | Numerator |
| `direct_cost_total_in_window` | Denominator |
| `burden_uplift` | The `computed`-method ratio, as a decimal (e.g., `0.115`). Present whenever any row resolves to `computed`; null when every row uses a declared method |
| `burden_uplift_pct` | Same, as a percentage (e.g., `"11.5%"`) — convenience for display |
| `burden_methods_by_type` | Per [[ADR-123]]: list of `{vehicle_type, method, rate, source}` for each distinct type in the run. Populated whenever any declared rate is active; the "method per type" the footer prints |
| `wo_count` | Number of rows in the report body |
| `zero_revenue_wo_count` | Rows where `revenue = 0` |
| `open_wo_count` | Rows where the WO is not yet `done` (only nonzero if `include_open=true`) |
| `notes` | Free-form footer text — populated for edge cases like "no overhead recorded in window" |

## Worked Example

Setup:

- `from = 2026-04-01`, `to = 2026-04-30`
- `multiplier_window = trailing_3mo` → 2026-01, 2026-02, 2026-03
- Trailing 3-month overhead = 90,000 + 95,000 + 100,000 = **285,000**
- Trailing 3-month direct cost (Σ `wo.cost` for WOs with `driving_started_at` in those months) = **2,375,000**
- `burden_uplift = 285,000 / 2,375,000 = 0.12` = **12.0%**

April WO example:

```
wo_code:          WO-2026-04-0312
direct_cost:      8,200
revenue:          11,000
contribution:     11,000 − 8,200          =  2,800
overhead_share:   8,200 × 0.12            =    984
burdened_cost:    8,200 +   984           =  9,184
burdened_margin:  11,000 − 9,184          =  1,816
```

Same WO on direct view: 25.5% margin. On burdened view: 16.5% margin. Both numbers are honest — the gap is the overhead this WO would notionally bear if we allocated overhead proportional to direct cost.

## Compose

Pseudo-SQL (real implementation uses repository methods on `work_order_repository` and `cost_event_repository` per [[CLAUDE.md]] three-layer):

```sql
-- direct cost total in multiplier window
SELECT COALESCE(SUM(wo.cost), 0) AS direct_cost_total
FROM   t_work_order wo
WHERE  wo.driving_started_at >= :mw_from
AND    wo.driving_started_at <= :mw_to
AND    wo.status = 'done';

-- overhead total in multiplier window (per Monthly Operational Cost)
-- Σ active fixed_time CostRules (user, facility) prorated by days_in_month
-- + Σ one_off CostEvents (user, facility) where occurred_on in window
-- (full formula in [[Monthly Operational Cost]]#Computation)

-- per-WO rows in report window
SELECT wo.id, wo.code, wo.driving_started_at, wo.actual_distance_km,
       wo.cost AS direct_cost,
       wo.display_revenue AS revenue,
       v.plate, vt.name AS vehicle_type, d.name AS main_driver,
       c.name AS customer_name
FROM   t_work_order wo
JOIN   t_vehicle v   ON wo.vehicle_id = v.id
JOIN   t_vehicle_type vt ON v.type_id = vt.id
LEFT JOIN t_driver d ON wo.main_driver_id = d.id
JOIN   t_order o     ON wo.order_id = o.id      -- simplified; real path is via WorkOrderStop → OrderLocation → OrderLine → Order
JOIN   t_customer c  ON o.customer_id = c.id
WHERE  wo.driving_started_at >= :rpt_from
AND    wo.driving_started_at <= :rpt_to
AND    (:include_open OR wo.status = 'done')
AND    (:customer_id IS NULL OR o.customer_id = :customer_id)
AND    (:vehicle_type_id IS NULL OR v.type_id = :vehicle_type_id)
ORDER  BY wo.driving_started_at, wo.code;
```

The Python compose step then computes `burden_uplift = overhead_total / direct_cost_total`, multiplies each row, and assembles the run record. SQL-side aggregation per [[ADR-062]] / [[ADR-069]] discipline; the Python layer is arithmetic, not row iteration over transactional data.

## Render

**JSON**: `{ meta: {...run-level fields...}, rows: [...] }`. Inline in `result_json` if total size <256KB; otherwise uploaded as `{run_id}.json` to object storage and referenced via `file_url`.

**XLSX**: Two-sheet workbook:

- **Sheet 1 — "Burdened P&L"**: One row per WO. Header row frozen. Money columns formatted with thousand separators and two decimals. Margin % columns formatted as percentages. Negative margins highlighted (red text). Sorted by `driving_started_at`.
- **Sheet 2 — "Summary"**: Run metadata table — multiplier window, totals, uplift %, WO counts, notes. When any declared rate is active ([[ADR-123]]) a **"Burden method by type"** block lists each `{vehicle_type, method, rate, source}`. Footer line: "Generated {timestamp} by {requested_by} from definition_version {n}. Burden applied at report time — not persisted to source data."

A second mandatory footer line states the scope of the burden. Its wording depends on the resolved method ([[ADR-123]]):

- **All rows `computed`:** "Burden covers office and facility overhead only. Unabsorbed fleet fixed cost for this window is reported separately on the Operation Cost view and is not included in any figure above."
- **Any declared method active:** "Burden applied per configured operating-cost rate by vehicle type (see method table). This is a declared rate, not the computed overhead pot; the overhead pot and idle-cost figures on the Operation Cost view are informational and do not feed these numbers."

Both footer lines are mandatory. The report ships with overhead-applied numbers; the reader must be able to reconcile against operational reports, understand why the numbers differ, and not mistake `burdened_cost` for a full absorption figure.

## What This Report Does Not Do

- **Does not write to `work_order.cost`.** Source data is unchanged by any number of runs.
- **Does not store the multiplier anywhere outside `t_report_run`.** Each run captures its own multiplier; runs are independent.
- **Does not allocate per-vehicle or per-customer.** The `computed` multiplier is fleet-wide; the declared methods ([[ADR-123]]) vary by **vehicle type**, which is a policy the customer sets, not a system-derived per-vehicle allocation. Deriving a per-vehicle or per-customer split from the pool would require an honest cost driver (controller hours per customer, etc.) — that is activity-based costing, intentionally out of scope. ([[ADR-106]]'s km-share is the one *derived* per-type lens, and it stays a labelled secondary view, never the P&L's burden.)
- **Does not adjust dashboards.** The Work Order and Cost Ledger dashboards from [[ADR-062]] continue to show direct cost only.
- **Does not feed the Finance / accounting export.** That export is governed by [[ADR-005 — Finance vs Operations Cost Views]] and presents overhead and per-WO cost as separate, disjoint views. A burdened P&L would double-count.
- **Does not absorb idle fleet fixed cost.** Vehicle depreciation, insurance and tax on days a vehicle did not run are outside both `direct_cost` and `overhead_share`. They are reported as a standalone line per [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]], never allocated into a row here. A second uplift for them was considered and rejected — see that ADR's Alternatives.

## Related

- [[ADR-069 — Reports Module]] — the parent ADR
- [[Reports — Overview]] — module overview
- [[Monthly Operational Cost]] — overhead data source (numerator)
- [[Integration — Order × Cost Ledger]] — direct cost and `wo.display_margin` definitions
- [[Integration — Order × Work Order]] — `wo.display_revenue` definition
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — why this allocation must live on the report side
- [[ADR-005 — Finance vs Operations Cost Views]] — the disjoint-views discipline this report respects
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — revenue allocation source
- [[ADR-033 — Work Order Date Anchored on driving_started_at]] — the WO inclusion anchor
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — `wo.cost` is read live; report respects current value
- [[ADR-003 — Month-by-Month Proration]] — overhead proration rules
- [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] — what `burdened_cost` still does not cover, and why it stays out
- [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] — the `fixed_cost_share` component; its amendment explains the components-vs-`direct_cost` drift the reconciliation guard catches
- [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] — makes the burden multiplier a per-type resolved method; `computed` is this report's original behaviour
