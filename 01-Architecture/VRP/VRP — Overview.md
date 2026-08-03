# VRP — Overview

#module/vrp #status/active

> Planner-driven routing helper. Wraps an external solver, stages a proposed plan, lets the planner review and commit. Not the primary path to a [[Work Order]] — manual creation remains the default.

> **Second consumer (2026-06-15):** the Pricing Console reuses this same solver via [[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]] — but with **one mixed-fleet call** (no per-type bucketing, since scenario stops aren't class-constrained) over ad-hoc scenario locations, returning proposed trips for pricing. It reuses `build_solver_payload` + `vrp_client` + the RQ queue unchanged; it does not touch the planner's `vrp_service.plan` / commit path.

## Context

VRP (Vehicle Routing Problem) is a planning aid. It takes a planner-selected set of [[Order]]s and a planner-selected vehicle pool, asks an external solver for an efficient assignment, and returns a **staged plan** — a proposal, not a commitment. The planner reviews, edits (future), and commits the plan to materialise [[Work Order]]s.

The previous-system approach treated VRP as the primary WO source; that produced cascading rigidity (route changes had to round-trip through the solver, ad-hoc edits broke traceability). This redesign positions VRP explicitly as a **helper**: one of several ways to create WOs, never the only way. Manual WO creation is fully supported (see [[Work Order — Overview]]) and is expected to handle the bulk of low-complexity, single-order trips.

## Operating Model

```
Planner picks date range
    ↓
System lists Orders confirmed in that range
    ↓
Planner deselects unwanted Orders, picks vehicle pool, picks options
    ↓
POST /api/vrp/plan          — pre-process + solve, returns staged plan, NO DB writes
    ↓
Staged plan held by FE      — planner reviews, sees per-route cost / dropped locations / warnings
    ↓
POST /api/vrp/commit        — system materialises WOs, WorkOrderStops, Routes, WorkOrderVehicle (tractor)
    ↓
Operator manually assigns drivers per WO using existing Work Order endpoints
```

Two-phase plan/commit means a VRP run never silently mutates the data model. Every committed plan was explicitly approved.

## Pre-Processing

Server-side, before calling the external solver:

1. Resolve `order_ids` → leaf [[Order Location]]s (canonical rows + any existing execution-split children per [[ADR-039 — VRP Pickup Split via OrderLocation Children]]).
2. Apply `replan_mode`:
   - `skip_planned` — exclude any [[Order Location]] that already has a [[Work Order Stop]]. Planner is layering new WOs on top of unplanned stops only.
   - `free_planned` — find planned-status WOs whose stops point to selected [[Order Location]]s, delete those WOs and their children. Re-plan from scratch. Never touches in-progress / completed / cancelled WOs.
3. Bucket remaining [[Order Location]]s by required `vehicle_type_id` (from parent [[Order Line]]).
4. Bucket vehicles by `vehicle_type_id`.
5. Build `occupied_windows` per vehicle from all non-cancelled WOs (in-progress + planned-not-being-replanned + completed-today) using effective windows per [[ADR-028 — Driver Vehicle Overlap Check via Effective Window]].
6. Filter sub-contract slots without a valid [[Subcontractor Rate]] for the date — surface as a warning, exclude from pool.

## Per-Vehicle-Type Bucketing

The external solver does not support per-location vehicle-type filters. To honour `OrderLine.vehicle_type_id` (the customer paid for a specific class), the planner makes **one solver call per vehicle type bucket**:

```
Selected pool by type:
  type 3: [V10, V11, V13]
  type 5: [V12, V14]

Selected orders by required type:
  type 3: A, B, D
  type 5: C

Solver calls:
  Call 1 — locations from A+B+D, vehicles V10+V11+V13
  Call 2 — locations from C, vehicles V12+V14

Merge both responses → single staged plan
```

**Tradeoff.** Cross-bucket merging is impossible (a small type-3 trip cannot ride along a type-5 route). For the current 1-Order-1-WO usage pattern this is no loss. When the external solver gains per-location vehicle-type constraints, the bucket loop collapses to a single call.

## Multi-Pass Cost Strategy

The external solver minimises vehicle **count**, not cost. Two-pass per bucket biases toward in-house use:

```
Pass 1 — In-house only
  Solver input: in-house vehicles of this type + all bucket locations
  Solver output: routes + dropped_locations

Pass 2 — Sub-contract gap fill (if include_subcontract=true AND dropped > 0)
  Solver input: expanded sub-contract slots of this type + dropped_locations
  Solver output: routes + final_dropped
```

In-house wins by going first. Sub-contract only fills what in-house could not. Greedy, not globally cost-optimal — acceptable in helper mode where the planner can manually swap routes before commit.

True cost-optimal mixing requires either solver-side cost weighting or a custom solver wrapper. Out of v1 scope.

## Sub-Contract Slot Expansion

Per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]], the [[Vehicle]] table stores one row per `(Subcontractor, VehicleType)` — one supply slot per partner per class. A partner may actually supply multiple trucks of that class on a given day; the request expresses this without schema change:

```json
{
  "subcontract_pool": [
    { "vehicle_id": 100, "slot_count": 3 },   // Partner X type-3 — 3 trucks today
    { "vehicle_id": 103, "slot_count": 1 }    // Partner Z type-3 — 1 truck today
  ]
}
```

Backend expands each entry into `slot_count` solver slots with IDs `sub_<vehicle_id>_<inst_idx>`:

```
sub_100_0, sub_100_1, sub_100_2, sub_103_0
```

Each carries the resolved capacity from the [[Vehicle]] row (override) or [[Vehicle Type]] (default).

Solver returns assignments using the synthetic ID. Backend parses prefix `sub_<id>_<idx>`, recovers the real `Vehicle.vehicle_id`, discards the instance index. Created `WorkOrderVehicle` row points to that one [[Vehicle]] row; the actual partner truck plate gets recorded later at execution time on `WorkOrder.subcontract_actual_plate`.

## Pickup-Split (ADR-039) Encoding

Pickup splits are pure execution-layer artefacts: they are created post-solver, at commit time, only when needed.

**Pre-solver encoding.** Pickup [[Order Location]]s are sent with `weight=0`, `volume=0`. Drops carry their actual weight and volume. The pickup-before-drop precedence is expressed via the solver's `sets` field:

```json
{
  "sets": {
    "ol_42_pickup": {
      "depot": <pickup_index>,
      "locations": [<drop_indexes>],
      "prerequisites": []
    }
  }
}
```

This avoids a phantom-capacity false-negative — a 2000kg pickup paired with two 950kg drops should not require a single 2000kg truck. Capacity is consumed at the drops, where the cargo actually rides.

**Post-solver split.** During commit, the system counts the distinct WOs that visit each pickup [[Order Location]]. If one WO, no split — the canonical pickup row receives one [[Work Order Stop]]. If N WOs, the system creates N execution-split children per [[ADR-039]] invariants (snapshot inheritance, per-child weight from the drops served by that WO, parent retains zero direct WorkOrderStops).

**Re-plan cleanup.** When `replan_mode=free_planned` deletes a planned WO, its child [[Order Location]]s (created by previous splits) are also deleted. The next commit regenerates child structure from scratch based on the new routing. Children carry no user data beyond snapshot inheritance, so this is safe.

## License Handling

The external solver has no concept of driver licences. The vehicle pool is **not** pre-filtered for licence eligibility. Rationale:

- Driver assignment is manual after VRP per [[Driver Management — Overview]] (#8).
- The soft-block at driver assignment time per [[ADR-026 — Vehicle Type License Requirement and Driver Filter]] is the existing enforcement point.
- Pre-filtering risks false negatives (override flow exists; roster context lives with the planner).

The staged plan response surfaces a per-route hint:

```json
{
  "vehicle_id": 12,
  "eligible_driver_count": 4,
  ...
}
```

When `eligible_driver_count = 0`, the planner is warned that no active driver in the roster can legitimately operate this vehicle today. They can re-pool before commit, override at assignment, or accept the route knowing they will need to handle licensing manually.

## Staged Plan Shape

```json
{
  "plan_id": "uuid-temp",
  "date": "2026-05-04",
  "buckets": [
    {
      "vehicle_type_id": 3,
      "routes": [
        {
          "vehicle_id": 10,
          "ownership": "owned",
          "subcontractor_id": null,
          "eligible_driver_count": 4,
          "stops": [
            { "order_location_id": 55, "sequence": 1, "planned_arrival": "2026-05-04T08:30:00+07:00" },
            { "order_location_id": 56, "sequence": 2, "planned_arrival": "2026-05-04T11:15:00+07:00" }
          ],
          "route": {
            "total_distance_km": 189.4,
            "estimated_duration_min": 222,
            "route_code": "abcd1234..."
          },
          "planned_start": "2026-05-04T08:00:00+07:00",
          "planned_end": "2026-05-04T13:00:00+07:00",
          "estimated_cost": 5670.00
        }
      ],
      "dropped_order_location_ids": [60, 61]
    }
  ],
  "warnings": [
    "OrderLocation 60: no vehicle of type 3 had capacity",
    "Subcontractor rate missing for (Partner X, type 3) — slot excluded"
  ]
}
```

`estimated_cost` is informational only — the canonical WO cost is computed at WO close per [[Integration — Order × Cost Ledger]]. For in-house: `Σ CPK_buckets × planned_distance_km`. For sub-contract: `SubcontractorRate.compute(planned_distance_km)`.

## Commit-Time Validation

Between plan and commit, another planner may have moved things. At commit:

1. Re-check each [[Order Location]]: still no [[Work Order Stop]] pointing to it (else conflict — except for the canonical pickup whose child rows we are about to create).
2. Re-check each [[Vehicle]]: not assigned to a different in-progress / planned WO with overlapping effective window per [[ADR-028]].
3. Re-check [[Subcontractor Rate]]: still valid for the planning date for every sub-contract slot used.

Any failure → return `409 Conflict` with details. Planner refreshes data and re-plans. The staged plan is discarded.

## Failure Modes

| Solver outcome | Wrapper behaviour |
|---|---|
| `200 OK` with empty `dropped_locations` | All locations planned. Routes appear in staged plan. |
| `200 OK` with non-empty `dropped_locations` | Partial success. Successful routes appear in staged plan; dropped IDs surface separately with reason. |
| `422 No solution found` | Bucket fails entirely. Bucket appears in staged plan with no routes; all bucket locations listed as dropped. Planner can adjust pool / orders / options. |
| Solver unreachable / timeout | Wrapper returns `502 Bad Gateway` with the bucket that failed. No partial commit. |

A staged plan with dropped locations is still committable — the planner accepts that those stops will need a follow-up plan or manual WO creation.

## Key Design Principles

1. **Helper, not primary.** Manual WO creation is the default path. VRP exists for batch optimisation when it pays off.
2. **Two-phase plan/commit.** A solver run never writes to the database. Every committed plan was explicitly approved by the planner.
3. **Bucket per vehicle type.** Honours `OrderLine.vehicle_type_id` until the solver supports per-location filters.
4. **In-house first.** Sub-contract fills gaps. Planner can override via pool selection.
5. **Pickup splits at commit.** Pre-solver encoding stays simple; split structure materialises only when actually needed.
6. **No silent enforcement.** Licence and capacity issues surface as warnings, not pre-filters.

## Out of Scope (v1)

- Driver auto-assignment (manual per [[Driver Management — Overview]]).
- Trailer pairing (manual per [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]]).
- Cross-vehicle-type merging (waits for solver upgrade).
- True cost-optimal mixing of in-house vs sub-contract (waits for solver cost-weight or custom wrapper).
- Per-location vehicle-type constraint flexibility (`none` / `soft` / `hard-list`) — current bucketing assumes hard-single only.
- Edit-staged-plan endpoint — staged plan is read-only in v1; planner re-runs to change.
- Persisted staged plans — held by FE; no `t_vrp_plan` table in v1.
- Special-equipment requirements (`requires_forklift`, `requires_reefer`) — see [[Unplanned Topics and Remaining Decisions]].
- Driver leave / weekly schedule respect — see [[Unplanned Topics and Remaining Decisions]].

## Key Decisions

- [[ADR-008 — WorkOrderStop as Movable Join]] — why VRP can re-plan freely
- [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped]] — why VRP route distance never feeds revenue
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — how cost rolls back through the movable join
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]] — soft-block pattern that replaces a pre-filter
- [[ADR-028 — Driver Vehicle Overlap Check via Effective Window]] — source of `occupied_windows`
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — single pool feeding the solver
- [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]] — why VRP returns tractor only
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]] — `estimated_cost` source for in-house routes
- [[ADR-033 — Work Order Date Anchored on driving_started_at]] — why planning-day handling is single-day
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]] — the post-commit split mechanism
- [[ADR-082 — Weight Volume Units, Capacity Resolution, and VRP Solver Scaling]] — kg/m³ units, the `?? ` capacity fallback, and the ×1000 solver integer scaling
- [[ADR-083 — Async VRP Planning via Job Queue]] — `/api/vrp/plan` is submit + poll (job queue), not a synchronous response

## Connects To

- [[Order Management — Overview]] — source of orders
- [[Work Order — Overview]] — what VRP materialises
- [[Driver Management — Overview]] — driver assignment happens after VRP
- [[Cost Ledger — Overview]] — supplies CPK + SubcontractorRate for `estimated_cost`
- [[Integration — Order × Work Order]] — manual creation flow that VRP supplements
- [[Model — Order to Work Order Chain]] — the spine VRP operates against
