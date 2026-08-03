# ADR-091 — In-App Notification System for TMS Users (Web and Mobile)

#decision #status/active

## Status

Accepted. Defines the **internal, operator- and driver-facing** notification system: a notification box in the web app, OS-level toasts on web and mobile, and per-tenant control over which notifications fire. It is a **new consumer of the [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] event backbone**, not new transport — the hard part (durable events) already exists.

This is the "Slice 6" hole the eta-worker code comments point at (`# durable "running late" → outbox once a Notification target exists`), resolved for the **internal** audience. See [Relationship to the Notification & Tracking sibling service](#relationship-to-the-notification--tracking-sibling-service) — that sibling service is the *external/customer* slice of the same backbone, and the two must not be conflated.

## Context

The TMS already produces everything a notification system needs to consume. [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] established a typed domain-event stream landing in a transactional outbox (`t_outbound_event`), with a relay worker fanning events to consumers. Transition events (`wo.started`, `stop.arrived`, `stop.delivered`, `stop.departed`) and projection/exception events (`eta.slipped`, `stop.projected_miss`, `stop.stalled`) are already specified; the eta-worker already *computes* driver-late and stalled conditions, gated behind `ETA_EMIT_EVENTS`. What is missing is a consumer that turns those events into **notifications a TMS user actually sees** — a dispatcher at a desk, a driver on the mobile app.

The product need is small and concrete. The app does not fire many notifications — after scoping (see the discussion that shaped this ADR), v1 is three signals:

- **Driver running late** (web/dispatcher, marquee) — `eta.slipped` / `stop.projected_miss` / `stop.stalled` from the projection evaluator. The one that must reach the dispatcher **even when the TMS tab is closed** — an OS-level desktop toast.
- **Work order assigned** (mobile/driver) — a driver needs to know they have a new job; they aren't staring at the app waiting. This is what makes "to Mobile" real.
- **Driver progress** — arrived / departed at a stop. Ambient status, default off, in-app box only (the control-tower live board is its real home).

Two things were considered and **dropped from notification scope**: *VRP finished calculating* (handled front-end — leave the page open, poll the existing job-status endpoint, signal on done; see piece 1) and the future *drove-off-without-scanning-evidence* driver alert (a projection type for a later slice). Both are recorded so the boundary is deliberate, not forgotten.

Three forces shape the design:

1. **No transport is reliable on its own.** Browser push, FCM, and APNs are all best-effort — they drop, delay, and throttle by design. The old system pushed-and-prayed over WebPush and it was, in the user's words, "terrible." Reliability does not come from a better wire; it comes from a **durable per-recipient record plus resync on reconnect**. The notification row is the truth; push is only a "go look" tap on the shoulder.

2. **One transport must cover web toast + mobile + waking a closed app.** WebSocket cannot wake a closed tab, raise a desktop toast when nothing is running, or reach a backgrounded mobile app. Browser WebPush is web-only and platform-fragmented. **FCM** is the one transport that delivers to web browsers (with OS toast via a service worker) *and* native mobile (the Flutter driver app, [[project_adr_076_driver_mobile|JOS-TMS-mobile]]) *and* wakes a killed app — one integration for all three surfaces.

3. **Not every user should get every notification, and tenants want a volume knob.** A driver-late alert belongs to whoever watches the fleet, not to everyone. And a tenant must be able to silence a noisy category. But eligibility (who is *allowed* a notification) and preference (what a tenant *chooses* to receive) are different concerns — the first is a security/role question, the second is a noise question, and only the second is overridable.

## Decision

**Build an internal notification module inside tms-2 as a new consumer of the ADR-089 backbone. The per-recipient notification row in MySQL is the source of truth. FCM is the single push transport for v1. Eligibility is derived from `role_permission` and is non-overridable; a per-tenant toggle controls volume on top of it. WebSocket is explicitly deferred.**

Five pieces.

### 1. The notification-type registry (the durable contract, in code)

Following the ADR-089 discipline — *the contract is the durable asset, define it in code, not a table* — notification types are a code-side registry, not rows. Each type declares:

| Field | Meaning |
|---|---|
| `type_code` | stable id, e.g. `vrp.plan_completed`, `driver.running_late`, `stop.arrived` |
| `category` | grouping for the preference UI (`Planning`, `Fleet`, `Exceptions`) |
| `source_event` | which ADR-089 event(s) trigger it |
| `audience` | `ROLE_SCOPED` (every eligible user in the tenant), `ASSIGNEE` (the user tied to the subject entity, e.g. the WO's driver), or `ACTOR` (the user who caused it) |
| `required_permission` | the `MODULE.action` a user must hold to be eligible. **Applies to `ROLE_SCOPED` only** — `ASSIGNEE`/`ACTOR` authorize by relationship (you are the assigned driver / you caused it), not by permission |
| `default_channels` | `["inapp"]`, `["inapp","push"]` — default delivery surfaces |
| `default_enabled` | whether a tenant receives it unless they turn it off |
| `toggleable` | whether the tenant may disable it; `false` = mandatory, the toggle UI can't switch it off |
| `priority` | `normal` / `high` — `high` requests an OS-level toast even when foregrounded |
| `copy` | title/body template (Thai), and the deep-link target builder |

v1 types:

| `type_code` | audience | required_permission | channels | priority | default | surface |
|---|---|---|---|---|---|---|
| `wo.assigned` | `ASSIGNEE` | — (relationship) | inapp + push | high | **ON** | **mobile** (driver) |
| `driver.running_late` | `ROLE_SCOPED` | `CONTROL_TOWER.view` | inapp + push | high | **ON** | web (dispatcher) |
| `stop.arrived` | `ROLE_SCOPED` | `CONTROL_TOWER.view` | inapp only | normal | **OFF** | web (dispatcher) |
| `stop.departed` | `ROLE_SCOPED` | `CONTROL_TOWER.view` | inapp only | normal | **OFF** | web (dispatcher) |

`wo.assigned` is the **driver/mobile-facing** type — "you have a new work order" — and is what makes "to Mobile" real (it resolves the [[ADR-076 — Driver Mobile App Flow on TMS v2|ADR-076]] §8 stub). The other three are dispatcher/web-facing. Only `driver.running_late` and `wo.assigned` — the two things that need a *pull* — are on by default and carry `push`. The two progress types default **OFF** and are **in-app box only, never push**: ambient status whose real home is the [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|control-tower live board]], available as opt-in history, never desktop spam.

**Deferred driver type (noted, not designed):** a future *exception* notification — driver departs a stop without scanning the invoice / capturing the receiver's signature. Like `driver.running_late` it is a **projection** (a condition that emerges from departure-without-evidence), so it will ride the same evaluator pattern, not a simple row-change. Out of scope here; recorded so the `ASSIGNEE` audience and mobile push stack are known to have a second consumer coming.

`driver.running_late` fuses `eta.slipped` / `stop.projected_miss` / `stop.stalled` into one user-facing type. Start narrow; add types as needs surface — the registry is additive.

**All v1 types are `ROLE_SCOPED`.** The `ACTOR` audience (notify the specific user who caused an event) is part of the contract but has **no v1 instance** — it is reserved for future types and need not be built until one appears.

Permission codes verified against `seeds/permissions.yml`: `CONTROL_TOWER` (parent `WORK` — what `/api/fleet/live` already gates on) and `SYSTEM_SETTING` (the toggle-edit gate, piece 4) exist. There is no `FLEET` module.

**VRP completion is deliberately NOT a notification.** The async-VRP "collapse the page and get pulled back" idea was considered and dropped: it would have required an `ACTOR` type carrying the caller's identity across the RQ worker boundary (no request context there), for marginal benefit. Instead VRP completion is handled entirely front-end — the planner leaves the VRP page open, the FE polls the existing `GET /api/vrp/plan/jobs/<job_id>` status endpoint and signals completion (e.g. a sound), and opens a second TMS tab to work meanwhile. Do not re-add this as a notification type without revisiting the cross-context identity cost.

### 2. The notification record (the source of truth)

**`t_notification`** — one row **per recipient per notification** (fan-out-on-write). At the app's notification volume this is the simplest correct model: read/unread state is a column, the notification box is a `WHERE user_id = ?` query, and there is no join fan-out at read time.

| Column | Notes |
|---|---|
| `notification_id` | PK |
| `group_id` | tenant scope (`GroupScopedMixin`) |
| `user_id` | recipient (FK `m_user`) |
| `source_event_id` | the originating event's stable id; **`UNIQUE(source_event_id, user_id)`** makes redelivery a no-op (idempotency — see the broker seam below) |
| `type_code` | from the registry |
| `title`, `body` | rendered at write time (copy can evolve without rewriting history) |
| `entity_type`, `entity_id` | deep-link target, e.g. `work_order` / `41822` |
| `payload` | JSON, **IDs and scalars only** (same rule as event payloads) |
| `priority` | denormalized from type for the box's visual treatment |
| `read_at` | nullable; null = unread |
| `created_date` | AuditMixin |

Indexed on `(group_id, user_id, read_at)` for the box and the unread-count badge.

**This row is written before any push is attempted.** A dropped FCM message costs nothing — the row is already durable and the client picks it up on its next poll/reconnect. That resync is the reliability the old WebPush-only system never had.

### 3. The consumer + recipient resolution

The internal notification consumer is an **in-process handler in the existing ADR-089 relay worker** (`tms-2-dispatcher`), not a new container and not an HTTP-to-self call. The relay's dispatch keys on target: remote targets (Subscription, the LINE sibling service) are HTTP; the internal notification target is a direct `notification_service.consume(event)` call. It reuses the models, `build_permission_tree`, and the DB session directly — no serialization hop, no second auth surface, no self-call. (The LINE consumer stays HTTP because it is genuinely remote; locality is the deciding factor.)

It hangs off the relay (registered alongside the LINE adapter), subscribed to the events behind the v1 types. Per event:

1. **Map** `source_event` → notification type(s).
2. **Resolve candidate recipients** by `audience`:
   - `ASSIGNEE` — the user tied to the subject entity. For `wo.assigned`: resolve the WO's drivers from `m_work_order_driver` (MAIN and HELPER), map each to a user via `m_user.driver_id`, keep the active ones. **No permission filter** — being the assigned driver *is* the authorization (step 3 is skipped). Drivers with no user account or external/subcontracted drivers (`driver_id` null) resolve to no recipient and are silently skipped — they have no app to notify. Reassignment re-fires for the new driver (correct: they should know); v1 does **not** notify the *removed* driver (`wo.unassigned` is a future type).
   - `ROLE_SCOPED` — all active users in the event's tenant. **This is tenant-wide by design for v1**: every eligible user gets the notification regardless of which work order/region it concerns. Per-dispatcher or per-branch/region routing (so a Rayong desk isn't toasted for Bangkok trucks) is a known refinement, deferred — it needs a dispatcher→area assignment model the TMS does not have yet. Until then the tenant toggle (piece 4) is the only volume control, accepted as adequate at current fleet sizes.
