# ADR-107 — Planner Route Authoring and Off-Route Deviation Alert

#decision #module/work-order #status/active #scope/saas

## Status

Active (2026-06-29), **saas branch** (proposed — pending build). Two capabilities
on one spine: a planner-facing **Route authoring workspace** that lets a human
draw/adjust a [[Work Order]]'s [[Route]] on a map, and an **off-route deviation
alert** that fires when a driver strays outside that route's corridor. The alert
half needs live GPS + the driver app + notifications, so the whole ADR is
**saas-only**; `iso` may take the authoring half alone (no alert) if wanted.

> **Amendment (2026-06-30) — driver-facing off-route push is now in scope (Phase 3).**
> The original ADR shipped the off-route alert to the **control tower only** and
> listed "driver-facing off-route push" as a Non-Goal. The mobile track has now
> reached this work, so Phase 3 below promotes it to in-scope: the same
> `route.deviation` event also notifies the **assigned driver's own device**
> ("you've gone off route"). This is additive — the dispatcher alert is unchanged;
> a second `AUDIENCE_ASSIGNEE` notification type is added off the same event. The
> corresponding Non-Goal is struck below.

Builds directly on:
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface|ADR-086]] — the routing-engine abstraction (`compute_route` / snap-to-road).
- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] — the eta-worker tick + outbox the alert rides.
- [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)|ADR-091]] — the notification consumer + channels.

**Generalizes [[ADR-104 — Package Scanning, Load Manifest, and Geofence Departure Alert|ADR-104]] Phase 2.** ADR-104 P2 is a depot
*geofence* (point-in-circle) check on the eta-worker. The off-route check here is
the same evaluator pattern with a different geometry — *point-to-polyline*
distance against the planned route corridor instead of point-to-depot-centre.
Reuses the same per-tick GPS pull, tenant scoping, prev-tick blob, and outbox
emit.

**Phased.**
- **Phase 1 — Route authoring.** The multi-WO Route Planner workspace, the
  `source` + `corridor_m` columns on `Route`, and the re-compute guard. Ships
  standalone value (planners can fix bad VRP polylines) with no GPS dependency.
- **Phase 2 — Off-route alert.** The point-to-polyline check on the eta-worker
  → `route.deviation` event → `driver.off_route` notification. Depends on Phase 1
  only for the per-route corridor override; works on the tenant default alone.
- **Phase 3 — Driver-facing off-route push (mobile track, in scope as of the
  2026-06-30 amendment).** The same `route.deviation` event also pushes to the
  *assigned driver's* device via a second `AUDIENCE_ASSIGNEE` notification type.
  Depends on Phase 2's event; the driver app already consumes the ADR-091 FCM
  pipeline, so the only new work is the BE assignee-type + a `type_code` dispatch
  in the app.

> **Build status (2026-06-29).** **Phase 1 built** on `saas-dev` (uncommitted),
> migration `a107routeauthor` **not yet applied** (needs MySQL). BE: `Route` gains
> `source` / `corridor_m` / `authored_by`; `upsert_route` stamps `source=planner`
> + enforces the re-compute guard; new `GET /api/work_orders/route_planner?date=`
> (slim WO+route+stops payload). FE: `RoutePlannerPage` workspace
> (`/work_order/planner/routes`, launched from PlannerPage) — multi-WO canvas with
> a native editable polyline (drag vertices) + snap-to-road + per-route corridor
> input. 5 new BE tests (full suite 128 green); FE tsc clean.
>
> **Phase 2 built (2026-06-29)**, same branch, no new migration. BE: `eta_service`
> now decodes the WO's planned `Route.polyline` and computes point-to-polyline
> distance (`app/services/eta/geo.py` — pure decoder + equirectangular
> point-to-segment) against `Route.corridor_m ?? tenant default`; blob gains
> `off_route` / `off_route_distance_m` / `corridor_m`; `_project_and_emit` adds the
> `route.deviation:{wo}` crossing (hysteresis via `emitted_flags`, gated by the
> existing `ETA_EMIT_EVENTS`). New `driver.off_route` notification type +
> `route.deviation → driver.off_route` mapping (dispatchers, `CONTROL_TOWER.view`,
> inapp+push+line). Tenant default = new `route_deviation_corridor_m` setting
> (seed, default 300 m) + `ETA_DEVIATION_CORRIDOR_M` config fallback. FE: control
> tower shows an "นอกเส้นทาง" badge (the blob field rides `/fleet/live`
> unchanged). 9 new BE tests (full suite **137 green**); FE tsc clean.
>
> **Phase 3 (2026-06-30) — in progress, mobile track.** Driver-facing off-route
> push promoted from Non-Goal to in-scope (see amendment above). BE: a second
> notification type off the same `route.deviation` event with
> `audience=AUDIENCE_ASSIGNEE` (mirrors `wo.assigned`); the existing dispatcher
> `driver.off_route` type is unchanged. Mobile: `type_code` dispatch in
> `fcm_service` + a driver-facing alert and in-app label. The Flutter route-map
> work (drawing `Route.polyline` + stops) lands on the same mobile track.

