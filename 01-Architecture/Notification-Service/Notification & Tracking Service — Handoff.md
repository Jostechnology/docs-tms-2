# Notification & Tracking Service — Handoff

#architecture #status/active #handoff

> Sibling app to the TMS. Owns the LINE provider, outbound notifications, recipient linking, and the public tracking page. Built in parallel with TMS, against a frozen contract and mocks — **does not touch TMS core.** Plugs in when TMS starts emitting.

Implements the consumer side of [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]], under the boundary rule of [[ADR-087 — TMS Scope and Non-Goals]]. This doc is the build brief for the engineer owning the provider.

## Why this is a separate app

The TMS owns the trip and its economics; it must not learn about LINE, channel tokens, message rendering, or recipient consent. Those live here. The two systems share exactly **two contracts** (below) and nothing else — no shared DB, no shared models, no imports across the line. That separation is the point: the provider work proceeds full-speed without risking TMS core, and integration day is a plug, not a merge.

## The two contracts (the only shared surface)

Everything else is free to change independently. These two are frozen jointly and versioned like an API.

1. **Event-in schema** — the typed trip events TMS emits ([[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] piece 1). Transition events (`wo.started`, `stop.arrived`, `stop.delivered`, `stop.failed`, `stop.departed`, `stop.load_start/end`) and projection events (`eta.slipped`, `stop.projected_miss`, `stop.stalled`). Payloads carry **IDs + scalars + `tenant_id` only** — never nested order graphs.
2. **Tracking read shape** — the JSON the public tracking page requests from TMS: status timeline + current GPS + ETA for a trip token. Defined as a fixture now; backed by one TMS read endpoint later.
   > **Amended 2026-07-27.** [[ADR-124 — Customer Tracking Link (Scoped Public Read over a Frozen Order Set)]] specifies that endpoint, and the shape is **not** the fixture's. A tracking link covers **a frozen set of one customer's orders**, whose stops may span several work orders — so the payload is rooted on `orders[]` with `trips` as a side lookup, not the fixture's single `trip_id` + single `eta`. The wire call is unchanged (`GET {TMS_TRACKING_URL}?token=…`); only the body differs. Cheap to amend because workstream 5 was never built — the fixture and `app/routers/tracking.py` are its only consumers. Also: `message_templates._tracking_footer` builds `?trip_id=…`, not `?token=…`, and already diverges from this service's own BFF — fix it to the token URL.

Until TMS is ready, the provider develops against a **mock event publisher** (a first-class tool — a script/UI that fires sample events on demand) and a **fixture** of the tracking read shape. The same mock publisher becomes the integration test harness later.

## Architecture

```mermaid
flowchart LR
  subgraph TMS["TMS core (do not modify)"]
    spine["Order → WorkOrder → Cost spine"]
    outbox[("outbox table")]
    relay["relay worker"]
    eval["projection evaluator"]
    readapi["tracking read endpoint"]
    spine -->|"same txn"| outbox
    eval -->|"eta.slipped / projected_miss"| outbox
    outbox --> relay
  end

  subgraph SEAM["Frozen contracts"]
    evschema{{"event-in schema"}}
    trackshape{{"tracking read shape"}}
  end

  subgraph NS["Notification & Tracking Service (intern owns)"]
    mockpub["mock event publisher<br/>(dev + test harness)"]
    consumer["event consumer<br/>(dispatch by type)"]
    registry[("tenant ↔ OA registry")]
    linking[("recipient linking<br/>& consent")]
    templates["message templates<br/>(Thai Flex cards)"]
    log[("delivery log")]
    track["public tracking page<br/>+ thin BFF"]
    webhook["LINE webhook intake<br/>(follow/unfollow, signature)"]
  end

  provider["central LINE provider"]
  consignee(["consignee / shipper on LINE"])

  relay -.->|"prod"| consumer
  mockpub -->|"dev"| consumer
  evschema -.-> relay
  evschema -.-> mockpub
  consumer --> registry
  consumer --> linking
  consumer --> templates
  consumer --> log
  templates --> provider
  provider --> consignee
  consignee --> webhook
  webhook --> linking
  consignee -->|"opens tracking link"| track
  track -.->|"prod"| readapi
  track -.->|"dev"| trackshape
  readapi -.-> trackshape

  classDef tms fill:#e8eef7,stroke:#4a6fa5;
  classDef ns fill:#eaf5ea,stroke:#5a9a5a;
  classDef seam fill:#f7f0e0,stroke:#b5912a;
  class spine,outbox,relay,eval,readapi tms;
  class mockpub,consumer,registry,linking,templates,log,track,webhook ns;
  class evschema,trackshape seam;
```

Dashed prod / mock edges show the swap: in dev the consumer is fed by `mock event publisher` and the tracking page reads a `fixture`; in prod the same two ports connect to TMS's `relay worker` and `tracking read endpoint`. Nothing else changes.

## Build order (provider side)

Start with the long pole, not the easy part.

| # | Workstream | Notes |
|---|---|---|
| 1 | **Recipient linking & consent** | The long pole. "Link your LINE to get delivery updates" — bind a follower's LINE userId to a customer/phone, opt-in/opt-out. Gates every notification, full of edge cases, and totally TMS-free. Do this first. |
| 2 | **Tenant ↔ OA registry** | Which tenant owns which OA; channel tokens; provider routing. Onboarding UI to register/revoke. |
| 3 | **Event consumer + mock publisher** | Subscriber that dispatches by event type. Build the mock publisher alongside it — it's how everything else gets tested. |
| 4 | **Message templates** | Per-event Thai copy and LINE Flex cards (arriving, delivered + ePOD image, exception), tracking-link button. |
| 5 | ~~**Public tracking page + BFF**~~ | **SUPERSEDED 2026-07-27** — the page moved into the TMS frontend (`tms-2-web` `/track`, shipped). See [[ADR-124 — Customer Tracking Link (Scoped Public Read over a Frozen Order Set)]] and the ADR-089 amendment of the same date: this service had no FE owner and the TMS already has the map + shell. Consequences here: `app/routers/tracking.py` and its fixture have no consumer left (dead code — delete at leisure, nothing depends on it), and the Flex "ติดตามสถานะ" button in `message_templates._tracking_footer` is **left as-is**. That button already pointed at a page that was never built (`{SERVICE_BASE_URL}/tracking?trip_id=…`, no credential), and it cannot be repaired by changing the URL — see the ADR-089 amendment for why linking a notification to a tracking link is an open design question, not a fix. |
| 6 | **Delivery log + dashboard** | Every push: sent / failed / retried, per tenant. Ops view. |
| 7 | **Webhook intake** | follow/unfollow/block, signature verification, normalize inbound. Foundation for any future inbound chatbot. |

Routing decision (recorded in [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]): push **through the central provider**, not a per-tenant webhook exposed from our API. Provider brokers channel tokens, signature, quota, retries.

## Recommended: migrate the provider Flask → FastAPI

The provider app is small today — a good moment to move it, and a poor one to defer. Recommended, with eyes open.

**Why it fits this service specifically:**
- **Webhook + push is I/O-bound fan-out.** Receiving LINE webhooks and pushing to the provider API is exactly the async-native workload FastAPI is built for; the TMS's sync Flask model is a worse fit here.
- **Pydantic *is* the contract.** Both frozen contracts (event-in schema, tracking read shape) become Pydantic models — validated at the door, versioned, and self-documenting. That enforces the seam mechanically instead of by convention.
- **Free OpenAPI / Swagger.** The mock publisher and the tracking BFF get generated, browsable API docs — high leverage for a solo engineer building against fixtures.
- **Small now, expensive later.** Almost no surface to port today; every month of provider growth raises the cost.

**Eyes open:**
- This is a **deliberate divergence** from the TMS stack (Flask 3.1 per [[project_tms_rebuild|stack]]). Acceptable *because* it's a separate app with no shared code — but it does mean two frameworks in the org. Worth it here; do not let it justify touching the TMS.
- Async discipline required (no blocking calls in the event loop) — a real but learnable shift for the engineer.
- If the provider is already entangled with sync libraries that have no async path, reassess. Otherwise, go.

**Verdict:** migrate now while it's cheap, model both contracts as Pydantic, lean on the generated docs. Keep it strictly inside this service.

## Integration day (TMS side, small)

When the provider is ready, the TMS work is: (1) emit events to the `outbox` in the originating transactions, (2) stand up the projection evaluator, (3) expose one tracking read endpoint matching the frozen shape. All three are already scoped in [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]. The provider swaps its two dev ports (mock publisher → relay, fixture → read endpoint) and ships.

> **Updated 2026-07-27.** Items (2) and (3) are no longer future work. The projection evaluator shipped with the ADR-089 amendment of 2026-06-09 (`eta-worker` + `eta:{group_id}:{wo_id}` cache + `GET /fleet/live`), and the read endpoint is specified by [[ADR-124 — Customer Tracking Link (Scoped Public Read over a Frozen Order Set)]] as `GET /api/tracking?token=…`. Integration day for this service is now smaller still: **the tracking page is no longer yours** (workstream 5 above), so the remaining swap is the mock publisher → relay port plus repointing the Flex tracking button at the TMS `/track` URL.

## Related

- [[ADR-124 — Customer Tracking Link (Scoped Public Read over a Frozen Order Set)]] — specifies the tracking read endpoint, and moves the public page out of this service
- [[Event Backbone — Overview]] — where this consumer sits in the full event flow (it is the *external/customer* consumer; the internal one is ADR-091)
- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] — the contract and transport this consumes
- [[ADR-087 — TMS Scope and Non-Goals]] — the boundary that puts this in a sibling app
- [[project_subscription_integration|Subscription / SaaS integration]] — where per-tenant config (incl. OA mapping) lives
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] — GPS + ETA behind the tracking read shape
