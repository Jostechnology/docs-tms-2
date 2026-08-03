# ADR-108 — Source-Scoped Session Revocation

#decision #module/auth #status/active

## Status

Accepted. Amends the **single-session-per-user rule** that `login_service` has enforced implicitly since the first auth build, and that [[ADR-077 — Driver Mobile Login in SaaS]] §52/§63/§123 explicitly aligns its driver-security model to. This ADR relaxes that rule along one new axis — the **client source** — so that a user may hold one live session per source concurrently. Within any single source the rule is unchanged: a second login from the same source still revokes the first. ADR-077's lost-phone story is preserved because all mobile clients share one source string (`mobile`), so two phones still collide. ADR-067 (permission-token binding) and ADR-088 (PIN-on-open) are unaffected — the JTI/`Tokenlist` revocation lever they depend on stays the source of truth.

## Context

`login_service`, `refresh_token_service`, `branch_select`, and `driver_login_service` all revoke every prior token for a `user_id` before minting a new pair:

```python
_bust_jti_cache_for_user(user.user_id)
Tokenlist.query.filter_by(user_id=user.user_id).delete()   # source-blind wipe
```

This is the single-session-per-user rule. It was never a standalone decision — it fell out of "delete the old, insert the new" — but ADR-077 leans on it for the driver lost/handed-over-phone story (§121: revoke → `Tokenlist` rows deleted → lost phone's next refresh returns 401), and ADR-077 §123 cites it by name to justify "same driver on two devices: not supported."

The rule now actively harms a real workflow. External services increasingly hold a user's access token on that user's behalf — MCP clients being the driving case, but the same is true of any long-lived integration. Because the wipe is source-blind, the moment the user logs into the web app their MCP token is deleted, and vice versa. In practice most users run MCP *alongside* the web app, so the two clients fight over the single session slot and one is always broken. There is no way today to say "these two live sessions belong to the same human but different front-doors, leave them both alone."

We want: `UserA-MCP` and `UserA-APP` coexist; a second `UserA-APP` login revokes the first `UserA-APP`. Same user, same source → revoke. Same user, different source → coexist.

## Decision

### 1. Add a `source` dimension to the session identity

`Tokenlist` gains a `source` column (`VARCHAR(20)`, nullable for backfill, treated as `"web"` when absent). The session identity for revocation purposes becomes the pair **(`user_id`, `source`)** rather than `user_id` alone. `token_type` (access/refresh) is orthogonal and unchanged — each (user, source) session still owns exactly one access + one refresh row.

The access and refresh JWTs carry a matching `source` claim, minted in `encode_token` alongside the existing `jti` / `group_id` claims. `verify_required` does **not** gate on `source` — it is not an authorization axis, only a revocation-scoping key. A token with no `source` claim (pre-deploy) is treated as `"web"`, same defaulting as the column.

### 2. Source is client-declared, defaulted, and allow-listed

The login request declares its source via an `X-Client-Source` header (falling back to a `source` field in the login body). Two properties are load-bearing:

- **Not a security boundary.** A caller holding valid credentials could lie about its source to avoid revoking its own other session. That is the entire blast radius — a user affecting only their own sessions — so it needs no defence. `source` is never consulted for authorization; `verify_required` ignores it.
- **Defaulted for backwards compatibility.** `source or "web"`. Every existing web/mobile client that sends nothing lands on `"web"` and keeps today's exact single-session behaviour. Only a client that opts into a distinct source string gets its own slot. No client change is required to preserve current behaviour; the web app is unaffected until it chooses to send a source.

To stop a buggy or hostile client from spraying unbounded rows per user, `source` is validated against a fixed allow-list — `{web, mobile, mcp}` — and anything else is rejected at login with a 400. The list is a single constant so adding a front-door (e.g. a future partner integration) is a one-line change plus this ADR's amendment.

### 3. Every issuance and revocation site scopes by (user_id, source)

- **`login_service`** reads the declared source, and scopes both the cache bust and the `Tokenlist` delete to `(user_id, source)`. Only the same-source session is revoked.
- **`refresh_token_service`** reads `source` off the incoming refresh token (never off a header — a refresh must not be able to migrate its session to another source) and carries it into the new pair, scoping its delete to that source. A refresh preserves the session's source across rotation.
- **`branch_select`** carries the source through unchanged from the token it upgrades.
- **`_bust_jti_cache_for_user`** takes an optional `source` argument and adds it to the lookup query. Called with no source it retains the whole-user bust (used by the wipe sites below).

### 4. Mobile is a single source; device-revoke stays a total wipe

All mobile clients — driver app included — send `source = "mobile"`. Two phones for one driver therefore still collide on `(user_id, "mobile")`, so ADR-077 §123 ("same driver on two devices: not supported") holds without change, and the pairing-supersede path is unaffected.

Device revocation (`POST /api/drivers/<id>/revoke-device`, and the auto-revoke on 10 failed PINs) continues to call `_bust_jti_cache_for_user(user_id)` **with no source** — a deliberate total wipe across every source for that user. Rationale: a lost or hostile phone is a whole-identity compromise, not a per-front-door one, so ADR-077's lost-phone story (§121) stays maximally safe — revoking the device kills the web and MCP sessions too, not just the mobile one. Source scoping narrows *login-time* revocation only; explicit security revocation stays broad.

## Consequences

- **Good.** MCP and the web app coexist for the same user — the driving workflow works. Any number of distinct front-doors can each hold one live session.
- **Good.** Backwards compatible with zero client changes: absent source ⇒ `"web"` ⇒ today's single-session behaviour, both in the column default and the JWT claim.
- **Good.** The driver-security invariants ADR-077 depends on are preserved: mobile-to-mobile still single-session (shared `mobile` source), and device-revoke stays a total cross-source wipe.
- **Good.** `source` is never an authz axis, so a lied-about source can only affect the liar's own sessions — no privilege or tenant-scope implication.
- **Tradeoff.** The single-session-per-user guarantee is genuinely weaker: a user can now have concurrent live sessions across sources, so a leaked web token is no longer implicitly killed by a mobile login (and vice versa). Explicit logout/refresh/device-revoke remain the levers; this is an accepted relaxation, not an oversight.
- **Tradeoff.** Session count per user is now bounded by the allow-list size (3) rather than 1. The allow-list is the cap that keeps this from being unbounded.
- **Migration.** `t_token_list` gains a `source` column, `NOT NULL DEFAULT 'web'`. Existing rows are **backfilled to `'web'`** (add nullable → `UPDATE … WHERE source IS NULL` → enforce `NOT NULL`). The backfill is load-bearing, not cosmetic: the revocation delete matches on `source = 'web'`, so a legacy row left at `NULL` would dodge the scoped delete and leak one dead session per user. This refines the original "reads default to 'web'" plan into a literal value. Migration `a108sourcescopedsession`, down_revision `a108wosunplanned` (single head).

## Implementation

| Change | Location |
|---|---|
| `Tokenlist.source` column + migration (nullable `VARCHAR(20)`) | `app/con_sqlalchemy.py`, new alembic revision |
| `source` claim minted into access + refresh JWTs | `app/utils.py` (`encode_token`) |
| Source read (`X-Client-Source` header → body `source` → `"web"`), allow-list validation | `app/services/auth_service.py` (`login_service`) |
| `(user_id, source)`-scoped delete + cache bust at login / refresh / branch-select | `app/services/auth_service.py` |
| `_bust_jti_cache_for_user(user_id, source=None)` gains source filter | `app/services/auth_service.py` |
| Device-revoke keeps source-less total wipe (no change beyond confirming intent) | `app/services/auth_service.py`, `app/services/driver_service.py` |
| Allow-list constant `{web, mobile, mcp}` | `app/services/auth_service.py` (or `app/utils.py`) |

## Related

- [[ADR-077 — Driver Mobile Login in SaaS]] — single-session rule this amends; mobile stays one source
- [[ADR-088 — Driver Device Visibility and PIN-on-Open]] — device-revoke lever, unaffected
- [[ADR-067 — Permission Token Binding to Authenticated User]] — JTI/`Tokenlist` revocation, unaffected
