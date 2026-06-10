# ADR-026 — Vehicle Type License Requirement and Driver Filter

#decision #module/driver-mgmt #module/work-order #status/active

## Status

Accepted. Refines license-check semantics from [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]] and earlier soft-block notes on [[Driver]] / [[Work Order Driver]].

## Context

The original license check was a single rule: if the assigned `main` driver's `license_expiry_date < work_order.date`, show a warning and let the controller proceed. This catches expired licenses but misses the more common everyday problem: the driver's licence **class** doesn't cover the assigned vehicle.

A driver licensed for a 4-wheel pickup cannot legally operate a 10-wheel rigid truck. Today the controller has to remember that mapping per driver. With dozens of drivers and several vehicle classes the mistake is easy and the consequences (fines, accident liability) are real.

There are two related operational asks:

1. **Filter UX.** When picking a `main` driver for a Work Order, the dropdown should default to drivers whose licence covers the assigned vehicle's type — not the full list.
2. **Override audit.** When the controller deliberately picks a driver outside the rule (expired licence, missing class), the system should record who did it, when, and why. The "why" is free text — the situations are too varied to enumerate.

The check should remain a **soft-block**, not a hard reject — operations sometimes legitimately need a one-off override and the controller is accountable for the call.

## Decision

**Vehicle Type carries the licence types required to operate it (via a many-to-many to [[License Type]]). Each [[Driver]] holds zero or more [[Driver License]] rows — one per physical license document. [[Work Order Driver]] carries audit fields for any override.**

This supersedes the earlier flat-field design (`Driver.license_classes` as JSON array, `VehicleType.required_license_classes` as JSON array). Replaced by proper entities to support multiple licenses per driver and the Thai multi-type license system.

### Schema

[[License Type]] (new entity):

| Field | Notes |
|---|---|
| `license_type_id` | PK |
| `code` | Short unique code (e.g. `T2`, `T3`) |
| `name` | Full name (e.g. `ประเภทที่ 3`) |
| `description` | Optional scope notes |

[[Vehicle Type]]:

| Field | Notes |
|---|---|
| `required_license_types` | Many-to-many → [[License Type]] via junction `m_vehicle_type_license_type`. Driver must hold at least one matching active, non-expired [[Driver License]]. |

[[Driver License]] (new entity, replaces flat license fields on Driver):

| Field | Notes |
|---|---|
| `driver_license_id` | PK |
| `driver_id` | FK → [[Driver]] |
| `license_type_id` | FK → [[License Type]] |
| `license_no` | Document number |
| `issued_date` | Nullable |
| `expiry_date` | Nullable — some types don't expire |
| `is_active` | Soft-disable without deletion |

[[Driver]]: flat license fields (`license_no`, `license_classes`, `license_issued_date`, `license_expiry_date`) **removed**. License data lives entirely on [[Driver License]].

[[Work Order Driver]] gains override audit fields, all NULL unless the override fires:

| Field | Notes |
|---|---|
| `license_override_by_user_id` | User who clicked "Proceed anyway". |
| `license_override_at` | Timestamp of override. |
| `license_override_reason` | Free text. Required when override fires. |

### Soft-Block Rule

On assigning a Driver as `main` to a Work Order with vehicle of type `T` on `wo_date`:

```
eligible = any(
    dl.license_type_id IN T.required_license_types
    AND dl.is_active = true
    AND (dl.expiry_date IS NULL OR dl.expiry_date >= wo_date)
    for dl in driver.licenses
)
```

| Outcome | Behaviour |
|---|---|
| `eligible = true` | Save junction row silently. Override fields stay NULL. |
| `eligible = false` | Show warning. Require explicit "Proceed anyway" + non-empty `license_override_reason`. Record `*_by_user_id`, `*_at`, `*_reason`. |

Helpers are not licence-checked. They may not hold a licence at all.

### Filter UX

The `main` driver dropdown defaults to filtering to drivers with at least one active, non-expired [[Driver License]] matching any of `T.required_license_types`. A "Show all drivers" toggle reveals the full list — picking from the unfiltered list triggers the soft-block flow above.

For helpers there is no filter — full driver list is shown.

### Reporting

Override rows are queryable for compliance review:

```sql
SELECT * FROM WorkOrderDriver
WHERE license_override_at IS NOT NULL
  AND license_override_at >= ?
ORDER BY license_override_at DESC
```

Override frequency by user/customer/period is the operational signal — frequent overrides for the same driver suggest their licence record needs updating; frequent overrides by the same controller suggest training is needed.

## Consequences

- **Good:** Class-mismatch is caught at assignment, not after a roadside check.
- **Good:** Filter UX cuts noise; controller picks from eligible pool by default.
- **Good:** Audit trail per override — who, when, why — supports compliance review.
- **Good:** Free-text reason captures novel situations the system can't anticipate.
- **Tradeoff:** `license_classes` as an array (vs. single class) requires the UI to render multi-class drivers correctly.
- **Tradeoff:** Vehicle Type catalogue must be maintained — adding a new class size means setting `required_license_classes`.
- **Tradeoff:** Free-text reasons can't be auto-categorised. Reporting reads them by hand or with later text mining.

## Related

- [[Driver]]
- [[Driver License]] — replaces flat license fields on Driver
- [[License Type]] — the license class catalog
- [[Vehicle Type]]
- [[Work Order Driver]]
- [[Work Order]]
- [[Driver Management — Overview]]
- [[Integration — Driver × Work Order]]
- [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]]
