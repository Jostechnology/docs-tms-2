# ADR-071 — Report Frontend Rendering Pattern

#decision #module/reports #status/active

## Status

Active. Companion to [[ADR-069 — Reports Module]]. ADR-069 defined the backend (definitions, runs, object storage, formats, sync/async) but said nothing about how the React frontend should present a report on screen. The first implementation answered the silence with a single generic `ResultDisplay` that auto-cards `meta` and auto-columns `rows`. The result was every report looking the same — a stack of grey key/value cards above a borderless table — regardless of whether the report carried six summary numbers or a forty-column burdened-margin breakdown. This ADR fixes the rendering pattern so the rebuild has a clear rule.

All twelve seeded reports (`monthly_operational_cost`, `wo_p_and_l`, `wo_burdened_pl`, `revenue_by_customer`, `driver_utilisation`, `vehicle_pl`, `vehicle_type_pl`, `driver_revenue`, `vehicle_distance`, `vehicle_fuel_consumption`, `on_time_delivery`, `carbon_footprint`) now have bespoke FE components per this ADR; the generic `ReportView` survives only as the fallback for any new code without a bespoke component yet.

## Context

The team's reference for what a "real" report looks like comes from the previous system (`jos-tms/src/app/modules/reports/`). The strongest example there is `DetailVehiclesReport.tsx`: vehicles pivoted into column groups, sticky first column and header, color-coded subtotal rows (green for group headers, gray for totals, gold for KPIs), percent columns next to value columns, fixed widths per vehicle plate. `CustomerSummaryDetails.tsx` shows the other shape — a list view that drills into a detail page with expandable rows showing nested route stops. Every report in that codebase is hand-rolled. There is no `<ReportShell>` wrapper, no schema-driven renderer. Atoms are shared (`SearchComponent`, `TableListConfig`, `TablePaginator`, `useTableParams`); layout is bespoke.

The reason is structural. Reports differ on more than columns:

- **Filter UX differs.** `DetailVehiclesReport` cascades a vehicle-type pick into a vehicle plate dropdown. `Revenue by Customer` exposes sort_by + sort_desc + a Boolean to include zero-revenue customers. A generic `<filter for type 'string'>` cannot get either right.
- **Table shape differs.** `WO Burdened P&L` is one row per Work Order with money columns and margin percentages. `Detail Vehicles` is a pivot — each *vehicle* is a column, each row is a cost category. An auto-table cannot pivot.
- **Drill paths differ.** `Revenue by Customer` is a list whose row click opens a customer detail page with its own date range and AR aging board. Most reports don't drill at all.
- **Visual cues differ.** Negative burdened margins are red; zero-revenue rows are yellow-tinted; subtotals are gray; AR `>90` days is danger-red. These are report-specific semantics that an auto-renderer has no way to know.

Pushing all of this into a schema-driven `ResultDisplay` would turn it into a bespoke renderer with extra ceremony — config blobs that mirror what code already says. The simpler answer is to write code.

The backend already supports the bespoke direction without changes:

- `preview_report` already returns `{meta, rows}` — same shape any bespoke component can consume.
- `create_report_run` already returns presigned XLSX URLs — any download button can open them.
- A small pagination addition (`page` / `per_page` on `preview_report`) lets bespoke tables paginate without hauling thousands of rows on every filter change. Full-dataset export remains the job of `create_report_run`, which composes once over the whole window.

The change is FE-only, plus that one small BE param.

## Decision

**Every report has its own React component under `src/app/modules/Reports/components/{ReportName}.tsx`. Each component owns its filter bar, table layout, summary cards, drill paths, and visual semantics. Shared atoms are reused via small helpers, not via a top-level `ReportShell`.**

### File layout

```
src/app/modules/Reports/
  components/
    ReportsList.tsx             -- catalog + run history (unchanged)
    ReportView.tsx              -- generic fallback; kept until every report is bespoke
    ResultDisplay.tsx           -- generic renderer; only the fallback uses it
    ReportFilters.tsx           -- generic filter form; only the fallback uses it
    ReportPickers.tsx           -- shared pickers + format helpers used by bespoke components
    WoBurdenedPL.tsx            -- bespoke
    RevenueByCustomer.tsx       -- bespoke (list)
    RevenueByCustomerDetails.tsx -- bespoke (drilldown)
  reportsPage.tsx               -- routes; `view/:code` dispatches to bespoke or generic
```

`reportsPage.tsx` switches on `code` and renders the bespoke component when one exists; otherwise it falls through to `ReportView`. New reports become bespoke as they're rebuilt — there's no big-bang migration.

### What a bespoke report owns

