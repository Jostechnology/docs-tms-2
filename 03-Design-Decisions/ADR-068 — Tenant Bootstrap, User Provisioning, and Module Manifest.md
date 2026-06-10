# ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest

#decision #module/auth #status/proposed

## Status

Proposed. Specifies (a) how a new tenant comes into existence in TMS when a customer first purchases TMS access via Subscription, (b) how individual employee users are provisioned ahead of their first login so they arrive with permissions already assigned, and (c) how TMS publishes its module catalog so Subscription can build a purchase UI without manually mirroring the list. Builds on [[ADR-065 — SaaS Subscription Portal Port Architecture]] and complements [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]] and [[ADR-067 — Permission Token Binding to Authenticated User]]. Conditional on the SaaS pivot — none of this applies to the current per-customer single-tenant deployments.

## Context

[[ADR-065 — SaaS Subscription Portal Port Architecture]] establishes the overall identity flow and entitlement webhook contract. This ADR covers three operational sub-problems left open by that ADR.

**Tenant bootstrap.** When a customer first buys TMS, TMS must come into existence for them: a `Group` row, an initial set of entitlements, and crucially a designated human who has the power to manage roles and assign permissions to other employees. Without that last piece, the tenant exists but nobody can log in with privileges — a brick.

**User provisioning.** Subscription is the source of truth for who works at the customer's company. TMS needs those user records too, ahead of first login, so an admin can pre-assign roles. Just-in-time provisioning (create on first login) was considered and rejected on UX grounds — the "log in, see nothing, wait for admin, log in again" sequence is a poor first impression.

**Module discovery.** When TMS ships a new module (e.g. Goods Storage), Subscription needs to know it exists to potentially sell it. Hardcoding the module list in Subscription works at two customers but drifts and creates a payment-flow risk: Subscription charging a card for a `module_code` that TMS doesn't recognise.

The identity model (three layers) is the given:

| Identity | Scope | Auth | Lives in |
|---|---|---|---|
| Main account | One per company | Email + password | Subscription only — never enters TMS |
| Subscription user | Many per company (created by main account) | Username + password | Subscription; mirrored to entitled programs |
| TMS user | Mirror of a Subscription user, scoped to one TMS group | SSO via Subscription portal | TMS `User` row, linked by `subscription_user_id` |

The main account never logs into TMS. Only Subscription users (created by the main account inside Subscription's console) SSO into TMS.

## Decision

### 1. Tenant bootstrap webhook

When the main account first purchases TMS, Subscription asks the main account "which of your Subscription users should be the initial TMS Owner?" then POSTs `tenant_provisioned` to TMS via the unified `/internal/events` endpoint (per [[ADR-065]]):

```json
{
  "event_id": "...",
  "event_type": "tenant_provisioned",
  "version": 1,
  "timestamp": "...",
  "group_id": 7,
  "payload": {
    "group_name": "Acme Logistics",
    "owner_subscription_user_id": 1234,
    "owner_username": "alice",
    "initial_modules": ["ORDER", "WORK_ORDER", "DRIVER", "VEHICLE", "MAINTENANCE"]
  }
}
```

TMS executes inside one transaction:

1. Insert `Group` row with `group_id`, `group_name`.
2. Insert one `GroupEntitlement` row per module in `initial_modules`.
3. Create the **Owner role** for the group (see below).
4. Insert a `User` row: `username = owner_username`, `subscription_user_id = owner_subscription_user_id`, `group_id = new_group_id`, `is_active = true`.
5. Assign the Owner role to this user.

Standard webhook safety rails (HMAC body signature, idempotency via `event_id`, monotonic `version` per dedup tuple, 5-minute timestamp skew window) apply per [[ADR-065]]. `tenant_provisioned` has `dedup_key = NULL` and is one-shot per `(target_system_id, group_id)`; a second arrival is rejected with `409 Conflict`. The `tenant_provisioned` event must precede any `user_created` event for the same group; out-of-order receipt is rejected with 4xx so Subscription's retry surfaces the bug.

### 2. Owner role

The Owner role is a **system role** with these properties:

- **Auto-created** at tenant provisioning. Cannot be deleted.
- **Permission set is auto-derived from current entitlements** — every action of every entitled module, plus the meta-permissions `ROLE.create`, `ROLE.edit`, `ROLE.delete`, `USER.assign_role`. Not operator-editable through the role management UI.
- **Updates automatically when entitlements change.** Entitlement grant for a new module immediately extends the Owner role's permissions; entitlement revoke immediately removes them. No manual re-grant required. Otherwise an entitlement grant for a new module would brick the tenant until someone (with what permission?) added the new permissions to the Owner role.
- **Last-Owner protection** — TMS rejects unassigning the final user holding the Owner role.
- **Multiple Owners allowed** — the Owner can grant the Owner role to additional users. Recommended for resilience.

The Owner role is the bootstrap **floor**, not the only role with role-management permissions. The Owner can grant `ROLE.create`, `ROLE.edit`, `USER.assign_role` to other roles (e.g. an "HR Manager" role with `USER.assign_role` but not `ROLE.create`). What makes the Owner distinct is the four invariants above — not exclusivity over role management.

### 3. Role-only permission model

There are **no user-level permission grants**. Permissions live on roles only. A user has permissions transitively through the roles assigned to them. This simplifies the soft-archive semantics of [[ADR-066]] (one join table to operate on) and the auto-derivation of the Owner role's permission set (compute once per role, not once per user).

### 4. Push user provisioning — gated on TMS entitlement

When the main account creates or disables a Subscription user, Subscription fires the corresponding webhook **only to programs the tenant is entitled to**. For TMS, the contract:

| Event | Status | TMS action |
|---|---|---|
| `user_created` | Phase 2 | Insert `User` row in the group with no roles. User is provisioned but powerless until a role-granter assigns them a role. |
| `user_disabled` | Phase 2 | Set `User.is_active = false`. Add active access tokens for this user to `Tokenlist` revocation. Soft-archive — do not delete role assignments. |
| `user_updated` | Deferred | When emitted: update mutable display fields (display name, email-on-file). Username is immutable in Subscription. |
| `user_re_enabled` | Deferred | When emitted: set `User.is_active = true`; existing role assignments preserved through the soft-archive. |

Phase 2 of the Subscription integration ships only `user_created` and `user_disabled`. `user_updated` and `user_re_enabled` are documented here so TMS's handler is shaped for them, but neither event is emitted today (per the Subscription vault's `Unplanned Topics` doc, §"Deferred event types"). TMS handlers can be added when Subscription starts emitting them.

