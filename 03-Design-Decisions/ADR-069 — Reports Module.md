# ADR-069 — Reports Module

#decision #module/reports #status/active

## Status

Proposed. Establishes the architecture for the Reports module — parameterised, exportable, audit-trailed analytics that complement the in-app dashboards defined in [[ADR-062 — Per-Module Dashboards with Tiered Cache]]. Reports were explicitly deferred by ADR-062 and listed as an Implementation TODO in [[Unplanned Topics and Remaining Decisions]]; this ADR picks them up.

## Context

ADR-062 split the two shapes of analytics:

- **Dashboards** — always-on KPI snapshots inside each module page. Cached aggressively. No history. Always reflect "now."
- **Reports** — on-demand, heavily parameterised, downloadable, often required for audit, finance, or external stakeholders. Run once, archived, occasionally re-run.

The Reports half was deferred. Two needs are now forcing the conversation:

1. **Burdened per-WO P&L.** Per [[Monthly Operational Cost]] and [[ADR-013 — Driver as Cost Entity, Not Employee]], overhead is **deliberately not allocated** to individual Work Orders. The previous system applied a prev-month revenue-weighted allocation per vehicle type — rejected here as dishonest (revenue is not a cost driver; temporal mismatch; recursive drift). Finance still legitimately wants a "fully-loaded" trip cost view for pricing and external reporting. The honest answer: compute a burden multiplier at *report time* from `Monthly Operational Cost / direct cost` for a chosen window, never persist it to `work_order.cost`.

2. **Audit-grade outputs.** Finance, tax, and customer-facing reports must be **reproducible** and **archived** — the accountant needs to rerun "April 2026 overhead" next year and explain exactly which numbers and which logic produced the file. Dashboards cannot satisfy this; they are TTL'd snapshots.

The Reports module is the place these two pressures land. It must be a first-class subsystem, not a thin wrapper over dashboard queries.

## Decision

**Reports are code-defined, parameterised computations whose every execution is recorded in an audit table. Outputs are returned inline (JSON) and written to object storage (XLSX). Execution is synchronous by default; async per definition. Definitions are versioned for reproducibility. No caching of runs.**

### Two-Table Data Model

```
m_report_definition
    code                VARCHAR PK         -- 'monthly_operational_cost', 'wo_burdened_pl', etc
    name                VARCHAR
    description         TEXT
    params_schema_json  JSON               -- declared param names, types, validators
    supported_formats   JSON               -- ['json','xlsx'] or subset
    execution_mode      ENUM(sync, async)
    permission_scope    VARCHAR            -- 'REPORT.{code}.run'
    definition_version  INT                -- bumped when compute/render logic changes
    created_date / updated_date

t_report_run
    run_id              UUID PK
    definition_code     FK m_report_definition
    definition_version  INT                -- snapshotted at run start
    params_json         JSON               -- normalised, after validation
    requested_by        VARCHAR            -- audit
    requested_at        TIMESTAMP
    status              ENUM(pending, running, completed, failed)
    completed_at        TIMESTAMP NULL
    file_url            VARCHAR NULL       -- signed-URL target in object storage
    file_size_bytes     INT NULL
    result_json         JSON NULL          -- inline payload if small (<256KB)
    row_count           INT NULL
    runtime_ms          INT NULL
    error_message       TEXT NULL
```

`m_report_definition` is a registry, not a designer. Rows are seeded by migration when a new report module ships. Operators do not create rows here.

### Code-Defined Reports

Each report is a Python module with three contracts:

```
app/reports/{code}/
  ├── __init__.py        -- VERSION constant; params_schema; permission_scope
  ├── compose.py         -- compose(params) -> rows  (SQL aggregation)
  └── render.py          -- render(rows, format) -> bytes | dict
```

The registry table mirrors what the code declares. A new report is a PR, not a runtime action. This keeps logic reviewable, version-controlled, and consistent with [[CLAUDE.md]] three-layer discipline — `compose.py` is a service; SQL aggregation lives in the relevant module's repository.