1. **Filter bar** — Date-range picker (`react-datepicker` `selectsRange` per project convention), domain-aware pickers (Customer, Vehicle Type, Driver), report-specific selects (`multiplier_window`, `sort_by`), Boolean switches (`include_open`, `include_zero_revenue`). Defaults are sensible for the report (e.g., burdened P&L defaults to last month).
2. **Summary cards** — Two-row band of metrics drawn from `meta`. Cards are bespoke per report — they know what's worth featuring and how to format it.
3. **Table** — Hand-coded `<table>` with sticky headers, sticky first column when wide, explicit column widths, sensible alignment (numbers right, codes left, badges centred), color cues per report semantics, totals row in `<tfoot>` when appropriate.
4. **Pagination** — Server-side via `previewReport(code, params, page, per_page)`. `TableListConfig` for the page-size dropdown, `TablePaginator` for navigation.
5. **Drilldowns** — Internal navigation via `useNavigate`; sub-routes registered in `reportsPage.tsx`.
6. **Export** — XLSX button calls `createReportRun({code, params, formats: ['xlsx']})` and opens `data.file_urls.xlsx` in a new tab.

### What stays shared

- `SearchComponent`, `TableListConfig`, `TablePaginator`, `useTableParams` — the atoms from `src/app/custom_components/` and `src/app/hooks/`.
- `ReportPickers.tsx` — `CustomerPicker`, `VehicleTypePicker`, and the formatters (`fmtNumber`, `fmtPct`, `fmtDate`, `fmtDateTime`, `toDateOnly`). Anything truly reusable across reports lives here.
- The Reports list / run history page (`ReportsList.tsx`) and the run detail modal — these are about the report system itself, not any one report.

### Backend implications

`preview_report` accepts optional `page` and `per_page`:

- When set: compose runs once over the full window, then the service slices `rendered.rows` and returns a `pagination: {page, per_page, total, total_pages}` block alongside.
- When omitted: behavior is unchanged.
- `create_report_run` is untouched — it must ship the full dataset for XLSX.

Tradeoff: paging the screen still pays the full compose cost. Worth it because (a) preview is interactive and the user can change filters quickly, (b) row counts for the reports we care about (per-WO, per-customer) are bounded — typically hundreds, not millions. If a specific report ever produces tens of thousands of rows in normal use, that's the report that needs a paginated compose (push paging into the SQL), not a frontend redesign.

### Conventions to follow

- **Backend enum casing** (per the FE CLAUDE.md): backend returns UPPERCASE; FE normalises via `?.toLowerCase()` before looking up label/badge dicts. Applies to every status field surfaced in a report row.
- **Date-range picker** uses the project's `selectsRange` pattern — one `dateRange: [Date | null, Date | null]` tuple, custom-input button styled `btn btn-light-primary` with `bi-calendar-event`, Thai locale labels.
- **API parameter names** are the report's `PARAMS_SCHEMA` keys verbatim. The compose function is the source of truth; the FE adapts to it, not the other way round.
- **Service convention**: all backend calls go through `front_api` from `apiConfig`; never a bare `fetch`. Pagination param name is `per_page`.
- **Page reset on filter change** uses the project's `prevRef` / `useEffect` pattern — when any non-pagination filter changes, `setCurrentPage(1)`.

## Consequences

- **Good:** Each report can look like a real report. Pivoted tables, sticky headers, color cues, drill paths, custom filter UX — all become trivial because they're plain React, not config in disguise.
- **Good:** No coupling between reports. Changing `WO Burdened P&L`'s column order doesn't risk breaking `Revenue by Customer`.
- **Good:** New reports stay reviewable in PR. Filter logic, formula, presentation, and edge cases live in one ~300-line file per report.
- **Good:** Backend stays generic. Compose returns flat rows; pivot, color, and grouping are FE concerns. XLSX rendering stays trivial.
- **Good:** Migration is incremental. The generic `ReportView` keeps working as the fallback while reports get rebuilt one at a time.
- **Tradeoff:** More code than a schema-driven renderer. Accepted — code that reads "this is the Burdened P&L table" beats config that reads "render rows with column overrides for fields matching pattern X."
- **Tradeoff:** Shared atoms can drift if not maintained. Mitigation: keep them small and obvious (the existing `SearchComponent`, `TableListConfig`, `TablePaginator` are each under 100 lines). When something is reused twice, lift it to `ReportPickers.tsx`. Don't pre-build a framework.
- **Tradeoff:** Preview pagination computes the full row set every page. Accepted for the reports in flight; if a report grows to a scale where this matters, push pagination into its compose function (`OFFSET/LIMIT` in SQL) and the FE contract stays the same.

## Related

- [[ADR-069 — Reports Module]] — defines the BE architecture this ADR's FE pattern sits on top of
- [[Report — WO Burdened P&L]] — first pilot report rebuilt under this pattern
- [[Report — Revenue by Customer]] — second pilot, demonstrates the list → drilldown shape
- [[ADR-062 — Per-Module Dashboards with Tiered Cache]] — the dashboard side; reports are the other half
- [[CLAUDE.md]] (frontend, `tms-2-web/.claude/CLAUDE.md`) — date-range, enum-casing, service conventions this ADR adopts verbatim
