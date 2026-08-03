# ADR-124 — Customer Tracking Link (Scoped Public Read over a Frozen Order Set)

#decision #module/work-order #module/order-mgmt #module/auth #status/proposed

## Status

Proposed — 2026-07-27. Three product decisions were taken in the originating discussion and are recorded inline: the public page lives in the TMS frontend (§Where the page lives — this **overrides** the sibling-service boundary drawn by [[Notification & Tracking Service — Handoff]], see the companion amendment on [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]); the live dot is **windowed**; the driver's **full name and portrait are shown by default**.

Supplies the "tracking read endpoint" that [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] and [[Notification & Tracking Service — Handoff]] both scoped for the TMS side but never specified. Neither document defined the token, its lifetime, or — critically — how a shared truck's payload is filtered per customer. This ADR supplies all three.

Design workbook: `tms-2/docs/design/tracking-link/DESIGN.md`.

## Context

Operators currently answer "where is my delivery?" by phone or LINE, reading off the control tower. The obvious fix — hand the customer a link — collides with the central fact of the [[Model — Order to Work Order Chain|Order → WorkOrder chain]]:

> **A WorkOrder is not owned by a customer.** Its stops resolve to `WorkOrderStop → OrderLocation → Order → Customer`, and a single WO routinely carries stops belonging to **several orders of several different customers**. There is no `WorkOrder.customer_id`, and there should not be.

So the thing we want to share — *a trip* — is precisely the thing we may not show. Every naive framing fails:

- **A per-WO link** shares a route that isn't one customer's.
- **A per-order link** is what the customer least wants: a distributor with eleven open orders would need eleven URLs, and would get a new one every day.
- **A "customer login"** is a whole authenticated portal — a second identity system, a second permission model, an onboarding burden on the operator, and out of scope for [[ADR-087 — TMS Scope and Non-Goals]].

The second problem is lifetime. A public URL with no natural end is a permanent disclosure. The originating request proposed "it expires when all the orders are closed", which is the right *primary* rule and insufficient on its own — see §Expiry.

The third problem is that stop filtering, which everyone reaches for first, is only half the leak. A live GPS dot discloses position with **no stop data attached to it at all**: a truck parked inside a competitor's distribution centre is a visible fact about a third party. And per [[ADR-081 — Line Sequence Numbers for Human-Readable Line Codes]] our human-readable codes are sequential per tenant, so exposing `work_order_code` to a customer who polls weekly hands them a volume estimate of the entire operation.

What we do *not* need to build: the ETA. The projection evaluator from the [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]#Amendment 2026-06-09 already computes live position + per-stop ETA for every `IN_PROGRESS` WO of every tenant and caches it in Redis under `eta:{group_id}:{work_order_id}`. This feature is a **filtered projection over an existing read model**, not new machinery.

## Decision

**Share a customer, not a trip.** The unit of sharing is a **TrackingLink**: one [[Customer]], plus a frozen set of that customer's [[Order|Orders]], addressed by an opaque secret in a URL. The payload is keyed on the customer's orders; trips appear only as a side lookup that stops point at.

### The entity

`t_tracking_link` (`AuditMixin`, `GroupScopedMixin`) + insert-only `t_tracking_link_order`.

| Field | Purpose |
|---|---|
| `token_hash` | SHA-256 of the secret, unique. The raw token is returned **once** at creation and never again — API-key discipline. Also means the URL survives a JWT signing-key rotation |
| `token_prefix` | first 8 chars in plaintext, so the operator list can identify a link without holding the secret |
| `customer_id` | **the audience anchor** — see below |
| `expires_at` | hard TTL, NOT NULL |
| `revoked_at` | manual kill |
| `last_accessed_at`, `access_count` | abuse signal; the only writes the public path may perform |

`t_tracking_link_order` is `(tracking_link_id, order_id)`, unique, **insert-only — no update or delete path exists**. The order set is immutable by construction; a different set means a different link. This is deliberate: a mutable list means the URL you emailed last week silently means something else today, and there is no way for the recipient to notice.