## Context

Two operator asks, both landing on the same planned-path geometry:

1. **"Let me draw the route."** VRP / ORS sometimes produces a polyline the
   planner knows is wrong (a closed road, a preferred lane, a customer's required
   gate). Today [[Route]] is **computed-only** — the only human edit is pasting a
   raw encoded polyline into `RouteModal`, which is unusable. Planners want to
   adjust the line on a map, and to see **several WOs at once** while doing it
   (routes interact — you plan them as a set, not one modal at a time).

2. **"Tell me when a driver goes off route."** We already alert on late ETA
   (`driver.running_late`). The symmetric ask: alert when the live GPS dot leaves
   the planned path by more than a tolerance — same control-tower audience, same
   delivery channels.

These compose: the route the planner authors in (1) **is** the reference corridor
the alert in (2) measures against. Building them together means the corridor is a
first-class, human-controlled property of the route rather than a guessed global.

### Why a new workspace, not a per-WO modal
A per-WO route modal can't show route *interaction* and forces one-at-a-time
editing. The Pricing/Planner Console already proves the multi-entity-on-one-canvas
pattern (`PlannerMap` draw modes, `TMSMap` multi-route render, ORS snap-to-road).
A **Route Planner** workspace — a Console sibling — loads a day's WOs onto one map,
colour-codes them, and lets the planner pick one to edit while the others stay
visible for context.

### Route stays per-WO geometry — but gains a provenance
This does **not** introduce a reusable named-route library. [[Service]] already
owns the per-customer *template* concept; an order-time route is and remains
per-WorkOrder [[Route]] geometry. The only conceptual shift: [[Route]] becomes
**computed-or-authored** rather than computed-only. That shift needs a provenance
flag so a later re-compute doesn't silently erase a planner's work (see Decision).

## Decision — Phase 1 (Route authoring)

### 1. `Route` gains provenance + corridor (`m_route`)

Two columns on the existing Route table; no new table.

| Field | Type | Note |
|---|---|---|
| `source` | enum `computed \| planner` | default `computed`. Set to `planner` when authored in the workspace. |
| `corridor_m` | Numeric, nullable | per-route off-route half-width override (metres). Null → tenant default (Phase 2). Mirrors `PlannerArea.buffer_m`. |

`polyline`, `total_distance_km`, `estimated_duration_min`, `computed_at` stay as
they are. When the planner saves an authored route, the snapped geometry's
**distance and duration are recomputed** from the routing provider's segment
metrics so the stored numbers stay honest — `source=planner` does not mean stale
metrics, only a human-shaped line. Authoring stamps `computed_at` (reuse) and the
audit columns if/when `Route` carries `AuditMixin`; if it does not today, add
`updated_by`/`updated_date` so "who last drew this" is answerable.

### 2. The re-compute guard (the one real semantic rule)

`planning_service.compute_route()` overwrites `Route` on draft save / re-plan
today. New rule: **a `source=planner` route is never silently overwritten.** A
re-compute against a planner-authored route must either skip it or require an
explicit `force=true` (which resets `source` to `computed`). This is the whole
point of the `source` flag — it makes "the planner drew this on purpose"
survivable across the next VRP run.

### 3. Route Planner workspace (web)

A new Console-sibling screen (`modules/WorkOrder/.../RoutePlanner` or a peer of the
Pricing Console), gated on a route-edit permission (reuse `WORK_DASHBOARD.view` for
read; a `WORK_ORDER.edit`-class gate for save).

