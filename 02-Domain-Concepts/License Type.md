# License Type

#concept #module/driver-mgmt #status/active

> A Thai driving license class. The reference catalog that links [[Driver License]] records to [[Vehicle Type]] eligibility requirements.

## Definition

License Type is the small reference catalog of Thai driving license classes. Each [[Driver License]] belongs to exactly one License Type. Each [[Vehicle Type]] declares which License Types satisfy its operating requirement — a driver is eligible when they hold at least one non-expired [[Driver License]] whose type appears in that set.

Thai license classes relevant to commercial transport:

| Code | Thai name | Typical scope |
|---|---|---|
| `T1` | ประเภทที่ 1 | Non-commercial — personal vehicles |
| `T2` | ประเภทที่ 2 | Commercial — vehicles ≤ 15 passengers or ≤ 2,200 kg |
| `T3` | ประเภทที่ 3 | Commercial — vehicles > 2,200 kg (trucks, heavy freight) |
| `T4` | ประเภทที่ 4 | Commercial — vehicles > 15 passengers (buses, coaches) |
| `T5` | ประเภทที่ 5 | Non-commercial — motorcycles |

Codes and names are operator-configurable — the catalog is not hardcoded. The table above is a typical initial seed.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `license_type_id` | int | PK |
| `code` | string | Short unique code (e.g. `T3`). Used in reports and filter UI. |
| `name` | string | Full display name (e.g. `ประเภทที่ 3`) |
| `description` | string? | Optional notes on scope / legal definition |
| `warning_days` | int | Buffer for the [[Problem]] scanner. When `today + warning_days >= dl.expiry_date`, a `license_expiry` Problem is raised at severity `warning`. Default 30. |

## Relationship to VehicleType

`VehicleType.required_license_types` is a many-to-many to `LicenseType` via a junction table. A vehicle type may require one or more license types (driver must hold at least one). See [[Vehicle Type]] and [[ADR-026 — Vehicle Type License Requirement and Driver Filter]].

## Expiry Scanning

The [[Problem]] scanner reads `warning_days` from this catalog when generating `license_expiry` problems. A driver with a Driver License of this type whose `expiry_date` falls within the buffer surfaces as `severity = warning`; once `today >= expiry_date` the same row escalates to `expired`. See [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]].

## Related

- [[Driver License]] — instance held by a specific driver
- [[Driver]] — holds zero or more Driver Licenses
- [[Vehicle Type]] — declares required license types
- [[Problem]] — surfaced via the daily scanner
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]]
- [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]]