3. **Filter by eligibility** — keep only users whose permission tree contains `required_permission`, via the existing `build_permission_tree(role_id)` ([[project_upsert_role_permission_guard|user_service]], admin `["*"]` passes everything). **This filter is non-overridable** — it is the "tied to role_permission" rule, and it is a security boundary, not a preference.
4. **Filter by tenant preference** — drop the type if it is disabled for this tenant (piece 4). **This is a type-level short-circuit evaluated first: a disabled type writes nothing — no recipient resolution, no `t_notification` rows, no push.** A notification that is off costs one cached preference lookup and stops. The preference is read through the same cache discipline as the permission tree / system settings (≈5-min TTL, busted on toggle change), so this check is not a DB hit per event.
5. **Fan out** — write the `t_notification` rows in **one bulk insert** (`bulk_insert_mappings`), then **enqueue the FCM sends onto RQ** (a `push` queue, the existing RQ infra) rather than sending inline. The rows — the durable truth — are committed synchronously; push is fire-and-forget. FCM sends use the **multicast batch API** (≤500 tokens/call), so a 1,000-recipient event is one bulk insert + ~2 batched calls, and the relay loop never blocks on push I/O.

**On scale.** The in-process choice does not constrain throughput, because no component holds a live per-user connection — FCM/Google owns the device connections (the reason this design uses push, not sockets). The three load surfaces scale independently: (1) *consume/fan-out* is bounded by recipients-per-event (1–3 for `wo.assigned`, a handful of dispatchers for the others), done as bulk-insert + RQ-offloaded multicast; spikes in event *rate* buffer durably in the outbox and absorb by adding RQ workers. (2) *Push delivery* is FCM's infrastructure, not ours. (3) *Notification-box reads* (1K browsers polling the unread badge) are served by the gunicorn web workers as a cheap indexed read on `(group_id, user_id, read_at)`, cacheable in Redis if hot — entirely separate from the relay. A dedicated notification worker would add a second outbox poller contending on the same table for zero throughput gain; the real levers are bulk-insert, RQ offload, and multicast batching, all available in-process.

