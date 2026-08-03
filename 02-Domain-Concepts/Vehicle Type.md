# Vehicle Type

#concept #module/work-order #status/active

> The vehicle class catalog. Defines licence requirements and (later) capacity limits for routing. Referenced by [[Quotation Service]] for per-vehicle-type pricing and by [[Vehicle]] for class assignment.

## Definition

Vehicle Type is the small reference catalog of operating vehicle classes — `4-wheel`, `10-wheel`, `18-wheel`, etc. Each individual [[Vehicle]] belongs to exactly one Vehicle Type. The Vehicle Type carries class-level facts: which driving licence classes can operate it, and (in v2) capacity limits for VRP filtering.

Vehicle Type is also the price dimension on [[Quotation Service]] per [[ADR-021 — QuotationService Keyed by Vehicle Type]] — same Service can be priced differently per vehicle class.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `vehicle_type_id` | string | PK |
| `name` | string | Display name (4-wheel, 10-wheel, 18-wheel, ...) |
| `code` | string | Short code for UI / reports |
| `required_license_types` | many-to-many → [[License Type]] | Driver must hold **at least one** active, non-expired [[Driver License]] of a matching type to operate without a licence override. See [[ADR-026 — Vehicle Type License Requirement and Driver Filter]]. |
| `is_trailer` | bool | When true, vehicles of this type are towed assets (no engine, no driver). CPK excludes the `fuel` bucket. Not eligible for tractor role in [[Work Order Vehicle]]. UI uses this to separate the tractor picker from the trailer picker. Default false. |
| `max_payload_kg` | decimal? | Class-level payload limit. Default for all [[Vehicle]] instances of this type. Per-vehicle override allowed on [[Vehicle]]. Used by VRP for capacity-aware routing. |
| `max_volume_m3` | decimal? | Class-level cargo volume limit. Same default + override pattern as `max_payload_kg`. |
| `default_fuel_type_id` | int? | FK to [[Fuel Type]]. Class-level default fuel grade. NULL when `is_trailer = true` or when class has no canonical fuel (legacy / mixed). Per-vehicle override on [[Vehicle]]. See [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]. |
| `default_fuel_kmpl` | decimal? | **km per litre.** Class-level default fuel economy. At WO cost-compute time litres = `wo.distance / default_fuel_kmpl`, then × current price from [[Fuel Price Log]]. Renamed + inverted from `default_fuel_lpk` (litres/km) per [[ADR-109]]; itself replaced the old `default_fuel_per_km` (baht/km) per [[ADR-044]]. |
| `default_maintenance_per_km` | decimal | Cold-start seed for the `maintenance` CPK bucket. |
| `default_tire_per_km` | decimal | Cold-start seed for the `tire` CPK bucket. |
| `notes` | string | Operational notes |

## Licence Matching

A driver is eligible to operate a vehicle of type `T` as `main` when they hold at least one [[Driver License]] where:

```
dl.license_type_id IN T.required_license_types
AND dl.is_active = true
AND (dl.expiry_date IS NULL OR dl.expiry_date >= work_order.date)
```

Failing this condition triggers the soft-block + free-text override flow on [[Work Order Driver]] per [[ADR-026]]. Helpers are not licence-checked.

## Pricing Dimension

[[Quotation Service]] is keyed by `(quotation, service, vehicle_type)`. Same [[Service]] for the same Customer can be offered at different prices per vehicle type. See [[ADR-021]].

## CPK Cold-Start Defaults — Maintenance and Tire Only

The `default_maintenance_per_km` and `default_tire_per_km` fields seed [[Cost Per Km]] for vehicles with no history. As soon as a vehicle accumulates events plus km in the lookback window, its computed CPK takes over per [[ADR-032]]. The `FUEL` bucket of [[Cost Per Km]] is no longer read by the cost-compute path — fuel cost is derived from `distance / default_fuel_kmpl × price_per_litre` per [[ADR-044]] (unit inverted to km/L by [[ADR-109]]).

Sub-contracted [[Vehicle]] rows do not consult these defaults — sub-contract WO cost is shaped by [[Subcontractor Rate]] and the `subcontract_payout` event per [[ADR-029]].

## Fuel Resolution

Fuel cost on a trip is computed as:

```
resolved_kmpl      = vehicle.fuel_kmpl      ?? vehicle_type.default_fuel_kmpl
resolved_fuel_type = vehicle.fuel_type_id   ?? vehicle_type.default_fuel_type_id
price_per_litre    = FuelPriceLog.get_price_at(resolved_fuel_type, wo.date)
fuel_cost          = wo.distance / resolved_kmpl × price_per_litre
```

Where any input is missing, the cost service falls back per [[ADR-044]]: nearest-prior price for stale dates, recompute warning when no price has ever been seeded.

## Capacity Resolution

Both `max_payload_kg` and `max_volume_m3` are class-level defaults. A specific [[Vehicle]] may override either with its own non-null value (e.g. modified truck). VRP capacity-check resolution:

```
effective_payload_kg = vehicle.max_payload_kg ?? vehicle_type.max_payload_kg
effective_volume_m3  = vehicle.max_volume_m3  ?? vehicle_type.max_volume_m3
```

If both are NULL, the vehicle is treated as unconstrained on that dimension (legacy / unmeasured).

## Held for v2

| Field | Why deferred |
|---|---|
| `axle_count` | Toll / road-restriction inputs. |

The current v1 list stays intentionally narrow — only what's needed for the licence rule, QuotationService key, CPK cold-start fallback, and VRP capacity filter.

## Related

- [[Vehicle]] — instances of this type
- [[Quotation Service]] — keyed in part by vehicle type
- [[License Type]] — required license types declared here
- [[Driver License]] — checked against required types at assignment
- [[Driver]] — holds the Driver Licenses
- [[Work Order]] — assigned vehicle's type drives the licence check
- [[Work Order Driver]] — holds licence override audit
- [[ADR-021 — QuotationService Keyed by Vehicle Type]]
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]]
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
- [[Fuel Type]] · [[Fuel Price Log]]
