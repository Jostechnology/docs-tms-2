# ADR-100 — Stop Lifecycle Timestamps and Detention Cost

#decision #module/work-order #module/cost-ledger #module/driver-mgmt #status/active

## Status

Accepted 2026-06-18. **Docs-only — not yet built.** Refines [[ADR-087 — TMS Scope and Non-Goals]] point 6 (the one item it classified as a genuinely new spine build) and resolves the long-standing "track idle time at the customer site?" open question in [[Work Order — Overview]].

Scope is deliberately **v1 = measure + cost**. Billing detention back to the customer (revenue) and feeding measured service time into the VRP solver are both **out of scope**, called out in §Out of Scope with their own future-ADR hooks.

## Context

- **The gap.** A truck held at a dock burns driver wage + vehicle time, and for some contracts it is billable. Today we measure none of it. [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance|Per-stop check-in]] is an append-only `WorkOrderStopCheckin` (server-stamped presence verification) that *gates* `done`/`failed`; `WorkOrderStop.actual_arrival` is set only on the DONE transition. There is no load-start / load-end / departure signal anywhere.
- **VRP plans service time but never validates it.** The solver accepts `loadingTime` / `unloadingTime` as planned inputs, but no actual is ever recorded (per [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] V1 limitation: trip duration is driving-only). Without an actuals signal there is no calibration loop and the driver-salary share is under-counted for load-heavy jobs.
- **Cost ledger already supports per-WO incidentals.** Tolls / parking / port fees ride [[ADR-015 — Per-WO Cost Events]]: a one-off `CostEvent` with `work_order_id` set, classified `one_off`, attributed via `source_ref`. `CostEvent` has **no** `order_location_id` / `work_order_stop_id` FK — per-stop attribution is by `source_ref` string (the [[ADR-093]]/[[ADR-094]] pattern). Detention cost is exactly this shape.
- **No revenue-extra surface exists.** All customer revenue flows `PriceRule → OrderLine.revenue → OrderLocation.allocated_share`. There is no surcharge / accessorial entity, so billing detention is a real new build — deliberately deferred.
- **Event vocabulary is pre-committed.** [[ADR-089]] already names `stop.load_start`, `stop.load_end`, `stop.departed` domain events.

## Decision

Capture a **stop-type-aware lifecycle of four server-stamped timestamps** per `WorkOrderStop`, derive `waiting` / `service` / `dwell` **on read** ([[ADR-002 — Compute on Read, Cache When Needed]]), and emit a **stop-attributed detention `CostEvent`** when `dwell` exceeds the contract free-time.

> **Phasing — what's load-bearing vs. investment.** The detention *cost* alone needs only an arrival and a departure signal, and crude versions of both already exist (`WorkOrderStopCheckin.checkin_at` ≈ arrival; the DONE-transition time ≈ departure) — so the cost could ship with **no new columns and no new driver taps**. The four-stamp lifecycle is the *calibration + attribution* investment on top: `waiting` (who caused the delay) and `service` (the actual handling time VRP will later consume). The owner chose the full lifecycle deliberately. Implication for the build: **slice it** — (1) detention cost off `arrived`+`departed`, then (2) the `service_start`/`service_end` taps once the driver-app UX and a consumer for `service` exist. Don't block the cost on the full four-tap flow.

### 1. Lifecycle timestamps — four columns on `WorkOrderStop`

Four nullable `DATETIME` columns on `m_work_order_stop`:

```
arrived_at        DATETIME NULL
service_start_at  DATETIME NULL
service_end_at    DATETIME NULL
departed_at       DATETIME NULL
```

The columns are generic; **`stop_type` (from the joined `OrderLocation`) labels them** for presentation only:

| Phase            | pickup label   | drop label        |
| ---------------- | -------------- | ----------------- |
| service_start_at | `load_start`   | `handover_start`  |
| service_end_at   | `load_end`     | `handover_end`    |

