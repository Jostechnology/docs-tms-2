# Garage

#concept #module/vehicle-maintenance #status/active

> A repair facility — either in-house (the operator's own bay) or external (a vendor garage). The `is_in_house` flag drives which [[Maintenance Order]] lifecycle applies per [[ADR-035]].

## Definition

A Garage is a workplace where vehicle maintenance is performed. Both the operator's own facilities and external vendor garages are stored as Garage rows; they differ by the `is_in_house` flag. The previous design distinguished them only by `own_garage` on a more general supplier table — the Garage entity here makes the distinction first-class.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `garage_id` | string | PK |
| `name` | string | Display name |
| `is_in_house` | bool | True for operator's own facilities; false for external vendors. Drives MO lifecycle ([[ADR-035]]). |
| `contact_name`, `contact_phone`, `email` | string? | External garages only (informational for in-house) |
| `tax_number` | string? | External garages — for invoice / withholding tax |
| `address` | embedded or FK | Province / district / subdistrict / street / zipcode |
| `notes` | string | |
| `group_id` | int | Tenant scope |

## Used By

- [[Maintenance Order]]: every MO references one garage. The flag `is_in_house` decides the status flow ([[ADR-035]]).
- Reports: cost rollup per garage; in-house labor utilisation; external spend tracking.

## Constraints

- An MO has exactly one garage. Cross-garage visits are modelled as separate MOs (one per garage).
- An in-house garage has no tax number (informational distinction; not enforced).
- Cancelling a garage row is via `archived = true` (close-and-replace per [[ADR-001]]) — historical MOs keep their reference.

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| Per-garage labor rate | v1 has per-resolve manual entry on [[Labor Log]]. v2 may resolve from garage. |
| Per-garage SLA / turnaround | When external-garage performance reporting is needed. |
| Garage capability flags (e.g., `does_accident`, `does_retread`) | When MO routing wants to filter eligible garages. |

## Related

- [[Maintenance Order]]
- [[Vehicle Maintenance — Overview]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[ADR-001 — Close and Replace, Never Mutate]]
