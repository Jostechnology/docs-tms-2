# ADR-172 — Driver Warning Letter (Severity-Graded, Incident-Linked)

#decision #module/driver-mgmt #status/active

> A **DriverWarning** is a disciplinary **letter issued to a driver** — a coded, dated document (`WRN-YYYYMM-XXXX`) with a title, a narrative, and a **severity grade (1–4)**. Where [[ADR-171 — Driver Incident as a Referenceable Event Record]] is the *neutral record of what happened*, a warning is the *action taken* in response — and it may **cite the incident** that prompted it. Like an incident it is stateless (issued, edited, deleted) and can back a pay deduction ([[ADR-148 — Head-Authored Driver Pay Adjustments]]). It is surfaced as **history** on the driver performance report; it is **not** wired into any KPI score (see Non-Goals).

## Status

**Active — documented retroactively 2026-12-03.** Built and shipping on `saas-dev`. Migration `a157driverwarning` (table + `WRN-YYYYMM-XXXX` gen-number seed); `a158payadjlinks` (pay-adjustment back-link).

## Context

An incident records that something happened; it does not by itself *do* anything to the driver. Operations needed the **disciplinary act** as its own document: a formal warning with a human-readable title, the date it was issued, a severity that says how serious it is, and — usually — a pointer back to the incident that triggered it. It needed to be citable by payroll (a warning can justify a deduction) and to appear in the driver's history.

The distinction from an incident is deliberate and load-bearing:

| | [[ADR-171 — Driver Incident as a Referenceable Event Record]] | DriverWarning (this ADR) |
|---|---|---|
| Meaning | the event that happened | the action taken about it |
| Time field | `occurred_at` (`DATETIME`) | `issued_date` (`DATE`) |
| Grading | none | `severity` 1–4 |
| Links out | to a work order | to an incident |
| Emits event | `incident.created` | none |

## Decision

**Model the warning as a standalone, stateless `DriverWarning` letter, severity-graded 1–4, optionally citing an incident of the same driver.**

```mermaid
erDiagram
    DRIVER ||--o{ DRIVER_WARNING : "issued to"
    DRIVER_INCIDENT |o--o{ DRIVER_WARNING : "prompted by (optional, SET NULL)"
    DRIVER_WARNING ||--o{ PAY_ADJUSTMENT : "deducted for (ADR-148)"
```

### Entity — `t_driver_warning`

| Column | Type | Notes |
|---|---|---|
| `driver_warning_id` | int PK | |
| `warning_code` | `VARCHAR(50)` NOT NULL | `WRN-YYYYMM-XXXX`; unique per group (`uq_driver_warning_code_group`) |
| `driver_id` | int NOT NULL | FK `m_driver`, **`ondelete=RESTRICT`** |
| `issued_date` | `DATE` NOT NULL | the day the letter was issued (date, not datetime) |
| `title` | `VARCHAR(200)` NOT NULL | the letter's subject |
| `description` | `TEXT` NULL | narrative |
| `severity` | `INTEGER` NOT NULL | grade; valid values **exactly** the four below |
| `driver_incident_id` | int NULL | FK `t_driver_incident`, **`ondelete=SET NULL`** — optional citation |

Inherits `AuditMixin` + `GroupScopedMixin`. Relationships `lazy='noload'`; `severity_label`, `incident_code`, driver fields decorated at read time.

### Severity scale

`{ 4: หนัก, 3: ปานกลาง, 2: เบา, 1: เตือน }` — **4 is heaviest, 1 is a nudge**. Stored as the raw int; the Thai `severity_label` is display-only. Any value outside the four keys → `DRIVER_WARNING_SEVERITY_INVALID`.

### Rules

- **Code minting:** `generate_number('DRIVER_WARNING')`, same data-driven mechanism as incidents.
- **Required on create:** `driver_id` (must exist), `issued_date` (ISO date), `title` (non-empty), `severity` (one of 1–4).
- **Optional `driver_incident_id`** — if supplied, the incident must exist **and belong to the same driver**, else `DRIVER_WARNING_INCIDENT_DRIVER_MISMATCH`. You cannot cite another driver's incident in this driver's warning.
- **No status, no outbox event** — unlike an incident, issuing a warning fires no notification fan-out.
- **Delete guarded:** blocked with `DRIVER_WARNING_HAS_ADJUSTMENTS` when a pay adjustment links to it.
- All user-facing errors via the [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] catalog (`DRIVER_WARNING_*`).

### API & auth

`/api/driver_warnings` — GET list (filters `driver_id`, `severity`, `date_from/to`, `search`), GET one, POST, PUT, DELETE. `@verify_required` + `@verify_permission` on the **`DRIVER_WARNING`** module (`view`/`create`/`edit`/`delete`). Operator surface.

## Non-Goals

- **KPI / scorecard scoring — explicitly not built.** A warning's `severity` is **not** converted into any score and is **not** weighted into the driver scorecard or any KPI (`driver_scorecard_service`, `kpi_*_service`, `kpi_controller` reference warnings nowhere). Warnings (and incidents) appear only as a **display history block** — `warning_incident_history` = `{ warning_count, incident_count, warnings[], incidents[] }` — on the driver performance/cost report, each warning row carrying `severity` + `severity_label`. That is counts-and-list, not a score. Turning severity into a KPI input would be a separate decision (and a wiring into the scorecard), deferred here.

## Alternatives Considered

- **Fold warnings into incidents (a `is_warning` flag + severity on the incident).** Rejected — the event and the disciplinary action have different shapes (date vs datetime, a severity, a title) and different lifecycles of *who* creates them; one table would muddy both and break the "incident is neutral" stance.
- **Make `driver_incident_id` required.** Rejected — a warning can be issued for conduct that was never written up as a standalone incident; forcing a citation would create junk incidents.
- **Severity as an enum type.** Kept it an `INTEGER` with a validated label map — the FE renders the Thai label, reports can `ORDER BY severity`, and the 1–4 ordering is meaningful numerically.

## Consequences

- **Good:** a clean disciplinary document that cites its cause and backs payroll deductions, with the same code/guard discipline as incidents.
- **Good:** the incident↔warning same-driver check keeps citations honest.
- **Tradeoff — severity is inert.** Operators grade warnings 1–4 but nothing downstream consumes the grade beyond display; if "serious drivers float to the top" is wanted, a future ADR must wire severity into the scorecard.
- **Tradeoff — operator-only.** Like incidents, no driver-facing surface; a driver sees their warnings only through whatever the mobile/portal chooses to read from `/api/driver_warnings` (permission-tree surface).

## Related

- [[ADR-171 — Driver Incident as a Referenceable Event Record]] — the event a warning cites
- [[ADR-148 — Head-Authored Driver Pay Adjustments]] / [[ADR-149 — Driver Deduction Installment Series]] — deductions that can reference a warning
- [[ADR-173 — Chat Rooms over an External Messaging Service (Document-Linked, Head-Owned)]] — a room can be opened against a warning (`ref_type='DRIVER_WARNING'`)
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] — `DRIVER_WARNING_*` codes
- [[Driver Management — Overview]]