- **Stamping endpoint:** `POST /api/work_order_stops/<id>/lifecycle` with `{ phase: "arrived" | "service_start" | "service_end" | "departed" }`. The server stamps `bangkok_now()` — **authoritative, online-required**, mirroring check-in. We explicitly do **not** accept a client-provided timestamp or buffer offline (see §5).
- **Ordering invariant (monotonic over *non-null* stamps):** any stamps that ARE present must be non-decreasing in the order `arrived → service_start → service_end → departed`; `departed` requires `arrived`; the two `service_*` stamps are **optional**. This admits the real abort case — a **failed** delivery where the truck *arrived → departed* without ever loading/handing over (both `service_*` null). It also admits a partial `arrived → service_start → departed` (started, then bailed). A stamp that violates monotonicity, or a duplicate of an already-set phase, raises `ValidationError`. Operator correction goes through a separate audited endpoint (the stamps are facts, not free-edit fields).
- **Reconciliation with the status machine (orthogonal):** the lifecycle is independent of `WorkOrderStopStatus`. Keep the [[ADR-060]] gate — a passing check-in is still required before `done`/`failed`, and `arrived` is stamped at/after a passing check-in. **On DONE, only `arrived_at` is backfilled** (`= actual_arrival` if the lifecycle flow wasn't used) so the COALESCE on-time reports have a value. **`departed_at` is NOT auto-stamped on DONE, and detention is NOT triggered there** — completion time ≠ departure (an operator recording the true earlier arrival on the web modal would otherwise mint a bogus multi-hour dwell). `departed_at` and the detention charge come **only** from the real `/lifecycle` `departed` stamp (driver app, real time). A **`failed`** stop that *did* stamp the lifecycle still carries dwell + detention; web completion without lifecycle stamps → no `departed_at`, no dwell metric, no detention. `cancelled` / `migrated` / `unplanned` stops never stamp.
- **`actual_arrival` is NOT silently re-pointed (explicit decision, not back-compat sync).** `WorkOrderStop.actual_arrival` is stamped *on DONE today* — it is effectively *completion* time, and three live consumers read it as the arrival signal: [[Report — On-Time Delivery]] and the subcontractor-performance report (`lateness = actual_arrival − planned_close`), plus per-stop arrival on Order Detail. The new `arrived_at` is the *true* arrival, so it is the more correct lateness input. Decision: **leave `actual_arrival` untouched** (keep writing it on DONE, no value change), introduce `arrived_at` as the canonical arrival fact, and **migrate those readers to `COALESCE(arrived_at, actual_arrival)`** — new stops measure lateness against true arrival, historical stops fall back to the old field. This is a *deliberate, documented metric improvement* (lateness numbers shift earlier/less-late for new stops), called out in release notes — never an implicit sync. Once `arrived_at` coverage is universal, `actual_arrival` can be deprecated in a later cleanup.
- **Domain events:** each stamp emits the corresponding [[ADR-089]] event (`stop.arrived`, `stop.load_start`/`stop.handover_start`, `stop.load_end`/`stop.handover_end`, `stop.departed`).

### 2. Derived metrics — compute-on-read, never stored

```
waiting = service_start_at − arrived_at      # site not ready → site/warehouse-attributable
service = service_end_at   − service_start_at # actual handling time (VRP-calibration signal)
dwell   = departed_at      − arrived_at       # total time held → the detention base
```

Null-safe: any missing stamp → that metric is `null` (not `0`). Surfaced on the WO-detail stop view; **never persisted** (per [[ADR-002]]).

**Why all four stamps** (settled with the owner): `dwell` drives the cost; `waiting` isolates *site-caused* delay for dispute attribution ("your DC made us wait 40 min before starting"); `service` is captured now purely to enable future VRP service-time calibration and accurate driver-cost — **nothing consumes `service` in v1**, and that is accepted.

### 3. Detention cost — a stop-attributed one-off `CostEvent`

**Config (free-time + rate):** a tenant default in `SystemSetting`, overridable per customer.

```
SystemSetting:  detention_free_time_min   (e.g. 60)
                detention_rate_per_hour    (THB)
Customer:       optional override (free_time_min + rate_per_hour)
```

Customer override storage is a build-time call: reuse `billing_schedule_config` (JSON, migration-free) **or** add a small sibling typed column / `detention_config` JSON — the latter reads cleaner since `billing_schedule_config` is named for billing *schedule*, not detention. Either is fine; don't block on it.

Resolution order: customer override → system default. Absent both → detention disabled (no event).

**Computation** (at the `departed` stamp, when `dwell` is known):

```
free_min       = resolve(customer, system)            # minutes
billable_min   = max(0, dwell_minutes − free_min)
amount         = round( billable_min / 60 × rate_per_hour, 2 )
```

**In-house only:** detention emits solely for an owned/leased tractor (resolved via the in-house asset set). A sub-contract trip is priced by its `SubcontractorRate`, which already covers the partner's dwell — adding a detention CostEvent there would double-count our cost. Unbound typed slots (no vehicle) also emit nothing.

`dwell` (not `waiting`) is the **cost** base — it is the defensible "truck-and-driver tied up N hours" figure regardless of who was loading; `waiting` remains in metadata for disputes. No event when `billable_min == 0`.

> **Caveat carried to the revenue ADR:** dwell includes *legitimate* service time, so a genuinely long-but-blameless load (2 h load, 1 h free-time) still books 1 h of detention. Acceptable for an internal **cost** (the asset really was occupied). It is **not** automatically acceptable for customer **billing** — the future revenue ADR should decide whether to bill on `waiting` (site-caused) or on dwell-excluding-expected-service, since customers will dispute being charged for normal handling.

**CostEvent shape** (mirrors the [[ADR-015]] toll pattern):

```
entity_type          = VEHICLE            # the in-house tractor (as fuel/toll)
entity_id            = vehicle_id
cost_type            = 'detention'
cost_classification  = ONE_OFF
amount               = <computed>
occurred_on          = stop date
work_order_id        = <WO>
source_type          = DETENTION          # NEW CostEventSourceType
source_ref           = str(work_order_stop_id)
metadata_            = { waiting_min, service_min, dwell_min, free_min, rate_per_hour }
```

- **Idempotent + correctable:** keyed by `(source_type=DETENTION, source_ref=work_order_stop_id)`. A re-stamp / lifecycle correction reverses the prior event and re-emits via the existing reverse path. Emit happens in the same transaction as the `departed` transition; busts the WO cost cache.
- **Stop-level attribution (a real work item, not a tweak).** Today every `one_off` event smears evenly: `_compute_events_cost` returns a single scalar `Σ events for WO` and `_compute_per_stop_breakdown` divides it by `N`. So a detention charge — like tolls/parking today — would land on the wrong lines. To keep it on the stop that caused it requires a genuine change across **three** points, kept consistent: (a) a query returning, per WO, the events whose `source_type=DETENTION` and `source_ref` matches one of this WO's stop ids; (b) `_compute_per_stop_breakdown` assigning those to the matching stop's `events_share` and even-splitting only the *untagged* remainder; (c) the **same logic at `finalize_wo_cost`** so persisted `WorkOrderStop.cost` agrees with compute-on-read. **Scope note:** this stop-tagging is *detention-specific* — tolls/parking stay evenly smeared (their `source_ref` doesn't resolve to a stop), so this does not retroactively fix all one-off attribution, only detention. WO-level total is unchanged either way. If this slice is cut, detention smears like tolls and the "lands on the right line" property is lost — call that out rather than assume it.

### 4. Out of scope (v2+ — captured here so the seams are deliberate)

- **Billing detention to the customer (revenue).** No surcharge entity exists; this needs an `OrderAdditionalCharge` / accessorial mechanism touching invoicing + AR. Separate ADR. The cost side ships now; revenue rides later. ([[ADR-087]] point 6: "for contracts that bill it, revenue" — explicitly contract-dependent.)
- **VRP consuming measured `service`** to calibrate planned `loadingTime`/`unloadingTime` and the driver-salary share. `service_end_at` is captured now to make this possible; the integration is its own ADR.

### 5. Authority & offline

Server-stamped, online required (chosen over client-time buffering). A stamp attempted with no connectivity is not recorded until it reaches the server, so the authoritative time can drift from the real-world moment.

**Reconcile with the existing offline check-in.** Mobile has recent offline-buffered check-in work — and `arrived` is meant to fold into the check-in tap (see Consequences). These collide: if a check-in is buffered offline and synced later, an `arrived_at` derived from it inherits the *sync* time, not the real arrival, silently inflating `dwell`. Decision for v1: **the lifecycle endpoint is strictly online and `arrived_at` is stamped by it, not back-derived from a possibly-offline check-in.** Where check-in itself was offline, `arrived_at` is whatever the (online) lifecycle stamp records — drift accepted and documented, consistent with the online-required stance. Revisit (client `captured_at` + offline buffer, like `WorkOrderStopEvidence.captured_at`) only if dock dead-zones prove common in the field; that is the trigger to move detention timing onto device clocks.

## Consequences

- **Schema:** 4 columns on `m_work_order_stop`; new `CostEventSourceType.DETENTION`; 2 `SystemSetting` keys; optional `Customer.billing_schedule_config` key. No new tables.
- **Driver app:** up to 4 lifecycle taps per stop — real UX weight. Coordinate with the [[ADR-076 — Driver Mobile App Flow on TMS v2|mobile flow]] and reuse the [[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate|BEWAGON]] interaction grammar. Mitigation: `arrived` rides the (online) check-in/arrival action. The four lifecycle stamps live in the driver app; detention requires the real `departed` stamp, so a stop completed only via the web modal (no lifecycle) simply records no dwell/detention. Per the phasing note the service taps can land in a second slice.
- **Cost ledger:** detention lands in `WO.events_cost`. It rolls up to the correct `OrderLine` **only if** the stop-tagged events split (§3) is built; absent that slice it smears evenly like tolls/parking (WO total still correct). Metrics are computed-on-read; the `CostEvent` is a persisted fact emitted at departure (consistent with [[ADR-002]] finalize-on-completion + [[ADR-015]]).
- **History:** pre-deploy stops have null stamps → null metrics, no detention. No backfill.
- **Reporting:** waiting/service/dwell + detention cost become available to fleet/customer analytics and a future on-time/detention report; `service` actuals seed the eventual VRP calibration.

## Related

- [[ADR-087 — TMS Scope and Non-Goals]] — point 6, the anchor
- [[Work Order — Overview]] — the "idle time at site" open question this resolves
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — the check-in gate the lifecycle sits beside
- [[ADR-076 — Driver Mobile App Flow on TMS v2]] — where the taps live
- [[ADR-089]] — domain events `stop.load_start` / `stop.load_end` / `stop.departed`
- [[ADR-015 — Per-WO Cost Events]] — the one-off CostEvent pattern detention reuses
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — per-stop `events_share`; §3 protects its attribution
- [[ADR-002 — Compute on Read, Cache When Needed]] — metrics derived, not stored
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] — the VRP service-time gap this begins to close
- [[Model — Cost System]] — CostEvent primitives

## Amendment — 2026-07-17: as-built corrections + operator lifecycle entry from web

The §Status line above ("Docs-only — not yet built") is stale: §1–§3 and §5 shipped.
Building them surfaced two divergences from this ADR and one gap the ADR itself
named but deferred. All three are settled here.

### A. The lifecycle accepts a supplied `at` (revises §5)

§5 chose "server-stamped, online required … we explicitly do **not** accept a
client-provided timestamp or buffer offline". **The as-built code does accept one.**
`stamp(work_order_stop_id, phase, at=None)` takes an ISO `at`, and the driver app's
offline queue posts `{phase, at}` carrying the device wall-clock, replayed FIFO on
reconnect. That shipped and is load-bearing in dock dead-zones — the very condition
§5 named as the trigger to revisit ("client `captured_at` + offline buffer … that is
the trigger to move detention timing onto device clocks"). The trigger fired; the
doc simply never caught up.

**Decision: `at` is accepted and supported.** The accuracy trade-off §5 wanted to
avoid is real and now explicit: a supplied `at` is only as good as its source. A
driver's device clock at the real moment is the best available signal; the sync
time would have been strictly worse. Absent `at`, the server still stamps
`bangkok_now()`, so a live tap is unchanged.

### B. Stamps require an open stop (revises §1)

§1 states "the lifecycle is independent of `WorkOrderStopStatus`" and names only
`cancelled` / `migrated` / `unplanned` as never-stamp. As built, **a stamp is
rejected unless the stop is `PLANNED`** — the sole open state, as stops have no
in-progress status.

Rationale: §1's orthogonality is true of *reads* but was unsafe for *writes*. With
no status guard, a `departed` stamp on an already-`done` stop measured dwell from
the `arrived_at` that DONE backfills from `actual_arrival` and emitted a real
detention `CostEvent` for a trip that never waited. Every real flow stamps before
the stop closes (the driver app gates ส่งงาน behind `departed`; the web panel hides
on a terminal stop), so a post-closure stamp is always a mistake or a stale replay.
This extends §1's never-stamp set to `done` / `failed` rather than contradicting it.

**Consequence, accepted:** a stamp that *should* have been made before closing is
now permanently unmakeable, because §1's correction endpoint (below) is still not
built. Silent fabricated cost is the worse failure.

### C. Operator lifecycle entry from web (implements the fill half of §1's deferred endpoint)

§1 says "operator correction goes through a separate audited endpoint (the stamps
are facts, not free-edit fields)". That endpoint was never built, and §Consequences
assumed "the four lifecycle stamps live in the driver app". Operationally that
proved too narrow: dispatchers routinely know the real times (radio, phone, GPS)
and had no way to record them, so web-run stops carried no dwell and no detention
— permanently, since §B now forecloses late stamping.

**Decision: dispatchers may enter all four times from web**, via a separate audited
endpoint mirroring the existing `/checkin` (driver) vs `/checkin/override`
(operator, explicit reason) split that [[ADR-060]] already established:

- `POST /api/work_order_stops/<id>/lifecycle` — driver app. Tap-now, or offline `at`.
- `POST /api/work_order_stops/<id>/lifecycle/entry` — operator. **Requires** an
  explicit `at` and a `reason`.

**Fill-blanks-only.** An entry may not overwrite a time already recorded, by driver
or operator. This deliberately stops short of the *correction* half of §1: editing a
recorded time would drag in §3's "a re-stamp / lifecycle correction reverses the
prior event and re-emits", which the as-built code punts on
(`# already charged — idempotent (re-stamp correction is manual for v1)`). Until
that reverse path exists, an entered time is a one-way fact. A wrong entry stays
wrong — deferred, not solved.

**Web never auto-stamps.** The operator surface offers a time *field*, never a
"record now" button. This is the whole point: a tap records the moment of the tap,
so a dispatcher tapping ออกจากจุด at 17:00 for a truck that left at 14:00 fabricates
three hours of dwell. An entered 14:00 is a measurement; a desk tap is a fiction.
The distinction is the mechanism, not the person.

**Validation** (beyond §1's existing monotonic rule): `at` may not be in the future;
the phase must not already be recorded; the stop must be open per §B.

**Detention** behaves identically for an entered `departed` — it emits the normal
first-emit path. No reversal is needed precisely because entry cannot overwrite.
This is intended: accuracy, not provenance, was always the constraint.

### D. `t_wos_lifecycle_entry` — append-only provenance (new)

Because detention cost derives from these times, a measured time and a typed one
must be distinguishable forever. Every lifecycle write — driver *and* operator —
records an append-only row: `phase`, `at`, `source`, `reason`, plus the audit-mixin
`created_by` / `created_date`. Mirrors `WorkOrderStopCheckin` (ADR-060); the four
`WorkOrderStop` columns from §1 remain the queryable current value.

`source` ∈ `driver_app` | `web_operator`, **derived from which endpoint was called**.
This is a convention, not an enforced claim — a web client holding `WORK_ORDER.edit`
could call the driver endpoint and be recorded as `driver_app`. Same trust model as
`/checkin` vs `/checkin/override` today. [[ADR-108 — Source-Scoped Session]] adds a
JWT `source` claim that could make this authoritative; it is not wired into request
context (`g.source` is unset), so tightening it is a follow-up, not a blocker.

**Permission:** `WORK_ORDER.edit`, same as the driver endpoint. A dedicated
permission for cost-bearing time entry is arguable — deferred rather than dismissed;
it needs a permission-tree seed and role reconfiguration.

### Still not built after this amendment

- **Correction** of an already-recorded time (§1's actual ask) and §3's detention
  reverse-and-re-emit. The pair must land together.
- Billing detention to the customer (§4) — unchanged.