### Definition Versioning

Each definition module carries a `VERSION: int` constant. When `compose` or `render` changes in a way that would alter output for the same params, the author bumps `VERSION` in the same PR.

On every run, `t_report_run.definition_version` is snapshotted at run start. **Old runs are not re-executable against old code** — we do not keep multiple versions of report code simultaneously. The version field is an audit witness, not a time machine: it tells you "this XLSX was produced by v3 of the logic." The archived file in object storage is the bit-exact reproducible artefact.

This is the pragmatic trade. True multi-version replay (keep v3 code forever, rerun against v3) is enterprise-grade complexity not justified for an SMB fleet. Storing the rendered output covers 99% of audit needs.

### Execution Model

Two modes, declared per definition:

**Sync** (default). Request → validate params → insert `t_report_run` row → compute → upload XLSX to MinIO → update row → return run record with `file_url` and (if small) inline `result_json`. Caller blocks for the duration. Suitable for sub-2-second reports under ~10k output rows.

**Async**. Request → validate → insert `t_report_run` row with `status=pending` → enqueue job → return `run_id` immediately. Caller polls `GET /reports/runs/{run_id}` until `status ∈ {completed, failed}`. Job worker handles compute and upload, then updates the row.

Async is opt-in per definition (`execution_mode` column). Most reports start sync; flip to async only when a specific report demonstrably needs it. No premature async.

### Output Formats

Three formats supported, declared per definition:

| Format | When | Storage |
|---|---|---|
| `json` | UI rendering | Inline in `result_json` if <256KB; otherwise uploaded to object storage and returned via `file_url` |
| `xlsx` | Finance / Excel export, the common ask | Always uploaded to object storage |
| `csv` | Fallback for systems that can't read XLSX | Always uploaded to object storage |

XLSX is the default exportable format — preserves number formatting, dates, sheet structure, frozen headers. CSV is included only when a definition explicitly opts in (e.g., import-into-other-system case). PDF is **out of scope** for v1 — defer until a real demand surfaces.

A single run may produce multiple formats if requested via `formats=['json','xlsx']`; each lands in `result_json` and/or `file_url`.

### Object Storage

S3-compatible (MinIO in self-hosted deployments; AWS S3 or equivalent in cloud):

- One bucket per environment: `tms-reports-{env}`
- Object key pattern: `{definition_code}/{yyyy}/{mm}/{dd}/{run_id}.{ext}`
- Lifecycle policy: 90-day retention by default; per-bucket override via env config
- Downloads served via short-lived (15-minute) signed URLs; never expose direct bucket access

Object storage configuration lives in env (`REPORTS_BUCKET`, `REPORTS_OBJECT_STORE_ENDPOINT`, credentials). The Reports service uses an `object_store` adapter — the same primitive can sit on top of MinIO, S3, or filesystem in dev.

### Endpoint Shape

```
POST   /api/reports/runs
  body: { code, params, formats? }
  → 200 { run_id, status, file_url?, result_json?, ... }    (sync)
  → 202 { run_id, status: 'pending' }                       (async)

GET    /api/reports/runs/{run_id}
  → { run_id, status, file_url?, result_json?, ... }

GET    /api/reports/runs?
         code=&from=&to=&requested_by=&page=&per_page=
  → paginated list of past runs for browsing / re-download

GET    /api/reports/definitions
  → catalog: [{ code, name, description, params_schema, supported_formats, ... }]
```

All endpoints require `@verify_required`. The run endpoints additionally require the definition's declared `permission_scope` via `@decode_and_verify_permission_jwt`.

### Parameter Validation

Each definition declares `params_schema` (JSON Schema or equivalent). The service:

1. Drops params not in the schema (no error, drop silently — same discipline as ADR-062 dashboard filters)
2. Coerces types (date strings → dates)
3. Validates required fields, raising `MissingFieldsError` or `ValidationError` per [[CLAUDE.md]] exception hierarchy
4. Normalises (date snap to day boundary, sorted keys) before persisting to `params_json`

