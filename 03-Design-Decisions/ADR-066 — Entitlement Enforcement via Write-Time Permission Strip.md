# ADR-066 — Entitlement Enforcement via Write-Time Permission Strip

#decision #module/auth #status/proposed

## Status

Proposed. Specifies how TMS enforces Subscription-managed module entitlements **without** baking the entitlement list into every issued permission token. Builds on [[ADR-065 — SaaS Subscription Portal Port Architecture]]. Conditional on the SaaS pivot — current single-tenant deployments do not need this mechanism.

## Context

Once entitlements are mirrored into TMS (per [[ADR-065]]), TMS must enforce them. The straightforward approach is a **two-layer check** at every protected request: a user's permission tree is intersected with their group's entitlement set, and the request only proceeds if the requested action is present in both. This was the initial design.

It was rejected because:

- The permission token already carries a base64-encoded `signed_permission_tree` (see `decode_and_verify_permission_jwt` in `app/api_auth.py`). It is one of the largest pieces of state TMS sends on every protected request.
- Duplicating the entitlement list into every token bloats every request header. Two customer groups become N groups under SaaS; the marginal cost compounds.
- Two-layer reasoning at request time means two places to read and two places to keep in sync mentally. The simpler model is one source of truth for "what this user can do".

The alternative: keep entitlements **off the token**, and instead **mutate the underlying permission rows** whenever entitlements change. The permission tree then always reflects the current allowed permissions — no runtime intersection needed, hot path is unchanged from today.

## Decision

### Hot path: unchanged

`check_true_permissions` in `app/utils.py` and `@decode_and_verify_permission_jwt` in `app/api_auth.py` are not modified by this ADR. They continue to check the requested action against `signed_permission_tree` only. The permission tree itself has been pre-filtered at issuance to exclude permissions for unentitled modules.

### On entitlement grant (webhook handler)

1. Upsert the `GroupEntitlement` row (per the webhook contract in [[ADR-065]]).
2. **No mutation of permission rows.** The admin in the affected tenant gains the *ability* to assign `MODULE.action` permissions to roles through the management UI. Nothing is auto-assigned; existing soft-archived rows from a prior subscription are restored (see "Re-subscribe restoration" below).

### On entitlement revoke (webhook handler)

All steps inside a single database transaction:

1. **Soft-archive** all role-permission rows where `module_code = X AND group_id = Y` by setting `is_active = false`. Do not delete.
2. Delete or soft-mark the `GroupEntitlement` row.
3. Add all active access tokens for that tenant to `Tokenlist` revocation (existing infrastructure — same code path as logout).
4. Commit.

Order matters: permission rows are soft-archived **before** tokens are invalidated. Any in-flight request that completes between the soft-archive and the token revocation operates on its already-decoded permission tree (stale by one request); any retry after the resulting 401 reaches a system already consistent.

### Permission-token issuance filters by `is_active`

When TMS issues a permission token (at login, after role change, on refresh), the `signed_permission_tree` is built from role-permission rows where `is_active = true`. Soft-archived rows do not appear in any newly-issued token.

### Role/permission management UI — the only consumer of the entitlement table at request time

Two queries against `GroupEntitlement`, both on the management UI, not on the hot path:

- **Form render**: query entitled modules for `g.group_id`. Restrict the grantable-modules list to those. An admin in a tenant without `MAINTENANCE` entitlement simply does not see `MAINTENANCE.*` actions in the grant form.
- **Form save**: validate every submitted `MODULE.action` against the entitlement set before persisting. Server-side enforcement — the UI filter is cosmetic; a malicious admin posting `MAINTENANCE.edit` directly to the API must still be rejected.

### Soft-archive over hard-delete

When a tenant cancels a module and later re-subscribes, the role configuration that referenced that module should not have to be rebuilt from scratch. The role-permission join table gets an `is_active` boolean. Revoke flips it to `false`; re-grant flips it back to `true` for matching rows (matched on `group_id + role_id + module_code + action`). Customer-experience win, one boolean column cost.

### Re-subscribe restoration flow

When a webhook re-grants a previously-revoked module:

1. Upsert `GroupEntitlement` row.
2. Update role-permission rows where `is_active = false AND module_code = X AND group_id = Y` → set `is_active = true`.
3. No token invalidation needed — granting is non-disruptive. Next-issued permission token picks up the restored rows naturally.

If the customer has never had this module before, step 2 affects zero rows; the admin assigns permissions manually through the management UI.

## Consequences

- **Good:** Permission token size unchanged. Existing `@decode_and_verify_permission_jwt` decorator code unchanged. Hot path stays O(1) in-memory against an already-decoded payload.
- **Good:** Single source of truth at request time — the permission tree. No two-layer mental model.
- **Good:** Re-subscribe restores configuration without operator re-work. Real win for the cancel-then-resubscribe lifecycle that SaaS customers actually exhibit.
- **Good:** Reuses the existing `Tokenlist` revocation pattern. No new revocation infrastructure.
- **Tradeoff:** Entitlement revoke is a multi-row write plus a token-revocation batch. Tenants with many active users experience a brief blip at the moment of revoke (next request after webhook → 401 → re-login → fresh token). Acceptable — entitlement changes are rare events, measured in months or quarters.
- **Tradeoff:** One in-flight request per user can complete with stale permissions during the revoke window. Bounded by request duration (sub-second). Strict revoke ordering (soft-archive permissions → invalidate tokens) prevents any retry from observing inconsistency.
- **Tradeoff:** Requires an `is_active` boolean on the role-permission join table. Schema change required at SaaS port time.
- **Tradeoff:** Permission-token issuance must include the `is_active` filter. Forgetting this filter is a silent bug: the token still carries revoked permissions. Mitigation: a single helper function `build_permission_tree(role_id, group_id)` that always applies the filter — all issuance sites must go through it.
- **Migration:** No code change until SaaS port. This ADR documents the soft-archive column as a precondition for any future role-permission schema work. Any schema change to the role-permission join table between now and the SaaS port should include the `is_active` flag from the start to avoid a second migration.

## Related

- [[ADR-065 — SaaS Subscription Portal Port Architecture]]
- [[ADR-067 — Permission Token Binding to Authenticated User]]
- [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]]
