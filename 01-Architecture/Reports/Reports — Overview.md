# Reports

#module/reports #status/active

> Parameterised, exportable, audit-trailed analytics. The complement to [[Per-Module Dashboards|in-app dashboards]] — where dashboards answer "what's happening right now," reports answer "what happened across this window, in a form I can hand to finance, the auditor, or the regulator."

## Context

[[ADR-062 — Per-Module Dashboards with Tiered Cache]] drew the line between two analytics shapes and scoped only dashboards. Reports were deferred. [[ADR-069 — Reports Module]] picks them up.

Reports differ from dashboards on every axis:

| Axis | Dashboard | Report |
|---|---|---|
| Trigger | Open module page | Explicit "run report" action |
| Freshness | TTL'd (5 min default) | Frozen at moment of run |
| Parameters | Light filters (date, vehicle id) | Full param set declared per report |
| Output | JSON for in-browser charts | JSON + XLSX (CSV/PDF optional) |
| History | None — always current | Every run archived |
| Reproducibility | Not a requirement | Core requirement (audit) |
| Storage | Redis cache + transactional tables | Object storage (MinIO/S3) for files + `t_report_run` for audit |

Reports also carry a different liability profile. A wrong KPI on a dashboard is noisy; a wrong number on a financial report that left the building is a problem. The module is designed around that liability — every run is recorded, every definition is versioned, every file is archived.

## How It Works

The system has three layers.

### Layer 1 — Definitions (Registry)

`m_report_definition` is the catalogue. One row per available report, seeded by migration when the report ships in code. Operators do not create rows here — definitions are code, not config.

Each definition declares:

- **Code** (`monthly_operational_cost`, `wo_burdened_pl`, …) — stable identifier
- **Params schema** — declared param names, types, required/optional, validators
- **Supported formats** — subset of `{json, xlsx, csv}`
- **Execution mode** — `sync` or `async`
- **Permission scope** — `REPORT.{code}.run` in the permission tree
- **Definition version** — bumped when compute/render logic changes

### Layer 2 — Runs (Audit Log)

Every report execution is a row in `t_report_run`. The row exists from the moment of request, before any computation, and is updated as the run progresses.

Lifecycle:

```
                ┌──────────────────────────────────────┐
   request ───→ │ INSERT row, status='pending'         │
                │ snapshot definition_version          │
                │ snapshot normalised params           │
                └─────────────────┬────────────────────┘
                                  │
                ┌─────────────────▼────────────────────┐
                │ compose(params) → rows  (SQL agg)    │
                │ status='running'                     │
                └─────────────────┬────────────────────┘
                                  │
                ┌─────────────────▼────────────────────┐
                │ render(rows, format) → bytes         │
                │ upload to object storage             │
                │ UPDATE row, status='completed'       │
                │ set file_url, row_count, runtime_ms  │
                └──────────────────────────────────────┘
```

On failure, the row is updated to `status='failed'` with `error_message` populated. Failed runs are kept — the audit trail wants the attempt recorded, not erased.

### Layer 3 — Object Storage

Rendered files (XLSX, CSV, large JSON) live in S3-compatible object storage (MinIO in self-hosted; AWS S3 or equivalent in cloud).

```
bucket: tms-reports-{env}
key:    {definition_code}/{yyyy}/{mm}/{dd}/{run_id}.{ext}
```

Retention policy at the bucket level — 90 days by default, configurable per environment. Downloads served via short-lived (15-minute) signed URLs; direct bucket access is never exposed to clients.

Small JSON results (<256KB) are stored inline in `t_report_run.result_json` to avoid the object storage round trip — these are typically charts or summary numbers the frontend renders directly.

## Code Layout

Per [[CLAUDE.md]] three-layer architecture:

```
app/reports/{code}/                    -- one folder per report definition
  ├── __init__.py                      -- VERSION, params_schema, permission_scope
  ├── compose.py                       -- compose(params) -> rows
  └── render.py                        -- render(rows, format) -> bytes | dict

app/services/report_service.py         -- orchestrates lifecycle (insert run,
                                          dispatch sync/async, update status)
app/services/object_store_service.py   -- thin adapter over MinIO/S3
app/repositories/report_repository.py  -- t_report_run CRUD; pagination
app/controllers/report_controller.py   -- HTTP endpoints
app/jobs/report_runner.py              -- async worker entry point
```

The `compose` function does the SQL aggregation by calling repository methods on the relevant module (e.g., `wo_burdened_pl/compose.py` calls `work_order_repository` and `cost_event_repository`). It does not invent new query primitives — same discipline as [[ADR-062]] dashboard services.

## Execution Modes

**Sync** is the default. Suitable for reports that complete in under ~2 seconds with under ~10k output rows.

```
POST /api/reports/runs
  { code: 'monthly_operational_cost', params: {month: '2026-04'}, formats: ['json','xlsx'] }

→ 200 OK
  { run_id, status: 'completed', file_url, result_json, ... }
```

**Async** is opt-in per definition. The request returns immediately with a run_id; the client polls until the run completes.

```
POST /api/reports/runs
  { code: 'annual_cost_audit', params: {year: 2025}, formats: ['xlsx'] }

→ 202 Accepted
  { run_id, status: 'pending' }

GET /api/reports/runs/{run_id}
→ { run_id, status: 'running' }
…
→ { run_id, status: 'completed', file_url }
```

