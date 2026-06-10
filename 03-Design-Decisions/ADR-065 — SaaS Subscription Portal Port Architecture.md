# ADR-065 — SaaS Subscription Portal Port Architecture

#decision #module/auth #status/proposed

## Status

Proposed. Forward-design ADR for the future port of this TMS into a SaaS subscription ecosystem in which a separate **Subscription portal** owns user identity, plan/billing, and module entitlements. The platform is currently sold to two customer groups as separate isolated deployments (consistent with [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]]). This ADR captures the architecture we adopt **if and when** we consolidate those deployments onto a shared SaaS instance. ADR-031's single-tenant decision remains valid for the current per-customer-deployment model; this ADR re-applies multi-tenancy conditionally on the SaaS pivot.

## Context

Two customer groups run today on isolated deployments — no `group_id` columns, no cross-tenant data, no shared infrastructure beyond the codebase itself. A SaaS pivot would consolidate them onto one deployment, with the commercial option to sell per-module subscriptions (e.g. customer A pays for Vehicle Maintenance, customer B does not).

We do not want to bolt user identity, billing, and entitlement management into TMS itself. A separate **Subscription portal** already exists as the natural home for those concerns:

- User authenticates at Subscription (single login spanning multiple SaaS products).
- Subscription holds the plan, billing state, and per-tenant module entitlements.
- TMS becomes a **resource server** — it trusts Subscription's identity assertions and enforces entitlement constraints, but never originates them.

The current TMS auth flow (`@verify_required` in `app/api_auth.py`) issues its own access tokens with JTI revocation via `Tokenlist` + Redis cache. That infrastructure is reusable — we extend it rather than replace it.

## Decision

### Identity flow — Subscription as IdP, TMS as resource server

1. User authenticates at Subscription portal.
2. Subscription creates a session in its cache marking "user A is entering TMS" and redirects the browser to TMS with a short-lived **single-use redirect token** (JWT or opaque, signed/encrypted by Subscription).
3. TMS receives the redirect, calls **Subscription's `/validate` endpoint once** with the token. Subscription confirms legitimacy and returns the user's identity + entitlement snapshot.
4. TMS issues its own **access token + permission token** using existing infrastructure (`Tokenlist`, `jti`, Redis cache). Subsequent requests use TMS-issued tokens.
5. No per-request callback to Subscription. The validation hit happens once at session start.

### Multi-tenancy reintroduced via `group_id`

Tenant-scoped tables (`User`, `Role`, `Customer`, `Vehicle`, `Order`, `WorkOrder`, etc.) carry a `group_id` column. Every repository query filters by `group_id` derived from `g.group_id` set during `@verify_required`. This reverses the single-tenant simplification of [[ADR-031]] but only when running in SaaS deployment mode.

### Entitlement source of truth — Subscription

Subscription owns the `GroupEntitlement` data and the UI to change it. TMS never originates, edits, or surfaces entitlement-management UI. TMS receives entitlement changes via webhook and mirrors them locally.

### Local entitlement mirror table

TMS holds a `GroupEntitlement` table:

| Column | Type | Description |
|---|---|---|
| `group_id` | FK → Group | Tenant |
| `module_code` | string | e.g. `MAINTENANCE`, `SPARE_PARTS` |
| `granted_at` | datetime | Last time this row was activated |
| `last_event_id` | string | For idempotency on webhook replays |
| `last_version` | int | Monotonic version from Subscription; out-of-order events ignored |

This table is **read-mostly** — only the webhook handler writes to it. It is **not** consulted on the hot path (see [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]]). Its consumers are: the role/permission management UI, the periodic reconciliation job, and audit reporting.

### Webhook contract — Subscription → TMS

Subscription POSTs to a single TMS internal endpoint (`POST /internal/events`) for every cross-tenant state change — entitlement transitions, tenant bootstrap, and user lifecycle. Event-type discrimination happens via the `event_type` field inside the body, not via URL path. The frozen interface spec is the Subscription vault's `05-Module-Integrations/Integration — Subscription × TMS — Wire Contract.md`; this section summarises the parts TMS must implement.

- **Authentication**: HMAC-SHA256 of the raw request body using a shared secret, sent as `X-Signature: hmac=<hex>`. Constant-time comparison on TMS side. Static bearer tokens rejected — the signature must cover the body, otherwise body tampering goes undetected.
- **Envelope**: every event carries `event_id`, `event_type`, `version`, `timestamp`, `group_id`, and `payload`. Unknown payload fields are ignored; unknown `event_type` values are rejected (see response codes below).
- **Replay protection**: the `timestamp` field is signed (it lives in the body). TMS rejects events outside ±5 min of its clock.
- **Idempotency**: every event carries a unique `event_id`. TMS records seen `event_id`s and ignores duplicates. Necessary because networks drop responses and Subscription will retry.

  **TMS-side handoff contract**: the handler MUST wrap business state changes and the seen-event record in **one DB transaction**, in this exact order:

  ```python
  def handle_event(body):
      seen = SeenEvent.query.filter_by(event_id=body["event_id"]).first()
      if seen:
          return 200  # or 409 — Subscription's outbox treats both as success

      with db.session.begin():
          apply_event(body)                                      # business state
          db.session.add(SeenEvent(event_id=body["event_id"]))   # idempotency marker
      return 200
  ```

  Why both writes must share a transaction: if TMS crashes between `apply_event` and inserting the seen-event row, the transaction rolls back, the next retry from Subscription re-applies cleanly. If TMS crashes between the commit and sending the 200 response, the next retry sees the seen-event row and returns 200 without re-applying. Either way, the business state is applied exactly once.

  Subscription generates the `event_id` UUID once at outbox-write time and sends the same UUID on every retry attempt. Subscription's dispatcher does not generate a new UUID per attempt.
