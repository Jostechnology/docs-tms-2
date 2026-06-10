# Driver License

#concept #module/driver-mgmt #status/active

> A specific license document held by a [[Driver]], of a specific [[License Type]], with its own number and expiry date.

## Definition

A Driver License is a single physical (or digital) license document. A [[Driver]] may hold multiple licenses of different types — e.g. both a T2 and a T3. Each license has its own number and expiry date because Thai authorities issue them independently.

License eligibility is evaluated per license, not per driver: a driver is eligible to operate a given [[Vehicle Type]] if **at least one** of their non-expired Driver Licenses matches a [[License Type]] in that vehicle type's `required_license_types` set.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `driver_license_id` | int | PK |
| `driver_id` | int | FK → [[Driver]] |
| `license_type_id` | int | FK → [[License Type]] |
| `license_no` | string | License document number |
| `issued_date` | date? | Date of issue. Nullable. |
| `expiry_date` | date? | Expiry date. Nullable — some license types do not expire. |
| `is_active` | bool | Soft-disable without deletion (e.g. licence surrendered, superseded). Default true. |

## Eligibility Check

Given a [[Driver]] and a [[Vehicle Type]] `T` for a [[Work Order]] on `wo_date`:

```
eligible = any(
    dl.license_type_id IN T.required_license_types
    AND dl.is_active = true
    AND (dl.expiry_date IS NULL OR dl.expiry_date >= wo_date)
    for dl in driver.licenses
)
```

If `eligible = false`, the soft-block fires on `main` assignment: warning + required free-text override reason recorded on [[Work Order Driver]]. Helpers are not checked.

## Expiry Warning

A daily check surfaces drivers who have at least one license expiring within 30 days on the controller dashboard. This is a per-license check — a driver with two licenses may have one expiring soon while the other is still valid.

## Related

- [[Driver]] — the holder
- [[License Type]] — the class catalog
- [[Vehicle Type]] — declares which license types are required
- [[Work Order Driver]] — records override audit when eligibility fails
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]]
