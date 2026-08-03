# ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment

#decision #module/vrp #module/work-order #status/active #scope/saas

## Status

Accepted. Introduces [[Yard]] — a first-class, tenant-owned dispatch base — plus a static `Vehicle.yard_id` home-yard assignment with an append-only assignment log. V1 delivers yard CRUD, the planner-map own-yard layer, per-yard route planning (yard picker as the plan origin, vehicle pool filtered by home yard), and migration off the `company_depot_lat/lng` system-setting pair. V2 (documented below, deferred) extends the solver contract to per-vehicle start/end so one solve can mix yards.

## Context

Some tenants operate more than one yard. Today the tenant's own base has **no entity anywhere in the system** — it exists only as two key-value settings, `company_depot_lat` / `company_depot_lng`, consumed by exactly one reader: the VRP payload builder's `resolve_office()`, which injects a single "Office" anchor at `locations[0]` with `returnDepot=true` for every vehicle in every bucket. Inventory of the single-yard assumption:

- **Planner VRP** — one office anchor per solve; the FE offers only a raw lat/lng override (no picker, no entity). The `depot_id` parameter on `GET /api/planning/vehicles` is accepted and silently ignored — vestigial plumbing with no depot dimension behind it.
- **Pricing Console** ([[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]]) — origin is per-scenario by design (map click); own yards are simply not available as pickable refs, while subcontractor yards already render as a map layer.
- **`Vehicle`** — no home/base/yard column. A per-vehicle start location cannot be resolved from data.
- **[[ADR-104 — Package Scanning, Load Manifest, and Geofence Departure Alert]]** — Phase 2's depot-geofence centre is an explicit open question ("office lat/lng + radius?"). It presumes a single depot that the domain model cannot even name.
- **[[ADR-103 — Returnable Containers and Post-Plan Load Visualization]]** — `Container.status = in_yard` is a flat state; with two yards it cannot say *which*.
- **[[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]]** — overhead is one tenant-wide pot; no facility→vehicle linkage.

Meanwhile the vault already contains the multi-yard pattern: [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] models a partner's yards as a small metadata child entity with a service-enforced single primary. [[ADR-075]] cites it as the structural analog for multi-site sub-organisations. This ADR deliberately mirrors that shape for the tenant's own fleet — with one deliberate departure: unlike ADR-057, own yards **do** bind to vehicles, because that binding is what makes yards useful beyond map display (pool filtering now, per-vehicle solver starts in V2).

**The load-bearing semantic decision:** `Vehicle.yard_id` means *"where this vehicle parks — where it starts and ends a working day by default."* It is an operator-maintained assumption, **not** a live-location fact. "Where will vehicle X be on 3 December" is a temporal fleet-position problem this ADR explicitly does not enter. VRP already handles mid-trip vehicles via `occupied_windows`; the home yard only matters for vehicles being planned, and a plannable vehicle is by definition one expected back at base.

## Decision

**Add `Yard` as a tenant-scoped master entity (ADR-057 shape), a nullable `Vehicle.yard_id` home-yard FK, and an append-only `VehicleYardAssignment` log written on every change of that FK. V1 planning is per-yard: the planner picks one yard per plan; that yard is the office anchor and filters the vehicle pool. The solver contract is untouched in V1.**

### Entity — Yard (`m_yard`)

| Field | Type | Notes |
|---|---|---|
| `yard_id` | PK | |
| `name` | string | e.g. "ลานบางนา", "Lat Krabang yard" |
| `address` | text | full address line |
| `lat`, `lng` | decimal | nullable for address-only entry; map and planning skip null-coord yards |
| `is_primary` | bool, default false | default plan origin; migration target of `company_depot_*` |
| `is_active` | bool, default true | deactivate instead of delete once history exists |
| `notes` | text | optional |
| audit fields | | per `AuditMixin`; tenant-scoped per `GroupScopedMixin` |