- **Ordering**: every event carries a monotonic `version` per `(target_system_id, group_id, dedup_key)` tuple — where `dedup_key` is event-type-specific (`"module:<code>"` for entitlement events, `"user:<id>"` for user events, `NULL` for one-shot `tenant_provisioned`). TMS tracks the last-seen version per tuple and rejects an event whose `version` is less than or equal to the stored value with `410 Gone` — superseded by a later event for the same key.
- **Response codes** (Subscription's outbox interprets these):

  | Code | Meaning | Outbox action |
  |---|---|---|
  | `200` / `204` | Accepted and processed | Mark `delivered` |
  | `409 Conflict` | Duplicate `event_id` (idempotent retry) | Mark `delivered` |
  | `410 Gone` | `version` ≤ last seen for the dedup tuple | Mark `delivered` |
  | `400 Bad Request` | Bad signature, timestamp out of window, unknown `event_type`, unknown `module_code`, dependency violation, malformed payload | DLQ — human triage |
  | `401 Unauthorized` | HMAC signature mismatch | DLQ — secret rotation skew |
  | `5xx` / timeout | Transient | Retry per Subscription's backoff schedule |

- **Retry + DLQ on Subscription side**: TMS may be down. Subscription retries with exponential backoff and eventually parks unresolved events in a dead-letter queue for human review.
- **Capability validation**: TMS validates incoming `module_code` against the module manifest (see [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]]). Unknown codes are rejected with 4xx. Expected-rare — covers the deploy-race window where Subscription has synced a newer manifest than the TMS pod handling the webhook. Subscription's retry resolves it as the rolling deploy completes.
- **Dependency validation**: events that grant a module whose `depends_on` modules are not already entitled (and not co-granted in the same event batch) are rejected with 4xx. Subscription is the primary enforcer of bundle dependencies via its SKU catalog; the reject is a backstop against bundle-logic bugs.

### Reconciliation endpoints

TMS exposes HMAC-authenticated GET endpoints Subscription calls during drift detection:

- `GET /internal/entitlements/<group_id>` — current entitlement state for a group.
- `GET /internal/users/<group_id>` — current TMS user mirror for a group.

GET HMAC scheme is **different from POST**: signature covers `path + "\n" + timestamp`, with `X-Timestamp` and `X-Signature` headers. ±5 min clock skew. Same per-pair `webhook_secret` as the POST channel. Used by:

- Subscription's periodic audit job to detect drift.
- Subscription's full-sync on plan import or migration.
- Manual operator diagnosis when entitlements or users look wrong.

Webhooks will eventually be lost or misapplied. Reconciliation is the safety net.

### Network hardening on top of HMAC

- IP allowlist between Subscription and TMS where both have stable IPs.
- Webhook endpoint exposed on an internal-only route, not the public-internet API surface.
- mTLS optional — HMAC + IP allowlist is sufficient for a known internal pair.

### No SuperAdmin user inside TMS

The platform owner administers via Subscription. TMS does not need (and must not have) a built-in role that can grant cross-tenant access or modify entitlements directly. Entitlement decisions enter TMS exclusively through the webhook.

## Consequences

- **Good:** Auth, billing, and entitlement concerns stay out of TMS. Subscription is one system; TMS is another. Each remains internally cohesive.
- **Good:** Existing `Tokenlist`/JTI revocation extends cleanly. Webhook-triggered token invalidation is the same code path as logout.
- **Good:** Hot path unchanged. Entitlement table is read-mostly, never queried on protected requests (see [[ADR-066]]).
- **Good:** HMAC + idempotency + reconciliation gives correctness without distributed transactions. Eventual consistency with an explicit drift-detection mechanism.
- **Tradeoff:** Multi-tenancy returns. Every tenant-scoped table needs a `group_id`, every query needs filtering. This is the cost [[ADR-031]] was trying to avoid. Justified by the SaaS business model — if the consolidation goes ahead, this cost is unavoidable.
- **Tradeoff:** Webhook reliability becomes a correctness concern for entitlement state. Mitigated by HMAC + idempotency + monotonic versioning + reconciliation endpoint.
- **Tradeoff:** Brief inconsistency window between an entitlement revoke event and active-token invalidation. Strict ordering of operations in the revoke flow (see [[ADR-066]]) plus the existing `Tokenlist` O(1) revocation keeps the window bounded to one in-flight request.
- **Tradeoff:** Coupling on a shared HMAC secret. Rotation procedure must be documented (overlap window where both old and new secrets validate, then cutover).
- **Migration:** No code change yet. Codebase remains single-tenant until SaaS port is greenlit. This ADR documents the target shape so that any future schema work (especially permission-table schema in [[ADR-066]] and permission-token claims in [[ADR-067]]) is shaped compatibly with the eventual port.

## Related

- [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]]
- [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]]
- [[ADR-067 — Permission Token Binding to Authenticated User]]
- [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]]