### `customer_id` is stored, not derived — and re-checked on every read

Visibility is the conjunction of two independent gates:

```
stop visible  ⟺  order_location.order_id ∈ link.order_ids
              AND order.customer_id == link.customer_id
```

The first gate alone would suffice on the day the link is minted. The second is what survives history: an order reassigned to another customer months later stops appearing, with no cleanup job and no operator action. Enforced at create (`TRACKING_LINK_ORDER_CUSTOMER_MISMATCH`) **and** on every read.

This is the difference between a privacy property that is *checked* and one that is *structural*. We want structural.

### Expiry — three gates, any one closes the link

Evaluated per request. **No cron, no scheduled job, no `closed_at` column** — [[ADR-002 — Compute on Read, Cache When Needed]] applies, and a `MAX(completed_at)` + `COUNT` aggregate answers this exactly.

| Gate | Rule | Why it exists |
|---|---|---|
| **A — order set closed** | every order `status ∈ (COMPLETED, CANCELLED)` **and** `now > MAX(completed_at) + grace` | The primary rule. The grace window (default **72 h**) exists because a link that dies the instant the last order completes dies at the exact moment the consignee wants to open it — to read the ePOD |
| **B — hard TTL** | `now > expires_at` | Backstop. Gate A never fires for an order stuck in `in_progress`, which would otherwise leave a live public URL open forever |
| **C — revoked** | `revoked_at IS NOT NULL` | Wrong recipient, leaked link, relationship ended |

Defaults: TTL **30 d**, tenant ceiling **90 d**, grace **72 h** — all [[System Setting]] rows.

HTTP: an unknown token is `404`; a **recognised but dead** token is `410 Gone` carrying the [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)|ADR-114]] Thai reason, so the page can say *why*. Telling the holder of a token that their own token expired is not a disclosure.

### Authentication — an opaque row, deliberately not a JWT

New module `app/tracking_auth.py`, sibling to `internal_auth.py`, never touching `api_auth.py`:

1. Read `token` from the **query string** — this is a URL people click, not a header they set.
2. `sha256` → look up `token_hash`. This runs in **system context** (`g.group_id` unset, which is naturally the case on a public request) — the documented `GroupScopedMixin` escape hatch. Sound because `token_hash` is globally unique, so there is no cross-tenant ambiguity to resolve.
3. Evaluate the three gates.
4. Set `g.group_id = link.group_id`. **From here the auto-filter scopes every subsequent query for free** — the read service needs no tenant predicates of its own.
5. Set `g.username = f"track:{id}"` so `AuditMixin` has something honest to stamp.
6. Extend the existing `before_flush` listener to **raise if any object other than the link's own telemetry row is dirty while `g.tracking_link` is set.** "A public token cannot write" becomes a property of the session, not of every future developer remembering.
7. Rate-limit on the token hash via the existing `flask_limiter`.

**Why not a JWT.** Three reasons, in order of weight: (1) `verify_required` would need a branch for a token with no `user_id`, no `role_id` and no permission tree — that reopens precisely the surface [[ADR-067 — Permission Token Binding to Authenticated User]] closed, and the public door must stay out of the authenticated door's code path; (2) a JWT is self-contained, so revocation needs a DB round-trip anyway, and the row is already the cheapest truth (cf. `Tokenlist` in [[ADR-108 — Source-Scoped Session Revocation]]); (3) the link is a durable, listable, revocable, telemetried object an operator manages in a UI — that is a row, not a claim set.

### The read shape — orders are the spine, trips are a leaf

```
{ link:   { label, customer_name, expires_at, state },
  trips:  { "T_<hmac>": { plate, driver, live|null, live_suppressed_reason,
                          next_leg_polyline|null, stale } },
  orders: [ { order_code, status,
              stops: [ { stop_ref, trip_ref, stop_type, name, address, lat, lng,
                         sequence_in_order, status, promised, eta, late,
                         arrived_at, departed_at, rating, evidence[] } ] } ] }
```

