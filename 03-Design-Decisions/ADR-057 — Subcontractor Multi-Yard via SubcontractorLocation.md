# ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation

#decision #module/work-order #module/vrp #status/active

## Status

Accepted. Adds a one-to-many child entity, [[SubcontractorLocation]], that carries the geographic addresses of a [[Subcontractor]]'s yards or offices. Pure metadata; no cost flow impact. Enables the planner map to render where each partner dispatches from — particularly valuable for tenants running heavy or 100% sub-contract operations.

## Context

Per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] the [[Subcontractor]] entity is the standing partner relationship; sub-contracted [[Vehicle]] rows are *supply slots* with no plate and no geo. The actual truck that arrives for a trip is captured per-WO on `subcontract_actual_plate`. None of these carry the partner's physical location.

Two operational realities motivate adding sub geography:

1. **Heavy or 100% sub-contract tenants.** Some operators run all jobs through partners. Memorising "Partner X is in Lat Phrao, Partner Y is in Bangna" and matching that to lane geography is mental load the system can absorb.
2. **Multi-yard partners.** A single partner often has more than one dispatch location. Picking the partner whose nearest yard minimises deadhead is a real planning lever; recording one address per partner forces the operator to pick a winner among yards or invent a centroid.

Three options were considered:

- **Geo on Subcontractor itself (single yard).** Two new columns on `m_subcontractor`. Cheap, but loses multi-yard fidelity.
- **One new child entity, simple.** `SubcontractorLocation(name, address, lat, lng, is_primary)` referencing Subcontractor. Models multi-yard naturally; primary flag for the default-display case.
- **Reuse [[Customer Location]] generalised to "addressable party".** Tempting since CustomerLocation already exists, but conflating sub yards with delivery destinations adds polymorphism complexity to a system that has worked fine with separate concepts so far.

The second option is the right size: enough to model multi-yard, no domain refactor, no impact on cost or assignment logic.

## Decision

**Add `SubcontractorLocation` as a one-to-many child of `Subcontractor`. The entity is metadata-only — it does not feed cost calculations, vehicle assignment, or any other domain logic. The planner map renders yard markers as an optional layer; subs without any locations simply don't appear on the map.**

### Entity

| Field | Type | Notes |
|---|---|---|
| `subcontractor_location_id` | PK | |
| `subcontractor_id` | FK to [[Subcontractor]] | `ondelete='CASCADE'` — yards are meaningless without their partner |
| `name` | string | e.g. "Bangkok HQ", "Lat Phrao yard" |
| `address` | text | Full address line |
| `lat`, `lng` | decimal | Optional but expected for map display |
| `is_primary` | bool, default false | Used when the UI shows one address (e.g. partner card) |
| `notes` | text | optional |
| audit fields | | per `AuditMixin` |

**Constraints:**
- At most one `is_primary = true` per Subcontractor — enforced at the service layer, not by a partial unique index (MySQL doesn't support partial uniqueness portably).
- `lat` / `lng` are nullable to allow address-only entries during data import; the map filters those out.

### Cardinality

One Subcontractor → zero or many SubcontractorLocations.

A Subcontractor with zero locations is fully valid — partners we only contract by phone, with no fixed yard, fit this case. They just don't appear on the planner map.

### What this does NOT do

- **No effect on cost.** [[Subcontractor Rate]] resolution, [[trip_cost_service]] estimation, AP billing — all unchanged.
- **No effect on vehicle assignment.** [[ADR-029]] supply-slot model is preserved. The actual plate per WO still lives on `WorkOrder.subcontract_actual_plate`.
- **No tie to specific Vehicle rows.** A sub-contracted Vehicle is per `(subcontractor, vehicle_type)` per ADR-029, not per yard. Yards are partner-level, not vehicle-level.
- **Not used for soft-block on assignment.** No "this yard is too far from this lane" logic. Pure decision-support display.

### Planner map integration

The planner map ([[PlannerPage]]) gains a new toggle alongside the existing district / subdistrict layers — "Subcontractor yards." When on, every `SubcontractorLocation` with non-null `(lat, lng)` renders as a coloured marker labelled by `Subcontractor.name`. Hover shows `address` and the yard name. The marker layer is independent of the order pin layer and the trip polylines.

Loading: a single `GET /api/subcontractor_locations` returns all yards across all subs (small dataset; subs are typically few). Cached client-side; refreshed on planner page mount, same shape as the districts loader.

## Consequences

- **Good:** Heavy-sub-contract operations get a real visual aid for partner selection.
- **Good:** Multi-yard partners are modelled accurately without forcing an artificial "primary yard" choice in data.
- **Good:** Zero impact on cost, assignment, billing — strictly additive.
- **Good:** Subcontractors without yards are still valid; gracefully absent from the map.
- **Tradeoff:** New table, new CRUD surface (admin UI for yards), new endpoint. Real implementation cost; mitigated by the small entity shape.
- **Tradeoff:** Operator must populate yards for the feature to be useful. Not enforced — partial adoption (some subs with yards, others without) is acceptable.
- **Tradeoff:** No automatic lat/lng — operators paste from Google Maps. A future ADR could integrate a geocoder if address-only entries become common.

## Related

- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — supply-slot model, unchanged
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] — analogous one-to-many shape on a different entity
- [[Subcontractor]] · [[SubcontractorLocation]] — concept docs
- [[PlannerPage]] — consumer of the new map layer