Constraints, mirroring ADR-057:
- At most one `is_primary = true` per tenant — service-enforced (no portable partial unique index in MySQL). First yard created auto-becomes primary; deleting/deactivating the primary promotes a survivor if one exists.
- A yard referenced by any `Vehicle.yard_id` or any assignment-log row cannot be hard-deleted (`RESTRICT`); deactivate it instead. Deactivated yards stay resolvable in history but disappear from pickers.
- A yard used as a plan origin must have non-null `(lat, lng)` — validated at plan time, not at save time.

### Vehicle home yard

- `Vehicle.yard_id` — nullable FK to `m_yard`, `ondelete='RESTRICT'` (delete is blocked anyway, see above). **Own-fleet vehicles only**; sub-contracted supply slots ([[ADR-029]]) never carry it — subcontractor geography stays on [[SubcontractorLocation]] per ADR-057.
- NULL is valid and means "unassigned"; planning treats an unassigned vehicle as based at the primary yard. Tenants with one yard therefore never have to touch the assignment UI at all.

### Assignment log — VehicleYardAssignment (`t_vehicle_yard_assignment`)

Append-only. One row written by the service on **every** change of `Vehicle.yard_id` — initial set, reassignment, and clear.

| Field | Type | Notes |
|---|---|---|
| `vehicle_yard_assignment_id` | PK | |
| `vehicle_id` | FK to [[Vehicle]] | `ondelete='CASCADE'` — log is meaningless without the vehicle |
| `from_yard_id` | FK to Yard, nullable | NULL = was unassigned |
| `to_yard_id` | FK to Yard, nullable | NULL = cleared |
| `notes` | text | optional operator remark ("moved for Q3 southern contract") |
| audit fields | | `created_by` / `created_date` are the who/when of the change |

"Which yard was this vehicle based at in June" = latest row with `created_date <= X`, read `to_yard_id`. Rows are never updated or deleted. This is a **change journal, not a position track** — it records operator decisions, not GPS truth.

### V1 planning integration

- **Planner map** — own-yard marker layer, toggled like the ADR-057 subcontractor-yard layer, rendering every active yard with non-null coords.
- **Plan origin** — VRP Step 2 replaces the raw lat/lng inputs with a yard picker (default: primary yard). The chosen yard's coordinates feed the existing office anchor; `returnDepot` semantics unchanged (out-and-back to the plan yard). A manual lat/lng override remains available for ad-hoc origins.
- **Vehicle pool** — the vestigial `depot_id` parameter on `GET /api/planning/vehicles` is renamed `yard_id` and actually wired: pool = vehicles whose home yard is the plan yard, plus unassigned vehicles (treated as primary-yard). Planner can widen to all yards explicitly.
- **[[ADR-090]] typed tractor slots** — a vehicle-less slot has no home yard; in V1 it inherits the plan yard. No change to the slot model.
- **Pricing Console** — own yards join the pickable origin refs (alongside the existing sub-yard layer). ADR-096's per-scenario origin principle is unchanged; this is a fill-helper, not a binding. *(Superseded 2026-07-29 by [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]]: in the console a yard is now a **binding** — `trip.origin_yard_id` / `trip.return_policy` anchor the deadhead legs of the LSP cost view. It remains a fill-helper everywhere else, and the binding dies at the commit boundary — no `OrderLocation`, no `WorkOrderStop`.)*
- **Settings migration** — migration seeds one primary Yard from `company_depot_lat/lng` where those settings exist. `resolve_office()` resolution order becomes: request override → plan yard → primary yard → legacy `company_depot_*` (deprecated fallback, removed once tenants have yards).

### What this does NOT do (V1)

