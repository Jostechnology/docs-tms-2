# Report — Monthly Operational Cost

#module/reports #status/active

> Overhead bucket totals + per-source breakdown for a month or year. The report-side surface for [[Monthly Operational Cost]] — same computation, archived as an audit-grade XLSX with run record. Computes from [[Cost Rule]] + [[Cost Event]] with `entity_type ∈ {user, facility}`.

## Purpose

Finance needs a periodic, exportable snapshot of overhead — office salaries, facility fixed costs, amortized purchases, one-off events — with a drilldown per source row for reconciliation against payroll, lease, and AP records. Dashboards (per [[ADR-062 — Per-Module Dashboards with Tiered Cache]]) show "now"; this report freezes a period and produces the file the accountant signs off on.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `monthly_operational_cost` |
| `name` | "Monthly Operational Cost" |
| `permission_scope` | `REPORT.monthly_operational_cost.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx', 'csv']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `period_type` | enum | yes | — | `month` or `year` |
| `period` | string | yes | — | `YYYY-MM` if `month`, `YYYY` if `year` |
| `entity_type_filter` | enum | no | — | `user` or `facility` to restrict; omit for both |
| `include_breakdown` | bool | no | `true` | If `false`, return totals only (no per-source rows) |

## Compute

Per [[Monthly Operational Cost]]#Computation:

```
Σ active CostRule (entity_type ∈ filter, classification=fixed_time)
    day-prorated by the rule's effective window intersected with each month
+ Σ CostEvent (entity_type ∈ filter, classification=one_off, occurred_on ∈ period)
```

A CostRule with `frequency=monthly, amount=X` contributes X to a month it covers fully; pro-rates for partial months. `frequency=yearly` rules contribute `amount × days_active / 365` per month. `frequency=daily` rules contribute `amount × days_active`.

For `period_type=year`, the same formula runs 12 times and per-month totals are exposed in a trend sheet.

## Edge Cases

**Current month requested.** Period is partially in the past. Report runs but summary flags `"Period is in progress — partial-month proration applied to active CostRules."` Same-period accruals continue after the run; rerunning produces a different number, by design.

**Future month requested.** Rejected with `ValidationError`. No data to report.

**Period with zero overhead.** Allowed. All totals are zero; summary flags `"No overhead rules or events found in {period}."`

**Negative net** (one-off refund larger than fixed costs in a month). Allowed per [[ADR-018]]. Total displays as a negative number; not an error.

**CostRule with no `effective_until`** (open-ended). Active for any month where `effective_from <= month_end`. Standard semantics.

**CostRule with `frequency=once`** (if such a value exists). Treated as inactive for this report — one-off costs should be CostEvents instead. Excluded.

**`entity_type_filter` outside {user, facility}.** Rejected with `ValidationError` — the report is overhead-only. In particular `entity_type=vehicle` is **not** accepted here: vehicle fixed cost belongs to the per-WO view, and its unabsorbed remainder is a separate measure per [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]]. That measure is page-side (`GET /api/operations/overhead_snapshot` and the Operation Cost view), not part of this report's output. Exporting it as a report variant is a possible follow-up; it would need its own definition code and `params_schema_json`, not a widened filter here.

## Output Schema

**Summary (always returned):**

| Field | Description |
|---|---|
| `period_label` | e.g., `"2026-04"` or `"2026"` |
| `period_type` | `month` or `year` |
| `rules_total` | Σ active CostRule contributions in period |
| `events_total` | Σ one_off CostEvents in period |
| `total` | Sum |
| `by_entity_type` | `{ user: {rules_total, events_total, total}, facility: {...} }` |
| `days_in_period` | Total days in window, used for proration audit |

**Breakdown rows (if `include_breakdown=true`):**

A `rules` list — one entry per CostRule that contributes to the period:

| Column | Description |
|---|---|
| `source_type` | `cost_rule` |
| `source_id` | `CostRule.id` |
| `entity_type` | `user` or `facility` |
| `entity_id` | The user or facility key |
| `cost_type` | Free-string category (`salary`, `rent`, `building_depreciation`, …) |
| `amount` | The rule's amount |
| `frequency` | The rule's frequency (monthly/yearly/daily) |
| `effective_from`, `effective_until` | Rule date range (until is null for open-ended) |
| `contribution_in_period` | Computed sum across the period |
| `notes` | Free-form |

An `events` list — one entry per CostEvent in the period:

| Column | Description |
|---|---|
| `source_type` | `cost_event` |
| `source_id` | `CostEvent.id` |
| `entity_type`, `entity_id` | Same |
| `cost_type` | Free-string category |
| `amount` | Event amount (may be negative) |
| `occurred_on` | Event date |
| `notes` | Free-form |

**Year report** additionally returns a `monthly_breakdown` array: 12 rows of `{ month, rules_total, events_total, total }` for trend plotting.

## Render

**XLSX layout** — three sheets:

- **Summary** — totals, period label, run metadata, by-entity breakdown
- **Breakdown** — `rules` and `events` tables stacked
- **Monthly Trend** (year reports only) — 12 rows for line-chart pasting

Currency columns formatted with thousand separators, two decimals.

## Related

- [[Monthly Operational Cost]] — the computation this report exports
- [[ADR-069 — Reports Module]]
- [[ADR-003 — Month-by-Month Proration]]
- [[ADR-013 — Driver as Cost Entity, Not Employee]]
- [[ADR-014 — Cost Classification]]
- [[ADR-018 — Negative Amounts and Disposal]]
- [[ADR-070 — Operation Cost Two-Table Model]] (superseded — kept for context)
- [[Integration — User × Cost Ledger]]
- [[Report — WO Burdened P&L]] — uses this report's output as the burden numerator
- [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] — the companion vehicle-side measure, deliberately outside this report's scope
