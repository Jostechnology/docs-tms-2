# Tire Depth Reading

#concept #module/vehicle-maintenance #status/active

> One tread depth measurement at a point in time for a [[Tire]]. Append-only fact for decay-curve plotting and pre-replacement decisions.

## Definition

A Tire Depth Reading is a single observation of `tread_depth` (mm) on a tire, captured during routine inspection or as part of a [[Maintenance Order]]. Append-only — readings are never edited; subsequent readings supersede earlier ones in display but never overwrite them.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `tire_depth_record_id` | string | PK |
| `tire_id` | string | FK to [[Tire]] |
| `tread_depth` | decimal | Tread depth in mm |
| `position_index` | int? | Vehicle position at read time (denormalised — saves a join when plotting) |
| `vehicle_km` | int | Vehicle odometer at read time |
| `tire_km` | int | Derived: `vehicle_km - current_position.mounted_at_vehicle_km + position.mounted_at_tire_km` |
| `recorded_at` | datetime | |
| `recorded_by_user_id` | string? | Who measured |
| `notes` | string | |
| `group_id` | int | Tenant scope |

## Use Cases

- Decay plot: `(tire_km, tread_depth)` series per Tire shows wear rate.
- Pre-replacement alert: when `tread_depth < threshold` (per vehicle type or regulator), surface to the operator.
- Brand/model comparison: aggregate decay slopes across tires of the same `Spare Part`.

## Capture Triggers

- During [[Maintenance Order]] inspection (any fix type) — mechanic reads depth as part of the walk-around.
- During a dedicated tire-check operation — no MO, just a standalone reading.
- At dismount — final reading written before [[Tire Position]] closes.

## Held for v2 #v2

| Field                                         | Why deferred                                                                   |
| --------------------------------------------- | ------------------------------------------------------------------------------ |
| Multi-point depth (inner/middle/outer groove) | Most ops capture one number; tiered captures help wear-pattern diagnosis later |
| Photo of tread                                | Same shape as [[Stop Evidence]]                                                |

## Related

- [[Tire]] · [[Tire Position]]
- [[Maintenance Order Item]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
