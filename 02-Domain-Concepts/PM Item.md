# PM Item

#concept #module/vehicle-maintenance #status/active

> A single preventive maintenance task in the catalog. Generic across vehicles. Per-[[Vehicle Type]] intervals (km + months) and warning buffers configured on [[PM Item Vehicle Type]].

## Definition

A PM Item is a named maintenance task — "engine oil change," "air filter replacement," "brake pad inspection." It is a catalog row independent of any specific vehicle or interval. Vehicle-type-specific intervals and warning buffers live on the [[PM Item Vehicle Type]] junction.

When operators create a [[Maintenance Order]] with `fix_type = pm`, they select PM Items to perform. On MO close, the per-item interval clock resets and the corresponding [[Problem]] (if any) auto-resolves per [[ADR-041]].

## Key Fields

| Field | Type | Description |
|---|---|---|
| `pm_item_id` | int | PK |
| `code` | string | Short code, unique (e.g. `oil_change_engine`, `brake_pad_inspect`) |
| `name` | string | Display name (e.g. "Engine oil change") |
| `category` | string? | Optional grouping (e.g. `engine`, `brakes`, `electrical`) |
| `is_active` | bool | Soft-disable without deletion. Default true. |
| `notes` | string? | Operator-facing description |

PM Item carries no interval or buffer values itself — those are per-vehicle-type on [[PM Item Vehicle Type]]. The same PM Item ("engine oil change") may have a 10,000 km interval on a 4-wheel and 20,000 km on an 18-wheel.

## Relationship to Maintenance Order

```
MaintenanceOrder (fix_type = pm)
  └─ MaintenanceOrderItem
       └─ pm_item_ids: [pm_item_id, pm_item_id, ...]   -- one MOI may cover multiple PM items
```

Per [[ADR-034]], a `pm` MaintenanceOrderItem references PM Items via a denormalised array (or a join table if v2 needs cross-MOI queries). The exact storage shape is open in [[Maintenance Order Item]]; the scanner only needs the closed-at timestamp on the MOI to reset the clock.

## Interval Reset (PM Problem Resolution)

The [[Problem]] scanner ([[ADR-041]]) considers `pm_overdue` resolved when:

```
EXISTS (closed MaintenanceOrderItem
        WHERE pm_item_id IN this MOI's pm_items
          AND vehicle_id = this vehicle
          AND closed_at > problem.detected_at)
```

The next overdue calculation (next km/months breach) starts from that `closed_at` timestamp and the vehicle's odometer at MO close.

## Problem Buffers (PM Item Vehicle Type)

Buffers live on [[PM Item Vehicle Type]] alongside the interval, not on PM Item itself. Each `(pm_item, vehicle_type)` row carries:

- `interval_km`, `interval_months` — when overdue starts
- `warning_km`, `warning_months` — buffer before that, when `warning` severity is raised

## Related

- [[PM Item Vehicle Type]] — interval + buffer per vehicle type
- [[Maintenance Order]]
- [[Maintenance Order Item]]
- [[Vehicle]]
- [[Vehicle Type]]
- [[Problem]]
- [[Vehicle Maintenance — Overview]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]]