**Trips must be a side lookup, never the spine.** Two reasons. Factually, one order's stops can span several WOs (replan, migration, multi-day), so a trip-rooted shape cannot even express the data. And defensively: if trips were the spine, the next field anyone naturally adds is `trip.stops[]` — and that single field leaks the entire multi-customer route. **This shape leaves nowhere to put it.** The schema enforces the privacy rule so that no future reviewer has to.

Deliberately absent, and why:

| Omitted | Reason |
|---|---|
| `work_order_code`, `work_order_id` | Sequential per tenant ([[ADR-081 — Line Sequence Numbers for Human-Readable Line Codes]]) — weekly polling yields a volume estimate. Emit an HMAC'd `trip_ref` |
| `WorkOrderStop.sequence` | Reveals how many other stops share the truck. Renumber within the customer's own order |
| `work_order_stop_id`, `order_location_id` | Same sequential-id inference; also stops a public frontend from ever being built to call an internal endpoint with them |
| Any other stop — including a count or a hint of one | Not greyed out, not "และอีก 3 จุด". **Absent** |
| Cost, revenue, subcontractor identity, other order codes | Permanently out of scope |

Stop labels prefer `OrderLocation.name` ([[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]) → `contact_name` → `address`; the evaluator's blob currently carries only `contact_name`.

### The live dot is windowed

Stop filtering does not contain the GPS dot, which discloses position independently of any stop data. **Decision: `windowed`.** The dot is emitted only while the trip is *inbound to, or working,* one of this link's own stops — `blob.next_stop_id ∈ my stops`, or one of my stops is currently arrived / in service ([[ADR-100 — Stop Lifecycle Timestamps and Detention Cost]] stamps). Otherwise the dot is withheld with `live_suppressed_reason`, **and the ETA is still shown**.

This grants the consignee the only thing they actually want — *is it coming to me, and when* — while disclosing nothing about where the truck sits on someone else's business. `next_leg_polyline` inherits the same gate automatically, since by definition it draws a line to the next stop.

Tenant setting with three values (`windowed` default, `always`, `never`). Note that **เหมาคัน / `is_dedicated_trip` orders ([[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]]) are single-customer by construction**, so windowing never suppresses anything there.

### Driver identity is shown; the presign clamp is therefore mandatory

**Decision: full name + portrait photo, on by default** (phone stays off). The trust signal wins — the consignee knows who is arriving at their gate, which is the difference between a delivery and a stranger at the dock. Both remain tenant settings for operators who want to dial back.

Because the photo is on by default, the presign clamp stops being a nicety. `storage_service.get_presigned_url` takes `expires_seconds`, and the public projection **must** pass `min(PRESIGNED_URL_TTL, seconds_until_link_dies)` for portraits and for [[Stop Evidence]]. Without it a presigned URL scraped from the page keeps resolving after the link is revoked — **the revoke button would be a lie.** The internal `fleet_service._presigned()` helper takes no TTL and must not be reused on this path.

ePOD evidence for the customer's own stops is shown (default on): genuinely valuable, and third-party-free by construction.

Plate is always shown. The consignee needs it at the gate, and it is painted on the side of the truck.

### ETA is reused, with three gaps stated rather than hidden

The read path mirrors `fleet_service.get_fleet_live` exactly: scoped SQL first (link's orders → `OrderLocation` → `WorkOrderStop` → `WorkOrder`), then `eta_cache.get_many` for **only those wo-ids**, then filter `eta_per_stop` to the customer's own stops. The invariant that keeps Redis tenant-safe — *the wo-id list always comes from a tenant-scoped MySQL query; never fetch a Redis key by a client-supplied id* — carries over untouched. **No eta-worker change, no new cache key, no new routing calls.**

Three limits the frontend must be designed around, not papered over:

1. **`PLANNED` work orders have no ETA and no dot.** The evaluator only walks `IN_PROGRESS`. For a next-day delivery that is *most of the link's life*, so "ยังไม่เริ่มออกรถ" + the promised window is a first-class state, not an empty map.
2. **ETA lives in Redis with a TTL.** An eta-worker outage silently removes it. Internally tolerable; customer-facing it is not — surface `updated_at` and degrade explicitly past a staleness threshold.
3. **A customer's ETA is computed *through* other customers' stops, and that is correct.** It is why the number is accurate. A timestamp discloses no third-party identity. Recorded here so that nobody later "fixes" it by recomputing a direct-line ETA, which would be a strictly worse number sold as a privacy improvement.

### Where the page lives

**Decision: the public page is a new thin route at `/track` in `tms-2-web`**, reusing only the leaf `TMSMap` component — explicitly **not** `ControlTowerLive.tsx`, which is a fleet-wide dispatcher console carrying driver photos and authenticated service calls. The LINE Flex "ติดตามสถานะ" button points at that URL.

This **overrides** [[Notification & Tracking Service — Handoff]] workstream 5, which placed the public tracking page in the sibling service. The justification is the same one already accepted in [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]]#Amendment 2026-06-12, which moved OA registration into the TMS for identical reasons: **the sibling service has no frontend owner, and the TMS already has the shell, the map, and the design system.** A companion amendment on ADR-089 records the boundary move; see it for what did and did not change.

### Operator surface

New permission module **`TRACKING_LINK`** (`view / create / delete`) — handing tenant data to an outsider is a distinct capability from editing an order and must be grantable separately. This pulls in [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]] / [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]] entitlement and manifest wiring; it is a dependency, not a freebie.

