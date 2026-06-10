# Subcontractor Location

#concept #module/work-order #status/active

> A physical yard or office of a [[Subcontractor]]. Pure metadata — used by the planner map to show where each partner dispatches from. Has no impact on cost calculation, vehicle assignment, or billing.

## Definition

A SubcontractorLocation is one physical place a Subcontractor operates from — typically a yard, dispatch depot, or office. One Subcontractor can have zero or many. Modelled per [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]].

## Key Fields

| Field | Type | Description |
|---|---|---|
| `subcontractor_location_id` | int | PK |
| `subcontractor_id` | int | FK to [[Subcontractor]] (cascade on delete) |
| `name` | string | e.g. "Bangkok HQ", "Lat Phrao yard" |
| `address` | text | Full address line |
| `lat` | decimal? | Latitude — nullable to allow address-only entries during data entry; the planner map skips entries without lat/lng |
| `lng` | decimal? | Longitude |
| `is_primary` | bool | Default false. At most one primary per Subcontractor (enforced in service). Used when a UI shows a single address. |
| `notes` | text? | Optional |
| audit fields | | per `AuditMixin` |

## Cardinality

- One [[Subcontractor]] → zero or many SubcontractorLocations.
- Subs without locations are fully valid (e.g. partners contracted only by phone). They simply don't appear on the planner map.

## What This Does Not Do

Per [[ADR-057]] this entity is metadata-only:

- Doesn't feed [[Subcontractor Rate]] resolution.
- Doesn't influence vehicle assignment (the supply-slot model from [[ADR-029]] is unchanged).
- Doesn't tie to specific [[Vehicle]] rows — sub-contracted vehicles are per `(subcontractor, vehicle_type)`, not per yard.
- Doesn't soft-block assignments based on yard distance.

A future ADR may add yard-aware deadhead estimation if planner data shows it would change decisions enough to be worth it.

## Operations

```
Adding a yard:
  INSERT SubcontractorLocation row.
  If first yard for the partner, set is_primary = true.

Removing a yard:
  Hard delete (no historical references — locations aren't carried into WOs).
  If the deleted yard was primary, the service promotes any remaining yard
  to primary, or leaves the partner with no primary if none remain.

Editing:
  Free-form on name, address, lat, lng, notes.
  is_primary toggle: setting one to true clears the flag on others for the
  same partner (service-side, single transaction).
```

## Planner Map Layer

The planner map renders a marker per `(lat, lng)`-populated SubcontractorLocation when the "Subcontractor yards" layer is toggled on. Marker label = `Subcontractor.name` + (optional) `SubcontractorLocation.name`. Hover surfaces the address.

Loaded once via `GET /api/subcontractor_locations` (small dataset); cached for the planner session.

## Related

- [[Subcontractor]] · [[Vehicle]] · [[Subcontractor Rate]]
- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — design decision
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — supply-slot model (unchanged)