- **Load** — pick a plan date; fetch that day's WOs (`PLANNED / ACCEPTED /
  IN_PROGRESS`) with their current `Route` polyline (straight-line fallback when a
  WO has no route yet, same as `VrpRouteMap`).
- **See all at once** — render every WO on one `TMSMap`, colour-coded, with stop
  markers. A side list toggles WO visibility and selects the edit target.
- **Edit one** — the route is edited as a **handful of waypoints**, never the
  exploded road geometry. Entering edit seeds draggable handles from the route's
  saved `waypoints` (or, first time, the WO's stops). Drag / insert / remove
  waypoints; the dense **road line is snapped from just those waypoints** via the
  `computeRoute` ORS proxy (`[lng,lat]`) and shown as a read-only preview. Auto-
  snaps (debounced) on each edit, with straight-line fallback if snap fails. The
  waypoints are persisted (`Route.waypoints`) so a re-edit reloads the few handles
  rather than re-exploding the polyline. **This waypoint/geometry split is what
  keeps the snap request small — sending the dense polyline back to OSRM was
  overrunning the URL limit (412 "Request URL too large").**
- **Set corridor** — a per-route `corridor_m` control (default shown from the
  tenant setting; override here).
- **Save** — `PUT /api/work-orders/{id}/route` with `{ polyline,
  total_distance_km, estimated_duration_min, corridor_m }`; service sets
  `source=planner`, persists, returns the updated Route.

Drag-vertex + snap-to-road is the chosen editing power (not list-only reorder, not
unconstrained freehand) — it gives real path control while keeping the line
driveable.

## Decision — Phase 2 (off-route deviation alert)

A strict addition to the eta-worker loop (`app/services/eta/eval_job.py` →
`eta_service.py`), exactly as ADR-104 P2 is. Per active WO, per tick, the worker
already pulls the live GPS fix and holds the prev-tick blob. Add:

1. **Decode the planned corridor.** Decode `Route.polyline` for the WO (skip WOs
   with no route). Compute the **minimum point-to-polyline distance** from the live
   `(lat, lng)` to the route's segments — a small new geo helper
   (point-to-segment, built on the ADR-100 haversine
   `work_order_stop_checkin_service._haversine_m`).
2. **Threshold = `Route.corridor_m ?? tenant default`.** The tenant default is a
   tenant-template setting (`route_deviation_corridor_m`, with the `999999`
   sentinel fallback), per the SaaS tenant-settings pattern. So: **template
   setting + per-route override** — the planner tightens/loosens individual routes,
   the tenant sets the house default.
3. **Hysteresis.** Carry an `off_route` flag in the live blob (the prev-tick
   pattern). Fire once on the *crossing* into deviation (out-of-corridor for N
   consecutive ticks / a dwell debounce), not every tick — same discipline as
   `eta.slipped`. Clear on return inside the corridor.
4. **Emit.** On the crossing, `outbox_service.enqueue('route.deviation', …)` with
   payload `{ work_order_id, distance_m, corridor_m, lat, lng, nearest_stop_id }`,
   gated by the existing `ETA_EMIT_EVENTS` flag.

### Notification type

Register `route.deviation` → `driver.off_route` in the notification registry,
mirroring `driver.running_late`:

| field | value |
|---|---|
| `type_code` | `driver.off_route` |
| source event | `route.deviation` |
| audience | ROLE_SCOPED — dispatchers with `CONTROL_TOWER.view` |
| channels | inapp + push + line |
| toggleable | tenant-toggleable (default ON) |
| entity | `work_order` / WO id |

v1 audience is the **control tower (dispatchers)**, matching `driver.running_late`.
Notifying the *driver* on their own device is added in Phase 3 below.

## Decision — Phase 3 (driver-facing off-route push)

*Added by the 2026-06-30 amendment. Mobile track.*

The driver should know on their own device when they have strayed off the planned
route — not only the tower. This is a second consumer of the **same**
`route.deviation` event Phase 2 already emits; no new worker logic, no new event,
no schema change.

### 1. A second notification type (assignee audience)

Register a second type off `route.deviation`, alongside the existing dispatcher
type. The event→type mapping becomes one-to-many (the registry resolves both types
per crossing; if the mapping is 1:1 today, generalize it to a list).

| field | dispatcher type (existing) | driver type (new) |
|---|---|---|
| `type_code` | `driver.off_route` | `driver.off_route_self` |
| source event | `route.deviation` | `route.deviation` |
| audience | ROLE_SCOPED — `CONTROL_TOWER.view` | `AUDIENCE_ASSIGNEE` — the WO's assigned driver |
| channels | inapp + push + line | inapp + push |
| toggleable | tenant-toggleable (default ON) | tenant-toggleable (default ON) |
| entity | `work_order` / WO id | `work_order` / WO id |
| render | 3rd-person ("คนขับ … ออกนอกเส้นทาง") | 2nd-person ("คุณออกนอกเส้นทาง …") |

`AUDIENCE_ASSIGNEE` resolution + the FCM/inapp delivery already exist (this is how
`wo.assigned` reaches the driver). The driver type carries the same
`{entity_type: work_order, entity_id}` payload, so the device deep-links to the WO
exactly like `wo.assigned`. `line` is omitted for the driver type (drivers use the
app, not an OA).

### 2. Mobile consumption

The app already receives the FCM data block `{notification_id, type_code,
entity_type, entity_id}` and the in-app notification box. Today routing keys only
on `entity_type == 'work_order'`; Phase 3 adds **`type_code`-based dispatch** so
`driver.off_route_self` raises a distinct driver-facing alert (banner/dialog
"คุณออกนอกเส้นทาง") while still deep-linking to the WO, plus an icon/label for the
type in the in-app box. No new endpoint — pure consumer work on the existing
pipeline.

```mermaid
flowchart TD
    subgraph P1["Phase 1 · Route authoring · web"]
        A["Route Planner workspace<br/>day's WOs on one TMSMap"]:::p1
        B["Drag vertices + snap-to-road<br/>reuse PlannerMap route mode"]:::p1
        C["PUT /work-orders/{id}/route<br/>source=planner · corridor_m"]:::p1
        A --> B --> C
        C -. "guards" .-> R["compute_route() skips<br/>source=planner unless force"]:::p1
    end

    subgraph P2["Phase 2 · Off-route alert · eta-worker"]
        D["eta-worker tick · live GPS<br/>existing ADR-089 loop"]:::p2
        E{"min point-to-polyline dist<br/> > corridor_m ?? tenant default ?"}:::p2
        F["route.deviation → outbox<br/>(hysteresis: once per crossing)"]:::p2
        G["Noti driver.off_route<br/>dispatchers · CONTROL_TOWER.view"]:::p2
        D --> E
        E -- "yes, crossing" --> F --> G
        E -- "no / still out" --> D
    end

    C -. "authored polyline = corridor" .-> E

    classDef p1 fill:#dcfce7,stroke:#22c55e,color:#14532d;
    classDef p2 fill:#fef9c3,stroke:#eab308,color:#713f12;
