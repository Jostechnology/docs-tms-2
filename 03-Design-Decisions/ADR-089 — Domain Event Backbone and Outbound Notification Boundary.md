# ADR-089 — Domain Event Backbone and Outbound Notification Boundary

#decision #status/active

## Status

Accepted. Establishes the integration foundation by which the TMS announces trip progress to the outside world, and fixes the boundary between TMS core and any outbound channel (LINE first, others later).

Triggered by the LINE Official Account capability: the SaaS already brokers a central LINE provider that each tenant hooks their own OA into (see [[project_subscription_integration|Subscription / SaaS integration]] for where per-tenant config lives). The question "what do we push, and how does the TMS feed it?" forced the architectural decision recorded here. Sits directly under [[ADR-087 — TMS Scope and Non-Goals]] — this is the *integrate-at-the-edge* mechanism that ADR-087 calls for.

**Amendment 2026-06-09** — piece 3 (projection evaluator) and the control-tower read path are now specified against the `saas-dev` runtime; the recomputed ETA is cached in Redis with a TTL, not written to a durable snapshot table. See [Amendment 2026-06-09](#amendment-2026-06-09--projection-evaluator-live-eta-cache-and-control-tower-read-path) at the foot of this ADR.

## Context

The TMS knows, moment to moment, what is happening on every trip: a Work Order starts, a driver checks in, a stop is delivered with ePOD, a stop fails, an ETA slips past the promised window. That knowledge has commercial value the instant it can leave the system — a consignee notified "driver arriving, ETA 14:00" over LINE is the single most-loved feature in Thai B2B2C logistics.

Three things must be true for that to work without corrupting the core:

1. **The core must not know about LINE.** LINE webhook semantics, channel access tokens, push quota, message rendering — none of it belongs in the Order/WorkOrder spine. Today it's LINE; tomorrow it's SMS, email, a customer webhook, a dashboard. The core should emit *what happened*, not *who to tell or how*.

2. **Events must not be lost.** A "delivered" notification that silently fails to fire is worse than no feature — it erodes trust. The mechanism that turns a state change into an event must be as reliable as the state change itself.

3. **Two different kinds of "event" exist, and conflating them breaks the second kind.** Most events are *state transitions* (a row changed). But the most valuable exception signals — "running late," "stalled, no check-in" — are *projections*: nothing transitioned, the condition emerges from the passage of time. These cannot be emitted from a transaction handler.

There is also a standing temptation to jump straight to Kafka / a message broker. At current scale (single Flask + MySQL app, [[project_tms_rebuild|see stack]]) that buys fan-out, replay, and throughput we do not yet need, at the cost of infrastructure we would have to run and monitor. The durable asset is the **event contract**, not the pipe beneath it.

## Decision

**The TMS publishes a typed stream of domain events. Outbound channels are consumers that hang off that stream and never touch core tables. The transport is a MySQL transactional outbox now, broker-swappable later.**

The foundation is three separable pieces. Build them in this order.

### 1. The event contract (the durable part)

A typed taxonomy of trip events. This is the interface every consumer codes against; getting it right matters more than any transport choice. Two classes:

**Transition events** — a real row changed; emit at the originating transaction.

| Event | Source | Carries |
|---|---|---|
| `wo.started` | Work Order start gate ([[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate\|BEWAGON]] pass) | wo_id, vehicle, driver, tenant |
| `stop.arrived` | per-stop check-in ([[ADR-060 — Stop Checkin with Ambiguous Location Tolerance\|ADR-060]]) | stop_id, order_location_id, at |
| `stop.load_start` / `stop.load_end` | detention lifecycle ([[ADR-087 — TMS Scope and Non-Goals]] #6) | stop_id, at |
| `stop.delivered` | stop → `done` + [[Stop Evidence]] | stop_id, ePOD ref, at |
| `stop.failed` | stop → `failed` | stop_id, reason |
| `stop.departed` | detention lifecycle | stop_id, at |

**Projection events** — nothing transitioned; a condition emerged over time. Emitted by an evaluator (see piece 3), not a transaction.

| Event | Condition |
|---|---|
| `eta.slipped` | recomputed ETA crosses promised window (`close_time` / `appointment_at` per [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops\|ADR-045]]) |
| `stop.projected_miss` | ETA projects arrival after the committed appointment |
| `stop.stalled` | no check-in / no GPS movement past threshold |

Event payloads carry **IDs and scalars only** — never SQLAlchemy objects, never nested order graphs. A consumer that needs more rehydrates via the normal read path. Every event carries `tenant_id` so the consumer can resolve which tenant's OA / channel to use.

### 2. Transactional outbox (the reliable transport)

Emitting an event is **writing a row to an `outbox` table in the same DB transaction as the domain change**. Stop flips to `done` and the `stop.delivered` row insert commit together, atomically — one commit, or neither.

A **relay worker** polls the outbox, hands undelivered events to registered consumers, and marks them sent (with retry + dead-letter on repeated failure).

- No lost events — the classic failure ("emit after commit," where the process dies between commit and emit) is structurally impossible here.
- No new infrastructure — a table and a worker loop under the existing Gunicorn / Docker runtime.
- **Broker-swappable** — when real fan-out / replay / throughput is needed, the relay worker changes its *output* to Kafka or similar and **nothing upstream changes**, because the contract (piece 1) was the foundation, not the transport. Deferring the broker is the decision, not rejecting it.

### 3. Projection evaluator (the exception engine)

A periodic worker (every N minutes) that recomputes ETA-vs-promised-window across active stops using the GPS + routing engine ([[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface\|ADR-086]]) and emits `eta.slipped` / `stop.projected_miss` / `stop.stalled` when a threshold trips, with hysteresis so it fires once per crossing, not every tick. This is the engine behind the control-tower exception view ([[ADR-087 — TMS Scope and Non-Goals]] #3). It writes to the same outbox, so projection and transition events share one delivery path.

### The consumer / channel boundary

A consumer subscribes to event types and does its own thing. The **LINE notification adapter** is the first consumer:

- Resolves `tenant_id` → that tenant's OA, routing through the **central LINE provider** (provider-as-main-webhook; see the rationale below and in the discussion that produced this ADR).
- Renders the message (Thai copy, tracking link, ePOD image).
- Calls the provider's push API; the provider owns channel tokens, signature, quota, retries.

The adapter lives at the edge. It imports the event contract, not the Order models. Per-tenant OA mapping lives with tenant/subscription config, **not** in the Order layer — the [[ADR-087 — TMS Scope and Non-Goals]] terminology guard applies: no channel identifiers leak into the trip spine.

### Provider vs. direct API (recorded)

Outbound push through the **central provider** is the default, not a per-tenant webhook exposed from our API. One integration for N tenants; the provider brokers each tenant's channel access token, signature secret, and push quota; smaller public-surface and no per-channel secret rotation on our side. Direct API exposure is reconsidered only for rich two-way conversational logic the provider can't model — out of scope for a notifications-first feature.

## Consequences

- **The core stays clean.** Trip code emits events and forgets them. Adding SMS, email, a customer-facing webhook, or a dashboard is "write another consumer," never a core change.
- **No premature broker.** We run a table and two workers, not a Kafka cluster, until measured load says otherwise — and the migration path is pre-paid by the contract.
- **Lateness becomes a first-class signal.** The projection evaluator makes "will miss the window" a discrete, push-able event instead of something only visible by staring at a map.
- **First feature is unblocked.** LINE consignee notifications (arriving / delivered + ePOD / exception) sit directly on `stop.arrived`, `stop.delivered`, `stop.projected_miss`.
- **Tradeoff — outbox polling latency.** A polling relay adds seconds of delay vs. a push broker. Fine for delivery notifications; revisit cadence if a future consumer needs sub-second.
- **Tradeoff — evaluator cost.** Recomputing ETAs on a loop costs routing-engine calls; scope it to active, in-window stops and cache per [[ADR-002 — Compute on Read, Cache When Needed]].
- **Discipline required.** The event contract must be guarded like an API: additive changes, versioned payloads, no leaking ORM objects. A sloppy contract re-couples everything it was meant to decouple.

## Amendment 2026-06-09 — Projection evaluator, live-ETA cache, and control-tower read path

Piece 3 (the projection evaluator) and the control-tower read path are now specified against the `saas-dev` runtime. This fixes the three questions piece 3 left open — *where the ETA is computed, where it lives, and how the control tower reads it* — and corrects one thing the original wording implied: the recomputed ETA is **cached in Redis with a TTL**, not persisted to a snapshot table. The durable asset is still the *event*, exactly as the original decision states.

### GPS service is a sensor; the TMS worker is the brain

The GPS service ([[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface|ADR-086]], the `MySQLGpsStore` variant) stores raw pings, latest position, and a map-matched track, keyed by an opaque `work_order_id`. It knows nothing about stops, windows, tenants, or customers, and stays that way (the [[ADR-087 — TMS Scope and Non-Goals]] boundary). ETA needs the stop sequence, each stop's `OrderLocation` lat/lng, and the promised window (`close_time` / `appointment_at`) — all TMS-side. So **ETA is computed in the TMS, never in the GPS service**, and the TMS consumes GPS over **HTTP** (`GET /gps/latest/{work_order_id}`, `GET /gps/track/{work_order_id}`), not by reading the GPS DB — the `GpsStore` abstraction exists precisely so consumers don't couple to its schema.

The join key is `work_order_id`. The driver mobile app pushes the TMS integer `work_order_id` PK to the GPS service; it is a global autoincrement (and `work_order_code` is globally unique), so the GPS key resolves to exactly one Work Order with no cross-tenant ambiguity.

### The evaluator is a fourth worker container, tenant-looped

The evaluator runs as `flask eta-worker --forever`, a new sidecar copying the `tms-2-dispatcher` poll-loop shape (a `@app.cli.command` + a long-lived container). It invents no infrastructure — Redis, RQ, the worker-container pattern, and the outbox already exist on `saas-dev`.

Each tick (default 30–60 s):

1. In system context (no `g.group_id` → tenant auto-filter off), collect the tenants that have active Work Orders.
2. For each tenant, under `with app.app_context(): g.group_id = tid` — the exact pattern `app/services/vrp/plan_job.py` already uses — read that tenant's active WOs + stops + windows (auto-scoped by `GroupScopedMixin`), pull GPS `/latest` per WO, compute ETA-to-remaining-stops via `get_routing_provider().matrix(...)`, write the live blob to Redis, and `outbox_service.enqueue(...)` any threshold crossings.

Setting `g.group_id` per tenant is mandatory, not hygiene: with it unset the `GroupScopedMixin` filter silently disables and the worker would read and write across every tenant. Hysteresis (fire once per crossing, per piece 3) is tracked in the Redis blob per stop so the evaluator does not re-emit `eta.slipped` every tick.

### Live ETA/position → Redis with TTL, not a table

The volatile per-WO blob — `{ lat, lng, speed, heading, next_stop_id, eta_per_stop[], flags, updated_at }` — is stored in Redis under `eta:{group_id}:{work_order_id}`, TTL ≈ 2–3× the tick. This is [[ADR-002 — Compute on Read, Cache When Needed]] applied to the evaluator: the ETA is a computed projection, cached, never a source of truth. A useful consequence of the TTL: a WO that stops reporting simply expires out of the live view — stale-GPS detection for free, and no cleanup job.

The durable signals are unchanged: `eta.slipped` / `stop.projected_miss` / `stop.stalled` go to the existing `t_outbound_event` outbox so a Redis restart can never drop a "running late" notification. **Redis holds the live dot; MySQL holds the durable fact.** This is the original "the event is durable, the ETA value is ephemeral" split, made concrete — and it makes the amendment *smaller* than a snapshot table would have.

### Control-tower read path: `GET /fleet/live`

The dispatcher cockpit polls `GET /fleet/live` (HTTP polling, matching existing FE patterns; no SSE/WebSocket in v1 — addable later without touching the producer). The endpoint:

1. Lists the tenant's active WOs + stable metadata (code, driver, vehicle, stop addresses) from MySQL — **tenant scoping happens here, via `GroupScopedMixin`**.
2. `MGET`s the Redis blobs for exactly those WO ids.
3. Merges and returns.

The invariant that keeps Redis tenant-safe despite Redis itself having no tenancy: **the WO-id list always comes from a tenant-scoped MySQL query first; the endpoint never fetches a Redis key by a client-supplied `work_order_id`.** The `{group_id}` key prefix is defense-in-depth on top of that.

The actual driven polyline is **not** in this payload — it is fetched on demand from `GET /gps/track/{work_order_id}` when a dispatcher opens a single WO ([[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface|ADR-086]]), keeping the live list cheap.

### Outbox generalization (the one real extension to existing infra)

`t_outbound_event` + the `tms-2-dispatcher` relay exist but today deliver to a single target (Subscription `/internal/*`). The projection events must additionally reach the **Notification & Tracking sibling service** (the LINE consumer of the consumer/channel boundary above). That requires the dispatcher to route by target rather than assume one base URL — a small, contained generalization of working code, not new infrastructure, and consistent with the "broker-swappable transport" clause.

### Net-new vs. reused

Reused on `saas-dev`: Redis + RQ, the outbox table + `enqueue` + relay, the worker-container + CLI pattern, the `plan_job` tenant-context pattern, the ORS/OSRM routing provider, `GroupScopedMixin`. Net-new: the `eta-worker` evaluator, a TMS-side GPS HTTP client, an `eta_cache` Redis store module, `GET /fleet/live`, the projection event types, and the dispatcher multi-target routing.

### Note on layering

The Redis cache read sits outside the strict Controller→Service→Repository rule (a repository is SQLAlchemy-only). It lives in a small store module (`app/transport/eta_cache.py`); the `/fleet/live` service composes the MySQL repository (the WO list) with the cache (the blobs). `job_queue.py` already sets this precedent.

## Related

- [[ADR-087 — TMS Scope and Non-Goals]] — this is the integrate-at-the-edge mechanism it calls for; supplies points #3 (exception view) and #6 (detention lifecycle) as event sources
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] — ETA source for projection events
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — `stop.arrived` source
- [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate]] — `wo.started` gate
- [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]] — promised window (`close_time` / `appointment_at`) that projection events measure against
- [[ADR-002 — Compute on Read, Cache When Needed]] — caching discipline for the evaluator
- [[Model — Order to Work Order Chain]] — the spine events are emitted from
- [[Stop Evidence]] — ePOD payload referenced by `stop.delivered`
