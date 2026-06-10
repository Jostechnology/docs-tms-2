# ADR-077 — Driver Mobile Login in SaaS

#decision #module/auth #module/driver-mgmt #status/active

## Status

Accepted. Amends [[ADR-076 — Driver Mobile App Flow on TMS v2]] §2 "Auth and identity" — replaces the `POST /api/login` (username + password) auth entry for the driver mobile app with a dispatcher-paired device flow. Sits alongside [[ADR-065 — SaaS Subscription Portal Port Architecture]] without depending on it — the driver mobile flow deliberately bypasses Subscription.

## Context

ADR-076 specified `POST /api/login` (username + password against TMS) as the auth entry for the driver mobile app. That worked for single-tenant deployments under [[ADR-031]]. The SaaS pivot ([[ADR-065]]) breaks it on three axes:

1. **Drivers are not SaaS customers.** Subscription owns tenant/plan/billing/module-entitlement identity. Drivers are employees of a tenant. Forcing every driver through Subscription signup would put data Subscription does not own (employee records) into a system that does not own the lifecycle. The tenant's operator already manages drivers inside TMS — that is where driver credentials belong.
2. **Mobile cannot do browser-redirect SSO ergonomically.** ADR-065's flow assumes a browser hop: Subscription login → single-use redirect token → TMS validates → TMS mints tokens. A Flutter app would need a WebView + custom URL scheme to replicate it. Heavy plumbing for an app whose user base is drivers with shared/handed-out devices.
3. **Driver UX must be near-zero cognitive load.** Drivers are not power users; many will treat the app as a punch-clock. Asking them to type a tenant code, an employee code, and a password every login produces support calls, written-down credentials, and password-stickered devices. The login surface must collapse to one field daily.

Two facts that simplify the design:

- The current JWT (`saas-main` and `main`) already carries `driver_id` in its claim set. No claim-set change required; only the **acquisition path** for that JWT changes.
- Driver onboarding is operator-mediated by definition — there is no driver self-signup. We can lean on the dispatcher being present at first device setup, the same way POS apps (Toast, Square, Lightspeed) pair employee tablets.

Out of scope: operator/admin auth (covered by [[ADR-065]]) is unaffected. The web console still goes through Subscription.

## Decision

### 1. Two-phase auth: one-time pairing, then daily PIN

The driver app has exactly two auth screens:

- **Pair Device** (visible once, before first successful pair): the driver enters a short pairing code and chooses a PIN.
- **Enter PIN** (daily, after pairing): one 4-digit field. That is the entire login UI.

Tenant resolution, driver identification, and refresh-token issuance all happen at pairing time and are bound to the device. The daily PIN path never asks for tenant or driver identifiers — they are implicit in the device binding.

### 2. Pairing flow

Dispatcher side (TMS web):

