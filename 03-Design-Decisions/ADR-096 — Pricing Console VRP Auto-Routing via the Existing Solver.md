# ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver

#decision #module/pricing-console #module/vrp #status/active

## Status

Active — signed off 2026-06-15. Delivers the VRP integration that [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] deferred ("V1 = manual ordering, V2 onwards = VRP swap-in behind the same compute interface"). Builds on [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] (per-stop pickup/drop, spot-Order commit). Reuses the existing solver stack ([[ADR-082]], [[ADR-083]], [[ADR-039]]) without modifying it.

## Context

The Pricing Console lets an operator lay out trips by hand: assign stops to trips, order them, route each via ORS, read cost. For a job with many stops and a mixed fleet, hand-building the trip split is exactly the work a VRP solver does — and this system **already has a complete, production solver stack** driving the Planner Console:

- External OR-Tools solver via `app/transport/vrp_client.py` (`enqueue_compute_route` → `wait_for_job`).
- Async RQ job queue + sidecar worker ([[ADR-083]]): `POST /api/vrp/plan` returns a `job_id`; the FE polls.
- `solver_payload.build_solver_payload(locations, vehicle_slots, office_lat, office_lng, options, occupied_windows)` — the single place that knows the solver wire shape. It is **duck-typed** on location attributes (`order_location_id`, `order_line_id`, `stop_type`, `open_time`, `close_time`, `weight_kg`, `volume_m3`, `lat`, `lng`, `address`), not bound to the ORM.
- Capacity scaling ×1000 ([[ADR-082]]); pickup-before-drop precedence via `sets` ([[ADR-039]]).
- `staged_plan_builder` maps solver routes (`route: [{location, arrival_time, …}]`, `total_distance_m`, `total_time`) into reviewable shape.

What does **not** exist is a path from a *scenario* (ad-hoc lat/lng locations, no DB rows) into that solver. The Planner path (`vrp_service.plan`) is bound to confirmed `OrderLocation` rows, buckets by `vehicle_type_id` (because each Order requires a specific class), and commits Work Orders. None of that fits an exploratory pricing scenario.

## Decision

**Add a thin scenario→solver bridge that reuses `build_solver_payload` + `vrp_client` directly, runs one mixed-fleet solver call asynchronously, and maps the result back into the scenario's `trips[]`. The FE gets an "Auto-route" action; everything downstream (cost compute, draft save, spot-Order commit) is unchanged.**

### 1. One mixed-fleet call, not per-type buckets

The Planner buckets by `vehicle_type_id` because an Order line is tied to a class. **A pricing scenario has no such constraint** — any vehicle can serve any stop. So the console issues a **single solver call** with a heterogeneous `vehicle_slots` list (different capacities in one call — the solver already supports this; bucketing was a domain rule, not a solver limit). This is simpler and gives the solver freedom to pack the whole fleet optimally.

In-house only in v1. Subcontractor gap-fill (the planner's pass 2) is out of scope — the console prices the owned fleet. The operator's pool is expressed as vehicle **types × counts**.

### 2. Scenario → adapter locations

Build lightweight adapter objects (a small dataclass, not ORM rows) from `scenario.locations`, one per stop, exposing exactly the attributes `build_solver_payload` / `sets_builder` read:

| Adapter attr | Source |
|---|---|
| `order_location_id` | synthetic stable int per scenario location (its array index +1) |
| `order_line_id` | synthetic — all stops share one line so pickup→drop sets pair correctly |
| `stop_type` | `StopType` from the location's `type` (pickup / drop; yard_origin→pickup) |
| `weight_kg` / `volume_m3` | per-stop demand (see §5) |
| `lat` / `lng` / `address` | from the location |
| `open_time` / `close_time` | optional time windows (None → office hours) |

The synthetic `order_location_id` is the join key: solver route steps echo it back as `step.location`, which we map to the scenario location id.

### 3. Operator-picked origin = office anchor

The solver's `locations[0]` is the office/depot; `returnDepot=true` makes every route start and end there. The console requires the operator to set a **scenario origin** (yard or map point) — passed as `office_lat/office_lng`. Out-and-back from the origin includes deadhead, which is what the operator wants reflected in cost. (No reuse of the planner's `company_depot_*` system settings — pricing is per-scenario.)

> **Amendment — 2026-07-29, [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]].** This principle is generalised from the auto-route path to **every** trip, manual or solved, and the basis becomes explicit instead of implicit. Until ADR-125 it held only here: a solved trip's `distance_m` silently contained out-and-back deadhead while a hand-sequenced trip's did not, with nothing in the UI distinguishing the two. Deadhead is now carried in `route.deadhead` beside the customer-lane distance rather than blended into it, and the origin is a per-trip `origin_yard_id` + `return_policy` rather than one scenario-wide anchor.

### 4. Async job + poll, reusing the RQ infra

Mirror [[ADR-083]]. New endpoints under the pricing namespace:

```
POST /api/pricing/scenarios/optimize        PRICING_CONSOLE.view   -> 202 {job_id, status_url}
  body: { scenario, origin: {lat,lng}, vehicle_pool: [{vehicle_type_id, count}], options? }
GET  /api/pricing/scenarios/optimize/jobs/<job_id>   PRICING_CONSOLE.view
  -> { status: queued|started|finished|failed, result?: <optimized_trips>, error? }
```

A new job function `run_optimize_job(body, username, role_id)` enqueues onto the existing `vrp_plan` queue (same worker, same tenant-context restoration). The console call is `PRICING_CONSOLE.view` only — it is pure exploration and **writes nothing** (no Order, no WO, no DB rows). Commit stays the explicit ADR-095 action, run later on the applied scenario.

