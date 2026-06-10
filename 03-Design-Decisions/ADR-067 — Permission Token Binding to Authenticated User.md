# ADR-067 — Permission Token Binding to Authenticated User

#decision #module/auth #status/accepted

## Status

Accepted and implemented (2026-05-19). Closes an authentication-binding gap in the current `decode_and_verify_permission_jwt` flow where the permission token carries no proof of which user it was issued for, allowing a captured permission token to be paired with an unrelated access token to obtain elevated permissions. Independent of the SaaS pivot — the gap existed in the single-tenant codebase and the fix applies there.

## Context

Two token decorators in `app/api_auth.py`:

- **`@verify_required`** decodes the access token, sets `g.username` and `g.role_id` from token claims, and validates the JTI against `Tokenlist` (Redis fast path + MySQL source of truth). The access token is bound to a user via the `username` claim and revocable via JTI.

- **`@decode_and_verify_permission_jwt`** decodes the permission token (from `X-Permission-Token` header, request body `permission_token`, or `permission_token` query parameter). It extracts `signed_permission_tree` from the payload, base64-decodes it, and checks the requested authorisations against the tree. It does **not** check that the permission token was issued for the same user as the access token.

The signature on the permission token proves only that TMS issued it. It does not prove *for whom*. A permission token captured from one user (server logs, browser history, network interception of a non-TLS path, leaked support bundle) can be presented by any other authenticated user — or by the original attacker holding their own valid access token — and the permission tree it carries will be accepted at face value. The attacker gains whatever permissions the captured token grants.

The access token already proves user identity via `username` + JTI revocation. The permission token does neither. They must be bound together so that possessing one without the other is useless.

## Decision

### Add `username` to the permission token payload at issuance

The permission-token issuer (the same login/refresh code path that produces the access token) writes the issuing user's `username` into the permission token payload, alongside the existing `signed_permission_tree`. Optionally also `role_id` for symmetry with the access token claims.

### Verify the binding in `decode_and_verify_permission_jwt`

Decorator composition: `@verify_required` always precedes `@decode_and_verify_permission_jwt` on protected routes. By the time the permission decorator runs, `g.username` is set.

After decoding the permission token, compare:

```python
if decoded_payload.get("username") != g.username:
    return jsonify({"error": "Permission token user mismatch"}), 401
```

Mismatch → 401. The error message must not echo back the expected or received username (avoid leaking valid usernames to a probing attacker).

### Decorator ordering becomes load-bearing

`@verify_required` must run before `@decode_and_verify_permission_jwt`. Today this is the convention; the ADR makes it a contract.

Defensive check inside the permission decorator: if `g.username` is unset when the decorator runs, return 401 rather than skipping the binding check. This prevents a future refactor that accidentally reorders decorators from silently reopening the bypass.

### Reject permission tokens lacking the binding claim

A permission token without a `username` claim is treated as invalid (401). This is the rollout cutover: at the deploy boundary, all in-circulation permission tokens become invalid because they lack the new claim. Users are forced to re-login. There is no grace period — a grace period that accepts missing-claim tokens leaves the bypass window open for the full duration of the grace.

### No change to permission-token revocation

This ADR does not add JTI revocation for permission tokens. The user-binding alone closes the bypass: a captured token without the matching access token is useless, and the matching access token is already revocable via `Tokenlist`. Adding permission-token JTI revocation is orthogonal and not required for this fix.

## Consequences

- **Good:** Closes a real authentication bypass. A leaked permission token without the matching access token is useless.
- **Good:** A leaked access token alone is also insufficient — it lacks the permission tree. Both must leak to escalate, and revoking either via `Tokenlist` (access token) or forcing re-login (permission token) shuts down the attack.
- **Good:** Reuses `g.username` already set by `@verify_required`. No new state, no new database lookups, no new cryptographic operations.
- **Good:** Cheap to implement: one extra claim at issuance, one extra comparison at verification, both inside already-hot code.
- **Tradeoff:** Existing permission tokens in circulation lack the `username` claim and become invalid at deploy. All active users must re-login. Mitigation: announce a maintenance window, deploy at a low-traffic hour. Alternative (rejected): a grace period that accepts missing-claim tokens — defeats the purpose of the fix for the duration of the grace.
- **Tradeoff:** Permission tokens can no longer be reused across users for administrative or debugging convenience. Intentional. Cross-user token reuse is precisely the bypass this ADR closes. Operator workflows that depended on token reuse must be replaced with an explicit `impersonate` flow that issues a fresh access+permission pair for the impersonated user, with audit logging.
- **Tradeoff:** Decorator ordering becomes a correctness invariant. Documented in `app/api_auth.py` and enforced by the defensive `g.username` check.
- **Migration:** Implementation touches (a) the permission-token issuer at login/refresh in the auth service, and (b) `decode_and_verify_permission_jwt` in `app/api_auth.py`. Both changes deploy together — splitting them either rejects all current tokens prematurely (issue only) or leaves the bypass open (verify only). One PR, one deploy.

## Related

- [[ADR-065 — SaaS Subscription Portal Port Architecture]]
- [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]]
- [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]]
