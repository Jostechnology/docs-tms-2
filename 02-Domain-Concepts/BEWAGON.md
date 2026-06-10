# BEWAGON

#concept #module/work-order #module/vehicle #module/driver #status/active

> A readiness check of a vehicle (driver optional) — a per-[[Vehicle Type]] checklist with photo proof. **Standalone-first**: can be done any time (`work_order_id` nullable), even with no job. Optionally tied to a [[Work Order]]; when the org setting is on, a WO can't start until a BEWAGON carrying its `work_order_id` exists. See [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate]].

Two ways to create one, both on the **same full-page form** (`/bewagon/new`, checklist grouped into collapsible category sections): **standalone** (BEWAGON module → "ทำ BEWAGON" → pick a vehicle, optional driver; `POST /api/bewagon_submissions`), or **WO-bound** (Work Order detail → "ทำ BEWAGON" opens `/bewagon/new?work_order_id=…`; stamps `work_order_id` and can satisfy the start gate). Standalone checks are not linkable to a WO afterwards.

## Definition

BEWAGON is a point-in-time attestation that a driver and vehicle were checked and ready before a trip. It has two modes, switched by the org-level [[System Setting]] `bewagon.enforcement_enabled`:

- **Optional** (default) — submitted whenever; logged, gates nothing.
- **Required** — every Work Order must have its own submitted BEWAGON before transitioning `PLANNED → IN_PROGRESS`.

The checklist is configured per [[Vehicle Type]] (a template of items). A submission answers those items, derives an overall result, and can carry one photo per item. Submissions are append-only and snapshot the template/item text at submit time.

## Tenancy (SAAS)

All four BEWAGON tables are tenant-scoped (`GroupScopedMixin` → `group_id` FK `t_group`): each tenant has its own templates, submissions, and responses, auto-filtered by `group_id` on read and auto-filled on write. One template per vehicle type **per tenant** (`uq_bewagon_template_vt = (group_id, vehicle_type_id)`). The enforcement setting is per-tenant — `bewagon.enforcement_enabled` is an `m_system_setting` catalog row (`default_value='false'`); each tenant's value lives in `t_tenant_setting` (materialized at provisioning; the gate fails open until a tenant has a value).

## Tables

| Table | Role |
|---|---|
| `m_bewagon_template` | One active template per vehicle type (mirrors [[PM Item]]). |
| `m_bewagon_template_item` | Ordered items: `item_text`, `category` (display grouping, e.g. คนขับ/ยาง), `response_type` (pass_fail / numeric / text / photo), `photo_required`, `target` (driver / vehicle), optional `numeric_min`/`numeric_max`. |
| `t_bewagon_submission` | The check event, bound to a Work Order. `result` ∈ passed / failed / overridden, plus `override_by`/`override_reason`. |
| `t_bewagon_response` | Per-item answer with `item_result` (passed / failed / na), the typed value, optional photo, and snapshotted question text. |

## Lifecycle

```
driver/operator submits answers (JSON)
   → responses created, overall result derived server-side
   → if any item failed  → result = failed
   → else                → result = passed
photos uploaded per item (multipart, after)
WO start (enforcement on):
   no submission        → blocked (ValidationError)
   result = failed      → blocked until dispatcher override
   dispatcher override  → new append-only result = overridden row → start allowed
   result = passed / overridden → start allowed
```

## Gate semantics

- **Per-work-order**: the gate keys on `work_order_id` — one passing or overridden submission satisfies that WO.
- **No template ⇒ no gate**: enforcement only bites where an admin built an active template for the WO's vehicle type.
- **Soft-block**: a failed item never silently passes and never permanently blocks — a permission-gated (`BEWAGON.edit`) dispatcher override with reason proceeds. Mirrors [[ADR-026]] license soft-block and [[ADR-060]] checkin override.
- **Subcontract WOs** (no managed [[Vehicle]] / vehicle type, [[ADR-029]]) are out of scope — the gate no-ops.

## Permissions

- `BEWAGON_TEMPLATE` (under SETTING) — admin builds templates/items.
- `BEWAGON` (under WORK) — `create` submits (driver mobile + operator web), `edit` overrides, `view` reads. Driver tokens carry `view`/`create` only, never `edit`.

## Starter presets

To make a template usable immediately, three canned checklists (code, not DB — `app/services/bewagon_presets.py`) can be cloned into a vehicle-type template at create time via `preset_key` on `POST /api/bewagon_templates` (`GET /api/bewagon_presets` lists them, gated `BEWAGON_TEMPLATE.view`):

- **หัวลาก / รถบรรทุก — ตรวจเต็มรูปแบบ** (~50 items): driver, documents, readiness, lights, body, tyres, accessories.
- **หางพ่วง / เทรลเลอร์**: trailer brakes, container lock, landing legs, lights, tyres.
- **ตู้คอนเทนเนอร์ / ห้องเย็น**: cleanliness, leak, floor, door, cooling.

Content is ported from the legacy flat `m_bewagon` checklist (CAT 1-6) but upgraded to the richer item model: alcohol level is a numeric item (`numeric_min=numeric_max=0`), tyre tread depth numeric (`numeric_min=1.6`) — both pass/fail derived server-side — and a few items (odometer photo, tyre condition) are `photo_required`.

## Operational module

Besides the per-Work-Order check (embedded in the WO detail) and the per-vehicle-type template builder (under SETTING), BEWAGON has a standalone operational module under the WORK menu, all gated on `BEWAGON.view`:

- **Worklist** — jobs with their readiness status (`none` / `passed` / `failed` / `overridden`) so dispatchers see which jobs still need a check or override.
- **Audit log** — every submitted check across all jobs, filterable by result / date / vehicle / driver → submission detail.
- **Dashboard** — KPIs (total checks, pass rate, failed, overridden, jobs-checked %) + visualizers (result distribution, daily trend, top failing items, pass-rate by vehicle type).

Backed by `GET /api/bewagon_submissions`, `GET /api/bewagon/worklist`, `GET /api/bewagon/dashboard`. See [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate]] § Operational module.

## Related

- [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate]]
- [[Work Order]] · [[Work Order — Overview]]
- [[Vehicle Type]] · [[Vehicle]] · [[Driver]]
- [[PM Item]] / [[PM Item Vehicle Type]] — catalog pattern mirrored
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — gate/override pattern
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — submit surface
- [[System Setting]] — `bewagon.enforcement_enabled`
