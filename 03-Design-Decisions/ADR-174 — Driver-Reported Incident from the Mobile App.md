# ADR-174 — Driver-Reported Incident from the Mobile App

#decision #module/driver-mgmt #status/proposed

> Let a **driver report their own incident** from the mobile app — with photos — instead of incidents being only operator-entered after the fact ([[ADR-171 — Driver Incident as a Referenceable Event Record]]). The driver files against **themselves** (`driver_id` is taken from the authenticated session, never from the request), optionally against a work order they drove, with 0..N photos stored in MinIO. The incident is a first-class `DriverIncident` marked `source = DRIVER_APP`. It reuses the existing `incident.created` fan-out so a `CHAT.create` operator can open a chat about it (the driver is then auto-added); backend **auto-open** of that chat is a described fast-follow, not v1.

## Status

**Proposed — 2026-12-04.** Not built. Extends [[ADR-171 — Driver Incident as a Referenceable Event Record]] with a driver-facing write path + an incident photo sub-resource. Net-new backend: a current-driver resolver (`g.driver_id`), one self-scoped endpoint, one evidence table, a `source` column; plus the mobile report screen. No change to the operator incident surface.

## Context

[[ADR-171 — Driver Incident as a Referenceable Event Record]] built incidents as **operator-only** records: every endpoint is on the permission-tree `/api/driver_incidents` surface gated by `DRIVER_INCIDENT.*`, `driver_id` arrives in the request body, and there is **no photo capture** and **no driver-facing path**. But the field reality is that the driver is the first witness — a checkpoint hold, a customer dispute, damage — and should be able to file it *then and there, with a photo*, rather than phoning the office to type it up later.

Four things the existing code forces us to confront (all verified against `saas-dev`):

1. **"Auto driver_id" has no plumbing.** The driver JWT already carries a `driver_id` claim (minted in `_mint_driver_session`), but `verify_required` never puts it on `g` — nothing reads it. A self-scoped write needs a current-driver resolver that does not exist yet. **This is the single biggest net-new piece.**
2. **Drivers authenticate as normal users** with a role + permission tree and call `/api/*` (POD/checkin already do). They will **not** hold `DRIVER_INCIDENT.create` (an operator permission), so the new path cannot sit behind that gate.
3. **Photos** have a house pattern — MinIO `storage_service` (store `object_key`, serve via 1h presigned URL) + a per-entity child table (`t_wos_evidence`). The stop-evidence *service* can't be reused directly: it's bound to a work-order stop and gated behind an ADR-060 check-in.
4. **A driver can't open a chat.** `create_chat_room` hard-requires `CHAT.create` on the caller *and* a head who also holds it; a driver has neither. So "reporting an incident opens a chat" cannot be a direct driver call.

## Decision

**Add a self-scoped `POST /api/driver/incidents` (driver files against themselves), an incident photo sub-resource backed by MinIO, and a `source` marker. Reuse ADR-171's record, codegen, and `incident.created` notification unchanged.**

```mermaid
sequenceDiagram
    participant D as Driver app
    participant API as TMS /api/driver/*
    participant S3 as MinIO
    participant N as Notification backbone (ADR-091)
    participant OP as CHAT.create operators
    D->>API: POST /api/driver/incidents {incident_type, occurred_at, work_order_id?, description?}
    Note over API: driver_id = g.driver_id (from token, NOT body)
    API-->>D: 201 {driver_incident_id, incident_code INC-…}
    loop each photo
      D->>API: POST /api/driver/incidents/<id>/evidence (multipart file)
      API->>S3: upload → object_key
    end
    API->>N: incident.created (same txn as the row)
    N->>OP: role-scoped notify (CHAT.create)
    OP->>API: (later) open chat room on the incident → driver auto-added (auto_driver)
```

### 1. Current-driver plumbing (the enabling change)

Set **`g.driver_id = decoded.get("driver_id")`** in `verify_required` (the claim is already in every token; this only surfaces it). A small helper `require_current_driver()` raises 401 when `g.driver_id` is absent (an operator token has no driver). This is additive and touches no existing handler.

### 2. The endpoint — self-scoped, not the operator perm

`POST /api/driver/incidents`, `@verify_required` + `require_current_driver()` (**not** `DRIVER_INCIDENT.create`).
- `driver_id` is **always `g.driver_id`** — the body cannot set it (a driver reports only their own incident).
- Body: `incident_type` (free text, required), `occurred_at` (ISO, required; client wall-clock honored for offline, per the `serviced_at` precedent in commit 60bea94), `work_order_id?` (must be a WO this driver was assigned to — the existing `DRIVER_INCIDENT_WO_DRIVER_MISMATCH` rule), `description?`.
- Delegates to a thin wrapper over ADR-171's `create_driver_incident` so codegen (`INC-YYYYMM-XXXX`), group-scoping, the `incident.created` emit, and validation are **shared, not forked**.
- A matching **`GET /api/driver/incidents`** (and `/driver/warnings`) returns only the caller's own rows (`WHERE driver_id = g.driver_id`), so the driver can see what they filed and what ops filed about them. Read-only; no driver write to warnings.

### 3. Incident photos — new child table, MinIO

New `t_driver_incident_evidence` (mirrors `t_wos_evidence`, which omits `AuditMixin` and carries its own uploader fields):