`POST /api/tracking-link` (returns the full URL with the raw token, once) · `GET /api/tracking-link` (list + derived state) · `GET /api/tracking-link/<id>` (detail + telemetry, **never re-reveals the token**) · `POST /api/tracking-link/<id>/revoke` · `POST /api/tracking-link/for-order/<order_id>` (one-click from Order detail).

Public: `GET /api/tracking?token=…`.

## Alternatives Rejected

**Per-WorkOrder token.** The natural shape, and wrong: a WO is not a customer's object. Every payload would need the same filtering anyway, and the customer would receive a new URL per trip — the exact churn the request set out to avoid.

**Per-Order token.** Correct on privacy, unusable in practice. A distributor with eleven open orders gets eleven URLs and a twelfth tomorrow.

**Mutable order list on an existing link.** Superficially convenient ("just add today's order"). Rejected: the URL already sent means something different afterwards, silently, with no signal to the recipient and no audit of what they could see when. Immutability makes the disclosure surface of a given link a fixed, reviewable fact.

**A customer login / portal.** A second identity system, a second permission model, per-contact onboarding for the operator, password resets. Out of proportion to "where is my truck", and out of scope per [[ADR-087 — TMS Scope and Non-Goals]].

**JWT-based token.** See §Authentication. Would force a no-user branch into `verify_required`.

**A `closed_at` column maintained by cron.** A second source of truth and a new scheduled job, for something derivable in one aggregate.

**Greying out other customers' stops instead of omitting them.** "3 other stops" is itself the disclosure — route density and customer count per truck are competitive facts.

**Coarsening the live dot to a district centroid when not inbound.** A third option between `always` and `windowed`. Rejected as muddier in both directions: more code than suppression, and still a disclosure.

## Consequences