Suppression is not retroactive: a type turned on later produces notifications only from that moment — there is no backfill of events that occurred while it was off. This is the expected semantics of notifications and a non-issue.

The consumer lives at the edge: it imports the event contract and the registry, never the Order/WorkOrder models, and rehydrates any extra data via the normal read path (ADR-089 rule).

**One new emitter, at one site.** The three dispatcher types ride events the ADR-089 backbone already produces (`eta.slipped` / `stop.projected_miss` / `stop.stalled` / `stop.arrived` / `stop.departed`). The only net-new emit is **`wo.assigned`**, and crucially it has a **single choke point**: every driver-assignment path in the system — VRP commit, WO create (main + helper), the manual `assign_driver` endpoint, and migration — funnels through the internal helper `_assign_driver()` (`work_order_service.py`, ~line 1212). Emitting there, in the same transaction as the `m_work_order_driver` insert (the ADR-089 transactional-outbox rule), covers all five paths with one call and no risk of a path silently not notifying. The event payload carries IDs and scalars only (`work_order_id`, `driver_id`, `role`, tenant) — the consumer rehydrates WO detail via the read path.

### 4. Preferences — eligibility vs. tenant toggle (user-level deferred)

Two layers, deliberately separated:

- **System default (non-overridable): eligibility by permission.** Piece 3 step 3, for `ROLE_SCOPED` types. A user who lacks `CONTROL_TOWER.view` cannot receive `driver.running_late`, full stop — no setting exposes it. This is the security/role floor. (`ASSIGNEE` types like `wo.assigned` authorize by relationship instead, not permission.)
- **Tenant toggle (a hard master switch): volume control.** A `t_notification_preference` row — `(group_id, type_code, enabled)` — lets a tenant silence a category they find noisy (e.g. leave the default-off `stop.arrived` off, or turn it on). Absent row = the type's `default_enabled`. Resolution: tenant row, else registry default. Gated behind `SYSTEM_SETTING.edit` — one tenant admin sets it for the org. This is the **easy, ship-now** layer the user called out. **OFF is absolute** — when this layer is the only one (v1) it means nobody in the tenant receives the type, which is exactly what makes the type-level write short-circuit (piece 3 step 4) valid.