No report starts async. A report is flipped to async only when measurement shows the sync path is too slow for an operator-acceptable wait. Premature async is rejected.

## Initial Report Catalogue

The first PR ships these definitions. Each gets its own page under this folder.

### Cost & P&L

| Code | What it answers | Permission |
|---|---|---|
| [[Report — Monthly Operational Cost]] | "What overhead did we bear this month, broken down by office salaries, facility fixed, and one-off events?" | `REPORT.monthly_operational_cost.run` |
| [[Report — WO P&L]] | "Per-WO direct P&L (revenue − direct cost), no burden." | `REPORT.wo_p_and_l.run` |
| [[Report — WO Burdened P&L]] | "What does each WO cost if we layer overhead on top of direct cost via a transparent burden multiplier?" | `REPORT.wo_burdened_pl.run` |
| [[Report — Vehicle P&L]] | "Is this specific truck earning its keep across a period?" | `REPORT.vehicle_pl.run` |
| [[Report — Vehicle Type P&L]] | "Is this class of vehicle profitable in aggregate?" | `REPORT.vehicle_type_pl.run` |

### Sales & Customer

| Code | What it answers | Permission |
|---|---|---|
| [[Report — Revenue by Customer]] | "Revenue, order count, AR aging per customer over a window." | `REPORT.revenue_by_customer.run` |
| [[Report — On-Time Delivery]] | "What's our on-time rate per customer / route / vehicle / driver?" | `REPORT.on_time_delivery.run` |

### Driver

| Code | What it answers | Permission |
|---|---|---|
| [[Report — Driver Utilisation]] | "Hours allocated to WOs vs idle, per driver per month." | `REPORT.driver_utilisation.run` |
| [[Report — Driver Revenue]] | "Revenue contribution per driver — earning lens to pair with utilisation." | `REPORT.driver_revenue.run` |

### Fleet Operations

| Code | What it answers | Permission |
|---|---|---|
| [[Report — Vehicle Fuel Consumption]] | "Litres burned, km/L, baht/km per vehicle — fuel efficiency lens." | `REPORT.vehicle_fuel_consumption.run` |
| [[Report — Vehicle Distance]] | "Distance per vehicle per period — maintenance / tire / payroll input." | `REPORT.vehicle_distance.run` |
| `vehicle_daily_usage` | "Hours worked per vehicle per day vs available hours — time-utilisation, graded (legacy 13.1.8)." | `REPORT.vehicle_daily_usage.run` |
| `vehicle_daily_usage_weight` | "Delivered kg per vehicle per day vs max_payload_kg — load-utilisation by weight (legacy 13.1.9)." | `REPORT.vehicle_daily_usage_weight.run` |
| `vehicle_daily_usage_volume` | "Delivered m³ per vehicle per day vs max_volume_m3 — load-utilisation by volume (legacy 13.1.10)." | `REPORT.vehicle_daily_usage_volume.run` |

### ESG / Sustainability

| Code | What it answers | Permission |
|---|---|---|
| [[Report — Carbon Footprint]] | "CO2 emissions per vehicle / transport / customer — external ESG disclosure." | `REPORT.carbon_footprint.run` |

The `wo_burdened_pl` definition is the load-bearing example — it documents the burden-multiplier mechanic and is referenced from [[Monthly Operational Cost]] as the place users can see overhead "applied" to per-WO economics without that allocation ever touching `work_order.cost`.

## Why a Separate Module From Dashboards

Three forces keep this on its own footing:

1. **Audit liability.** A dashboard miss is a usability bug; a report miss is a finance or regulatory incident. The data model and lifecycle reflect that — every run recorded, every definition versioned, every file archived.
2. **Different cache shape.** Dashboards depend on tight cache-key normalisation and aggressive TTL. Report caching is mostly pointless — runs are user-initiated, infrequent, and the audit trail wants distinct rows per request anyway. Sharing cache infrastructure would be a mismatch.
3. **Different ownership boundary.** A new dashboard is one module's concern. A new report frequently spans modules (a P&L touches Order, Work Order, Cost Ledger). Centralising the orchestration here keeps the cross-module reach contained.

## What Stays Out

Documented in [[ADR-069]] but worth repeating:

- **Scheduled / emailed reports** — defer until a real schedule request lands
- **Subscriptions / share links** — same
- **PDF rendering** — XLSX covers internal finance; defer PDF for external-facing later
- **User-built ad-hoc report builder** — reports stay code-defined; exploration lives in dashboards
- **Multi-version code replay** — stored XLSX is the reproducible artefact; we do not keep historical compute paths alive

## Related

- [[ADR-069 — Reports Module]] — the deciding ADR
- [[ADR-062 — Per-Module Dashboards with Tiered Cache]] — the complement
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — why burden multiplier must live on the report side
- [[ADR-005 — Finance vs Operations Cost Views]] — the two-view discipline reports respect
- [[Monthly Operational Cost]] — overhead data source
- [[Integration — Order × Cost Ledger]] — primary source for P&L-shape reports
- [[CLAUDE.md]] — three-layer architecture; reports follow it
