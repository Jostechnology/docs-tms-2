# Maintenance Order

#concept #module/vehicle-maintenance #status/active

> The header for one garage visit. Carries vehicle, garage, mileage, and the lifecycle status. Has many [[Maintenance Order Item]] children — one per fix type the operator selected.

## Definition

A Maintenance Order (MO) is one garage visit for one vehicle. It is the unit of "we took the truck in to be worked on, and here's what happened." Multi-fix visits (PM + breakdown + tire rotation in one trip) stay together as one MO with multiple items. Locked by [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]].

The lifecycle branches on `Garage.is_in_house` per [[ADR-035 — Internal vs External Maintenance Flow Split]]: external garages use a short invoice-shaped flow; internal garages use a longer flow with picking and labor stages.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `ma_order_id` | string | PK |
| `ma_order_code` | string | Document code |
| `vehicle_id` | string | FK to [[Vehicle]] (owned/leased only) |
| `garage_id` | string | FK to [[Garage]]. Exactly one per MO. |
| `mileage` | int | Vehicle odometer at MO open |
| `status` | enum | Lifecycle — different shape per garage type, see below |
| `planned_date` | date | When the visit is scheduled |
| `started_at` | datetime? | First work begun (`awaiting_resolution` external / `inspecting` internal) |
| `finished_at` | datetime? | Work complete (`resolved` external / `finished` internal) |
| `closed_at` | datetime? | Cost posted to ledger |
| `cancelled_at` | datetime? | Cancellation timestamp |
| `notes` | string | Free text on the MO as a whole |
| `group_id` | int | Tenant scope ([[ADR-031]]) |

No `maintenance_type` field on the header. Fix types live on items.

## Lifecycle

### External flow (`garage.is_in_house = false`)

```
draft → awaiting_resolution → resolved → closed
                                          ↘
                                       cancelled (from any non-terminal)
```

| Status | Operator action |
|---|---|
| `draft` | Operator created MO and items, picked target garage. |
| `awaiting_resolution` | Truck dispatched to garage. |
| `resolved` | Truck back; per-item `resolution_detail` and `resolved_price` filled from invoice. |
| `closed` | Cost posted to ledger. Vehicle returns to `active`. |

### Internal flow (`garage.is_in_house = true`)

```
draft → inspecting → parts_requested → parts_picked → fixing → finished → closed
                                                                            ↘
                                                                       cancelled
```

| Status | Operator action |
|---|---|
| `draft` | MO created. Mechanic not yet assigned. |
| `inspecting` | Mechanic walks the truck, fills per-item diagnosis. |
| `parts_requested` | Mechanic created at least one [[Picking Request]]. |
| `parts_picked` | All open picking requests have been picked by the storeroom. |
| `fixing` | Mechanic doing the work; [[Labor Log]] entries accrue. |
| `finished` | Per-item resolution complete; per-item cost finalised. |
| `closed` | Cost posted to ledger. |

### Vehicle status linkage

When MO transitions out of `draft`: `Vehicle.status = active → in_maintenance`.
When MO closes (`closed` or `cancelled`): `Vehicle.status = in_maintenance → active`.

## Items

An MO has at least one [[Maintenance Order Item]]. Each item carries one fix type (`pm` \| `breakdown` \| `accident` \| `tire`), its own diagnosis, resolution, price, and type-specific fields.

The header `closed` requires every non-cancelled item is `resolved`. A header with all items `cancelled` closes as `cancelled`.

## Cost

On close, one [[Cost Event]] is emitted per item (not per MO). Bucket attribution per fix type:

| Fix type | classification | bucket |
|---|---|---|
| `pm`, `breakdown` | `variable_usage` | `maintenance` |
| `accident` | `one_off` | excluded from CPK; if `work_order_id` set, lands as per-WO `events_cost` |
| `tire` (replace / repair / retread) | `variable_usage` | `tire` |
| `tire` (per-trip blowout) | `one_off` | excluded; `work_order_id` set |

Header `cost = Σ item.resolved_price`. Detailed in [[Integration — Vehicle Maintenance × Cost Ledger]].

## Cancellation

Cancellation is allowed from any non-terminal status.

- External flow: cheap, no cleanup.
- Internal flow: cancellation after parts are issued triggers a return — each [[Spare Part Issue]] reverses via the existing return log action. Cancellation after `fixing` begins closes the MO as `closed` with whatever work was done; no return.

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| Mid-fix re-request | Internal flow doesn't allow new picking requests after `fixing`. Audit pattern + UX needed first. |
| Mechanic skill / certification | Some fix types may require certified mechanics. Add when role data is rich enough. |
| Photo evidence on inspection | Same shape as [[Stop Evidence]] when added. |
| External-garage formal quote → approve → invoice flow | v1 jumps to typed price. |
| Warranty claim flow | When real warranty disputes happen. |

## Related

- [[Maintenance Order Item]]
- [[Garage]]
- [[Picking Request]]
- [[Labor Log]]
- [[Accident Detail]]
- [[Vehicle]]
- [[Cost Event]]
- [[Vehicle Maintenance — Overview]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
- [[Integration — Maintenance × Spare Parts]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