- **A mandatory tier the toggle can't reach.** Types with `toggleable = false` — `driver.running_late` in v1 — are **not disableable**. The preference UI renders them read-on, and the consumer ignores any preference row for them. Rationale: the late alarm is a safety-of-operation signal; letting a tenant silence the one alert that prevents a missed delivery window is the same operator foot-gun rejected in [[project_upsert_role_permission_guard|the upsert_role_permission guard]]. The optional types are the tenant's to silence; the critical one is not.

**Why a hard master switch, not an overridable default.** Making the tenant toggle absolute (rather than a default an individual could override) is what keeps the write short-circuit alive for the long term: "tenant off" always means "nobody," so the consumer can skip the entire fan-out on a single per-tenant lookup, forever — even after per-user preference exists. The cost — a power user can't opt back into something the org disabled — is accepted.

**User-level preference is deferred, but the schema is built to accept it.** `t_notification_preference` carries a **nullable `user_id`**. v1 only ever writes tenant-level rows (`user_id IS NULL`). When per-user preference is built later it sits **below** the tenant master switch (a user may opt *out* of an optional type that's on, or tune their own delivery — never opt *into* a type the tenant turned off, preserving the short-circuit). Resolution becomes: tenant master (hard gate) → user row → registry default — additive, no migration, no consumer rewrite. The better-UX user layer is acknowledged as wanted and explicitly punted, exactly as discussed.

### 5. FCM transport + device registry

**One shared Firebase project for all of TMS** — not per-tenant. Unlike the LINE OA (genuinely tenant-owned, brokered per-tenant in ADR-089), FCM here is *internal plumbing* delivering to TMS's own Flutter app and own web console — there is no tenant-owned asset to broker, and a single shipped app binary is bound at build time to one `google-services.json` / sender, so per-tenant Firebase is infeasible for mobile anyway. Tenant isolation stays where it already is: `group_id` on every `t_push_device` row. The service credential + web VAPID key live in the secrets/config layer (per the [[ADR-087 — TMS Scope and Non-Goals|ADR-087]] boundary — never in the trip spine). One credential set to monitor is also simpler to keep *reliable*, which was the original motivation.

**FCM is the single push transport.** It covers all three required surfaces with one integration:

- **Web** — firebase-js-sdk + a service worker raises an OS-level toast whether the TMS tab is open, backgrounded, or closed. This is what makes the **desktop driver-late alert** reach a dispatcher who has navigated away or minimized the app.
- **Mobile** — `firebase_messaging` in the Flutter app; foreground, background, and killed-app delivery. Resolves the [[project_adr_076_driver_mobile|ADR-076]] §8 notification stub.

**`t_push_device`** registers tokens per user:

| Column | Notes |
|---|---|
| `push_device_id` | PK |
| `group_id`, `user_id` | owner |
| `platform` | `web` / `android` / `ios` |
| `fcm_token` | the push target |
| `last_seen`, `active` | prune stale/uninstalled tokens |

A user has many devices (desk browser + phone); fan-out sends to all active ones. Drivers are users too, so the mobile app registers here at login. This is distinct from [[project_adr_088_device_visibility|ADR-088]]'s `m_driver_device` (which is about device identity + PIN-on-open, not push); `t_push_device` may *reference* it but owns the push concern separately.

FCM client lives in `app/transport/fcm_client.py` (edge, like `gps_client.py`), best-effort with token cleanup on `NotRegistered`/`InvalidToken` responses — never blocks or fails the notification write.

### Delivery mechanics

**FCM is push, not poll — nothing ever polls `t_notification` to send.** The DB row and the push are two parallel outputs of the same consumer step; FCM never reads the database. The send uses the **`firebase-admin` Python SDK** with the recipient's stored device tokens, triggered right after the rows are written.

```mermaid
sequenceDiagram
  participant C as Consumer (in relay)
  participant DB as t_notification (MySQL)
  participant Q as RQ push queue
  participant W as RQ worker
  participant PD as t_push_device
  participant FCM as FCM (Google)
  participant D as Device (web SW / mobile)

  C->>DB: bulk-insert rows (durable truth) + commit
  C->>Q: enqueue send_push(notification_ids)
  Note over C: relay loop returns — never blocks on push I/O
  W->>PD: load active fcm_tokens for recipients
  W->>FCM: send_each_for_multicast(tokens, small payload)
  FCM->>D: OS toast (works tab-closed / app-killed)
  FCM-->>W: per-token result
  W->>PD: mark InvalidToken / NotRegistered rows inactive
  D->>D: user taps toast → open app
  D->>DB: GET /notifications → full detail, mark read
```

Step by step:

1. **Consumer writes the rows and commits.** The `t_notification` rows are now the durable truth, safe regardless of what FCM does next.
2. **Consumer enqueues an RQ `send_push` job** — it does *not* call FCM inline, so the relay loop never blocks on push I/O. This reuses the existing RQ workers; there is **no dedicated FCM worker**.
3. **The RQ worker loads tokens** from `t_push_device` for the recipients and calls `messaging.send_each_for_multicast(tokens, message)` in batches of ≤500.
4. **The payload is small** — title, body, `notification_id`, and deep-link IDs only. The toast pops; tapping it opens the app, which calls `GET /notifications` for full detail and to mark-read. Keeping the payload thin is deliberate: FCM is the tap on the shoulder, not the data channel.
5. **Token cleanup** — `InvalidToken` / `NotRegistered` responses flip that `t_push_device` row inactive.

**Why this is reliable despite FCM being best-effort:** if Google drops a push, the row is already in the box, and the client's next `GET /notifications/unread-count` poll surfaces it. **Push is the tap; the durable row + client poll is the guarantee.** This is the specific structural fix for the old WebPush-only unreliability.

**Device side (where the OS toast comes from):**
- **Web** — `firebase-js-sdk` registers a **service worker** that receives the push and raises the OS-level toast even when the TMS tab is closed (the piece that makes it a Windows notification, not an in-app banner).
- **Mobile** — `firebase_messaging` in Flutter; foreground / background / killed-app delivery.
- **Token registration** — at login the client requests an FCM token from the SDK and POSTs it to `/notifications/devices` → stored in `t_push_device` (one row per device; a user has many).

### Endpoints (Controller → Service → Repository)

- `GET /notifications` — the box; paginated, `?unread=true` filter, tenant+user scoped.
- `GET /notifications/unread-count` — badge.
- `POST /notifications/{id}/read`, `POST /notifications/read-all` — mark read.
- `POST /notifications/devices` / `DELETE /notifications/devices/{token}` — register/unregister FCM token (login/logout).
- `GET /notifications/preferences` / `PUT /notifications/preferences` — tenant toggles (permission-gated).

Same endpoints serve web and the driver app.

### WebSocket — explicitly deferred

No Flask-SocketIO in v1. Rationale: FCM web push already delivers to an *open* tab via the service worker, so socket buys only marginal in-app latency, while costing real infrastructure — eventlet/gevent gunicorn workers (the stack is sync + RQ) and a Redis pub/sub backplane, a new failure surface. The notification box refreshes on FCM receipt and on a poll fallback (the app already polls `GET /fleet/live`). If measured in-app latency proves insufficient, socket is added **as another delivery channel on the same consumer** — producer and notification record are untouched, mirroring the ADR-089 "addable later without touching the producer" stance on `/fleet/live`.

## Forward compatibility: the broker (Kafka) seam

The in-process consumer (piece 3) is a current *implementation*, not a commitment, and it is deliberately built so the planned move to a real broker — Kafka, as the event mesh grows across TMS / Subscription / VRP / GPS and out to other companies' platforms — is a transport swap, not a rewrite. This is ADR-089's "the contract is the durable asset, the pipe is swappable" clause made concrete for the consumer side.

**Two layers, only one of which is the pipe:**

- **Handler** — `notification_service.consume(event: DomainEvent) -> None`. A pure function of a **transport-agnostic** event (the ADR-089 contract — stable `event_id`, `type`, IDs and scalars; never an ORM object or an HTTP request). It maps event → types, resolves recipients, writes rows, enqueues FCM. It does not know or care how the event arrived. **This layer never changes.**
- **Driver / subscription layer** — whatever obtains an event and calls `consume()`. Today: the relay loop, in-process. Tomorrow: a Kafka consumer-group that deserializes a message into the same `DomainEvent` and calls the same `consume()`. **Only this layer changes.**

This is the same swappable-interface discipline already used for `GpsStore` (Firestore→MySQL) and the routing provider (ORS/OSRM) in [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface|ADR-086]].

