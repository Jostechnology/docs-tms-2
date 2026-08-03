# Yard

#concept #module/vrp #module/work-order #status/active

> A tenant-owned dispatch base — the physical place the tenant's own fleet parks, loads, and starts/ends a working day. First-class entity per [[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]], replacing the old `company_depot_lat/lng` system-setting pair. The own-fleet counterpart of [[SubcontractorLocation]] — with one deliberate difference: yards bind to vehicles.

## Definition

A Yard is one physical base the tenant operates from. One tenant can have one or many; exactly one is primary. The primary yard is the default plan origin and the assumed base of any vehicle without an explicit home yard, which keeps the whole feature invisible for single-yard tenants.

A vehicle's home yard (`Vehicle.yard_id`) means *"where this vehicle parks — where it starts and ends a day by default."* It is an operator-maintained assumption, **not** a live-location fact; "where is the truck right now" is explicitly not this entity's question.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `yard_id` | int | PK |
| `name` | string | e.g. "ลานบางนา", "Lat Krabang yard" |
| `address` | text | Full address line |
| `lat` | decimal? | Nullable for address-only entry; map and plan-origin use require non-null coords (validated at plan time) |
| `lng` | decimal? | |
| `is_primary` | bool | Default false. Exactly one primary per tenant (service-enforced). First yard auto-becomes primary; removing the primary promotes a survivor. |
| `is_active` | bool | Default true. Deactivate instead of delete once history exists — deactivated yards stay resolvable in history but leave all pickers. |
| `notes` | text? | Optional |
| audit fields | | per `AuditMixin`; tenant-scoped per `GroupScopedMixin` |

**Deletion:** a yard referenced by any `Vehicle.yard_id` or any [[Vehicle Yard Assignment]] log row cannot be hard-deleted (`RESTRICT`) — deactivate it.

## Cardinality

- One tenant → one or many Yards (zero only before onboarding; migration seeds the primary from legacy `company_depot_*` settings where present).
- One Yard → zero or many [[Vehicle]] rows via `Vehicle.yard_id` (nullable, own-fleet only). NULL = unassigned = treated as based at the primary yard.
- Sub-contracted supply slots ([[ADR-029]]) never carry a yard — partner geography stays on [[SubcontractorLocation]] per [[ADR-057]].

## Assignment Log

`VehicleYardAssignment` (`t_vehicle_yard_assignment`) is an append-only journal: one row on **every** change of `Vehicle.yard_id` — initial set, reassignment, clear — carrying `from_yard_id` / `to_yard_id` (both nullable) plus optional notes; `created_by`/`created_date` are the who/when. "Which yard was this vehicle based at in June" = latest row at or before that date. Rows are never updated or deleted. It records operator decisions, never GPS truth.

## What This Does (V1)

- **Planner map layer** — active yards with coords render as markers, toggled like the ADR-057 sub-yard layer.
- **Plan origin** — VRP Step 2 yard picker (default: primary) feeds the office anchor; out-and-back (`returnDepot`) to the plan yard. Manual lat/lng override remains for ad-hoc origins.
- **Vehicle pool filter** — planning vehicles endpoint takes `yard_id`; pool = that yard's home vehicles + unassigned ones. [[ADR-090]] typed slots inherit the plan yard.
- **Pricing Console origin ref** — own yards join the pickable refs; [[ADR-096]]'s per-scenario origin principle unchanged.

## What This Does Not Do

Per [[ADR-119]] V1 scope:

- No solver contract change — one office anchor per solve; multi-yard tenants run one plan per yard (per-vehicle starts are V2, scoped 2026-07-22: yards join the solver as appended location nodes referenced by per-vehicle `starts`/`ends`; node 0 numbering never changes).
- No live or temporal vehicle location.
- No effect on cost, billing, or WO stop generation — no auto-injected yard stops. (V2 adds a passive `WorkOrder.origin_yard_id` snapshot at plan-commit — attribution history only, nothing consumes it.)
- No per-yard overhead split ([[ADR-106]] single pot stands until the V2 amendment: facility costs optionally linked to a yard, allocated over that yard's home vehicles by km-share) and no container yard identity ([[ADR-103]] `in_yard` stays flat — still deferred).

## Operations

```
Adding a yard:
  INSERT Yard row. If first yard for the tenant, is_primary = true.

Reassigning a vehicle:
  UPDATE Vehicle.yard_id + INSERT VehicleYardAssignment(from, to, notes)
  in one transaction (service-side). Same on initial set and on clear.

Retiring a yard:
  is_active = false. If it was primary, service promotes a survivor.
  Vehicles still homed there should be reassigned; planning treats a
  deactivated home yard like unassigned (falls back to primary).

is_primary toggle:
  Setting one true clears the flag on the others (service-side, single
  transaction) — same pattern as SubcontractorLocation.
```

## Related

- [[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]] — design decision, incl. the V2 roadmap
- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — the template; partner yards, unbound from vehicles
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — supply slots never yard-bound
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] — slots inherit the plan yard
- [[Vehicle]] · [[SubcontractorLocation]] · [[Garage]] (maintenance facility — a different concept, already multi-row)
