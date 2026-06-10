# ADR-088 — Driver Device Visibility and PIN-on-Open

#decision #module/auth #module/driver-mgmt #status/active

## Status

Accepted. Amends [[ADR-077 — Driver Mobile Login in SaaS]] on three points: (1) the mobile app must require the PIN on every cold start and after a background timeout — holding a valid token is no longer sufficient to enter the app; (2) `m_driver_device` gains descriptive device-metadata columns captured at pairing time; (3) a new operator read endpoint surfaces the active device so a dispatcher can see what they are about to revoke. ADR-077 stays in force for everything else (pairing flow, token plumbing, revocation semantics, rate limiting).

## Context

ADR-077 §1 framed the PIN as the **daily** login gate ("Enter PIN (daily, after pairing)… that is the entire login UI"). The shipped Flutter app does not enforce that. On cold start the splash calls `AuthService.tryAutoLogin`, which routes straight to `HomePage` whenever a non-expired **access token** (10h) is present, and silently spends the **refresh token** (7d) when the access token has expired. The consequence: `PinUnlockPage` is only ever reached once the entire 7-day refresh chain is dead, or after a server-side revoke. In practice the driver is asked for a PIN roughly once a week, not daily. The PIN degraded into a one-time setup + recovery credential, defeating its purpose as a device lock.

This also weakens the lost/handed-over-phone story ADR-077 leaned on. ADR-077 §Consequences accepted "lost phone is bound by lock-screen + 10 PIN guesses." That assumed the app actually asks for the PIN on open. As built, a found or borrowed phone with the app already in its token window opens with zero challenge.

Separately, two operator-facing gaps surfaced during the revocation-UI build:

- **No device visibility.** `m_driver_device` stores only `device_id` (an opaque on-device UUID v4), `paired_at`, `last_seen_at`, and PIN/revocation bookkeeping. There is no human-readable device descriptor, so an operator cannot answer "is this the right phone?" before revoking. ADR-077 §6 also specced no read endpoint — the data that *is* stored is unreachable from the web console.
- **Revoke is blind.** `POST /api/drivers/<id>/revoke-device` revokes the driver's active device without the dispatcher being able to see it first.

## Decision

### 1. PIN required on every cold start

The mobile splash no longer treats "I hold a valid token" as "this human is authenticated." When the install is paired, cold start always routes to `PinUnlockPage`. The PIN is verified server-side via the existing `POST /api/driver/login` (`loginWithPin`) — there is no local PIN check, because `pin_hash` lives only on the server. Token auto-refresh (`TokenManager`) is retained for **in-session** API calls; it no longer participates in the app-open gate.

Routing after this change:

| Install state | Cold-start destination |
|---|---|
| Not paired (no `device_id` + token) | `PairDevicePage` |
| Paired | `PinUnlockPage` → (PIN ok) → `HomePage` |

`tryAutoLogin`'s "drop straight to HomePage on a live token" path is removed from the cold-start decision. Offline cold start (no connectivity) keeps the existing fallback: if a token is present the app opens read-only, since `/driver/login` is unreachable to verify the PIN — connectivity-gated, same as ADR-076 §9 offline behaviour.

### 2. PIN re-lock after background timeout

A lifecycle observer records a monotonic timestamp when the app is backgrounded. On resume, if more than **5 minutes** have elapsed, the app pushes `PinUnlockPage` over the current screen before any further interaction. Under 5 minutes resumes in place (a driver glancing at a map then returning is not re-prompted). The threshold is a single constant (`kPinRelockAfter`) so it can be tuned without structural change.

This covers the mid-shift hand-over case the lock-screen alone does not: a driver who unlocks the phone and hands it to someone is re-gated by the app after the timeout.

### 3. Device metadata captured at pairing

`POST /api/driver/pair` accepts an optional `device_info` object:

```json
{
  "pairing_code": "K7M3PQ",
  "device_id": "…uuid…",
  "pin": "1234",
  "device_info": {
    "model": "SM-A155F",
    "platform": "android",
    "os_version": "14",
    "app_version": "2.3.0+45"
  }
}
```

All four fields are advisory and nullable — pairing must still succeed if the block is absent or partial (older app builds, restricted permissions). They are stored for operator display only; **no auth decision keys off them**. Enumeration safety is unaffected because the block is only read on the success path, after the pairing code already matched.

