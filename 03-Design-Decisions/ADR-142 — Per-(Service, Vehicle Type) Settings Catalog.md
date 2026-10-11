# ADR-142 — Per-(Service, Vehicle Type) Settings Catalog

#decision #module/order-mgmt #scope/saas #status/active

## Status

Accepted. **Amends [[ADR-021 — QuotationService Keyed by Vehicle Type|ADR-021]] and [[ADR-020 — Service Is Per-Customer|ADR-020]]** — they keep vehicle-type *pricing* off the [[Service]] catalog; this ADR adds a sibling table of per-`(service, vehicle_type)` *operational settings* that **references** Service without living on it, so Service identity stays intact. Reuses the existing [[System Setting]] / [[Tenant Setting]] catalog-plus-value pattern at a new grain. First consumer: [[ADR-143 — Fuel-Saving Driver Incentive|ADR-143]].

> **Amended by [[ADR-147 — Catalog-Owned Service × Vehicle-Type Pairing|ADR-147]]** — this ADR keyed settings by `(service, vehicle_type)` but left the *pairing itself* implicit (derivable only from QuotationService lanes). ADR-147 adds the catalog-owned `m_service_vehicle_type` pairing table as the explicit source of valid pairs these settings attach to, and splits setting ownership by [[ADR-144 — Setting Categories|category]] — the catalog (`SERVICE`) owns `route` settings (`DISTANCE`, `EXPECTED_TIME`), the Driver-Pay console (`DRIVER_PAY`) owns `driver_pay` settings (`FUEL_USAGE`).

## Context

Some operational values genuinely vary by both the route and the vehicle class that runs it — a 40ft tractor and a 6-wheeler burn differently on the same lane, take different times, cover different distances. The first concrete need is an operator-entered **expected fuel usage** per `(route, vehicle_type)` for the fuel-saving incentive ([[ADR-143]]); more are anticipated (`DISTANCE`, `EXPECTED_TIME`, …). The operator wants to **type a value in**, not have the system compute it; a system estimate is at most a prefill helper.

Two standing decisions constrain where this can live:

- **[[ADR-020]]** — Service is per-customer and vehicle-type-free.
- **[[ADR-021]]** — vehicle_type is a first-class **pricing** dimension on `QuotationService`, deliberately kept **off** the Service catalog: its rejected-options list says putting vehicle_type on Service "pollutes the Service catalog with non-route data and breaks Service identity."

ADR-021's concern is specifically about **Service identity and pricing**. Operational settings keyed by `(service, vehicle_type)` are neither — they are cost/ops metadata that merely *reference* a route and a vehicle class.

The codebase already has the right mechanism. **[[System Setting]]** (`m_system_setting`) is a catalog of codes — `key`, `value_type`, `allowed_values` (the JSON option set that renders a FE dropdown), Thai `description`, seeded from `seeds/system_settings.yml` — and **[[Tenant Setting]]** (`t_tenant_setting`) holds one value row per `(group_id, system_setting_id)`, value stored as TEXT and cast at the read site by `value_type` (decimals stored as `str`, parsed with `Decimal()`). [[ADR-139 — Retire Dedicated-Trip Taxonomy for a Generic Order Setting|ADR-139]] chose a weightless JSON bag for `Order.settings` and **explicitly rejected** a table+registry as "over-built **for one key**." This case is the opposite: multiple coded settings, backend-consumed by a payout calc, needing typed values and a FE dropdown — exactly what the System Setting pattern exists for.

## Decision

Introduce the System Setting / Tenant Setting pattern at the `(service_id, vehicle_type_id)` grain, as two new tables.

### Catalog (master) — `m_service_vehicle_setting_def`

Mirrors `m_system_setting`. Global (not group-scoped); defines which codes exist and how they are typed/rendered.

```
service_vehicle_setting_def_id  PK
code            String(100) UNIQUE     # SCREAMING_SNAKE, stable forever: FUEL_USAGE, DISTANCE, EXPECTED_TIME, …
value_type      Enum(int | str | bool | enum)   # decimals ride 'str' + Decimal() at read, per house convention
unit            String(20) nullable    # display metadata only: 'L', 'km', 'min'
allowed_values  Text nullable          # JSON [{"value","label"}] when value_type='enum' (feeds the FE value dropdown)
default_value   String(500) nullable
description     Text                   # Thai operator-facing label
```

