# ADR-076 — Driver Mobile App Flow on TMS v2

#decision #module/work-order #module/driver-mgmt #status/active

## Status

Accepted. Replaces the mobile-facing surface of the prior TMS (a ~10-verb `/driver/*` flow tied to an Employee-position model) with the canonical TMS v2 endpoints. Builds on [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] and [[ADR-061 — Ambiguous Location Operator Review]] for the field-presence gate. Builds on [[ADR-013 — Driver as Cost Entity, Not Employee]] for the identity model.

No existing mobile ADR. This is the first one and is the source of truth — the prior `JOS-TMS-mobile` Flutter app talks to a different API surface and must be rewritten to consume what is documented here.

## Context

The Flutter driver app (`../JOS-TMS-mobile`) was written against the old TMS backend. Two structural shifts in v2 break the existing wire:

1. **Identity model changed.** Old: driver = `Employee` with `employee_position_id == 1`. JWT carried `employee_id`, `employee_position_id`, `group_id`, `role_code`. New (per [[ADR-013]]): `Driver` is its own entity. `User.driver_id` is a nullable FK on the user record; a user with a non-null `driver_id` *is* a driver, and the link is the only identity check the app needs. JWT in v2 currently carries only `user_id, username, role_id`.
2. **Stop semantics changed.** Old: the driver app called ~10 different `/driver/*` verbs (`submit/`, `workorder-pre/`, `workorder-start/`, `confirm-arrival/`, `update-process-arrival/`, `submit-deliver/`, `takeoff/`, `cancel/`, `finish-work/`, `workorder-end/`). New (per [[ADR-008]], [[ADR-060]]): the work order has four lifecycle actions (`start`, `complete`, `cancel`, `abort`); each `WorkOrderStop` has its own checkin, status, and evidence endpoints. Per-stop presence is a real audit gate, not a self-reported state flip.

The old surface was also undocumented — no ADR ever defined what `workorder-pre/` did differently from `workorder-start/`, why `takeoff/` and `cancel/` both existed, or whether `submit-deliver/` overlapped with `finish-work/`. The rewrite is also an opportunity to write the flow down so the next driver-app rebuild doesn't start from cargo-culted endpoint names.

A separate constraint: there is no mobile-only API tier. The mobile app consumes the same `/api/*` endpoints the web operator console uses. The few mobile-specific behaviours (driver-scoped list filtering, "which driver am I" resolution) are exposed by adding parameters to canonical endpoints, not by a parallel `/api/driver/*` namespace. Rationale: a BFF tier would duplicate auth, validation, and permission checks already enforced canonically, and would drift over time. One surface, filtered by request context.

## Decision

The driver app is rewritten to consume canonical TMS v2 endpoints. The state machine collapses from ten verbs to three lifecycle actions plus a per-stop checkin/evidence loop. Identity flows from `User.driver_id`, not employee position.

### 1. Identity resolution

The mobile app needs the current user's `driver_id` to filter work orders, fuel logs, and payouts. Two options were considered:

| Option | Where `driver_id` comes from |
|---|---|
| **A. JWT claim** | `auth_service.py` adds `driver_id` to the access-token payload at login |
| B. `/api/me` endpoint | Mobile calls a new endpoint that returns the current `User` row, including `driver_id` |

**Chosen: A.** One-line change in `auth_service.py`; no extra round-trip on every cold start; the claim is already authenticated by the same JWT signature. Option B is cleaner for non-driver consumers (web operator console) but they don't need `driver_id` in the first place. If `User.driver_id` later becomes mutable (driver reassignment), the JWT will be stale until refresh — acceptable because driver reassignment is rare and the next refresh (≤10h) corrects it.

`role_code`, `group_id`, `employee_id`, `employee_position_id` are **not** added back. The old mobile code that reads them is deleted, not preserved behind compatibility flags.

### 2. Endpoint mapping (old → new)

Auth and identity:

> **Amended by [[ADR-077 — Driver Mobile Login in SaaS]].** The `/api/login` username+password entry below is no longer the driver app's auth path on the SaaS deployment. The app now uses `POST /api/driver/pair` (one-time dispatcher pairing) and `POST /api/driver/login` (daily PIN). Refresh and permission endpoints below are unchanged.

| Old | New |
|---|---|
| `POST /login` (responds `{data: {access_token, refresh_token}}`) | ~~`POST /api/login`~~ → `POST /api/driver/pair` (first launch) + `POST /api/driver/login` (daily) per [[ADR-077]]. Response shape unchanged: flat `{access_token, refresh_token, success}` |
| `POST /get_role_permission` | `POST /api/get_role_permission` (same body) |
| `POST /verify_token` | **removed** — replaced by `@verify_required` on every protected route |
| `POST /extend_token_time` | `POST /api/refresh-token` with `{refresh_token}` |