```

## Consequences

- [[Route]] becomes **computed-or-authored**. The concept doc gains a "Provenance"
  note and the `source` / `corridor_m` fields; the re-compute guard is the rule
  that makes authoring durable. (Route.md to be amended on build.)
- Planners get a real route-fixing tool on the existing map stack — no new map
  library, reusing `TMSMap`, `PlannerMap` route mode, and the ORS `computeRoute`
  proxy. The multi-WO canvas also surfaces route interaction the per-WO views hide.
- The off-route alert is an **addition to the eta-worker loop** (one polyline
  decode + a point-to-segment distance + one cached threshold), not new
  infrastructure — the symmetric twin of ADR-104 P2's geofence check. It can be
  cut or deferred without touching Phase 1.
- The corridor is **human-controlled, two-level** (tenant default + per-route),
  reusing the `PlannerArea.buffer_m` precedent and the tenant-settings pattern.
- The only new schema is two columns on `m_route`; the only new behaviour is one
  notification type and one worker check.

## Non-Goals (deferred)

- **Reusable named-route library / templates** — that is [[Service]] (per-customer)
  and is out of scope; this ADR keeps routes per-WorkOrder geometry.
- ~~**Driver-facing off-route push** — notifying the driver's own device ("you are
  off route") is a mobile-track concern, deferred with the rest of mobile.~~
  **Promoted to in-scope (Phase 3) by the 2026-06-30 amendment.**
- **Auto-rerouting / re-optimization on deviation** — alert only, never a route
  change. (You cannot redraw a moving truck's plan from the tower in v1.)
- **Blocking** — off-route is an alert, never a block (same stance as ADR-104 P2).
- **Matching against the *driven* track** — the corridor is the *planned* Route
  polyline, not the map-matched actual path (that is ADR-086's reconstruction, a
  different artifact).

## Open Questions

- **Whole route vs remaining legs.** Should the point-to-polyline distance measure
  against the entire route polyline, or only the portion ahead of the driver's
  next stop? Whole-polyline is simpler and self-corrects (the driver is always near
  *some* point of the line), but a route that doubles back near itself could mask a
  real deviation. Lean whole-polyline for v1; revisit if false-negatives show up.
- **Hysteresis tuning.** N consecutive out-of-corridor ticks and/or a metres-beyond
  margin before firing, to avoid flapping at corridor edges and GPS jitter (reuse
  the ADR-100 radius debounce thinking).
- **Tenant default value.** Starting `route_deviation_corridor_m` — 200 m? 300 m?
  Set a conservative default and let tenants tune.
- **Re-plan UX.** When VRP re-plans a day that contains planner-authored routes,
  does it warn-and-preserve, or offer force-recompute per WO? The guard makes
  preserve the default; the UX for overriding it is a build detail.
- **Authoring on IN_PROGRESS WOs.** Editing the route of a WO a driver is already
  running mid-trip — allowed (it just moves the corridor), but worth a confirm in
  the UI.
