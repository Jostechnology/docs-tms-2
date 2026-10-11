# ADR-147 — Catalog-Owned Service × Vehicle-Type Pairing

#decision #module/order-mgmt #module/billing #status/active

## Status

Accepted. Adds a **catalog-side `(service → vehicle_type[])` pairing** so a [[Service]] (catalog) declares which vehicle types it serves, and the per-pair [[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog|ADR-142]] settings attach to those declared pairs. **Amends [[ADR-021 — QuotationService Keyed by Vehicle Type|ADR-021]]** (which kept vehicle_type off Service) and **[[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog|ADR-142]]** (which keyed settings by `(service, vehicle_type)` but left the pairing itself implicit). It also refines the [[ADR-146 — Driver Payment Console and DRIVER_PAY Role Split|ADR-146]] Route Settings tab, whose first cut let operators invent arbitrary pairs.

## Context

[[ADR-021]] deliberately kept vehicle_type **off** `Service` and made it a dimension of `QuotationService` (the priced lane). [[ADR-142]] then built the per-`(service, vehicle_type)` settings catalog (`t_service_vehicle_setting`, e.g. `FUEL_USAGE`) but **did not** create a pairing master — it leaned on the lane convention, so "which vehicle types a service serves" was only derivable from active `QuotationService` rows.

Two problems surfaced building the [[ADR-146]] Route Settings tab:

1. **The console let operators invent pairs.** Its first cut had two free pickers (any service × any vehicle type) whose "add pair" created a pair implicitly on first value-save — unconstrained by any catalog, confusing, and the wrong owner for that decision.
2. **No catalog-side source of truth.** The right model (per the business): the **catalog declares its vehicle types** — "this catalog serves types A, B, C" — each pair carrying its settings; and a quotation, when it pulls a catalog in, **derives** that vehicle-type list rather than re-declaring it. Sales/Marketing own the catalog pairing; the Transportation Head only assigns the driver-pay values.

This reverses [[ADR-021 — QuotationService Keyed by Vehicle Type|ADR-021]]'s "vehicle_type off Service" for the catalog's purpose. Accepted as a deliberate change of direction.

## Decision

### 1. New pairing table `m_service_vehicle_type`

A group-scoped catalog pairing: one row per `(service, vehicle_type)` the service serves.

- Columns: `service_vehicle_type_id` PK, `service_id` FK→`m_service` (CASCADE), `vehicle_type_id` FK→`m_vehicle_type` (RESTRICT), `group_id` (GroupScopedMixin), `AuditMixin`.
- `UniqueConstraint(group_id, service_id, vehicle_type_id)`.
- This is the **source of truth** for which `(service, vehicle_type)` pairs exist. The [[ADR-142]] `t_service_vehicle_setting` values attach to these pairs (keyed the same way, `(service_id, vehicle_type_id, def_id)`); removing a pair deletes its setting rows.

`QuotationService` is **unchanged** and still carries its own `vehicle_type_id` as the priced lane — the two coexist for now. Wiring the quotation to *derive* its vehicle-type list from this pairing (so a pulled-in catalog auto-populates its lanes) is **deferred** to its own future ADR; nothing in the quotation flow changes here.

### 2. Ownership split by setting category ([[ADR-144 — Setting Categories|ADR-144]])

- **Catalog page (`SERVICE` permission — Sales/Marketing)** owns pair creation/removal and the **non-`driver_pay`** settings (the `route` category: `DISTANCE`, `EXPECTED_TIME`).
- **Driver Payment Console (`DRIVER_PAY` — Transportation Head)** owns the **`driver_pay`** settings (`FUEL_USAGE`). It never creates pairs; it reads the pairs on hand and assigns their driver-pay values.
- Each write path is **category-guarded**, mirroring [[ADR-146]]'s tenant-settings guard: the `SERVICE`-gated settings write refuses `driver_pay` codes; the `DRIVER_PAY`-gated write refuses non-`driver_pay` codes. So neither permission is a backdoor into the other's settings.

### 3. Endpoints

- **Catalog (`SERVICE`-gated):** `GET/POST/DELETE /api/services/<id>/vehicle_types` (list/add/remove pairs) and a `SERVICE`-gated per-pair settings upsert restricted to non-`driver_pay` codes.
- **Console (`DRIVER_PAY`-gated):** `GET /api/driver_pay/service_lanes` — all pairs fleet-wide (joined with service + vehicle-type names) plus their `driver_pay`-category values — replaces the free-picker matrix as the Route Settings source. The existing `PUT /api/service_vehicle_settings` stays `DRIVER_PAY.edit`, now category-guarded to `driver_pay`.

### 4. Route/distance display — deferred stub

Showing a catalog's route/distance in the fuel-usage section is wanted but the catalog does **not** run through OSRM, and the pairing carries no distance (the `quoted_distance_km` that exists is a `QuotationService` quote figure, not a catalog property). So v1 shows a **stub/placeholder** note; real routing distance waits on OSRM for the catalog (future).

```mermaid
flowchart LR
  CAT["Catalog / Service page (SERVICE)<br/>declares service → vehicle_type[]"] --> PAIR[(m_service_vehicle_type)]
  PAIR --> RSET["route settings (DISTANCE, EXPECTED_TIME)<br/>SERVICE-gated"]
  PAIR --> CON["Driver-Pay console (DRIVER_PAY)<br/>reads lanes, assigns FUEL_USAGE"]
  PAIR -.->|future ADR| Q["Quotation pulls catalog<br/>→ derives vehicle_type list"]
```

## Consequences

- **Good:** the catalog owns its vehicle-type list (correct owner, Sales/Marketing); the console stops inventing pairs and just assigns driver-pay values to the list on hand.
- **Good:** the category split gives each role exactly its settings, guarded both ways; reuses [[ADR-144]].
- **Good:** additive — `QuotationService` and the whole pricing/quotation spine are untouched this pass.
- **Tradeoff — reverses [[ADR-021]]:** vehicle_type is now also a catalog property, not only a `QuotationService` dimension. Until the deferred derive lands, the catalog pairing and the quoted lanes are declared independently and can disagree; that's accepted for v1 and is exactly what the derive feature will reconcile.
- **Tradeoff — per-customer duplication persists:** `Service` is per-customer ([[ADR-020]]), so the same physical lane pairs once per customer-service. Inherited, not introduced here.
- **Out of scope:** quotation auto-derive of the vehicle-type list; OSRM route/distance for the catalog; a customer-independent lane master.

## Related

- [[ADR-021 — QuotationService Keyed by Vehicle Type]] (amended — vehicle_type now also a catalog property) · [[ADR-020 — Service Is Per-Customer]]
- [[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog]] (the settings that attach to a pair) · [[ADR-144 — Setting Categories]] (the category split) · [[ADR-146 — Driver Payment Console and DRIVER_PAY Role Split]] (Route Settings tab consumes the pairs)
- [[Service]] · [[Quotation Service]] · [[Vehicle Type]]