`m_driver_device` gains four nullable columns:

| Column | Type | Notes |
|---|---|---|
| `device_model` | `VARCHAR(120)` | Marketing/model string from the OS (`SM-A155F`, `iPhone14,5`). |
| `platform` | `VARCHAR(20)` | `android` / `ios`. |
| `os_version` | `VARCHAR(40)` | OS release string. |
| `app_version` | `VARCHAR(40)` | `version+build` from the bundle. |

No backfill — existing rows (none in production per ADR-077 §12) stay null and render as "ไม่ทราบ / Unknown" in the UI. `change-pin` and `login` do not refresh metadata in v1; it is a point-in-time snapshot from the last pair. (Re-pair captures fresh metadata, which is the path that matters for a phone change.)

### 4. Operator device-visibility read endpoint

| Endpoint | Auth | Returns |
|---|---|---|
| `GET /api/drivers/<id>/device` | `@verify_required` + `DRIVER_MANAGEMENT.view` | `{data: DriverDevice \| null, success}` |

Returns the driver's **active** (`revoked_at IS NULL`) device, or `null` when none is paired. Serialized via a new `DriverDeviceSchema` that **excludes `pin_hash`** (and `failed_pin_attempts` is exposed read-only for operator insight). The web driver-detail page calls this to decide whether to show "Pair device" (no active device) or the device card + "Revoke device" (active device present).

`view` is the correct gate (read), distinct from the `edit` gate already on pair-code/revoke (write). One active device per driver still holds (ADR-077 §8) so the endpoint returns a single object, not a list.

### 5. Schema additions

```
m_driver_device  + device_model   VARCHAR(120) NULL
                 + platform        VARCHAR(20)  NULL
                 + os_version      VARCHAR(40)  NULL
                 + app_version     VARCHAR(40)  NULL
```

Migration adds the four columns idempotently (guard with an information-schema check, per the repo's existing `_add_if_missing` migration pattern). `down_revision` set to the current head at apply time.

### 6. Mobile app changes (consequences for the Flutter app)

- `lib/main.dart` splash: paired installs route to the PIN screen, not `HomePage`. The token-validity short-circuit is removed from the cold-start path.
- New `lib/services/app_lock_service.dart` (or equivalent root observer): records background time, decides re-lock on resume against `kPinRelockAfter = 5 min`.
- `lib/services/device_id_service.dart` is unchanged; a new `device_info` collection step (via `device_info_plus` + `package_info_plus`) feeds the pair payload.
- `AuthService.pair` sends the optional `device_info` block. `loginWithPin` is unchanged on the wire.

### 7. Web (operator console) changes

- Driver detail page calls `GET /api/drivers/<id>/device` on load.
- No active device → **Pair device** button → modal showing the one-time code (existing `pair-code` endpoint).
- Active device → device card (model, platform, OS, app version, paired_at, last_seen_at, failed_pin_attempts) + **Revoke device** button (existing `revoke-device` endpoint), behind a confirm dialog that names the device.

## Consequences

- **Good.** The PIN becomes a real device lock again — asked on every cold start and after a 5-minute background gap — restoring the lost/borrowed-phone protection ADR-077 assumed but the build didn't deliver.
- **Good.** Operators can see the bound device before revoking, and the previously-dead `paired_at` / `last_seen_at` data becomes visible.
- **Good.** Metadata is purely advisory and nullable — no new failure mode in the auth path, no enumeration surface, backward-compatible with app builds that don't send it.
- **Tradeoff.** One extra PIN entry per cold start is friction for the driver. Accepted: it is the entire point, and it is one 4-digit field. The 5-minute resume window keeps in-shift glance-and-return from re-prompting.
- **Tradeoff.** Metadata is a point-in-time snapshot from the last pair, not continuously refreshed. Acceptable for "which phone is this" — the value that changes (phone swap) goes through a re-pair anyway.
- **Tradeoff.** Four new columns + one read endpoint. Localised to driver-management; no change to token, `Tokenlist`, or revocation semantics.

## Related

- [[ADR-077 — Driver Mobile Login in SaaS]] — amended by this ADR (§1 daily-PIN intent, §5 schema, §6 endpoints)
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — offline cold-start behaviour referenced in §1
- [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]] — `m_driver_device` tenant scoping unchanged
- [[Driver]] — the identity entity the device binds to