- **No solver contract change.** One office anchor per solve, exactly as today. Multi-yard tenants run one plan per yard.
- **No live or temporal vehicle location.** The assignment log answers "what did we decide", never "where is the truck". The "where will vehicle X be on date D" question is out of scope, deliberately.
- **No effect on cost, billing, or WO stop generation.** No auto-injected yard stops; [[wo_cost_service]] and reports untouched. *(Narrowed 2026-07-29 by [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]] — a Yard may now anchor a deadhead leg inside the **pricing sandbox** and thereby move a quoted number. Unchanged for billing, `wo_cost_service`, reports, and WO stop generation, which remain untouched.)*
- **No per-yard overhead split.** ADR-106's single pot stands; `CostEvent`'s `facility` entity ids can already record multiple facilities for whoever wants the raw data.
- **No container yard identity.** `in_yard` stays flat in V1 (see V2).
- **No sub-contractor coupling.** ADR-057 and ADR-029 are untouched.

## V2 — scoped 2026-07-22

V1 shipped (BE `feat/adr-119-yards`). V2 was scoped after a change-surface audit of the solver repo. Committed items:

### 1. Per-vehicle start/end in the solver (mixed-yard single solve)

The OR-Tools engine supports the `RoutingIndexManager(num_nodes, num_vehicles, starts, ends)` overload, and the repo's manual mode already constructs it (zero-filled) — that pattern generalizes to all modes. The audit found the change **moderately entangled**, and fixed two design constraints:

- **Yards enter as ordinary location nodes referenced by `starts`/`ends` — never inserted at the front of the node list.** The ADR-039 pickup-split machinery (`prepare_routing_data`) hardcodes node 0 = office and builds all duplicate/prereq index math from index 1 up (including defaulting a set's pickup origin to node 0); prepending yard nodes shifts every stored index. Appending yards keeps node numbering byte-identical and confines the change.
- **Phased rollout: first ship per-vehicle `starts`/`ends` with all values equal to the office node** — behavior-identical to today, proves the plumbing against the existing smoke test — **then allow them to differ.**

Solver change surface beyond the manager construction: the `Vehicle` request model must gain explicit `start_index`/`end_index` fields (pydantic silently drops unknown fields there); the scalar `data["depot"]==0` has ~6 readers to de-scalarize (service-time, max-drop callback, TW skip, drop-penalty loop — which must also skip start/end nodes, disjunctions on them are forbidden — and the matrix's `j==0` return-leg zeroing, which must become per-vehicle-end); every vehicle's start/end time window and the route horizon anchor to the office window and must come from the vehicle's own yard; solution extraction detects the route origin via `locations[...]["index"]==1` and must switch to `index == routing.Start(vehicle_id)`; empty-route pruning compares `route[0]==route[-1]`, false when start ≠ end. Yard nodes must carry zero demand/volume (nothing zeroes depot demand today — add a guard). Test coverage is one smoke test; a ≥2-vehicle multi-yard case asserting per-route endpoints is mandatory.

TMS side mirrors: `build_solver_payload` appends one node per distinct yard in the pool and points each vehicle at its home yard (unassigned and ADR-090 typed slots → the plan yard); `returnDepot` becomes "return to own home yard"; `staged_plan_builder` bookends each route's polyline with that vehicle's yard.

### 2. `WorkOrder.origin_yard_id` snapshot

Nullable FK, written once at plan-commit from the plan yard (direct-trip WOs: the bound vehicle's home yard, else NULL). No logic consumes it yet — same rationale as the assignment journal: costs nothing now, cannot be reconstructed later, and is the trip-attribution history any future yard-P&L needs. Yard deletion guard extends to count WO references.

### 3. Per-yard overhead (ADR-106 amendment — the SMALL version)

Explicitly **not** profit-center accounting. The attribution key is the home yard + assignment journal, not per-trip tracking:

- Facility cost entities (`CostRule`/`CostEvent`, `entity_type=facility`) gain an optional `yard_id`; un-linked facility costs stay tenant-wide.
- ADR-106 allocation stays compute-on-read but splits into pots: a yard's pot spreads over that yard's home vehicles by km-share; the tenant-wide pot over all own vehicles.
- One per-yard **cost** report (not P&L). Yard revenue attribution / yard P&L is rejected for now — revenue belongs to customers, and "is the Bangna branch profitable" is an org-structure question (branches), not a parking question (yards).

ADR-106 gets its amendment note when this builds.

### 4. Per-solve departure-yard override (added 2026-07-24)

The plan request's `vehicle_pool` accepts `yard_overrides: {vehicle_id: yard_id}` — "truck A normally parks at yard A, but for **this solve** it departs from yard B." Semantics: the override replaces the slot's effective yard for that one solve only; `Vehicle.yard_id` is untouched and **no assignment-journal row is written** (the journal records home-base decisions, which this deliberately is not — same spirit as the manual lat/lng origin override). The WO `origin_yard_id` snapshot records the *effective* yard, so trip history stays true. Overrides apply to specific in-house vehicles only — unspecified slots and sub-contract slots have no home yard to override. This does not reopen the temporal fleet-position question: the operator asserts today's departure point; the system still tracks nothing.

### Still deferred (unchanged triggers)

- **Container yard identity (ADR-103 amendment).** `Container.current_yard_id` + yard on ISSUE/RETURN movements. Adoption note: existing `in_yard` containers will need a one-time physical "which yard" assignment (stock-count exercise, default primary). *Trigger:* first multi-yard tenant using RTIs.
- **ADR-104 Phase-2 geofence centre — resolved on paper:** the centre is **the WO's origin yard** (now snapshotted per item 2, falling back to the primary yard), radius from the existing settings pattern. Implementation waits for Phase 2 itself.
- **Assignment effective-dating.** `effective_date` on the log for scheduled future moves; not needed while moves are recorded as they happen.
- **Retire the legacy `company_depot_*` fallback.** Delete the deprecated branch at the tail of `resolve_office()`, drop the two settings keys, and remove the FE "ค่าเริ่มต้นระบบ" origin option (redundant once the fallback is gone — for any tenant with a yard it already resolves to the primary yard, so the picker's yard list covers it). *Trigger:* every active tenant has ≥1 active yard with non-null coords — verifiable with one query; migration path for stragglers is the same seed rule a125 used (their explicitly-configured depot settings become a primary yard).

## Consequences

- **Good:** Yards become first-class; the planner finally sees where the tenant's own fleet dispatches from, mirroring what ADR-057 already gave subcontractors.
- **Good:** Single-yard tenants feel nothing — primary-yard defaults make the whole feature invisible until a second yard exists.
- **Good:** The static home-yard semantic captures most of the planning value while keeping the temporal fleet-position problem firmly out of scope.
- **Good:** The assignment log is cheap now and impossible to reconstruct later; V2 items 3 and 5 both stand on it.
- **Good:** V2 is pre-designed against the same schema — no rework, only extension.
- **Tradeoff:** New master table, log table, one Vehicle column, CRUD surface, and a settings migration — real V1 cost, bounded by the ADR-057 template.
- **Tradeoff:** Home yard is operator-maintained; stale assignments degrade pool filtering. Mitigated by the unassigned→primary default and by the log making corrections auditable.
- **Tradeoff:** V1 per-yard planning cannot interleave vehicles across yards in one solve; that is exactly the V2 item-1 trigger.

## Related

- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — the template; partner yards, deliberately unbound from vehicles
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — supply-slot model, unchanged; `yard_id` is own-fleet only
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] — slots inherit the plan yard in V1
- [[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]] — per-scenario origin principle preserved; yards become pickable refs
- [[ADR-103 — Returnable Containers and Post-Plan Load Visualization]] — `in_yard` yard identity deferred to V2
- [[ADR-104 — Package Scanning, Load Manifest, and Geofence Departure Alert]] — Phase-2 geofence centre resolved as "plan yard"
- [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] — per-yard split deferred to V2
- [[Yard]] · [[Vehicle]] · [[SubcontractorLocation]] — concept docs