Work order flow (the big collapse):

| Old verb | New |
|---|---|
| `submit/` (accept), `workorder-start/` (depart) | `POST /api/work_orders/<id>/start` |
| `workorder-pre/` (pre-mileage) | folded into `start` payload |
| `confirm-arrival/` | `POST /api/work_order_stops/<stop_id>/checkin` with `{lat, lng}` |
| `update-process-arrival/` | `PATCH /api/work_order_stops/<id>/status` |
| `submit-deliver/` (PoD/signature upload) | `POST /api/work_order_stops/<id>/evidence` (multipart) |
| `takeoff/`, per-stop `cancel/` | stop status transition or `POST /api/work_order_stops/<id>/unplan` |
| `finish-work/`, `workorder-end/` (return + final odo) | `POST /api/work_orders/<id>/complete` |

Profile, history, fuel, money:

| Old | New |
|---|---|
| `GET /get_employee_by_id` | `GET /api/drivers/<my_driver_id>` |
| `GET /get_license_number` | `GET /api/drivers/<id>/licenses` |
| `GET /employee/work-history/<id>` | `GET /api/work_orders?driver_id=<id>&date_from=…&date_to=…` |
| `POST /fuel_refill/get_all` | `GET /api/fuel_logs?driver_id=<id>` |
| `POST /fuel_refill/create` | `POST /api/fuel_logs` |
| `POST /get_fuel_types` | `GET /api/fuel_types` |
| `POST /vehicles/search` | `GET /api/vehicles/search` |
| (no equivalent in old app) | `GET /api/driver_payouts?driver_id=<id>` + `POST /api/drivers/<id>/payout_preview` for "what I've earned this period" |

### 3. Driver state machine

```
                 ┌──────────────────────────────────────────┐
                 │                                          │
                 ▼                                          │
   [assigned] ── start ──► [in_progress] ──► loop: for each stop:
                                              │
                                              ├─ checkin (lat,lng)
                                              │      │
                                              │      ├─ passed/skipped/overridden ──► evidence upload ──► status=done
                                              │      └─ failed ──► retry (no client lockout)
                                              │
                                              └─ next stop
                                              │
                                              ▼
                                          complete
                                              │
                                              ▼
                                          [done]
```

Three terminal lifecycle actions exist on the work order: `complete` (happy path), `cancel` (operator pre-execution), `abort` (operator mid-execution). The driver app only invokes `start` and `complete`. `cancel` and `abort` are operator-only and show up on the driver app as inbound state changes (the trip disappears or is marked cancelled), not as buttons.

### 4. Radius checkin behaviour (mobile side of ADR-060)

The driver app posts `{lat, lng}` to `POST /api/work_order_stops/<id>/checkin`. The response payload carries:

- `result` ∈ `passed | failed | skipped | overridden`
- `distance_m` — distance from the master pin (null when ambiguous mode is `skip`, or when overridden without GPS)
- `radius_used_m` — the effective radius used for this attempt (snapshot of system setting at attempt time)
- `is_ambiguous_loc` — snapshot of `OrderLocation.is_ambiguous` at attempt time

Mobile UI rules:

- `passed | skipped | overridden` → unlock the per-stop completion UI (evidence upload control + "mark done" button).
- `failed` → show a non-blocking error: *"You are `<distance_m>` m from the destination. Required radius: `<radius_used_m>` m. Move closer and try again."* No retry counter, no client-side lockout, no auto-skip. The driver moves or dispatch overrides server-side.
- For stops whose `order_location.is_ambiguous` is true (visible in the work-order detail payload), show a banner before the driver attempts checkin: *"This destination has a rough pin — a wider radius applies."* Avoids the "I'm 800 m away but it counted?" confusion.

The driver app **never** calls `POST /api/work_order_stops/<id>/checkin/override`. That endpoint requires `SKIP_CHECKIN.edit`, which is a dispatcher permission per [[ADR-060]]. There is no driver-side skip button.

### 5. Ambiguous location surfacing

Ambiguity is a master-record state ([[ADR-061]]), edited by operators in the Customer module's Ambiguous Location Review screen. Mobile is a *reader* of the flag, not an editor. Two consequences:

- The flag is snapshotted onto `OrderLocation` at order creation (per [[ADR-009]]), which means the driver app sees the *order-time* ambiguity, not the live customer-master state. If operators repin a location while a work order is mid-flight, the in-flight stop still uses the rough geo. This is documented behaviour, not a bug — the snapshot rule is older than ADR-076.
- The mobile app does not surface "operators are reviewing this location's pin" or any operator-side review state. The driver only sees: ambiguous yes/no, the radius being used, and the checkin result.

