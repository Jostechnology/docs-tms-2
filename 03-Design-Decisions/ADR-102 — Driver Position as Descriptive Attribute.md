# ADR-102 — Driver Position as a Descriptive Attribute

> **[For specific customer's ISO version only]** — ships on the `iso` branch to satisfy that customer's ISO/requirements checklist. **Not** intended for the primary/saas systems; do not port to saas-dev.

#decision #module/driver-mgmt #status/active #scope/iso-only

## Status

Active (2026-06-19), **iso-version only**. Narrow, deliberate exception to [[ADR-013 — Driver as Cost Entity, Not Employee|ADR-013]] and [[ADR-077 — Driver Mobile Login|ADR-076/077]] — it does **not** re-open them, and it is **not** part of the primary product.

## Context

Legacy TMS-1 requirement **"3.2 ตำแหน่งพนักงาน — แสดงรายละเอียดข้อมูลตำแหน่งพนักงาน"** (employee position master + detail view) is still on the requirements list. TMS-2 has no `Employee` entity: [[ADR-013]] collapsed every human actor to `Driver` (cost) + `User` (auth), and ADR-076 explicitly removed the old auth-tangled `employee_position_id` (it rode in the JWT next to `role_code`/`group_id`).

The operator acknowledges this module was unused even in TMS-1. The goal is requirement traceability, not a real workflow.

## Decision

Add a **descriptive** `DriverPosition` master (`m_driver_position`: code, name, description) and a nullable `Driver.driver_position_id` (FK, `SET NULL`). It is a cosmetic label on the Driver — e.g. `พนักงานขับรถ` (normal) vs `หัวหน้าพนักงานขับรถ` (head).

Hard boundaries that keep this clear of ADR-013/076:
- **No economics.** Pay still varies only by `WorkOrderDriver.role` (main/helper), scope, and manual override — never by position. See [[Driver Rate]] / [[Driver Salary]].
- **No auth.** Nothing about permissions, `User`, JWT, or eligibility reads this field. It is not `employee_position_id` reborn.
- **No role logic.** Distinct from the per-trip [[Work Order Driver|DriverRole]] (main/helper).

CRUD lives under the existing `EMPLOYEE_LIST` permission (drivers already sit under the "พนักงาน" menu); no new permission module.

## Consequences

- Satisfies requirement 3.2 with a small master + a driver-detail/form field. Migration `b7d8e9f0a1c2` seeds the two positions.
- If position-based pay is ever wanted, it must go through the rate book ([[ADR-013]]); a position is **not** an economic hook and must not become one without a new ADR.
- `Driver` concept doc gains one optional descriptive field; the no-Employee stance of ADR-013 is unchanged.
