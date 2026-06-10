# Tire Position

#concept #module/vehicle-maintenance #status/active

> One mount span — when a [[Tire]] was mounted to a specific position on a specific vehicle. Append-only history; one open span at a time per Tire while `mounted`. Locked by [[ADR-037]].

## Definition

A Tire Position row records that a tire was on a vehicle at a position from `mounted_at` to `dismounted_at`. The span is open while `dismounted_at IS NULL`; closed when the tire is dismounted, rotated to a different position, or sent for retread. Open and closed spans are append-only — past mountings are never overwritten.

`position_index` is a flat integer in `1..MAX_TIRE_POSITIONS` (default `MAX_TIRE_POSITIONS = 40`, defined as a constant in `app/con_sqlalchemy.py`). The numbering is **global, not per-vehicle-type** — every Vehicle uses the same index space. The legacy `m_tire_layout` per-vehicle-type catalog has been dropped; every Vehicle accepts any index in range. The only invariant enforced at mount is that the slot is not currently occupied.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `tire_position_id` | string | PK |
| `tire_id` | string | FK to [[Tire]] |
| `vehicle_id` | string | FK to [[Vehicle]] |
| `position_index` | int | Position slot, `1..MAX_TIRE_POSITIONS` (default 40). Flat index space across the fleet. No two open spans on the same `(vehicle_id, position_index)`. |
| `mounted_at` | datetime | When the tire went on |
| `mounted_at_vehicle_km` | int | Vehicle odometer at mount |
| `mounted_at_tire_km` | int | Tire's accumulated km at mount (0 for new; carries over after rotation) |
| `dismounted_at` | datetime? | Null while open |
| `dismounted_at_vehicle_km` | int? | |
| `dismount_reason` | enum? | `replace` \| `rotate` \| `retread` \| `scrap` |
| `notes` | string | |
| `group_id` | int | Tenant scope |

## Open / Closed Span Invariants

- A Tire has at most one open Position at any time (`dismounted_at IS NULL`).
- A Tire with `status = mounted` has exactly one open Position; `Tire.current_position_id` points to it.
- Closing a Position requires setting `dismounted_at`, `dismounted_at_vehicle_km`, and `dismount_reason`.
- A `(vehicle_id, position_index)` pair has at most one open span. Mount and rotate flows free the old slot before validating the new one.

## Position Validation

Mount / rotate paths run `_validate_tire_position(vehicle, position_index)` in `app/services/spare_parts_service.py`:

```
position_index ∈ 1..MAX_TIRE_POSITIONS
no other open TirePosition exists for (vehicle_id, position_index)
```

Any failure raises `ValidationError`.

## Km Computation

Km the tire travelled while in this position:

```
km_in_position = (dismounted_at_vehicle_km OR vehicle.current_odometer)
                 - mounted_at_vehicle_km
```

Per-tire lifetime km (across all positions, including before retread):

```
total_km = Σ km_in_position
           WHERE tire_position.tire_id = this
```

Used by per-tire cost-per-km computation on [[Tire]].

## Driven By

[[Maintenance Order Item]] with `fix_type = tire` and various `action` values:

| Action | Tire Position effect |
|---|---|
| `replace` | New Tire created → open new Position. Old Tire's open Position closes with `dismount_reason = replace`. |
| `rotate` | Same Tire. Close current Position with `dismount_reason = rotate`; open new Position at new index. |
| `repair` | None. Position unchanged. |
| `retread` | Close current Position with `dismount_reason = retread` (if currently mounted). After retread complete, a future replace/install opens a new Position. |

## Related

- [[Tire]] · [[Tire Depth Reading]]
- [[Vehicle]]
- [[Maintenance Order Item]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
