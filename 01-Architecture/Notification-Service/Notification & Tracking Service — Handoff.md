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
    mockpub["mock event publisher\n(dev + test harness)"]
    consumer["event consumer\n(dispatch by type)"]
    registry[("tenant ↔ OA registry")]
    linking[("recipient linking\n& consent")]
    templates["message templates\n(Thai Flex cards)"]
    log[("delivery log")]
    track["public tracking page\n+ thin BFF"]
    webhook["LINE webhook intake\n(follow/unfollow, signature)"]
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
| 5 | **Public tracking page + BFF** | Token → map + ETA + status timeline. Full FE against the tracking-read fixture. |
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

## Related

- [[Event Backbone — Overview]] — where this consumer sits in the full event flow (it is the *external/customer* consumer; the internal one is ADR-091)
- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] — the contract and transport this consumes
- [[ADR-087 — TMS Scope and Non-Goals]] — the boundary that puts this in a sibling app
- [[project_subscription_integration|Subscription / SaaS integration]] — where per-tenant config (incl. OA mapping) lives
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] — GPS + ETA behind the tracking read shape
