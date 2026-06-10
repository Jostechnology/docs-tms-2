# ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding

#decision #module/work-order #module/vrp #status/active

## Status

Accepted. Amends [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]] §Constraints — the active tractor row may now be **typed** (bound to a `vehicle_type_id` with a null `vehicle_id`) while the Work Order is `planned`, instead of always requiring a concrete vehicle. Resolves the unspecified-slot-at-commit gap left open by [[ADR-082 — Weight Volume Units, Capacity Resolution, and VRP Solver Scaling]] and the commit contract in [[ADR-083 — Async VRP Planning via Job Queue]]. Builds on the vehicle-type cost estimate (`trip_cost_service.estimate_trip_cost_for_type`).

## Context

[[ADR-082]] introduced **unspecified slots** in the VRP planner — type-only capacity the operator adds without naming a specific vehicle. The solver returns routes for those slots with no concrete vehicle (`kind = "unspecified"`, `vehicle_id = null`, `slot_id = "unspec_<vt>_<n>"`).

Today nothing can be done with such a route. The commit path (`vrp/commit_service._commit_one_route`) hard-rejects a null `vehicle_id`, and the planner UI blocks the commit button with a "go back and pick a real vehicle" warning — but **no screen lets the planner assign a vehicle to a slot**. The result: a planner who planned by type cannot create Work Orders at all without re-planning with specific vehicles.

This is the wrong forcing point. Operators routinely plan capacity by **type** ("I need three 6-wheelers for this lane tomorrow") and decide *which* truck closer to execution — at the yard, at dispatch, the morning of. Forcing a concrete vehicle at plan time is premature precision and produces churn when the named truck changes before the trip runs.

Two facts shape the fix:

- [[ADR-030]] removed `WorkOrder.vehicle_id` in favour of the [[Work Order Vehicle]] junction and mandates **exactly one `role = tractor` row** per WO. A vehicle-*less* WO (no junction row) would violate that invariant — and `WorkOrder` has no `vehicle_type_id` column, so the intended type would have nowhere to live.
- The cost layer now estimates a trip from a **vehicle type** (the average across the type's active in-house vehicles, `estimate_trip_cost_for_type`). A typed-but-unbound WO therefore already has a meaningful planned cost — the thing that previously made an unbound WO useless is solved.

So the junction row should still exist for an unspecified slot; it should simply point at a **type** until a real vehicle is bound. The "exactly one tractor row" invariant is preserved; only what the row references is relaxed.

Out of scope: subcontract WOs (always carry a concrete partner-rig Vehicle per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]), trailer rows, and mid-trip swaps (only happen `in_progress`, always bound).

## Decision

### 1. The tractor row may be BOUND or TYPED

[[Work Order Vehicle]] gains a nullable `vehicle_type_id`, and `vehicle_id` becomes nullable. A tractor row is exactly one of two states:

- **BOUND** — `vehicle_id` set, `vehicle_type_id` ignored. The status quo. A concrete vehicle is assigned.
- **TYPED** — `vehicle_id` null, `vehicle_type_id` set. A placeholder for "a vehicle of this type, to be named later."

The [[ADR-030]] invariant is unchanged in shape: **exactly one `role = tractor` row per WO where `removed_at IS NULL`.** The row always exists; a TYPED row simply defers which asset it names. Trailer rows are always BOUND (no typed trailers in v1).

### 2. Commit materialises a TYPED tractor for unspecified slots

`vrp/commit_service` stops rejecting null-vehicle routes. Per route:

- `kind = "specific"` → BOUND tractor (unchanged).
- `kind = "subcontract"` → BOUND tractor at the partner rig slot (unchanged, [[ADR-029]]).
- `kind = "unspecified"` → **TYPED tractor** with `vehicle_type_id` taken from the route's bucket, `vehicle_id = null`. The Work Order is created `planned` exactly as today.

The route's `vehicle_type_id` is threaded from the staged-plan bucket at commit time (the flattened route dict does not currently carry it).

### 3. Start gate requires a BOUND tractor

The `planned → in_progress` transition (`work_order_service.start_work_order`) already requires "a tractor and a main driver." Sharpen it: the active tractor row must be **BOUND** (`vehicle_id IS NOT NULL`). A TYPED slot fails the gate with:

> `"ไม่สามารถเริ่มงานได้: slot รถยังเป็นประเภทรถ ยังไม่ได้เลือกรถจริง"`
> (Cannot start: the tractor slot is still a vehicle type — assign a real vehicle first.)

This is the  hsingle hard requirement that survives: **a real vehicle is mandatory to start working, never to plan.** The driver gate and the [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate]] gate are unchanged and run after it (so neither ever sees a typed slot).

### 4. Vehicle assignment binds a TYPED slot

A new operation binds a concrete vehicle to a TYPED tractor slot: set `vehicle_id`, keep `vehicle_type_id` for provenance, run the [[ADR-028 — Driver and Vehicle Overlap Soft-Block]] overlap re-check (the slot booked no real asset before, so binding is the first moment a conflict can exist). Allowed only while the WO is `planned`. Exposed two ways:

- **VRP wizard, step 3** — a per-route vehicle picker (mirror of the existing driver picker) lets the planner resolve a slot before committing, if they want concrete assignment up front.
- **Work Order detail** — an "assign vehicle" action on a planned WO whose tractor is TYPED, for the assign-at-dispatch flow.

Both call the same assignment service. Binding a vehicle that mismatches the slot's `vehicle_type_id` is allowed but surfaces a soft warning (the planner may legitimately substitute).

### 5. Cost: typed plans cost by type, bound plans cost by vehicle

- **TYPED, planned** — planned cost uses `estimate_trip_cost_for_type(vehicle_type_id, …)`: the average over the type's active in-house vehicles, driver cost added once. This is the estimate the VRP staged plan already shows for unspecified slots.
- **BOUND** — the specific vehicle's cost (existing `estimate_trip_cost` / `wo_cost_service` paths).
- **Actual cost at close** — always a BOUND tractor (the start gate guarantees it), so the actual/posting path (`wo_cost_service`, `actual_cost_service`) is unaffected and never has to reason about a typed slot.

### 6. License and overlap on typed slots

- **License** ([[ADR-026 — Vehicle Type License Requirement and Driver Filter]]) reads the tractor's `vehicle_type_id` for the requirement. A TYPED slot exposes that directly — eligibility is if anything cleaner.
- **Overlap** ([[ADR-028]]) only applies to **BOUND** rows. A TYPED slot books no physical asset, so it cannot double-book one; the overlap check fires at bind time (step 3 or assign-on-detail) and at commit for `specific` routes, exactly as before.

### 7. Read paths tolerate a null tractor vehicle on planned WOs

Any reader that resolves "the tractor's vehicle" must tolerate `vehicle_id = null` on a `planned` WO:

- **Serialization** (WO detail/list schemas) shows the `vehicle_type` and an `unassigned` vehicle marker instead of a plate.
- **`planning_service`** displays planned WOs and must not assume a plate.
- **Reports, billing, cost close** run on `in_progress`/closed WOs only, where the start gate guarantees a BOUND tractor — so they are unaffected and need no change. This is audited, not assumed.

### 8. Schema and migration

| Change | Detail |
|---|---|
| `m_work_order_vehicle.vehicle_id` | `nullable=False` → `nullable=True` |
| `m_work_order_vehicle.vehicle_type_id` | new nullable FK → `m_vehicle_type.vehicle_type_id`, `ondelete='RESTRICT'` |
| Check (logical) | a `tractor` row is BOUND (`vehicle_id` not null) **or** TYPED (`vehicle_type_id` not null); never neither |

No backfill — existing rows are all BOUND (`vehicle_id` set, `vehicle_type_id` null), which is valid under the new shape. The `(work_order_id, vehicle_id)` unique constraint tolerates one null `vehicle_id` per WO on most engines; if MySQL semantics require it, scope uniqueness to non-null `vehicle_id` only.

### 9. Front-end consequences

- Step 3 (`Step3RoutesSummary`) gains a vehicle `react-select` per route, populated from assignable in-house vehicles of the route's type for the plan date. Picking one flips the route to `specific`.
- Step 5 (`Step5Commit`) drops the `hasUnspecified` block — unspecified routes are now committable.
- Work Order detail shows an "unassigned — \<type\>" state for a TYPED tractor and an **Assign vehicle** action; the start control stays disabled until a vehicle is bound, with a clear reason.

## Consequences

- **Good.** Planners can plan by type and commit immediately — vehicle naming moves to where the real decision is made (dispatch), not where the plan is drafted.
- **Good.** [[ADR-030]]'s one-tractor invariant is preserved; the junction row always exists. No vehicle-less WO, no orphaned type.
- **Good.** The hard safety line is unmoved and explicit: **a real vehicle is required to start work**, enforced at one gate.
- **Good.** Reuses the vehicle-type cost estimate already shipped — a typed WO has a real planned cost, not a stub.
- **Good.** The previously-impossible "assign the truck the morning of" flow is now first-class.
- **Tradeoff.** `wov.vehicle_id` becomes nullable — read paths that resolve the tractor on a *planned* WO must be None-safe. Bounded: almost every consumer runs post-start. Audited per §7.
- **Tradeoff.** One schema migration (nullable + new FK). One-shot, no backfill.
- **Tradeoff.** A small new assignment surface (service + endpoint + two UI entry points). Localised to work-order assignment.
- **Tradeoff.** A bound vehicle may differ from the slot's planned type (substitution). Allowed by design; surfaced as a soft warning, mirroring [[ADR-028]]'s override ergonomics.

## Related

- [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]] — amended by this ADR (§Constraints)
- [[ADR-082 — Weight Volume Units, Capacity Resolution, and VRP Solver Scaling]] — unspecified slots originate here
- [[ADR-083 — Async VRP Planning via Job Queue]] — the commit contract this completes
- [[ADR-028 — Driver and Vehicle Overlap Soft-Block]] — overlap re-check at bind time
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]] — license reads the tractor's type
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — subcontract tractors stay BOUND
- [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate]] — start gate composes after the bound-vehicle gate
- [[Work Order Vehicle]]
- [[Work Order]]
- [[Vehicle Type]]
