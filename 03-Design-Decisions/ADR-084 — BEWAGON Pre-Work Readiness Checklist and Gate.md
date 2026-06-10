# ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate

#decision #module/work-order #module/vehicle #module/driver #status/active

## Status

Accepted. Introduces [[BEWAGON]] — a pre-work driver-and-vehicle readiness checklist with photo proof, and an optional gate on Work Order start.

**Amended 2026-06-05 (SAAS tenant-scope):** all four BEWAGON tables carry `group_id` (`GroupScopedMixin`, FK `t_group`) — templates/submissions/responses are per-tenant, auto-filtered. Template uniqueness is `(group_id, vehicle_type_id)`. Enforcement is per-tenant via the split `m_system_setting` catalog (`default_value`) + `t_tenant_setting`. The create migration (`b4e7a1c9d2f8`) was re-parented onto the SAAS tenant infrastructure head so `t_group` and the setting split exist before it runs.

**Amended 2026-06-05 (standalone-first):** a BEWAGON is anchored on a **vehicle** (driver optional) and `work_order_id` is **nullable** — a check can be recorded any time, even with no job. The enforcement gate is unchanged: it only matches a submission carrying that `work_order_id`, so a standalone check never satisfies it (to satisfy the gate you run the check from the Work Order, which stamps its id). Standalone checks are not linkable to a WO after the fact. Builds on the gate pattern from [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]], the soft-block precedent in [[ADR-026 — Vehicle Type License Requirement and Driver Filter]], the evidence/photo pattern behind [[Work Order Stop]] evidence, and the driver mobile flow in [[ADR-076 — Driver Mobile App Flow on TMS v2]].

## Context

There is no record in the system that a driver and vehicle were checked for readiness before a trip. Operators want a configurable pre-trip inspection that, depending on the customer/operation, is either an optional best-effort log or a hard requirement before any work begins.

Two distinct modes are required from one feature:

1. **Optional** — a driver or operator submits a readiness check whenever they choose. It is logged for the record but gates nothing. This is the default so the feature can be rolled out without disrupting existing operations.
2. **Required** — every Work Order must have its own submitted readiness check before it can transition `PLANNED → IN_PROGRESS` (the point `driving_started_at` is set in `work_order_service.start_work_order`).

Constraints and decisions that shaped this ADR:

- **Per-vehicle-type checklists.** A 4-wheel and an 18-wheel need different checks. The checklist must be configurable per [[Vehicle Type]], mirroring the [[PM Item]] catalog. This also gives a natural enforcement boundary: a vehicle type with no template is never gated.
- **Soft-block, not hard-block.** A failed item must not strand a driver in the field. Following the license soft-block ([[ADR-026]]) and checkin override ([[ADR-060]]), a failed check requires a permission-gated dispatcher override-with-reason to proceed — it does not silently pass and does not permanently block.
- **Mobile-first, operator-capable.** The driver submits from the mobile app ([[ADR-076]]) with photo capture; operators can also submit and override from web.
- **Per-work-order binding.** Each WO requires its own check. (A per-day validity window was considered and rejected for V1 — per-WO is simpler to reason about and audit, and matches the existing per-stop checkin granularity.)
- **Immutability.** Like the odometer ledger ([[ADR-079]]) and stop checkin ([[ADR-060]]), submissions and their per-item responses are append-only and snapshot the template/item text at submit time, so later template edits never rewrite what a driver attested to.

## Decision

### 1. Checklist templates per vehicle type

Two catalog tables, mirroring [[PM Item]] / [[PM Item Vehicle Type]] but with the template bound directly to one vehicle type (a template is a single ordered list used as a unit).

New table `m_bewagon_template` — one active template per vehicle type:

| Column | Type | Notes |
|---|---|---|
| `bewagon_template_id` | INT PK | |
| `vehicle_type_id` | FK → `m_vehicle_type` (CASCADE) | `UniqueConstraint(vehicle_type_id)` |
| `name` | VARCHAR(200) | |
| `is_active` | BOOL default true | soft-disable |
| `notes` | TEXT? | |

New table `m_bewagon_template_item`:

| Column | Type | Notes |
|---|---|---|
| `bewagon_template_item_id` | INT PK | |
| `bewagon_template_id` | FK → `m_bewagon_template` (CASCADE) | |
| `sequence` | INT | display order |
| `item_text` | VARCHAR(500) | the question |
| `response_type` | ENUM | `pass_fail`, `numeric`, `text`, `photo` |
| `photo_required` | BOOL default false | |
| `target` | ENUM | `driver`, `vehicle` — which subject this item checks |
| `numeric_min` / `numeric_max` | DECIMAL(12,2)? | NUMERIC only; out of range ⇒ item failed |
| `is_active` | BOOL default true | |
| `notes` | TEXT? | |

### 2. The submission (append-only event)

New table `t_bewagon_submission` — the check event, mirroring `WorkOrderStopCheckin`. Multiple rows allowed per WO; the latest terminal row gates start.

| Column | Type | Notes |
|---|---|---|
| `bewagon_submission_id` | INT PK | |
| `work_order_id` | FK → `m_work_order` (CASCADE), **nullable** | null = standalone check; set = WO-bound (can satisfy the gate) |
| `vehicle_id` | FK → `m_vehicle` (SET NULL)? | vehicle attested (default active tractor) |
| `driver_id` | FK → `m_driver` (SET NULL)? | submitting driver |
| `bewagon_template_id` | FK → `m_bewagon_template` (SET NULL)? | source template |
| `template_name_snapshot` | VARCHAR(200)? | frozen at submit |
| `result` | ENUM | `passed`, `failed`, `overridden` |
| `submitted_at` | DATETIME | Bangkok time |
| `submitted_by` | VARCHAR(100)? | `g.username` |
| `override_by` / `override_at` / `override_reason` | VARCHAR / DATETIME / TEXT | dispatcher override path |