JIT provisioning (create on first login) is rejected: it forces a "log in → no access → wait → log in again" loop that's a poor first impression. Push provisioning lets the admin assign roles before the user's first login, so they arrive with permissions in place.

Same webhook safety rails as entitlement events — HMAC body signature, idempotency, monotonic version per `(group_id, "user:<subscription_user_id>")` dedup tuple.

A tenant **without** TMS entitlements receives no `user_*` webhooks from Subscription. This keeps TMS's user table clean of users for tenants that haven't bought TMS.

### 5. Backfill on first TMS entitlement

When a tenant first becomes TMS-entitled (either at `tenant_provisioned` or when TMS is added to an existing tenant's subscription later), Subscription must backfill TMS with the existing Subscription-user list.

Backfill happens by firing one `user_created` webhook per existing Subscription user immediately after the entitlement grant. Reuses the same handler — no special-case code path. Ordering: entitlement event first (so the group exists and is entitled), then `user_created` events. Idempotent if retried.

### 6. Username uniqueness scoping

`(username, group_id)` is the composite unique constraint on the `User` table — not `username` alone. Two different tenants can both have a user `john_doe`. This is a multi-tenancy fundamental that gets missed when porting single-tenant codebases.

### 7. Module manifest endpoint

TMS exposes `GET /internal/modules` (HMAC-authenticated, same scheme as the webhook channel in [[ADR-065]]). Returns:

```json
{
  "manifest_version": "2026-05-15-1",
  "modules": [
    {
      "module_code": "ORDER",
      "version": 1,
      "depends_on": []
    },
    {
      "module_code": "WORK_ORDER",
      "version": 1,
      "depends_on": ["ORDER"]
    },
    {
      "module_code": "GOODS_STORAGE",
      "version": 1,
      "depends_on": ["WORK_ORDER"]
    }
  ]
}
```

The manifest is the **source of truth for which `module_code`s TMS recognises**. Sourced from `seeds/permissions.yml` (or a derived `seeds/modules.yml`) — every `module_code` appearing in the permission catalog appears here. Subscription consumes the manifest to render its purchase UI, validate pre-charge that a module being sold is actually known to TMS, and detect new modules to evaluate for commercialisation.

### 8. Manifest is capability-only, not sales

The manifest contains **technical identity only**. No display names, no marketing descriptions, no pricing, no sellability flag.

| Field | In manifest? | Why |
|---|---|---|
| `module_code` | ✓ | Canonical identity — the only thing both systems must agree on. |
| `version` | ✓ | Change detection for Subscription. |
| `depends_on` | ✓ | Technical constraint — Subscription must enforce when bundling. |
| `display_name` | ✗ | Marketing copy belongs to whoever writes the pricing page. |
| `description` | ✗ | Same. Sales-facing strings are Subscription's concern. |
| `price` / `tier` / `is_sellable` | ✗ | Pure commerce concerns. TMS has no opinion. |

Subscription maintains its own catalog of sellable SKUs, each composed of one-or-more manifest modules plus commercial metadata (marketing name, description, price plan, visibility, bundle composition). When a customer purchases a SKU, Subscription expands it to its constituent `module_code`s and fires one entitlement webhook per module. **TMS never sees the SKU, the bundle name, or the price.**

Subscription is free to ignore manifest modules. TMS publishing a module does not obligate Subscription to commercialise it. Subscription may decline to sell a module for any reason (pricing not ready, product not ready, strategic) and the module simply sits dormant in the manifest — capability ahead of commerce, by design.

### 9. Capability validation on entitlement webhooks

The entitlement webhook handler validates incoming `module_code` against TMS's known module catalog. Two cases:

- **Unknown module_code** — reject with 4xx. Expected-rare; covers the deploy-race window where Subscription has synced TMS's new manifest but the TMS pod handling this specific webhook is still on the pre-deploy code. Subscription's retry resolves it as the rolling deploy completes.
- **Dependency violation** — entitlement grants a module whose `depends_on` modules are not already entitled and not co-granted in the same event batch. Reject with 4xx. Subscription is the primary enforcer of bundle dependencies; the reject is a backstop.

Both rejections surface in Subscription's retry-with-DLQ machinery so platform operators see the failure.

### 10. Reconciliation endpoint for users

Mirroring the entitlement reconciliation in [[ADR-065]], TMS exposes `GET /internal/users/<group_id>` (HMAC-protected) returning the current TMS user list for a group. Used by:

- Subscription's periodic audit job to detect drift between its user list and TMS's mirror.
- Full-resync if Subscription detects a missing-user incident or recovers from a webhook outage.
- Manual operator diagnosis when user lists look wrong.

## Consequences

- **Good:** New tenant onboarding is one transactional webhook. No multi-step ceremony, no human in the loop on TMS side.
- **Good:** Owner role auto-updates with entitlements — tenants never get locked out by a new module grant. The "who manages the new permissions?" question answers itself.
- **Good:** Push user provisioning gives the right UX — admin pre-assigns roles, employee logs in once with permissions in place.
- **Good:** Module manifest cleanly separates capability (TMS) from commerce (Subscription). New modules don't require code changes in Subscription beyond Subscription's own SKU/pricing configuration.
- **Good:** Pre-charge validation in Subscription against the manifest prevents the failure mode of charging a customer for a module TMS doesn't recognise. The payment flow stays clean — no refunds, no held-charges, no support tickets from feature-paid-but-not-delivered.
- **Good:** Role-only permission model halves the surface area of the entitlement-revoke soft-archive — one join table to operate on.
- **Tradeoff:** Push provisioning stores `User` rows for employees who may never log into TMS. Storage cost is negligible (one row × number of TMS-entitled tenants' active users).
- **Tradeoff:** Webhook reliability becomes a correctness concern for user lifecycle as well as entitlements. Mitigated by the same HMAC + idempotency + monotonic version + reconciliation pattern as [[ADR-065]].
- **Tradeoff:** Backfill on first TMS entitlement creates a burst of N `user_created` webhooks. Subscription must not rate-limit itself out. Acceptable — onboarding is a rare event.
- **Tradeoff:** Dependency rejection in the webhook handler can fail a customer purchase mid-flow if Subscription has a bug in its bundle logic. Acceptable — surfacing the bug to Subscription's retry/DLQ is the correct outcome.
- **Tradeoff:** The manifest exposes TMS's internal module taxonomy to Subscription. If a module is renamed (`SPARE_PARTS` → `INVENTORY`), the manifest version bumps and Subscription's SKU catalog must be updated to reference the new code. Module-code renames are expensive — treat `module_code`s as stable public identifiers from first publication.
- **Migration:** No code change yet. When the SaaS port is greenlit, the bootstrap webhook handler, user lifecycle webhook handlers, manifest endpoint, and reconciliation endpoints are all net-new — none touch existing single-tenant code paths.

## Related

- [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]]
- [[ADR-065 — SaaS Subscription Portal Port Architecture]]
- [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]]
- [[ADR-067 — Permission Token Binding to Authenticated User]]