**The producer side is already broker-ready.** The transactional outbox is the textbook reliable-producer-into-Kafka pattern: the relay changes its *output* from an in-process call (or HTTP) to a topic publish, and nothing upstream moves. Each service owning its own outbox means each already has its Kafka on-ramp. External companies integrate by subscribing to topics against the published, versioned contract — no bespoke point-to-point wiring.

**Idempotency is the one non-deferrable prerequisite, and it is built in now.** A broker is at-least-once — duplicate deliveries are guaranteed (the outbox relay can double-deliver too, on crash-after-send-before-mark). Without idempotency, the day the transport becomes Kafka every duplicate is a double-notification and double-push. The `UNIQUE(source_event_id, user_id)` constraint on `t_notification` (piece 2) makes redelivery a no-op insert, and the RQ push job dedups on the same key. This is bolted in from day one precisely because retrofitting it onto a live broker is a bug hunt, not a migration.

**Two corollaries.** The handler must **not assume cross-event ordering** — a broker orders only within a partition, so `consume()` treats each event as self-contained (e.g. never assumes `wo.assigned` lands before a later `stop.arrived`). And, reassuringly, the consumer **stays inside tms-2 even post-Kafka**: it needs `build_permission_tree` and the user model, so only its *arrival mechanism* migrates, not its home — today's "module in tms-2" decision is durable across the broker transition.