Seeded from `seeds/service_vehicle_settings.yml` (same discipline as `system_settings.yml`: upsert by `code`, never delete, enum rows must carry options).

### Value — `t_service_vehicle_setting`

Mirrors `t_tenant_setting`. Group-scoped (`GroupScopedMixin`); one row per `(group, service, vehicle_type, code)`.

```
service_vehicle_setting_id  PK
group_id                                        # GroupScopedMixin
service_id                FK m_service       (ondelete CASCADE)   # setting meaningless without its route
vehicle_type_id           FK m_vehicle_type  (ondelete RESTRICT)  # reference data
service_vehicle_setting_def_id  FK …_def      (ondelete RESTRICT)
value                     Text nullable
UNIQUE(group_id, service_id, vehicle_type_id, service_vehicle_setting_def_id)
```

Keying matches the existing lane convention (`QuotationService` uniqueness `(quotation_id, service_id, vehicle_type_id)`, index `ix_qs_customer_lane`).

### Rules

- **Value typing lives in the catalog + service layer, not the DB.** Single TEXT `value`, cast by `value_type` in a service accessor (`int()` / `Decimal()` / bool parse) — no `value_numeric`/`value_text` split, no JSON scalar. A read accessor `service_setting_decimal(service_id, vehicle_type_id, CODE)` mirrors `system_setting_service.setting_decimal`.
- **Codes are stable, SCREAMING_SNAKE, seeded.** A backend-consumed code (e.g. `FUEL_USAGE`, read by [[ADR-143]]) is referenced from a module-level Python constant at the read site, so catalog/code drift surfaces as a `ValidationError`, not a silent wrong answer — the same stability discipline as the messages catalog ([[ADR-114 — Dual-Locale User-Facing Error Catalog|ADR-114]]).
- **This is settings, not pricing.** The table must never carry a price or a rate; pricing stays on `QuotationService` / `PriceRule` ([[ADR-021]]). That boundary is what keeps the amendment narrow.
- **Service is still vehicle-type-free.** No column is added to `m_service` or `m_quotation_service`; the new table references both ids. ADR-020/021 are honoured in substance.

### Precise amendment to ADR-020 / ADR-021

The blanket reading "vehicle_type never touches the route catalog" becomes: **vehicle-type-keyed _pricing_ stays off Service (unchanged); vehicle-type-keyed _operational settings_ may be attached to `(service, vehicle_type)` through this dedicated sibling table.**

## Consequences

- **Good:** reuses a proven pattern — FE dropdown, value typing, seeding, validation all come for free; adding a new setting is a YAML row, never a new table or migration.
- **Good:** Service identity preserved; the settings layer references routes, it does not pollute them.
- **Good:** one home for all per-lane-per-type ops settings, not a column sprawl.
- **Tradeoff — per-customer duplication:** because Service is per-customer ([[ADR-020]]), the same physical lane run for two customers is two Service rows, so a physical-fact setting (fuel burn) is entered twice and can drift. A customer-independent physical-lane master was considered and **deferred** — not worth a new master concept for v1. Operators maintain per-Service.
- **Tradeoff — EAV shape:** value typing is enforced in the catalog + service layer, not by DB columns; backend-consumed codes depend on the stable-constant discipline above.
- **Tradeoff:** amends two active ADRs. Scoped narrowly (settings ≠ pricing) and documented here and in their "Related".

## Related

- [[ADR-020 — Service Is Per-Customer]] · [[ADR-021 — QuotationService Keyed by Vehicle Type]] (both amended)
- [[ADR-139 — Retire Dedicated-Trip Taxonomy for a Generic Order Setting]] (contrasting JSON-bag choice — the weightless case)
- [[System Setting]] · [[Tenant Setting]] (the mirrored pattern)
- [[ADR-143 — Fuel-Saving Driver Incentive]] (first consumer — `FUEL_USAGE`)
- [[ADR-114 — Dual-Locale User-Facing Error Catalog]] (stable-code discipline analog)
- [[Service]] · [[Vehicle Type]] · [[Quotation Service]]