- **The privacy guarantee is carried by the schema, not by reviewers.** Trips-as-leaf leaves no field in which a route can be leaked; the two-gate visibility rule survives customer reassignment. The cost is a payload shape that reads oddly to anyone expecting trip-rooted JSON — hence this section of the ADR.
- **A public, unauthenticated read surface now exists on the TMS API.** Mitigated by: no writes possible (session-level guard), no user identity to escalate, rate limiting, three independent expiry gates, and a hashed secret at rest. It remains a new class of surface for this codebase and should be treated as such in review.
- **A revoked link truly dies only if the presign clamp ships.** This is the one place where a missing `min()` silently converts a security control into decoration. It belongs in the test suite, not in a comment.
- **The eta-worker becomes customer-facing infrastructure.** Its outages were previously an internal annoyance; they are now visible to customers. No change in code, a real change in operational priority.
- **The [[Notification & Tracking Service — Handoff]] read-shape contract must be amended.** Its fixture is single-trip / single-ETA and cannot express a multi-order link. Cheap today — workstream 5 was never built, so only the fixture and a BFF stub consume it — but it is a coordinated change, not a unilateral one. The wire call itself (`GET {TMS_TRACKING_URL}?token=…`) already matches. Separately, `message_templates._tracking_footer` builds `?trip_id=`, not `?token=`, and already diverges from its own BFF.
- **First consignee-facing use of the ADR-114 Thai locale.** Every prior Thai string targets an operator. On the public endpoint the Thai message *is the page copy*, read by someone outside the company — it needs polite consumer register, not ops shorthand.
- **Subcontracted trips ([[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]) and GPS-less tenants degrade to plate + timeline + promised windows.** Still useful; not a blocker.

## Implementation Surface

Migration `a134tracklink`, revising `a133ffrmethod` (the saas-dev head — note `a131burdenrule` already branched to `a132wofixedshare → a133ffrmethod`). Full phase plan in `tms-2/docs/design/tracking-link/DESIGN.md` §14.

Net-new: `t_tracking_link` + `t_tracking_link_order`, `app/tracking_auth.py`, `tracking_link_service`, `tracking_read_service` (the privacy-critical projection — its own test file), the `TRACKING_LINK` module, nine [[System Setting]] rows, nine ADR-114 codes, the operator FE (create modal on Order detail + link list), the public `/track` page.

Reused unchanged: `eta_service` / `eta_cache`, the `fleet_service` cache-read invariant, `GroupScopedMixin`, `flask_limiter`, `CORS(app)`, `storage_service`, `TMSMap`.

Tests that gate the ship: another customer's stop on the *same WO* is absent; a revoked / expired / all-closed link returns 410; any write attempt from the public path raises; `next_leg_polyline` is null when the next stop is not the link's; the dot is suppressed when `next_stop_id` belongs to another customer; presigned portrait and ePOD URLs carry a TTL no longer than the link's remaining life.

Note for the frontend: `AppRoutes.tsx` force-redirects unknown paths to `/login`, so the public route must be mounted **above** that bootstrap effect (or added to `allowedNoTokenPaths`).

## Related

- [[ADR-089 — Domain Event Backbone and Outbound Notification Boundary]] — scoped the tracking read endpoint; its 2026-06-09 amendment supplies the ETA/position cache this projects; a companion amendment records the page-location move
- [[Notification & Tracking Service — Handoff]] — the frozen read shape being amended, and the workstream this supersedes
- [[ADR-087 — TMS Scope and Non-Goals]] — why this is a scoped read, not a customer portal
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] — GPS behind the live dot
- [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]] — the `close_time` promised window ETA is measured against
- [[ADR-100 — Stop Lifecycle Timestamps and Detention Cost]] — arrived / departed stamps in the timeline and the windowing test
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] — the stop label snapshot
- [[ADR-081 — Line Sequence Numbers for Human-Readable Line Codes]] — why codes and ids are HMAC'd out of the payload
- [[ADR-067 — Permission Token Binding to Authenticated User]] · [[ADR-108 — Source-Scoped Session Revocation]] — the authenticated door this deliberately does not touch
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] — first consignee-facing Thai copy
- [[ADR-002 — Compute on Read, Cache When Needed]] — why expiry has no cron and no column
- [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] — เหมาคัน trips where windowing is a no-op
- [[Model — Order to Work Order Chain]] — the WO-is-not-per-customer fact this whole ADR is built around