## Relationship to the Notification & Tracking sibling service

There is a naming collision worth pinning, because [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] and the `01-Architecture/Notification-Service/` handoff doc both say "notification."

- **The Notification & Tracking sibling service** (handoff doc; suggested FastAPI, separate deploy) is **external / customer-facing**: LINE Official Account push to consignees, recipient linking, the public tracking page. It owns channel tokens and message rendering for *customers*.
- **This ADR** is **internal / operator + driver-facing**: the in-app notification box and FCM toasts for *TMS users*. It needs `role_permission`, the `m_user` model, and tenant scoping — all of which live in tms-2 and none of which the sibling service has. That is precisely why it is a **module in tms-2**, not folded into the sibling service.

Both are consumers of the **same ADR-089 backbone**. One backbone, two consumers, two audiences, two delivery paths. They share the event contract and nothing else.

## Consequences

- **Reliability comes from the row, not the wire.** Every notification is durable before push is attempted; a dropped FCM message self-heals on the next poll/reconnect. This is the specific fix for the old WebPush unreliability.
- **One transport, three surfaces.** FCM covers web OS-toast, mobile, and waking a closed app — no second push system, no separate WebPush + mobile-push split.
- **Eligibility is a security floor, not a setting.** Reusing `build_permission_tree` means notification routing inherits the same permission model as everything else; no parallel access logic to drift.
- **Ship-now tenant toggle, clean path to user prefs.** Nullable `user_id` on the preference table makes the deferred per-user layer additive.
- **One new emitter, one site.** The three dispatcher types ride existing ADR-089 events (the eta-worker's `ETA_EMIT_EVENTS` gate can finally flip on with a real consumer behind it); only `wo.assigned` is net-new, and it emits from the single `_assign_driver()` choke point all assignment paths share. VRP completion, which would have needed a *second* new emitter across a worker boundary, is handled front-end instead (see piece 1).
- **Tradeoff — fan-out-on-write.** One row per recipient is right at low volume; a high-volume type (a chatty `stop.arrived` across a big fleet) would multiply rows. Acceptable now; revisit with a notification + recipient-junction split if a type goes high-volume. `log` the choice if a future type risks it.
- **Tradeoff — FCM dependency + setup.** Needs a Firebase project, a web VAPID key, a service worker, and per-platform client wiring. Best-effort transport, covered by the durable-row + resync design. Web push on iOS Safari works only as an installed PWA (16.4+) — a known platform limit, not a design gap.
- **Polling latency inherited.** The consumer rides the ADR-089 outbox relay, so notifications carry the relay's seconds-of-latency. Fine for these signals (a driver-late or new-assignment alert a minute late is still useful); socket is the escape hatch if a future type needs sub-second.
- **Broker-ready, not broker-coupled.** The `consume(DomainEvent)` handler is transport-agnostic and idempotent (`UNIQUE(source_event_id, user_id)`), so the planned Kafka migration is a swap of the *driver* layer, not a rewrite — and the producer-side outbox is already the standard Kafka on-ramp. The discipline cost: the handler must never assume cross-event ordering, and the event contract must stay additive/versioned (the ADR-089 guard).
- **Tradeoff — the relay worker gains domain knowledge.** Running the consumer in-process means `tms-2-dispatcher` now imports notification + FCM code; it is no longer a pure dumb pipe. Accepted: it stays one process, avoids a self-HTTP hop and a redundant second outbox poller, and the heavy push I/O is offloaded to RQ so the relay loop stays fast.

## Related

- [[Event Backbone — Overview]] — the end-to-end map of how an event flows from producer to this and every other consumer, plus the Kafka path
- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] — the event stream this consumes; supplies `eta.slipped` / `stop.projected_miss` / `stop.stalled` / `stop.arrived` / `stop.departed` and the outbox + relay this hangs off
- [[ADR-087 — TMS Scope and Non-Goals]] — the integrate-at-the-edge boundary; control-tower exception view (#3) is the source of the lateness signals
- [[ADR-083 — Async VRP Planning via Job Queue]] — VRP completion is handled by FE-polling its job-status endpoint, *not* a notification (the dropped `vrp.plan_completed`); the RQ infra it established is reused for offloading FCM sends
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — §8 notification stub this resolves for the driver app via `wo.assigned`
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] — deferred binding is why driver assignment is multi-path; all paths share the `_assign_driver()` choke point `wo.assigned` emits from
- [[ADR-088 — Driver Device Visibility and PIN-on-Open]] — `m_driver_device` (device identity/PIN), distinct from the `t_push_device` token registry here
- [[ADR-002 — Compute on Read, Cache When Needed]] — unread-count / box read discipline
- `01-Architecture/Notification-Service/Notification & Tracking Service — Handoff.md` — the external/customer LINE consumer; sibling to this, same backbone
