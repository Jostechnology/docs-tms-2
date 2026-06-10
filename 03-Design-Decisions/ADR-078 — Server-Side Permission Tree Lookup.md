# ADR-078 — Server-Side Permission Tree Lookup

#decision #module/auth #status/accepted

## Status

Accepted (2026-05-30). Removes the `X-Permission-Token` header and the signed-permission-tree JWT entirely; the permission tree becomes a server-side lookup keyed by `(group_id, role_id)` against the same Redis instance already used for the JTI cache. Triggered by an operational incident: a small `X-Trace-ID` header added by the logging pipeline pushed some requests past the upstream max-header-size limit because `X-Permission-Token` already carries a base64-encoded JWT of the full permission tree (500B–2KB depending on role action count).

Supersedes the surface protected by [[ADR-067 — Permission Token Binding to Authenticated User]] — the user-binding check on the permission token is no longer reachable code once the permission token is removed. ADR-067's underlying invariant (the permission tree is bound to one authenticated user) is preserved by a stronger mechanism: the tree is never client-supplied, so there is no token to capture and replay.

## Context

`@verify_required` in `app/api_auth.py:44-106` validates the access token (Authorization bearer, JTI revocation, group binding). Cheap and small.

`@decode_and_verify_permission_jwt` in `app/api_auth.py:121-197` reads `X-Permission-Token` (or body / query as fallback), decodes the JWT, extracts the base64-encoded `signed_permission_tree` from the payload, parses it to a list of `MODULE.action` strings, and runs `check_true_permissions` against the requested authorisations.

The FE injects both headers from a single interceptor at `tms-2-web/src/app/services/apiConfig.tsx:66`. `X-Permission-Token` is populated from the `permission_signature` value the FE received at login from `/api/get_role_permission` (built in `app/services/user_service.py:154-181` via `mint_permission_token`).

Two problems with the current shape:

1. **Header bloat is unbounded.** Every new module or action grows the tree. The header carries the whole tree on every request — including reads to endpoints that need no permission check at all (`@decode_and_verify_permission_jwt` is opt-in, but the FE still sends the header globally). The first request after adding a small additional header (`X-Trace-ID` ~40 bytes) was enough to trip the upstream limit on requests where the tree happened to be near the ceiling.

2. **Staleness on permission edits.** When `upsert_role_permission` (`app/services/user_service.py:419-483`) commits a permission change, every user on that role keeps their signed tree in localStorage until next login. A revoked permission remains usable on the FE-cached tree until the access token expires (10h) or the user logs out. There is no propagation path.

The Redis infrastructure to fix both is already in production: `app/services/cache_service.py` exposes `get/set/delete/delete_pattern`, and `verify_required` uses it as a sub-millisecond JTI existence cache with MySQL fallback. The same pattern (read-through with TTL, invalidate on write) is the right shape for the permission tree.

## Decision

### 1. Remove the permission token from the wire

- `X-Permission-Token` header: removed at the FE interceptor (`apiConfig.tsx:66`). Scattered body-side `permission_token` duplications in `settingServices.ts`, `systemSettingService.ts`, etc. — also removed.
- `mint_permission_token` (`user_service.py:139`) and `signed_permission_tree` JWT issuance: deleted.
- The `/api/get_role_permission` endpoint stays, but its response becomes UI-only: a plain list of `MODULE.action` strings the FE uses to render menu items, buttons, and disabled states. **It is no longer trusted for authorisation.** The FE never sends it back to the BE.

### 2. Server-side lookup keyed by `(group_id, role_id)`

The permission decorator (renamed for clarity from `decode_and_verify_permission_jwt` to `verify_permission`) reads `g.group_id` and `g.role_id` already set by `verify_required`, then:

```
key = f"perm:{g.group_id}:{g.role_id}"
tree = cache_service.get(key)
if tree is None:
    tree = build_permission_tree(g.role_id)        # MySQL fallback, existing function
    cache_service.set(key, tree, ttl=3600)         # 1h TTL, hard ceiling against silent drift
g.permission_tree = tree
check_true_permissions(authorizes, tree)
```

Read path is one Redis GET on the hot path. Cold cache (restart, eviction, first request after invalidation) costs one MySQL query — same pattern as JTI cache.

Key shape `perm:<group_id>:<role_id>`. Group prefix is defensive: roles are already group-scoped via `GroupScopedMixin`, but the prefix makes accidental cross-tenant key collision impossible and lets `delete_pattern("perm:<group_id>:*")` bust an entire tenant on demand.

TTL is a backstop, not a correctness mechanism. Correctness comes from explicit invalidation on write (§3).

### 3. Invalidate on permission edit

`upsert_role_permission` (`user_service.py:419-483`) — at the end of the commit, before returning:

```python
cache_service.delete(f"perm:{g.group_id}:{role_id}")
```

This is the only write path that mutates `RolePermission` rows. Any other future code that writes to `RolePermission` must call the same delete (enforced by code review; the function is the only such caller today).

Entitlement strip on tenant subscription change ([[ADR-066]]) — when entitlement edits cascade into `RolePermission` deactivation, the same delete fires for every role in the tenant. `cache_service.delete_pattern(f"perm:{group_id}:*")` covers it in one call.

### 4. Decorator surface

| Today | After this ADR |
|---|---|
| `@verify_required` | unchanged |
| `@decode_and_verify_permission_jwt(authorizes=[...])` | `@verify_permission(authorizes=[...])` |
| `g.permission_tree` set by permission decorator | unchanged behaviour, different source |

