# ADR-171 — Driver Incident as a Referenceable Event Record

#decision #module/driver-mgmt #status/active

> A **DriverIncident** is a dated, free-text record of something that happened involving a driver — a customer complaint, a checkpoint hold, a near-miss — written up **after the fact** by an operator. It is a **stateless document**: no workflow, no resolution lifecycle. Its job is to be a stable, coded fact (`INC-YYYYMM-XXXX`) that **other documents reference** — a [[ADR-172 — Driver Warning Letter (Severity-Graded, Incident-Linked)]] issued because of it, a [[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]] opened to discuss it, a driver pay adjustment ([[ADR-148 — Head-Authored Driver Pay Adjustments]]) deducted for it. Creating one fans out a notification ([[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]]) so the right people can act.

## Status

**Active — documented retroactively 2026-12-03.** Built and shipping on `saas-dev`. Tables and code already exist; this ADR captures the as-built design that had no decision record. Migrations: `a156driverincident` (table + `INC-YYYYMM-XXXX` gen-number seed), `a159incidenttext` (`incident_type` enum → free `VARCHAR(255)`), `a158payadjlinks` (pay-adjustment back-links).

## Context

Operations needed a place to **record things that happen to a driver** so they can be referenced later — by a disciplinary warning, by payroll (a deduction), or just as history on the driver's performance report. The key realisation: an incident is **not a workflow item**. Nobody "resolves" an incident; it is a fact that occurred at a point in time. What it needs is:

- to be **recorded after the fact** (the event already happened; this is data entry, not a live capture),
- a **stable human code** so other documents and conversations can cite it,
- **references in both directions** — tied optionally to the work order it happened on, and citable by warnings / chat / pay adjustments,
- to **survive** even if the originating work order is later deleted.

It deliberately does **not** need a status machine, an assignee, or a close step — those belong to the documents that *act on* an incident (a warning is the action; a chat is the discussion), not to the record of the event itself.

## Decision

**Model the incident as a standalone, stateless `DriverIncident` record keyed by a per-group code, owned by nothing, referenced by many.**

```mermaid
erDiagram
    DRIVER ||--o{ DRIVER_INCIDENT : "subject of"
    WORK_ORDER |o--o{ DRIVER_INCIDENT : "occurred on (optional, SET NULL)"
    DRIVER_INCIDENT ||--o{ DRIVER_WARNING : "cited by (ADR-172)"
    DRIVER_INCIDENT ||--o{ CHAT_ROOM : "discussed in (ADR-173 ref)"
    DRIVER_INCIDENT ||--o{ PAY_ADJUSTMENT : "deducted for (ADR-148)"
```

### Entity — `t_driver_incident`

| Column | Type | Notes |
|---|---|---|
| `driver_incident_id` | int PK | |
| `incident_code` | `VARCHAR(50)` NOT NULL | `INC-YYYYMM-XXXX`; unique **per group** (`uq_driver_incident_code_group`) |
| `driver_id` | int NOT NULL | FK `m_driver`, **`ondelete=RESTRICT`** — a driver with incidents cannot be deleted |
| `incident_type` | `VARCHAR(255)` NOT NULL | **free text** (the "เหตุการณ์" field) — not an enum (see Alternatives) |
| `occurred_at` | `DATETIME` NOT NULL | the real event time, stored naive Bangkok |
| `work_order_id` | int NULL | FK `m_work_order`, **`ondelete=SET NULL`** — optional; incident outlives the WO |
| `description` | `TEXT` NULL | free narrative |

Inherits `AuditMixin` (created/updated by/date) and `GroupScopedMixin` (`group_id`, auto-scoped — never filter manually). Relationships `driver` / `work_order` are `lazy='noload'`; read endpoints decorate `driver_name`, `employee_code`, `work_order_code` at serialize time (not columns). **No status column** — stateless by design.

### Rules

- **Code minting** is data-driven via `document_code_service.generate_number('DRIVER_INCIDENT')` (format seeded per group in `m_gen_number_config`), incremented inside the caller's transaction — not a hardcoded format.
- **Required on create:** `driver_id` (must exist), `incident_type` (trimmed, non-empty, ≤255), `occurred_at` (ISO; tz-converted to Bangkok then stored naive).
- **Optional `work_order_id`** — if supplied the WO must exist **and the driver must have been assigned to it** (`m_work_order_driver`), else `DRIVER_INCIDENT_WO_DRIVER_MISMATCH`. An incident can't claim to have happened on a trip the driver never drove.
- **Create emits `incident.created`** (outbox, [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]]) in the **same transaction** as the row. Audience ROLE_SCOPED, `required_permission = "CHAT.create"`, channels in-app / push / LINE. This is the hinge to [[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]]: the people who can open a chat about an incident are exactly who gets told it happened.
- **Delete is guarded**: blocked with `DRIVER_INCIDENT_HAS_ADJUSTMENTS` if a pay adjustment links to it. The `SET NULL` back-links from warnings/pay-adjustments are only a backstop; the service guard is the real protection against orphaning money trails.
- All user-facing errors go through the [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] catalog (`DRIVER_INCIDENT_*`).

### API & auth

`/api/driver_incidents` — GET list (filters: `driver_id`, `incident_type`, `date_from/to`, `search`, paginated), GET one, POST, PUT, DELETE. Each route `@verify_required` + `@verify_permission` on the **`DRIVER_INCIDENT`** module (`view` / `create` / `edit` / `delete`). This is an **operator (office) surface** on the permission-tree `/api/*` family.

## Alternatives Considered

- **`incident_type` as a fixed enum.** Originally built that way; migration `a159incidenttext` converted it to free `VARCHAR(255)`. Rejected the enum: the set of "things that happen" is open-ended and site-specific, and a closed enum forced awkward "other" buckets. Free text + a `search` filter won; typeahead/suggestions are an FE concern.
- **Give incidents a status/resolution lifecycle.** Rejected — conflates the *event* with the *response*. The response is a warning (action taken) or a chat (discussion); the incident stays a neutral, immutable-ish fact.
- **FK-enforce the "referenced by" links.** The warning→incident and pay-adjustment→incident links *are* real FKs (SET NULL), but chat's reference is polymorphic (no FK, service-validated) because a room can point at an incident **or** a warning. See [[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]].

## Consequences

- **Good:** one clean, citable record that many documents hang off; the driver performance report's `warning_incident_history` block and the vehicle performance `incident_count` both read it directly.
- **Good:** stateless means no lifecycle bugs — there's no "stuck" incident.
- **Good:** `RESTRICT` on driver + the delete guard keep the history and its money trails intact.
- **Tradeoff — operator-only, after-the-fact.** There is **no driver-facing submission path** today: incidents are entered by office staff on the permission-tree surface, and there is **no photo/evidence sub-resource**. A driver-reported incident (mobile, with photos) would be a new endpoint + capture design — out of scope here, flagged for a future ADR if the mobile app needs it.
- **Tradeoff — free-text `incident_type`** means no clean aggregation by category without normalising strings.

## Related

- [[ADR-172 — Driver Warning Letter (Severity-Graded, Incident-Linked)]] — the disciplinary action that cites an incident
- [[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]] — a room can be opened against an incident (`ref_type='DRIVER_INCIDENT'`)
- [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]] — the `incident.created` fan-out
- [[ADR-148 — Head-Authored Driver Pay Adjustments]] — a deduction can reference the incident (delete-guarded)
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] — `DRIVER_INCIDENT_*` codes
- [[Driver Management — Overview]]