### Aggregation Discipline

Same rule as [[ADR-062]]: all aggregation pushed to SQL (`GROUP BY`, `SUM`, `COUNT`, `AVG`). No Python loops over full result sets. A report that materialises 50k rows in Python to count them violates this ADR; fail review. Reports reuse module repository methods; if the aggregation shape doesn't exist, add a new repository method, not a bespoke query inside the report code.

### Permissioning

Per-report permission via the existing tree. Definition declares `permission_scope: 'REPORT.{code}.run'`. Examples:

- `REPORT.monthly_operational_cost.run` — finance, accountant
- `REPORT.wo_burdened_pl.run` — finance only (sensitive — exposes overhead allocation)
- `REPORT.revenue_by_customer.run` — sales, finance
- `REPORT.driver_utilisation.run` — ops, fleet manager

Run history (`GET /api/reports/runs`) is scoped: a user sees runs they have permission to view (own runs always; others' runs gated on a meta-permission `REPORT.runs.view_all`).

### No Caching

Runs are not cached. If a user wants today's numbers again, they run it again. Reports are user-initiated and the audit trail expects each request to produce a distinct run record. Deduplication by params is **rejected** — it conflates "fetch existing" with "compute fresh" and breaks the audit semantics.

### Initial Report Catalogue

The Reports module ships with these definitions, grouped by domain. Each has its own concept page under `01-Architecture/Reports/`. The `wo_burdened_pl` page documents the burden-multiplier mechanic in detail and is the load-bearing example of "report-time computation that never persists to source data."

**Cost & P&L**

| Code | Source |
|---|---|
| `monthly_operational_cost` | [[Monthly Operational Cost]] |
| `wo_p_and_l` | [[Integration — Order × Cost Ledger]] |
| `wo_burdened_pl` | [[Integration — Order × Cost Ledger]] + [[Monthly Operational Cost]] |
| `vehicle_pl` | [[Integration — Order × Cost Ledger]] |
| `vehicle_type_pl` | [[Integration — Order × Cost Ledger]] |

**Sales & Customer**

| Code | Source |
|---|---|
| `revenue_by_customer` | [[Integration — Order × Cost Ledger]] + [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] |
| `on_time_delivery` | [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] + [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]] |

**Driver**

| Code | Source |
|---|---|
| `driver_utilisation` | [[ADR-019 — Driver Salary Allocation by Duration Share]] |
| `driver_revenue` | [[ADR-006 — Revenue Lives on Order, Not Work Order]] + [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]] |

**Fleet Operations**

| Code | Source |
|---|---|
| `vehicle_fuel_consumption` | [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] + [[Fuel Log]] |
| `vehicle_distance` | [[ADR-033 — Work Order Date Anchored on driving_started_at]] + odometer logs |

**ESG / Sustainability**

| Code | Source |
|---|---|
| `carbon_footprint` | [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] + `FuelType.greenhouse_emission` |

**Sub-contractor** (added 2026-05-18)

| Code | Source |
|---|---|
| `subcontractor_summary` | [[ADR-029 — Subcontractor Vehicle Assignment]] + [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] (AP side) |
| `subcontractor_performance` | Same + on-time stop logic shared with `on_time_delivery` |

Several of these are ports of equivalent reports from the previous system that proved useful. Reports without a clear domain question or data source (customer satisfaction, *formless* ad-hoc dumps) are intentionally not ported; the dashboards from [[ADR-062]] cover most of those needs.

**Amendment (2026-06-18) — daily vehicle-usage reports are in scope.** The earlier wording lumped "daily-usage dumps" into the de-scoped pile. On porting the legacy 13.1.x family it became clear these are *not* formless dumps — each has a precise domain question and is a structural sibling of `vehicle_distance` / `driver_utilisation`. Three were added:

| Code | Question | Metric |
|---|---|---|
| `vehicle_daily_usage` (13.1.8) | "How many hours did each vehicle work each day vs the hours it was available?" | Σ `work_ended_at − driving_started_at` over the day's COMPLETED WOs ÷ `available_hours` (request param, default 24). Graded ดีมาก/ดี/ปานกลาง/ใช้งานน้อย. |
| `vehicle_daily_usage_weight` (13.1.9) | "How full by weight was each vehicle each day?" | Σ `OrderLocation.weight_kg` over DROP+DONE stops ÷ `Vehicle.max_payload_kg`. |
| `vehicle_daily_usage_volume` (13.1.10) | "How full by volume was each vehicle each day?" | Σ `OrderLocation.volume_m3` over DROP+DONE stops ÷ `Vehicle.max_volume_m3`. |

Row granularity is **(vehicle, day)**, `day = WorkOrder.date`. This diverges from the legacy single-day, (vehicle, driver)-grouped form: v2 takes a from/to window like every other report. A multi-trip day can push the load % above 100% — the `wo_count` column makes that explicit rather than hiding it. Still de-scoped: the formless "dump everything for a day" export, which has no fixed question and belongs in dashboards.

### Out of Scope

- **Scheduled / emailed reports.** Cron-fired runs delivered to email. Real ask, but separate concern from this ADR. Defer until a specific schedule request lands.
- **User-built ad-hoc report builder.** No. Reports stay code-defined. Ad-hoc exploration belongs in dashboards (with their filter controls).
- **Report subscriptions / share links.** Same family as scheduled — defer.
- **PDF rendering.** Real demand expected later for external-facing docs; defer until then. XLSX covers internal finance.
- **Cross-module joins inside a single report.** Allowed where the SQL is honest (e.g., WO + Order + CostEvent for `wo_burdened_pl`). Discouraged where it forces denormalisation — prefer two reports.
- **Multi-version code replay.** Stored XLSX file is the reproducible artefact; we do not keep historical compute code paths alive.

## Consequences

- **Good:** Burdened cost views become a first-class report, never polluting per-WO source data. [[ADR-013]] stays whole.
- **Good:** Every report run is an audit record — finance can trace any number to a `run_id`, params, version, file, and timestamp.
- **Good:** Sync default keeps the module simple; async opens up only when a specific report needs it.
- **Good:** Code-defined definitions stay in PR review; no runtime config drift, no shadow logic.
- **Good:** Object storage is the right home for archival artefacts — cheap, durable, retention policies handled by the bucket, not the app.
- **Good:** Reuses three-layer architecture from [[CLAUDE.md]]; compose-as-service, repo methods do SQL, no new patterns.
- **Tradeoff:** No multi-version replay. If a definition changes logic and the old XLSX is lost, we cannot perfectly reproduce the old number from code alone. Mitigation: 90-day retention on the file; bump `definition_version` discipline catches the change in the audit trail.
- **Tradeoff:** No run caching means duplicate-params runs do duplicate work. Accepted; runs are user-initiated and infrequent relative to dashboard hits.
- **Tradeoff:** Permission tree gains one `REPORT.{code}.run` entry per definition. Manageable at the expected report count (~5-15 over the life of the system).
- **Tradeoff:** Two new tables and a new object-storage dependency. Accepted as proportionate to the audit and export requirements.

## Related

- [[ADR-062 — Per-Module Dashboards with Tiered Cache]] — the other half of analytics; reports were explicitly deferred there
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — the design choice that motivates the burden multiplier needing to be report-side, not per-WO
- [[ADR-005 — Finance vs Operations Cost Views]] — the two-view stance reports must respect
- [[Monthly Operational Cost]] — the overhead bucket that feeds the burden multiplier
- [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] — makes the burden multiplier's source pluggable (computed pot vs declared per-type rate)
- [[Integration — Order × Cost Ledger]] — primary data source for P&L-shape reports
- [[Unplanned Topics and Remaining Decisions]] — this ADR retires the "Reports module" deferral
- [[CLAUDE.md]] — three-layer architecture; reports follow it