| Column | Type | Notes |
|---|---|---|
| `incident_evidence_id` | int PK | |
| `driver_incident_id` | int NOT NULL | FK `t_driver_incident`, **`ondelete=CASCADE`** (photo meaningless without its incident) |
| `object_key` | `VARCHAR(500)` NOT NULL | MinIO key, pattern `evidence/incident/{incident_id}/{safe}_{uuid}.{ext}` |
| `file_name` | `VARCHAR(255)` | |
| `content_type` | `VARCHAR(100)` | jpeg/png/webp (image-only for incidents) |
| `captured_at` | `DATETIME` NULL | device clock, display-only |
| `uploaded_at` / `uploaded_by` | server / `VARCHAR(100)` | authoritative |

`BaseModel` + `GroupScopedMixin` (`group_id` auto-filled). `POST /api/driver/incidents/<id>/evidence` — multipart, field **`file`**, reusing `storage_service.upload_image` + presigned-URL-on-read. A new slim service (NOT `stop_evidence_service` — no check-in gate, not stop-bound). Ownership check: the incident must be the caller's own.

### 4. `source` marker — first-class, but attributable

Add `DriverIncident.source` `Enum(IncidentSource = {OPERATOR, DRIVER_APP})`, nullable, defaulting to `OPERATOR` for existing rows; driver path sets `DRIVER_APP`. The incident stays **first-class and stateless** (no review/approval gate — consistent with ADR-171) but ops can filter/flag driver-sourced ones. `created_by` is already the driver's username via `AuditMixin`, a usable audit trail.

### 5. Chat linkage — notification-first in v1

A driver-reported incident fires `incident.created` exactly like today → the backbone notifies every `CHAT.create` holder ([[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]], role-scoped on `CHAT.create`). An operator opens the room via the normal flow ([[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]]); the incident's driver is **auto-added** as `auto_driver` once it opens, provided their `m_user` link is active (it is, or they couldn't have logged in). **No new backend chat work for v1.**

**Fast-follow (NOT v1): backend auto-open.** To make "report → a thread exists immediately," the backend would call a *system* room-create that bypasses `_require_chat_permission` and names a **configured default head** (a dispatcher/manager per group — a room must have a head who can close it). That needs: a `system_create_chat_room(...)` path + a per-group "default incident-chat head" setting. Deferred because the head-bootstrapping policy is a real decision and the notification path already connects driver↔ops without it.

### Offline (mobile)

Mirror the delivery/ส่งงาน offline queue: an incident report queues with its client `occurred_at` and locally-saved photo paths; on reconnect, replay creates the incident then uploads each photo (evidence POST is not idempotent — checkpoint after the create, like the DELIVER replay's `evidence_uploaded`). Offline is **phase-2 polish**; the first cut can require connectivity to file.

## Alternatives Considered

- **Reuse `/api/driver_incidents` with the driver's token + `driver_id` in body.** Rejected — a driver would need `DRIVER_INCIDENT.create` (operator perm) and could file against *any* driver_id. Self-scoping is the whole point.
- **Resolve current driver via `g.username → User.driver_id`** instead of a `g.driver_id` claim. Both work; the claim is already present and one line to surface, vs. a per-request DB lookup. Chose the claim; the username lookup stays the fallback pattern (as chat/notifications use).
- **Single `photo_object_key` column on the incident** (like `Driver.photo_object_key`). Rejected — incidents want 0..N photos; a child table is the `t_wos_evidence` precedent for that.
- **JSON attachment array on the incident row** (like driver-advance slips). Viable and lighter, but a child table gives per-photo FKs, indexing, and cascade — preferred for evidence that may be audited.
- **Auto-open the chat in v1.** Deferred, not rejected — see §5 fast-follow; blocked only on the default-head policy.
- **Add a review/approval state for driver-reported incidents.** Rejected for v1 — ADR-171 is deliberately stateless; the `source` marker lets ops triage without a lifecycle. Revisit if spam/accuracy proves a problem.

## Consequences

- **Good:** the first witness files the incident at the scene, with photos; ops get it in real time via the existing notification.
- **Good:** maximal reuse — same record, codegen, validation, notification, and group-scoping as ADR-171; the only genuinely new primitives are `g.driver_id`, the evidence table, and `source`.
- **Good:** `g.driver_id` is a reusable building block — a driver-facing `GET` of their own incidents/warnings (and future self-scoped endpoints) falls out of it.
- **Tradeoff — a new auth primitive.** Surfacing `g.driver_id` is small but must be covered by tests (operator tokens must resolve `None`, not a stray driver).
- **Tradeoff — chat isn't instant in v1.** The driver sees a chat only after an operator opens it; acceptable given the notification immediacy, and upgradable via the fast-follow.
- **Tradeoff — a second evidence table.** Diverges slightly from `t_wos_evidence` rather than unifying; a generic evidence table was out of scope here (and no house precedent exists for one).

## Open points needing your sign-off

1. **Chat in v1 = notification-first (recommended), or do you want backend auto-open now** (requires choosing how the default incident-chat head is configured per group)?
2. **`source` marker only (recommended), or a review/approval step** for driver-reported incidents?
3. **Offline create in v1, or phase-2** (connectivity-required first cut)?

## Related

- [[ADR-171 — Driver Incident as a Referenceable Event Record]] — the record this extends; shared create/codegen/notification
- [[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]] — the chat the incident can be discussed in; auto_driver membership
- [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]] — `incident.created` fan-out to CHAT.create holders
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — the mobile surface this adds to
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] — new `DRIVER_INCIDENT_*` codes for the driver path
- [[Driver Management — Overview]]
