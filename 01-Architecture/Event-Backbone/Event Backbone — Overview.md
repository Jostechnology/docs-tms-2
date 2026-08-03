# Event Backbone — Overview

#architecture #status/active

> How something that happens in the TMS becomes an event, where that event goes, who acts on it, and which of those reactions is a *notification*. The mechanism is fixed by [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]; this doc is the readable map of it end-to-end, plus the [[#The Kafka future|Kafka migration path]] the design is built to absorb.

The one idea to hold onto: **an event is produced once, lands in the outbox once, and is fanned out to many consumers — each of which independently decides whether to act and how.** "Becomes a notification" is a *consumer's* decision, not a property of the event. The same `eta.slipped` becomes a desktop toast for a dispatcher, a LINE card for a consignee, and a moving dot on the control-tower board — three reactions, one event.

## The two kinds of event

| | **Transition events** | **Projection events** |
|---|---|---|
| What | A real row changed | A condition *emerged over time* — nothing transitioned |
| Emitted from | The originating DB transaction (same commit) | A periodic **evaluator** worker |
| Examples | `wo.started`, `stop.arrived`, `stop.load_start/end`, `stop.delivered`, `stop.failed`, `stop.departed`, `wo.assigned` | `eta.slipped`, `stop.projected_miss`, `stop.stalled` |
| Why split | Reliability — emit-in-txn can't be lost | These *cannot* be emitted from a transaction; they only exist because the clock moved |

Both classes write to the **same outbox** and share **one delivery path**. The split is about where they *originate*, not how they travel. See [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] piece 1 for the full taxonomy and payload rules (IDs + scalars + `tenant_id` only — never ORM objects or nested order graphs).

## The lifecycle, generically

```mermaid
flowchart LR
  subgraph PROD["Producers (inside TMS)"]
    spine["Order → WorkOrder spine<br/>(transition events)"]
    assign["_assign_driver()<br/>(wo.assigned)"]
    eval["eta-worker / projection evaluator<br/>(projection events)"]
  end

  outbox[("t_outbound_event<br/>(transactional outbox)")]
  relay["relay worker<br/>(tms-2-dispatcher)<br/>dispatch by target"]

  subgraph CONS["Consumers (each decides independently)"]
    notif["Internal notification consumer<br/>(in-process, ADR-091)"]
    line["External LINE consumer<br/>(sibling service, HTTP)"]
    subn["Subscription /internal<br/>(quota, etc.)"]
  end

  spine -->|"same txn"| outbox
  assign -->|"same txn"| outbox
  eval -->|"threshold crossing"| outbox
  outbox --> relay
  relay -->|"in-process call"| notif
  relay -.->|"HTTP"| line
  relay -.->|"HTTP"| subn

  classDef prod fill:#e8eef7,stroke:#4a6fa5;
  classDef infra fill:#f7f0e0,stroke:#b5912a;
  classDef cons fill:#eaf5ea,stroke:#5a9a5a;
  class spine,assign,eval prod;
  class outbox,relay infra;
  class notif,line,subn cons;
```

- **Produce** — a transition event writes its outbox row *in the same transaction* as the domain change (atomic: both commit or neither). A projection event is enqueued by the evaluator when a threshold trips, with hysteresis (once per crossing, not every tick).
- **Relay** — the relay worker polls the outbox and dispatches each undelivered event by *target*: in-process for the internal notification consumer (same app), HTTP for genuinely remote consumers (the LINE sibling service, Subscription). Marks delivered; retries + dead-letters on failure.
- **Consume** — each consumer subscribes to the event types it cares about and acts. None of them touch each other; none touch the producer's tables.

## Walkthrough: "the app thinks a driver will be late"

This is the most instructive event because it has the **most actors** and shows the live-vs-durable split.

```mermaid
flowchart TD
  gps["GPS service<br/>(sensor: latest position)"]
  routing["Routing engine<br/>(ORS / OSRM: leg durations)"]
  eval["eta-worker<br/>per tenant, per active WO:<br/>compute ETA vs promised window"]

  redis[("Redis<br/>eta:{group}:{wo}<br/>live blob, TTL")]
  outbox[("outbox<br/>eta.slipped")]
  relay["relay worker"]

  board["GET /fleet/live<br/>(control-tower board)"]
  notif["Internal notif consumer"]
  line["LINE consumer"]

  tnotif[("t_notification<br/>rows + FCM")]
  provider["central LINE provider"]

  dispatcher(["Dispatcher / planner<br/>(CONTROL_TOWER.view)"])
  consignee(["Consignee / shipper<br/>(linked on LINE)"])

  gps --> eval
  routing --> eval
  eval -->|"every tick: live dot"| redis
  eval -->|"threshold crossing only"| outbox

  redis --> board
  board -->|"pull / poll"| dispatcher

  outbox --> relay
  relay -->|"in-process"| notif
  relay -.->|"HTTP"| line

  notif --> tnotif
  tnotif -->|"push (FCM) + box"| dispatcher
  line --> provider
  provider --> consignee

  classDef sensor fill:#f0e8f7,stroke:#7a5a9a;
  classDef infra fill:#f7f0e0,stroke:#b5912a;
  classDef cons fill:#eaf5ea,stroke:#5a9a5a;
  classDef actor fill:#fde8e8,stroke:#b5512a;
  class gps,routing,eval sensor;
  class redis,outbox,relay,tnotif infra;
  class board,notif,line,provider cons;
  class dispatcher,consignee actor;
```

Reading it:

1. **Sensors feed the brain.** The GPS service is a dumb sensor (latest position only); the routing engine gives leg durations. The **eta-worker** ([[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]] amendment) is the brain — it knows the stops, the promised windows, and the tenant.
2. **Every tick → a live dot in Redis** (`eta:{group_id}:{work_order_id}`, TTL). This is *not* an event. It is the ephemeral projection the control-tower board reads. **Redis holds the live dot; MySQL holds the durable fact.**
3. **Only a threshold *crossing* → a durable event** (`eta.slipped`) in the outbox, with hysteresis so it fires once, not every tick.
4. **The relay fans that one event to two consumers.** Neither knows about the other.
5. **Internal notification consumer** (ADR-091) resolves the tenant's `CONTROL_TOWER.view` holders, writes `t_notification` rows, pushes FCM → the **dispatcher** gets a desktop toast + a box entry.
6. **External LINE consumer** (sibling service) resolves the linked **consignee/shipper** and sends a Thai Flex card "your delivery may be late" via the central provider.

### The actors involved in this one event

| Actor / role | How they touch the event | Path |
|---|---|---|
| **eta-worker** | Produces it (detects the slip) | producer |
| **Dispatcher / planner** (`CONTROL_TOWER.view`) | **Twice** — sees the dot on the live board (*pull*) **and** gets an FCM toast (*push*) | live board + internal notif |
| **Consignee / shipper** | LINE message, if they've linked their account | external LINE consumer |
| GPS service, routing engine | Upstream data sources (sensors), not actors on the event | feed the producer |
| (future) external company platform | Subscribes to the event topic post-Kafka | see below |

The dispatcher being reached **two ways** is deliberate, not redundant: the board answers "what's happening" when you look; the notification answers "something needs you" when you're not looking. Same projection, two surfaces — see [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]].

### Inside the internal consumer: how the push reaches the device (FCM)

The `notif → t_notification → push (FCM) + box → dispatcher` edge above is one collapsed arrow. Expanded, it is **two parallel outputs of one step** — a durable row *and* a best-effort push. **FCM is push, not poll; nothing ever polls `t_notification` to send.** Full detail in [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]] (Delivery mechanics); the map version:

```mermaid
sequenceDiagram
  participant N as Internal notif consumer
  participant DB as t_notification (MySQL)
  participant Q as RQ push queue
  participant W as RQ worker
  participant PD as t_push_device
  participant FCM as FCM (Google)
  participant D as Device (web SW / mobile)

  N->>DB: bulk-insert rows + commit (durable truth)
  N->>Q: enqueue send_push (no inline FCM — relay never blocks)
  W->>PD: load active fcm_tokens
  W->>FCM: firebase-admin send_each_for_multicast (≤500/batch)
  FCM->>D: OS toast (tab-closed / app-killed)
  W->>PD: mark Invalid/NotRegistered tokens inactive
  D->>DB: tap toast → GET /notifications (detail + mark read)
```

Three things this shows that matter at the system level:

- **The row is written first and committed**, then the push is *enqueued* (onto the existing RQ, no dedicated FCM worker). The durable fact never depends on the push succeeding.
- **The payload is thin** — title, body, `notification_id`, deep-link IDs. The toast is the tap on the shoulder; the app fetches detail from the box afterwards. FCM is not a data channel.
- **Reliability is structural, not transport-based** — if Google drops a push, the row is already in the box and the client's next unread-count poll surfaces it. This is the fix for the old WebPush-only unreliability, and it is *consumer-local*: the backbone delivered the event durably; how a consumer then reaches its end-user (FCM here, the central provider for LINE) is the consumer's own concern.

The **external LINE consumer** has the analogous last leg — it resolves a linked recipient and pushes through the central LINE provider instead of FCM. Same shape (event in → resolve recipient → push out over a best-effort channel), different channel.

## Which events become notifications?

Most events are consumed for *something*, but not all become user notifications. "Notification" is one consumer's reaction among several.

| Event | Internal notif (ADR-091)? | LINE (customer)? | Other consumers |
|---|---|---|---|
| `eta.slipped` / `projected_miss` / `stalled` | ✅ `driver.running_late` (dispatcher, push) | ✅ "may be late" card | live-board read path (Redis, not an event) |
| `wo.assigned` | ✅ driver mobile push (the only mobile type) | — | — |
| `stop.arrived` / `stop.departed` | ◻️ optional, **default off**, in-app only | possibly "arriving"/"left" | tracking timeline |
| `stop.delivered` (+ ePOD) | — (board/timeline shows it) | ✅ "delivered" + ePOD image | tracking timeline |
| `stop.failed` | (could be added) | ✅ exception card | tracking timeline |
| quota deltas (vehicle/user create) | — | — | ✅ Subscription `/internal` |

Two consequences of this table:
- **The same event can fan to a notification *and* a non-notification consumer.** `stop.delivered` updates the public tracking timeline *and* sends a LINE card, but raises no internal dispatcher notification.
- **Adding a reaction is "write/extend a consumer," never "change the producer."** This is the whole point of the boundary ([[ADR-087 — TMS Scope and Non-Goals]]).

## The Kafka future

The design is broker-swappable on purpose. ADR-089's durable asset is the **event contract**, not the MySQL transport beneath it. When the event mesh grows across TMS / Subscription / VRP / GPS and out to other companies' platforms, Kafka slots in — and it replaces a *specific, named pipe*, leaving everything else intact.

```mermaid
flowchart LR
  subgraph TODAY["Today"]
    o1[("outbox")]
    r1["relay worker<br/>(does the fan-out itself)"]
    c1["notif consumer<br/>(in-process)"]
    c2["LINE consumer<br/>(HTTP)"]
    c3["Subscription<br/>(HTTP)"]
    o1 --> r1
    r1 --> c1
    r1 -.-> c2
    r1 -.-> c3
  end

  subgraph LATER["With Kafka"]
    o2[("outbox<br/>(still the reliable on-ramp)")]
    pub["relay → publish to topic<br/>(or CDC / Debezium)"]
    topic{{"Kafka topic(s)<br/>wo.* / stop.* / eta.*"}}
    k1["notif consumer<br/>(Kafka consumer group)"]
    k2["LINE consumer<br/>(subscribes)"]
    k3["Subscription<br/>(subscribes)"]
    k4["external company<br/>(subscribes)"]
    o2 --> pub --> topic
    topic --> k1
    topic --> k2
    topic --> k3
    topic --> k4
  end

  classDef infra fill:#f7f0e0,stroke:#b5912a;
  classDef cons fill:#eaf5ea,stroke:#5a9a5a;
  classDef new fill:#e0f0f7,stroke:#2a7ab5;
  class o1,r1,o2,pub infra;
  class c1,c2,c3,k1,k2,k3 cons;
  class topic,k4 new;
```

**What Kafka comes in as, and what it replaces:**

- **It replaces the relay's *output / fan-out leg* and the point-to-point HTTP edges** — the part where the relay knows each consumer and pushes to each one. That becomes **publish to a topic + consumer groups subscribe themselves.** The relay no longer enumerates consumers; consumers opt in.
- **It does NOT replace the producer side.** The transactional outbox stays — it is the *textbook reliable on-ramp* into Kafka. The relay's job shrinks from "deliver to N consumers" to "publish the outbox to a topic" (or is replaced entirely by CDC/Debezium reading the outbox). Either way, transition events still write in-txn; nothing upstream of the outbox changes.
- **It does NOT replace the consumer business logic.** Each consumer is already a transport-agnostic `consume(DomainEvent)` handler (ADR-091). Today a relay call invokes it; tomorrow a Kafka consumer-group deserializes a message and invokes the *same* handler. Only the **driver layer** (what fetches an event and calls `consume`) swaps.
- **It does NOT move the internal notification consumer out of TMS.** It needs `build_permission_tree` and the user model, so it stays in-app and simply changes how events *arrive*.

**What Kafka adds that we don't have now:** replay, fan-out to subscribers the producer never heard of (this is how external companies integrate — they subscribe to topics against the published, versioned contract, no bespoke wiring), partitioned throughput, and consumer-group scaling.

**The two non-negotiables that make the swap safe** (both already mandated):
1. **Idempotency** — a broker is at-least-once, so duplicates are guaranteed. Consumers must dedup (e.g. ADR-091's `UNIQUE(source_event_id, user_id)`). The outbox relay can already double-deliver, so this is needed *today*, not just post-Kafka.
2. **No cross-event ordering assumptions** — a broker orders only within a partition. Each `consume()` must treat its event as self-contained.

> **Decision posture:** deferring the broker is the decision, not rejecting it. We run a table and a worker until measured fan-out / replay / throughput needs say otherwise — and the migration is pre-paid by the contract + idempotency + the transport-agnostic handler. Do not introduce Kafka before a real consumer or scale need demands it.

## Where each piece is documented

| Piece | Doc |
|---|---|
| Event contract, outbox, relay, evaluator | [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] |
| Boundary rule (core emits *what happened*, not *who to tell*) | [[ADR-087 — TMS Scope and Non-Goals]] |
| **Internal** notifications (dispatcher box + FCM, driver mobile) | [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]] |
| **External** notifications (LINE) + public tracking page | [[Notification & Tracking Service — Handoff]] |
| GPS sensor + routing abstraction (ETA inputs) | [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] |
| Live ETA cache + `/fleet/live` read path | [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] (2026-06-09 amendment) |

## Related

- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] — the mechanism this maps
- [[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)]] — the internal consumer + its broker-seam design
- [[Notification & Tracking Service — Handoff]] — the external/customer consumer, sibling on the same backbone
- [[ADR-087 — TMS Scope and Non-Goals]] — the integrate-at-the-edge boundary
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] — the sensor + routing inputs behind projection events