### 5. Weights are required for a real split

Capacity packing is the whole point of "auto-split." With no demand, the solver minimises vehicle count → one vehicle takes everything (degenerates to single-vehicle sequencing). So:

- Each **drop** should carry `weight_kg` (and optionally `volume_m3`). The FE surfaces a weight field per stop and warns when missing.
- With no weights, optimize still runs but returns one sequenced trip — documented, not an error.
- Pickups ride at weight 0 ([[ADR-039]]); demand is consumed at the drop.

### 6. Map-back → scenario trips; ORS for geometry

The solver returns assignment + sequence + distance, **not polyline geometry**. Map each returned route to one `PricingTrip`:

- `vehicle_ref = { mode: 'type', vehicle_type_id }` — recovered from the slot the route used (`unspec_<vt>_<n>`).
- `stop_ids` — scenario location ids in solver-visited order.
- `route` — fill geometry by calling the console's existing `route_trip` (ORS) on the trip's stops (origin + stops). Solver `total_distance_m` is available as a cross-check.

Dropped locations (capacity/time infeasible) surface as a warning with the stop list; they are left unassigned for the operator to handle (add a vehicle, drop a stop). The result is a **proposal**: the FE previews the trips and the operator clicks **Apply**, which replaces `scenario.trips`. Existing debounced compute then prices them; nothing else changes.

### 7. FE surface

A new "Auto-route" panel/modal in the console:
1. Vehicle pool editor — rows of (vehicle type, count).
2. Origin picker — map click or geocode name-search (reuse ADR-095 search).
3. "Optimize" → POST → poll → preview proposed trips (count, stops each, dropped) → **Apply** or discard.

Apply is reversible by undo/redo of scenario state (the operator can re-run with a different pool). The manual trip editor remains fully available — VRP is an accelerator, never the only path (mirrors the Planner's "VRP is a helper, not the primary WO source" stance).

## What this reuses vs. adds

**Reuses unchanged:** `vrp_client`, `build_solver_payload`, `sets_builder`, the RQ queue + worker, `trip_cost_service`, the ORS `route_trip`, capacity resolution ([[ADR-082]]), pickup encoding ([[ADR-039]]).

**Adds:** a scenario→adapter builder, a vehicle-pool→`vehicle_slots` builder (capacities from `VehicleType`, slot_ids `unspec_<vt>_<n>`), a single-call orchestration (no bucketing/two-pass), a solver-routes→`trips[]` mapper, two endpoints + one job function, and the FE Auto-route panel. Scenario JSON gains `origin` and a `vehicle_pool`, and stops gain `weight_kg`.

## Alternatives considered

- **Materialise scenario stops as temp `OrderLocation` rows and call `vrp_service.plan`.** Rejected — pollutes the DB with throwaway rows, needs cleanup, drags in bucketing/commit/subcontract machinery the console doesn't want, and couples exploration to confirmed-order semantics.
- **Per-vehicle-type buckets like the planner.** Rejected — console stops aren't class-constrained; bucketing would forbid the solver from packing a mixed fleet optimally and produce worse splits.
- **Synchronous solver call.** Rejected — the solver can spike to minutes; an inline HTTP call risks gateway timeouts. The async job + poll already exists and is proven.
- **Let the solver own geometry.** Rejected — the solver returns distance/sequence, not polylines; the console already draws ORS polylines, so reuse that for display and keep one geometry source.
- **Include subcontractor gap-fill.** Deferred — the console v1 prices the owned fleet; sub-contract mixing belongs to a later iteration (and is itself deferred in the planner per the VRP Overview).

## Consequences

- **Good:** The console's headline workflow — "drop N stops, pick my fleet, get priced trips" — works by reusing a proven solver. No solver, queue, or cost code is duplicated.
- **Good:** Pure-read; no commit-time risk. The optimize result is a proposal the operator applies; ADR-095 commit stays the only write path.
- **Good:** Composes cleanly — Auto-route → Apply → (ADR-095) Create Order → optional Work Orders.
- **Tradeoff:** Requires per-stop weights to split meaningfully; weightless scenarios get sequencing only. Surfaced in the FE, not hidden.
- **Tradeoff:** Two geometry sources of truth in principle (solver distance vs ORS polyline). Mitigated by using ORS for display and cost-distance consistently, solver distance only as a sanity cross-check.
- **Tradeoff:** A second job type shares the `vrp_plan` queue and worker; a burst of console optimizes competes with planner runs. Acceptable at current scale; a dedicated queue is a trivial later split if needed.
- **Limitation (inherited):** no driver auto-assignment, no trailer pairing, no equipment constraints, no subcontractor fill — all already deferred in the planner VRP scope.

## Migration

None for the solver/queue (reused as-is). Scenario JSON is schemaless (`m_pricing_scenario_draft.scenario_json`), so adding `origin` / `vehicle_pool` / per-stop `weight_kg` needs no migration. New endpoints + job function only.

## Related

- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] — deferred this; now delivered
- [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] — pickup/drop stops, commit path this composes with
- [[ADR-082 — Weight Volume Units, Capacity Resolution, and VRP Solver Scaling]] — capacity resolution + ×1000 scaling reused
- [[ADR-083 — Async VRP Planning via Job Queue]] — the RQ infra reused
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]] — pickup encoding reused (sets)
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] — typed slots when committing optimized trips to WOs
- [[VRP — Overview]] — the planner pipeline this borrows from