1. Dispatcher opens the driver's detail page and clicks **Pair device**. Requires `DRIVER_MANAGEMENT.edit`.
2. Backend generates a 6-character alphanumeric pairing code (uppercase, unambiguous alphabet excluding `0/O/1/I`), stores its bcrypt hash in `m_driver_pairing` with `expires_at = now + 10 min`, `used_at = NULL`, `driver_id = <this driver>`, `attempts = 0`.
3. UI displays the plaintext code to the dispatcher. It is shown **once** — never persisted in plaintext, never re-displayable.
4. Dispatcher reads the code to the driver in person (or via the driver's phone screen if they are co-located).

Driver side (mobile app):

5. On first launch, the app generates a `device_id` (UUID v4) and persists it in `SharedPreferences`. The same `device_id` is used for the life of the install.
6. Driver enters the pairing code, picks a 4-digit PIN, confirms PIN.
7. App POSTs `/api/driver/pair` with `{pairing_code, device_id, pin}` — no auth header.
8. Backend:
   - Hashes `pairing_code` with sha256, looks up the row by `code_hash` (unique indexed). Verifies `used_at IS NULL` and `expires_at > now`. On any miss → generic 401. Wrong-code online brute force is bounded by the per-IP rate limit (§7); there is no per-row strike counter because the row is not even located until the code is correct.
   - On match: creates `m_driver_device` with `device_id`, `driver_id`, `pin_hash = bcrypt(pin)`, `paired_at = now`, `revoked_at = NULL`. Marks pairing row used.
   - Mints access + refresh tokens with the existing `token_data` shape (same as `login_service` today). Records JTIs in `Tokenlist`, warms Redis cache. Applies the existing single-session-per-user rule: any prior tokens for this `user_id` are invalidated.
   - Returns flat `{access_token, refresh_token, success: true}` — same shape as ADR-076.
9. App stores the tokens and `device_id`. The "Pair Device" screen is never shown again until the device is revoked.

### 3. Daily login flow

10. App opens to the PIN screen. User types 4 digits.
11. App POSTs `/api/driver/login` with `{device_id, pin}` — no auth header.
12. Backend:
    - Loads `m_driver_device` by `device_id` where `revoked_at IS NULL`.
    - Verifies `bcrypt(pin) == pin_hash`. On mismatch, increments `failed_pin_attempts` on the device row. After 10 cumulative failures the device is auto-revoked (`revoked_at = now`); the dispatcher must re-pair.
    - On success: resolves `driver_id → user_id` and mints access + refresh tokens identical to a `/api/login` token (same claim set, same Tokenlist plumbing, same single-session invalidation). Resets `failed_pin_attempts`. Updates `last_seen_at`.
    - Returns flat `{access_token, refresh_token, success: true}`.

The `/api/refresh-token` endpoint is unchanged — refresh on a driver-paired device uses the same code path as refresh on a web operator session.

### 4. Lookup chain

```
pair:    pairing_code → m_driver_pairing (bcrypt match, not expired, not used)
                     → Driver
                     → User (by User.driver_id == driver_id)
                     → mint tokens; persist m_driver_device row keyed by device_id

login:   device_id    → m_driver_device (revoked_at IS NULL)
                     → Driver (and tenant group_id)
                     → User (by User.driver_id == driver_id)
                     → bcrypt(pin) against pin_hash
                     → mint tokens
```

Tenant `group_id` is recovered from `Driver.group_id` at lookup time — the device binding carries the tenant implicitly. The mobile app never sees, sends, or stores `tenant_code` or `group_id`.

All failure modes return the same generic `401, "ไม่สามารถเข้าสู่ระบบได้"` regardless of which lookup step failed. Enumeration must not leak which axis failed.

### 5. Schema additions

| Table | Columns | Notes |
|---|---|---|
| `m_driver_pairing` | `pairing_id` PK, `driver_id` FK, `code_hash` (sha256 hex, unique indexed), `expires_at`, `used_at` nullable, `created_by`, `created_at` | One row per pairing issuance. sha256 (not bcrypt) so the lookup is a single indexed `WHERE code_hash = sha256(input)` instead of a scan. Acceptable because the code's entropy is itself the secret (10-min TTL, single-use, 30-bit alphabet); bcrypt's salt benefit doesn't apply when we need an indexable lookup, and the threat model is dispatch-overhearing, not stolen-hash offline cracking. Cleanup job deletes rows where `expires_at < now - 1 day`. |
| `m_driver_device` | `device_id` PK (UUID string), `driver_id` FK, `pin_hash` (bcrypt), `paired_at`, `last_seen_at`, `revoked_at` nullable, `revoked_by` nullable, `failed_pin_attempts` int default 0 | One row per (device, driver) pairing. Unique constraint `(device_id, revoked_at IS NULL)` so a device can only be actively paired to one driver at a time. |

Both tables carry `group_id` via `GroupScopedMixin` so tenant filtering applies at the repository level same as other driver-management tables.

`m_driver` itself is unchanged. `User` is unchanged. JWT claim set is unchanged.

### 6. Endpoints

| Endpoint | Auth | Body | Returns |
|---|---|---|---|
| `POST /api/drivers/<id>/pair-code` | `@verify_required` + `DRIVER_MANAGEMENT.edit` | none | `{pairing_code, expires_at}` (plaintext code shown once) |
| `POST /api/drivers/<id>/revoke-device` | `@verify_required` + `DRIVER_MANAGEMENT.edit` | none | `{success}` — sets `revoked_at`, invalidates user's tokens via existing `_bust_jti_cache_for_user` + Tokenlist delete |
| `POST /api/driver/pair` | public | `{pairing_code, device_id, pin}` | flat `{access_token, refresh_token, success}` |
| `POST /api/driver/login` | public | `{device_id, pin}` | flat `{access_token, refresh_token, success}` |
| `POST /api/driver/change-pin` | `@verify_required` (driver's own token) | `{old_pin, new_pin}` | `{success}` — driver-initiated rotation, no dispatcher needed |
| `POST /api/refresh-token` | public (with refresh token) | unchanged | unchanged |
| `POST /api/get_role_permission` | unchanged | unchanged | unchanged |

`/api/login` is **not** called by the driver mobile app. It remains for the operator web console (consumed via ADR-065 redirect flow).

### 7. Rate limiting

- `POST /api/driver/pair`: 10/min per IP. The 6-char unambiguous alphabet (32 chars after excluding `0/O/1/I/L`) yields 32^6 ≈ 1.07B combos in a 10-min window — at 10/min/IP a single IP could try at most 100 codes per window per code-lifetime, so an attacker would need ~10M IPs sustained for one expected hit. Practically immune to online guessing.
- `POST /api/driver/login`: 30/min per `device_id`. Per-device `failed_pin_attempts` field caps at 10 before auto-revoke (`revoked_at = now`). 4-digit PIN = 10k combos; 10 tries before revoke + dispatcher re-pair gives a 0.1% per-revocation-cycle guess chance.
- Mobile app honours `429` with exponential backoff (capped at 3 attempts, per ADR-076 §9).

### 8. Re-pairing, revocation, lost phone

- **Driver forgets PIN**: dispatcher hits **Revoke and re-pair** → old device row's `revoked_at` set, user's `Tokenlist` rows deleted, JTI cache busted. Dispatcher issues a fresh pairing code. Driver pairs again (chooses a new PIN at that step).
- **Driver loses phone**: same flow. Old device's tokens are inert the moment `revoked_at` is set; even if the lost phone has signal, the next `/api/refresh-token` returns 401 because the JTI is gone.
- **Driver changes phone**: same flow. The system treats a new install as a new device because a fresh UUID is generated.
- **Same driver on two devices**: not supported. A new pairing automatically revokes the prior `m_driver_device` row for that driver. Aligns with the single-session-per-user rule already enforced in `login_service`.

### 9. Mobile app changes (consequences for the Flutter rewrite)

- `lib/pages/login.dart` is **deleted** in its current username/password shape. Replaced by:
  - `lib/pages/pair_device.dart` — pairing-code + new-PIN + confirm-PIN form, shown only when no `device_id` + token are stored.
  - `lib/pages/pin_unlock.dart` — single 4-digit PIN keypad, shown daily.
- `lib/services/auth_service.dart`:
  - `login(username, password)` is replaced with `pair(pairingCode, pin)` and `loginWithPin(pin)`.
  - `device_id` is generated on first launch via `uuid.v4()` and persisted under key `device_id`.
- `lib/config/api_config.dart`:
  - `signinEndpoint = '/login'` is **removed** (not deprecated) so the app cannot fall back.
  - New: `driverPairEndpoint = '/driver/pair'`, `driverLoginEndpoint = '/driver/login'`, `driverChangePinEndpoint = '/driver/change-pin'`.
- `SharedPreferences` keys:
  - Removed: `username`.
  - Added: `device_id`.
  - Unchanged: `t` (access), `rt` (refresh), `user_id`, `role_id`, `driver_id`, `permission_tree_encoded`, `permission_signature`, `token_expired_date`.
- "ลืมรหัสผ่าน" link is repurposed to "ลืม PIN — โทรหา dispatch" with the operator's number visible. No self-service PIN reset on mobile; resetting requires revocation by dispatcher.
- `TokenManager.checkAndRefreshToken` is unchanged — refresh path stays on `/api/refresh-token`.

### 10. Operator (TMS web) changes

- Driver detail page gains two buttons: **Pair device** (when no active device, or to re-pair) and **Revoke device** (when an active `m_driver_device` exists).
- Pair flow renders the plaintext pairing code in a modal with a clear "shown once" warning and a copy button.
- An audit log entry is written on every pair/revoke (`AuditMixin` covers `created_by`/`updated_by` automatically).

### 11. Backend changes summary

| Change | Layer |
|---|---|
| `POST /api/driver/pair`, `POST /api/driver/login`, `POST /api/driver/change-pin` | `app/controllers/auth_controller.py` (new routes) |
| `POST /api/drivers/<id>/pair-code`, `POST /api/drivers/<id>/revoke-device` | `app/controllers/driver_controller.py` (extend) |
| `driver_pair_service`, `driver_login_service`, `driver_change_pin_service`, `issue_pairing_code_service`, `revoke_device_service` | `app/services/auth_service.py` / `driver_service.py` |
| `m_driver_pairing` + `m_driver_device` models | `app/con_sqlalchemy.py` (new) |
| `pairing_repository`, `driver_device_repository` | `app/repositories/` (new) |
| Rate limit rules for the two public driver endpoints | `app/api_auth.py` or flask-limiter config |
| Operator UI: pair-device modal + revoke button | TMS web |

`/api/login`, `/api/refresh-token`, `/api/get_role_permission`, JWT claim set, `Tokenlist`, JTI Redis cache — all unchanged.

### 12. Migration

No production driver fleet on the SaaS deployment yet. No migration of existing credentials.

Rollout order:

1. Apply schema migrations for `m_driver_pairing` and `m_driver_device`.
2. Ship backend endpoints + operator-side pair/revoke UI.
3. Ship mobile build with the new pair + PIN screens.
4. For each tenant: operators pair each active driver's phone in person. Old app builds with username/password are uninstalled.

The old single-tenant deployments still on `/api/login` from mobile are unaffected — they are not running on the SaaS branch.

## Consequences

- **Good.** Daily driver UX is a single 4-digit PIN field. No tenant code typed, no username typed, no password typed. Lowest support-call surface.
- **Good.** Subscription stays clean. Drivers are not SaaS customers; their credentials live where their HR record lives (TMS, the operator's tenant).
- **Good.** JWT and `Tokenlist` plumbing unchanged. Refresh, permission token, JTI revocation all reused. Smallest viable surface change for the post-pairing path.
- **Good.** Pairing is dispatcher-mediated, matching how drivers are actually onboarded. The flow that requires a literate user (entering a 6-char code, setting a PIN) happens once with help; the daily flow that has to be foolproof is just a PIN.
- **Good.** Lost-phone story is clean: dispatcher revokes, tokens die, driver re-pairs on the new phone. No reused credentials.
- **Good.** Tenant disambiguation is solved at pairing time and persisted on the device — no per-login tenant input, and no risk of cross-tenant collision because `m_driver_device.device_id` resolves directly to one `Driver` row.
- **Tradeoff.** Two new tables (`m_driver_pairing`, `m_driver_device`) and four new endpoints. The complexity is real but localised to auth.
- **Tradeoff.** Driver cannot self-service phone change or PIN reset. Every reset requires dispatcher action. Acceptable because dispatcher contact is already the field workaround for everything else (per ADR-076 §7 offline checkin override).
- **Tradeoff.** Diverges from ADR-076 §2's `/api/login`. ADR-076 must be amended to point at the pair+login pair — this ADR is the amendment.
- **Tradeoff.** PIN entropy is low (10k combos). Mitigated by 10-strike auto-revoke + bcrypt + per-device rate limit. Acceptable threat model: lost phone is bound by lock-screen + 10 PIN guesses before TMS auto-revokes the device. Hostile shoulder-surfing is a higher risk than online brute force.

## Related

- [[ADR-013 — Driver as Cost Entity, Not Employee]] — driver identity model this ADR keys against
- [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]] — the tenant-scoping rule that `Driver.group_id` carries into the device binding
- [[ADR-065 — SaaS Subscription Portal Port Architecture]] — operator/admin auth, deliberately not reused here
- [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]] — permission token plumbing the minted access token feeds into
- [[ADR-067 — Permission Token Binding to Authenticated User]] — permission token binding rules unchanged by this ADR
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — amended by this ADR (§2 auth path)
- [[Driver]] — the identity entity
- [[User]] — the auth row paired via `User.driver_id`