### 6. GPS service

The standalone GPS service host is being migrated. For v1 of the new mobile app, `gps_batch_manager.dart` and `background_service.dart` point at a placeholder base URL (`https://edit.later.com/gps`) with the existing `/batch` and `/latest` paths. The mobile rewrite does **not** include rebuilding the GPS service — that is tracked separately. The placeholder must be replaced before the mobile app ships to production drivers.

### 7. Offline behaviour

[[ADR-060]] explicitly punted offline checkin replay: *"If the driver's phone has no signal at arrival, the override path is the answer for v1; queued offline checkins with later replay are deferred."*

This ADR holds that line. The mobile app's existing `offline_payload.dart` queue is preserved for evidence uploads and status transitions (which are safe to delay) but **not** for checkins. A checkin attempt while offline returns a local error telling the driver to call dispatch for an override. Re-evaluating this is out of scope until the rest of the rewrite ships and we have field data on how often it bites.

### 8. Notifications

The old `/notification_history/get` endpoint has no current TMS v2 equivalent. Mobile v1 leaves the notifications surface stubbed (the page renders empty with a "Coming soon" state), tracked as a backend follow-up. The notification module's mobile-facing shape is not designed in this ADR.

### 9. Login rate limit

`/api/login` is currently limited to 5/minute. The mobile app's auto-retry on flaky network can plausibly trip this. The mobile app must implement exponential backoff on login failure with status 429, capped at 3 attempts before surfacing the rate-limit message to the driver. Backend rate limit is *not* relaxed — drivers in poor coverage should see a graceful "try again in a moment", not a hard fail.

### Out of scope for this ADR

- **Operator dashboard for "drivers currently on the road".** Live driver tracking is consumed from the GPS service, not from this mobile flow.
- **Driver-to-driver handoff** (vehicle/work-order transfer mid-route). Old flow had no such concept; new flow doesn't add one.
- **In-app messaging or chat.** Mobile remains a one-way audit-driven app — driver reports events, dispatch acts; no conversational channel.
- **Tip / customer-rating capture.** The signature pad and rating widgets in the old app are removed unless and until a Pricing Console flow needs them.

## Consequences

- **Good.** Mobile state machine collapses from ~10 verbs to `start → (checkin → evidence → status)* → complete`. Easier to test, easier to handle offline, easier to onboard new drivers.
- **Good.** Identity is single-source-of-truth via `User.driver_id`. No more "employee_position_id == 1" magic-number check that breaks the moment someone renames a position.
- **Good.** Radius checkin and ambiguous-location handling become first-class on mobile, not bolted on. Drivers get a predictable "you are X m from the pin" message instead of opaque success/failure.
- **Good.** Mobile reuses the canonical `/api/*` surface. No parallel BFF to maintain. Operator console and driver app see the same data, the same way.
- **Tradeoff.** Three small backend additions are required before the mobile rewrite is functional: `driver_id` in JWT claims, `driver_id` filter on `GET /api/work_orders`, `driver_id` filter on `GET /api/fuel_logs`. These are mobile-driven asks that benefit no other consumer; we accept the small surface growth in exchange for keeping mobile on the canonical API.
- **Tradeoff.** No offline checkin. A driver in a signal-dead loading dock cannot mark arrival. Mitigation is the operator-side override; the field workaround is "call dispatch". Acceptable for v1.
- **Tradeoff.** GPS service has a placeholder URL. The mobile rewrite ships before the GPS service is rebuilt. Discipline required: the placeholder must be replaced before production cutover, and the dev/staging environments need a working GPS endpoint or the location-batching code paths can't be tested end-to-end.
- **Tradeoff.** Notifications are stubbed. Drivers who relied on push notifications for new assignments will need to refresh the list manually until the notification module is designed. Acceptable for v1 given the small driver pool.

## Related

- [[ADR-008 — WorkOrderStop as Movable Join]] — defines the per-stop entity the new flow operates against
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] — explains why mid-flight pin updates don't retro into in-flight stops
- [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]] — the main vs helper split that mobile must respect when filtering "my work orders"
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — the identity model this ADR builds on
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — the gate this ADR is the mobile face of
- [[ADR-061 — Ambiguous Location Operator Review]] — the operator surface for the data this app generates
- [[Driver]] — the identity entity
- [[Work Order Stop]] — the entity the mobile flow mutates
- [[Work Order Stop Checkin]] — the append-only audit record