Routes that today carry both decorators (e.g. every controller in `app/controllers/`) need a one-token rename. Routes that today call `decode_and_verify_permission_jwt` with no `authorizes` (i.e. just to populate `g.permission_tree`) — also rename. Sed-replace across the controllers folder.

### 5. ADR-067 user-binding becomes moot

ADR-067 added a `username` claim to the permission token and verified `decoded_payload.get("username") == g.username` to close a token-replay bypass.

After this ADR there is no permission token. The access token still carries `username` and is JTI-revocable. The `(group_id, role_id)` lookup is keyed off `g.group_id` / `g.role_id`, which are set from access-token claims by `verify_required` — claims an attacker cannot forge without breaking the JWT signature on the access token, which is the same threat model that already protects authentication.

The defensive `g.username` check inside the old decorator (the "decorator ordering invariant" of ADR-067) is preserved in `verify_permission`: if `g.role_id` is unset when `verify_permission` runs, 401 immediately. Same load-bearing decorator-order contract, different field.

### 6. FE migration

`tms-2-web/src/app/services/apiConfig.tsx`:
- Line 66: delete the `X-Permission-Token` header.
- The `getSignaturePermTree` helper and all `permission_signature` localStorage reads/writes: keep for now, but rename the localStorage key from `permission_signature` to `permission_tree_for_ui` (or similar) to make it loud that this value is for UI rendering only and is never sent to the BE.
- Scattered services (`settingServices.ts`, `systemSettingService.ts`, etc.) that embed `permission_token` in request bodies: remove the field.

`/api/get_role_permission` response shape changes: returns `{permissions: ["MODULE.action", ...]}` instead of `{permission_signature: "<jwt>", permissions: ...}`. FE consumes only `permissions`.

Login response shape (`auth_service.py` token bundle): the `permission_signature` field is removed. The FE calls `/api/get_role_permission` after login to get the UI-only tree — same call already exists, so the timing window doesn't change.

### 7. Rollout

Single deploy. The FE and BE must ship together because:

- BE shipped first → FE still sends `X-Permission-Token`, BE ignores it. Works. But `verify_permission` is now reading from Redis — if Redis is cold and the BE was deployed before any login warmed the cache, every protected request rebuilds the tree from MySQL on first hit. One-time burst, self-healing in seconds. Acceptable.
- FE shipped first → FE stops sending `X-Permission-Token`, BE still expects it via the old decorator. Hard fail. Don't.

Order: BE deploy, smoke-test that `verify_permission` Redis miss path works, then FE deploy. No grace period for old in-circulation permission tokens because the BE deploy stops reading them at all — they don't go "invalid", they go "ignored". Existing access tokens stay valid; users do not need to re-login.

## Consequences

- **Good.** Every request header drops by 500B–2KB. The `X-Trace-ID` precipitating incident, and every future header addition under the same upstream limit, is no longer a permission-tree-induced ceiling.
- **Good.** Permission edits propagate to all users on that role on their next request (millisecond-scale). Today's behaviour was up-to-10h staleness or a forced re-login. This is a correctness improvement, not just a header-size fix.
- **Good.** No new infrastructure. Redis is already in production for the JTI cache; this adds another key namespace on the same client.
- **Good.** ADR-067's bypass surface vanishes structurally. Removing the surface is stronger than guarding it.
- **Good.** Cache pattern is identical to JTI cache, so the operational model (read-through, TTL backstop, invalidate on write, MySQL fallback) is one shape engineers already know.
- **Tradeoff.** Adds one Redis GET to every permission-checked endpoint. Sub-millisecond on the hot path. Cold-cache rebuild is one MySQL query against an indexed join — milliseconds, not seconds. Measured cost is below the noise floor of a typical request.
- **Tradeoff.** Permission staleness on the FE for UI rendering is unchanged: the FE still caches `permission_tree_for_ui` in localStorage and won't notice a permission edit until next `/api/get_role_permission` call (typically next login or page reload). The BE no longer trusts that cache for authorisation, so a stale FE tree at worst shows a button that 403's when clicked — a UI annoyance, not a security gap.
- **Tradeoff.** Every controller that uses `@decode_and_verify_permission_jwt` needs a rename. Pure mechanical sed-replace; touches a lot of files but no semantic edits. One PR, one diff.
- **Tradeoff.** `cache_service.delete` calls inside `upsert_role_permission` add a write-path responsibility that future contributors must remember. Mitigation: `upsert_role_permission` is the single chokepoint for `RolePermission` mutation today, and the delete is right next to the commit. A unit test that mocks `cache_service.delete` and asserts it is called with the correct key locks the contract.
- **Operational.** The cache key namespace `perm:*` is observable in Redis with `SCAN`. Operators can dump the full set of cached trees, and `delete_pattern("perm:<group_id>:*")` is a one-liner to force a tenant-wide reload after a permission-model migration.

## Related

- [[ADR-065 — SaaS Subscription Portal Port Architecture]] — the access-token plumbing this ADR keeps intact
- [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]] — entitlement strip cascade is the other write path that must invalidate `perm:*` keys
- [[ADR-067 — Permission Token Binding to Authenticated User]] — surface this ADR removes; the binding invariant is preserved structurally
- [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]] — `group_id` prefix on the cache key
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — earlier precedent for the read-through cache pattern in this codebase