New table `t_bewagon_response` — one row per answered item:

| Column | Type | Notes |
|---|---|---|
| `bewagon_response_id` | INT PK | |
| `bewagon_submission_id` | FK → `t_bewagon_submission` (CASCADE) | |
| `bewagon_template_item_id` | FK → `m_bewagon_template_item` (SET NULL)? | source item |
| `item_text_snapshot` | VARCHAR(500) | frozen question |
| `response_type` | ENUM | frozen |
| `item_result` | ENUM | `passed`, `failed`, `na` |
| `value_bool` / `value_numeric` / `value_text` | BOOL? / DECIMAL(12,2)? / TEXT? | |
| `photo_object_key` / `photo_content_type` | VARCHAR(500)? / VARCHAR(100)? | MinIO key (one photo per item) |
| `note` | TEXT? | |

Overall `result` is derived server-side: `failed` if any item is `failed`, else `passed`. NUMERIC pass/fail is derived server-side from `numeric_min`/`numeric_max`, not trusted from the client.

### 3. The gate

New `SystemSetting` key `bewagon.enforcement_enabled` (BOOL, default `false`) — the org master switch.

`bewagon_service.assert_gate(work_order_id)`, called inside `work_order_service.start_work_order` after the tractor/main-driver checks and before `driving_started_at` is set:

```
if not setting_bool('bewagon.enforcement_enabled'):
    return                                  # optional mode → no-op
type_ids = distinct vehicle_type_ids of the WO's active vehicles
required = type_ids that have an active template
if not required:                            # no template → nothing to gate
    return
latest = latest submission for this work_order_id
if latest is None:
    raise ValidationError("BEWAGON required before starting this work order")
if latest.result == FAILED:                 # a failed check cannot self-satisfy
    raise DisabledAction("BEWAGON has failed items; dispatcher override required")
return                                      # PASSED or OVERRIDDEN → gate satisfied
```

Override path: `POST /api/work_orders/<id>/bewagon/override` (permission `BEWAGON.edit`) writes a new append-only `overridden` row carrying `override_by` / `override_reason`, which then satisfies the gate. Submit is `BEWAGON.create` (driver + operator); the two are deliberately distinct so drivers cannot self-override.

Enforcement is only effective where an admin has actually built a template for the WO's vehicle type — the master switch alone does nothing until templates exist.

### 4. Photos

Photos reuse the MinIO + presigned-URL pattern used for stop evidence (`storage_service.upload_image` / `get_presigned_url`, 55-min Redis-cached URL). Submission is **JSON for the structured answers + separate per-item multipart photo uploads** (`POST /api/bewagon_submissions/<id>/responses/<response_id>/photo`), not one multipart blob — the mobile app can submit gate-evaluable answers immediately and upload photos as they finish. `photo_required` is enforced at gate time, not at submit, so a flaky connection cannot block the answer payload.

## Consequences

**Positive**
- One feature serves both the optional-log and hard-gate operations via a single org toggle.
- Per-vehicle-type templates and the no-template no-op make rollout incremental and safe.
- Append-only + snapshot gives a defensible audit trail of exactly what was attested, by whom, with photos.
- Reuses three proven patterns (PM catalog, checkin gate/override, evidence photos) — little novel surface area.

**Negative / Costs**
- Adds a gate to the WO start path; a misconfigured template + enabled toggle can block starts until an override. Mitigated by the no-template no-op and the override path.
- More tables and a new permission surface to seed and maintain.
- Mobile must learn the two-step submit (answers, then photos).

## Known limitations / Out of scope

- **Per-day / per-shift validity window** — rejected for V1; each WO needs its own check.
- **Template versioning** — one active template per vehicle type; submission snapshots protect history, so explicit versioning is deferred.
- **Subcontract WOs** (plate-only, no managed [[Vehicle]] / vehicle type per [[ADR-029]]) — out of scope; the gate no-ops for them.
- **Cost** — a readiness check emits no [[Cost Event]] in V1.

## Operational module (read surfaces)

Additive to the design above (no change to the gate or data model): three read-only endpoints back a standalone BEWAGON operational module (worklist, audit log, dashboard) under the WORK menu, all gated on `BEWAGON.view`:

- `GET /api/bewagon_submissions` — cross-job audit list, paginated, filters: `result`, `date_from`/`date_to` (on `submitted_at`), `work_order_id`, `vehicle_id`, `driver_id`, `search` (WO code / template name). Rows enriched with WO code, plate, driver name.
- `GET /api/bewagon/worklist` — work orders (default `planned`+`in_progress`) with `bewagon_status` = latest submission result or `none`, plus tractor plate / main driver. Latest-per-WO resolved in one bulk query (no N+1).
- `GET /api/bewagon/dashboard` — aggregate KPIs + visualizer series (result distribution, daily trend, top failing items, pass-rate by vehicle type) over `submitted_at`; mirrors the `work_order_dashboard_service` normalize/tiered-cache/dict pattern.

## Related

- [[BEWAGON]] — domain concept
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — gate + override pattern
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]] — soft-block precedent
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — driver submit surface
- [[ADR-079 — Odometer Reading Ledger]] — append-only immutability precedent
- [[PM Item]] / [[PM Item Vehicle Type]] — per-vehicle-type catalog pattern
- [[Work Order — Overview]] — start-flow gate
- [[Vehicle Type]] · [[Driver]] · [[Vehicle]]
