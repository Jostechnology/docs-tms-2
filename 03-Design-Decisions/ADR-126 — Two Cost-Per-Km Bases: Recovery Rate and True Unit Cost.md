# ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost

#decision #module/cost-ledger #module/vehicle #module/work-order #status/accepted #scope/saas

## Status

Accepted. **Phase 0 built and committed 2026-07-29** (`ee637a3` — ledger write-path fixes, `get_ledger_km`, the `ledger_reconciliation` report; migrations `a135odocorrect` + `a136ledgerrecon` applied). **Phase 1 built and committed 2026-07-31** — `ebdf30e` (coverage predicate, `resolve_vehicle_distance` cascade, per-vehicle `cpk_true`) and `1f7d03f` (Phase 1a type-level rate, `basis` threading through `trip_cost_service`; migration `a137typecpktrue`, not yet applied).

**Phase 2 remains gated on an operator reading the `ledger_reconciliation` report against real tenant data.** What has been measured so far is a seeded fleet — `cpk_true` landed 7.76% below `cpk_recovery` there, with the deadhead distribution spread across 15 zero months and 13 ranging 12–102 km. That is enough to prove the machinery and to calibrate thresholds; it is **not** a statement about any real fleet, because the seed's repositioning parameters were chosen rather than observed. `return_leg_km` and the inter-WO gap distribution from a live tenant are the only things that size the gap for a given operator, and both are computable from columns that exist in production today. **Amended 2026-07-30 — §Phase 1a** adds the type-level `cpk_true` rule, without which ADR-125 v2 cannot be built (type-mode pricing and every VRP unspecified slot go through a per-type average). Discharges the follow-up named by [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]] and answers its Open Question 2. Extends [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]] (names its denominator and adds a second one beside it). Enabled by [[ADR-079 — Odometer Reading Ledger]] and its integrity fixes in [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]].

**This ADR supersedes its own first draft.** That draft was titled "*Denominators Move to True Odometer Distance*" and argued the existing CPK denominator was a defect to be replaced. It is not, and the replacement would have caused a real under-recovery. What follows is the corrected decision: **add a second basis, move nothing.**

## Context

### There is no defect. There are two questions.

Per-vehicle Cost-Per-Km divides windowed spend by `Σ WorkOrder.total_distance_actual_km` — `odometer_end − odometer_start` per WO, over COMPLETED and CLOSED_PARTIAL work orders (`work_order_repository.get_completed_distance_for_vehicle_in_window`).

The spend includes every kilometre the vehicle ran: loaded, empty, to the workshop, between yards, to the pump. Whether the *distance* includes them depends on when the operator closed the WO — and **that is a deliberate degree of freedom, not an accident.**

`odometer_end` is a free operator input at `complete_work_order` (`work_order_service.py:508`). Nothing pins it to the last customer stop; the only validation is the global monotonicity check. This is the same reason a [[Yard]] is never a [[Work Order Stop]] ([[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] §6): **a driver ends a trip when their context says the trip ended.** Sometimes that is at the yard. Sometimes it is at the last drop, because the next job starts from there.

The gap between `wo.odometer_end` and the last stop's `odometer_end` is therefore *signal*:

- **large** — the vehicle returned to the yard and the day ended;
- **≈ 0** — the vehicle stayed out, and the next WO picks up from there.

Encoding that as a persisted yard stop would freeze a decision that belongs to the driver. The variance is the model working.

So the denominator is not wrong. It is **the billable-kilometre base**, and it answers one question. There is a second question it does not answer, and the mistake was assuming one number had to serve both.

### The two questions

| | Denominator | Answers | Structural property |
|---|---|---|---|
| **`cpk_recovery`** | `Σ WO km` (today) | "what must I charge per km to get my money back?" | `cpk_recovery × Σ WO_km = total spend` — exact absorption |
| **`cpk_true`** | ledger km | "what does a kilometre of wheel-turning actually cost?" | fleet efficiency, benchmarking, real km/L |

`cpk_recovery` is a **standard-costing recovery rate**. Non-WO running — maintenance trips, repositioning, fuel runs — is *overhead of operating a fleet*, and overhead is absorbed over billable activity. You cannot sell a maintenance-trip kilometre, so you cannot recover cost on one. Spreading spend across kilometres you never bill under-prices the kilometres you do.

`cpk_true` is an **engineering and efficiency measure**. It is the honest unit cost, and it is what any deadhead-inclusive distance must be multiplied by.

Both are correct. They are different tools.

### Why replacing the denominator would have broken absorption

`wo_cost_service` writes `variable_cost` at close as `cpk × distance`, where distance is `total_distance_actual_km` (`_resolve_wo_distance`, `wo_cost_service.py:49`; applied at `:1105`). Had the denominator moved to ledger km while the multiplier stayed WO km:

```
today:  cpk_recovery × Σ WO_km  =  total spend                        (nothing leaks)
after:  cpk_true     × Σ WO_km  =  spend × (Σ WO_km / Σ ledger_km)    (strictly less)
```

The difference — the real cost of non-WO running — would land **nowhere**. Not on any WO. Not in the [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] pot, which is separately collected and which that draft explicitly left on WO km.

That is the variable-cost twin of the gap [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] identified for fixed cost, and ADR-122's ruling applies with equal force: **report the gap, never silently drop it.** Keeping `cpk_recovery` as the costing basis means there is no gap to report — absorption stays exact by construction.

### ADR-097 already established the principle — as two rates, not one

[[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] §3 states the rule this ADR follows:

> "**The distance in the rate is the interval span `F2.odo − F1.odo`, NOT the WO's own `odo_end − odo_start`.** … the litres are accumulated over the whole `F1 → F2` span, so the distance must be measured over that *same* span for the ratio to be a true km/L."

Read precisely, ADR-097 did **not** replace the WO distance. It introduced a *second* distance for a *different purpose* — a true km/L — and left WO distance doing its own job. That is exactly the shape adopted here. The house pattern is "denominator per question," and it was already in the vault.

Two shipped surfaces likewise already prefer odometer distance **for their own question** — [[Report — Vehicle Distance]] ("*discrepancy is normal … odometer captures it*") and [[Report — Vehicle Fuel Consumption]] ("*more accurate … captures non-WO movement*"). Neither costs a WO. They are `cpk_true`-basis consumers avant la lettre.

> **Corrected 2026-08-01.** This sentence originally listed [[Report — Carbon Footprint]] as a third such surface. It is not: `carbon_footprint/compose.py:88` computes `Σ WorkOrder.total_distance_actual_km` — a plain WO sum — as the denominator of its per-km CO₂ rate. That is the *opposite* of preferring odometer distance, and it is the same denominator mismatch this ADR exists to name: emissions are produced on every kilometre the vehicle turns a wheel, so dividing them by billable kilometres overstates the per-km rate exactly as it overstates cost per km. Carbon Footprint is therefore a **candidate** for the ledger basis, not an example of it.
>
> The two surfaces that do prefer odometer distance compute it as `MAX(odometer_end) − MIN(odometer_start)` over WorkOrder columns (`vehicle_distance/compose.py:38-39`) and as `MAX(odometer_km) − MIN(odometer_km)` over FuelLog rows respectively — both the `MAX − MIN` form §The aggregate rejects, and both blind to the ledger, so they miss every `MAINTENANCE_TRIP`, `FUEL_LOG` and `MANUAL` reading. They prefer the right *idea* with the wrong *arithmetic*. See Open Question 1.

### What ADR-112 §6.1 got right and what it got loose

ADR-112 §6.1 argued deadhead needs no explicit model because "CPK rates carry it… the odometer ledger counts every km, empty or loaded. A vehicle running more empty km has a higher rate."

The **conclusion is correct** and the system has run on it for a year. The mechanism is absorption: `cpk_recovery` is spend ÷ billable km, so a vehicle that runs more empty km does get a higher rate, and its empty running is recovered on the km it bills.

The **wording is loose** in a way that misleads. The denominator counts *billable* km, not "every km"; and how much empty running is inside it varies per trip with the operator's close point. Anyone reasoning forward from the literal sentence will mis-size the next change — which is precisely what happened in this ADR's first draft. §6.1's conclusion stands; its phrasing is corrected in the amendment below.

## Decision

**Publish two per-vehicle rates with explicitly named bases. `cpk_recovery` is today's rate, unchanged, and remains the only input to WO cost and pricing. `cpk_true` is new, ledger-based, and read-only.**

### Phase 0 — make the ledger readable (prerequisite for `cpk_true` only)

The ledger has **never been read by any analytics code path.** `reading_km` is consumed by zero aggregate queries; `odometer_reading_repository.py` contains no `MIN`/`MAX`/`SUM`. Nothing has ever forced the data to add up. Five write-path defects follow, each of which `cpk_true` would inherit silently:

1. **Corrections land in the wrong window.** `create_correction` stamps `recorded_at = bangkok_now()` (`odometer_reading_service.py:139`), not the corrected reading's original time. A January reading corrected in July lands in the July window carrying a January magnitude. **Fix:** inherit `replaces.recorded_at`; `bangkok_now()` moves to a separate `corrected_at` audit column.
2. **The ACTIVE ledger is not monotonic.** Deliberately not enforced for `WO_START` / `WO_STOP` (`odometer_reading_service.py:38-41`) so a mid-trip fuel log cannot reject valid stop readings. Consequence: `MAX − MIN ≠ last − first`, and successive-diff can produce negative legs. **Fix:** define the aggregate on ordered successive differences with negatives clamped and counted — see §Aggregate. Not a bug; a constraint.
3. **Vehicles are born with an odometer and no ledger row.** `vehicle_service.create_vehicle` sets `current_odometer` directly (`:325`) with no reading, as does the bulk import adapter; `update_vehicle` does write one (`:371-376`). The first window is unanchored. **Fix:** create/import writes an opening `MANUAL` reading, mirroring [[ADR-111 — Fleet Onboarding Opening Balance]].
4. **Fuel-log edits and deletes orphan their readings.** `update_fuel_log` mutates `odometer_km` in place (`fuel_log_service.py:224-225`); `delete_fuel_log` soft-deletes the log and reverses the cost event but leaves an ACTIVE reading with no source record (`:243-270`). **Fix:** delete voids the reading, update issues a correction.
5. **No cache invalidation for distance.** Closed by [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]] §2, which adds `bust_cpk` to `create_reading` / `void_reading` / `create_correction`. Listed here because `cpk_true` is what makes it mandatory rather than merely correct.

These are **live defects regardless of this ADR.** Fixing them is worth doing on its own merits — they corrupt the correction flow ADR-127 depends on, not just an unbuilt rate.

Phase 0 ships with a **reconciliation report** — per vehicle per month: ledger distance vs WO-sum distance vs [[Report — Vehicle Distance]]'s `effective_distance_km`, with the discrepancy distribution. It is the acceptance gate for Phase 1.

Because `cpk_recovery` does not move, the gate protects a **new** number rather than a live one. If a tenant's ledger turns out to be too sparse, `cpk_true` is simply not offered for that tenant. Nothing regresses. This is the whole reason the two-rate shape is safer than the replacement.

### The fleet-behaviour diagnostic (cheap, independent, do it first)

Per WO, both numbers already exist today — no ledger work, no Phase 0:

```
return_leg_km = wo.odometer_end − MAX(stop.odometer_end)
```

Distribution per vehicle, per driver, per tenant. This is **not** a correctness check — per §Context there is no wrong answer. It reports how a fleet actually operates:

- consistently large → vehicles return to yard; `cpk_recovery` already carries most deadhead, and the two rates will sit close together;
- consistently ≈ 0 → vehicles chain jobs from where they finish; the two rates will diverge, and `cpk_true` has the most to say.

It also tells an operator, before any of this is built, roughly how far apart the two bases will be for their fleet — which is the input to deciding whether `cpk_true` is worth turning on at all.

### The aggregate

```
ledger_km(vehicle, from, to) =
    over ACTIVE readings for vehicle, ordered by (recorded_at, id),
    anchored on the last ACTIVE reading at or before `from`:
        Σ max(0, reading[i].reading_km − reading[i−1].reading_km)
```

Four properties, each earned from a defect above:

- **Ordered successive differences, not `MAX − MIN`** — the ledger is legitimately non-monotonic (defect 2), and an odometer replacement or rollover makes `MAX − MIN` meaningless. [[Report — Vehicle Distance]] already flags that case as `odometer_anomaly`.
- **Negative legs clamp to zero and are counted** — `anomaly_leg_count > 0` suppresses `cpk_true` rather than reporting a wrong number.
- **Anchored on the reading immediately preceding the window** — a bare in-window aggregate drops the km driven between the last reading before `from` and the first inside it.
- **`id` as secondary sort is load-bearing** — `recorded_at` is `bangkok_now()` with no uniqueness guarantee, and a multi-stop WO closes several readings in one transaction.

**Clock mismatch, stated so it is not rediscovered:** `recorded_at` is a naive DATETIME; `cpk_recovery` windows on `WorkOrder.date`, a DATE locked to `driving_started_at`. A WO starting 23:50 on the 30th whose completion reading lands 02:00 on the 1st sits in different months on the two bases. This is now a **difference between two published rates**, not a silent shift in one — which is a further argument for the two-rate shape. The reconciliation report must show it.

### Phase 1 — `cpk_true` as a read-only sibling

`resolve_vehicle_distance(vehicle, from, to) → (km, source, flags)`, `source ∈ {ledger, wo_sum, none}`:

1. **`ledger`** — the coverage predicate below holds, no anomaly legs, and `ledger_km >= wo_sum_km` (empty running can only add distance; a ledger below the WO sum means missing readings).

> **Amended 2026-07-30 — the coverage predicate, which this ADR left undefined.** As first written,
> rule 1 said only "coverage exists across the window" and defined nothing. That is not a wording
> gap, it is a hole, because of how it interacts with the other two conditions: `ledger_km >=
> wo_sum_km` **guarantees** `cpk_true ≤ cpk_recovery` whenever the cascade publishes — both divide
> the same windowed spend — so the gate can never reject a too-low `cpk_true`. The only open
> question is how far below, and with sparse readings that ratio is an artifact of where readings
> happen to fall rather than a measurement of anything.
>
> Concretely: a vehicle whose only ledger rows are two `MAINTENANCE_TRIP` readings yields a single
> leg spanning two workshop visits, while the numerator covers the whole window. Numerator and
> denominator then span **different periods** — reintroducing the exact defect this ADR was founded
> on correcting, quoting [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] §3 to do it. It
> would sail past all three conditions and publish a confidently wrong rate, which
> [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]] v2 then
> multiplies by deadhead km — understating empty-running cost and under-pricing the lane.
>
> **Open question 2's "readings present for ≥90% of days" is NOT the right predicate**, and reusing
> it would be a mistake. That threshold is the operator-facing, fleet-level go/no-go for the
> reconciliation report, and it measures against the **calendar**. A vehicle that works eight days a
> month cannot reach 90% of days and should not be penalised for it — it is idle, not
> uninstrumented. Coverage has to be measured against **activity**, not elapsed time.
>
> **Rule — `ledger_coverage_ok(vehicle, from, to)` requires all four:**
>
> 1. **The window's start is accounted for.** ~~An ACTIVE reading at or before `from`.~~
>    **Corrected 2026-07-31 — a bare `anchor_found` was wrong and made Phase 1 inert.** It conflates
>    two situations that need opposite treatment:
>
>    - *"the ledger is missing the start of this window"* — kilometres are genuinely dropped, suppress;
>    - *"this window has no start to miss"* — nothing precedes the first reading, safe to use.
>
>    Only the first is dangerous, and the second is **not** an edge case. [[ADR-079 — Odometer Reading Ledger]]
>    shipped with no backfill, so every tenant's ledger begins at its migration date and **no vehicle
>    can hold a pre-window anchor for 180 days after it** — 365 for the `tire_repair` bucket, whose
>    window is longer. The same applies to every newly-onboarded vehicle from its opening reading.
>    Measured on a seeded fleet, the bare test suppressed **0 of 13 vehicles resolving** despite WO
>    coverage of 1.00, leg shares far under the ceiling, and `ledger_km > wo_sum_km` on every one —
>    the deadhead signal Phase 1 exists to capture, present and discarded.
>
>    So: **`anchor_found` OR no COMPLETED / CLOSED_PARTIAL WO in the window completed before the
>    first in-window ACTIVE reading.** Framed on activity rather than the calendar — the same
>    principle as condition 4 — and it fails safe: a vehicle that really was driving before its
>    ledger began still has a WO finishing ahead of the first reading, and is still suppressed.
> 2. **WO-anchored coverage ≥ `LEDGER_WO_READING_COVERAGE_MIN`** (proposed **0.95**) — the fraction
>    of this vehicle's COMPLETED / CLOSED_PARTIAL work orders in the window whose
>    `WorkOrder.odometer_reading_id` resolves to a reading with **`status == ACTIVE`**. This is the
>    load-bearing condition and it is nearly free: one FK, already populated by
>    `complete_work_order` per [[ADR-079 — Odometer Reading Ledger]] §5. It asks the only question
>    that matters — *does the ledger know about the driving `wo_sum` is counting?* `cpk_true` claims
>    to capture WO running **plus** non-WO running; if the ledger has not recorded the WO running,
>    `ledger_km` is not a superset of `wo_sum_km` in any meaningful sense and their comparison is
>    noise.
>
>    **The `ACTIVE` join is not a detail — non-null alone is a defect.** `void_reading`
>    (`odometer_reading_service.py:122`) flips the reading to `VOIDED` and only *reads*
>    `WorkOrder.odometer_reading_id` in order to flag dirty WOs (`:140`); it never nulls the pointer.
>    `get_ledger_km` is ACTIVE-only, so after a void with no correction the WO still looks covered
>    while the aggregate has silently dropped that leg — coverage reports 100% on a ledger that is
>    genuinely missing distance. That is the precise false-confidence failure this predicate exists
>    to prevent, arriving through the metric itself. Only the bare-void path is affected:
>    `_propagate_correction_to_wo` repoints the FK on correction (`:281`), and
>    [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]] left bare-void
>    deliberately, so it will not fix itself.
> 3. **`max_leg_share ≤ LEDGER_MAX_LEG_SHARE`**, evaluated only when
>    `reading_count ≥ LEDGER_MIN_READINGS` — no single successive-difference leg may carry more than
>    that share of the window's `ledger_km`. Below the reading-count floor, suppress outright.
>
>    **This replaces a day-based `max_gap_days`, which was self-contradictory.** The amendment above
>    rejects Open Question 2 for measuring the calendar, then a day-gap measures the calendar too: the
>    same eight-days-a-month vehicle passes (2) with every WO anchored and then trips a 21-day idle
>    stretch — suppressed by idleness rather than by instrumentation, the identical false negative.
>    A share-of-km test is self-normalising and calendar-free, and it measures what actually corrupts
>    the rate: km attributed to one unmeasured span, not time elapsed. An idle leg carries ≈ 0 km and
>    is invisible to it; a two-`MAINTENANCE_TRIP` ledger puts ≈ 100% of `ledger_km` in one leg and
>    fails. The reading-count floor exists because the threshold interacts with leg count — a vehicle
>    with two well-anchored WOs can legitimately show a 60% leg.
> 4. **Terminal coverage is activity-relative, not calendar-relative** — the last ACTIVE in-window
>    reading must be at or after the completion of the last COMPLETED / CLOSED_PARTIAL WO in the
>    window. The aggregate cannot see driving after its final reading, so an unbounded tail is the
>    mirror of the missing anchor in (1) — but bounding it in *days to `to`* would suppress a vehicle
>    that is simply idle at period end. Anchoring it to the last WO instead cannot: idleness means
>    there is no WO to be after.

> **Noted while implementing (2026-07-31):** condition (4) is weaker in practice than it looks on
> paper. Since [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]]'s
> `recorded_at` work, `complete_work_order` stamps the `WO_COMPLETE` reading with
> `wo.work_ended_at` — so on well-formed data the last reading and the last WO completion are the
> *same instant* and (4) passes by construction with equality. It only bites when a terminal
> reading is missing or voided, which (2) generally catches first. Kept as defence-in-depth, but do
> not count it as an independent guard: isolating a (4)-only failure in a test requires
> deliberately desynchronising the two timestamps.
>
> **Which condition does the real work.** (2) is the primary guard, and it subsumes the case that
> motivated this whole amendment — a maintenance-only ledger means no WO carries an ACTIVE
> `odometer_reading_id`, so coverage is ≈ 0 and (2) rejects it before (3) is consulted. (3) is
> defence-in-depth for shapes not enumerated here: coverage passes, yet one span still swallows a
> disproportionate share of the distance. Suppression is cheap and a wrong rate is not, so keeping
> both is the conservative choice.
>
> `get_ledger_km` already returns `anchor_found`, `reading_count` and `covered_dates`; it gains
> `max_leg_share` and `last_reading_at` (it has the latter). The cascade computes (2) and (4) from
> `m_work_order` joined to the reading table.
>
> Failing any of the four demotes to `wo_sum` and suppresses `cpk_true`, per §2's rule that a
> suppressed rate costs nothing and a confidently wrong one costs a mispriced lane.
>
> **This is the same class of hole as the type-level gap in §Phase 1a, one layer lower** — in both
> cases the rule said *what* to publish and not *when to refuse*. Phase 1a is arithmetic over
> per-vehicle results once this predicate exists; this predicate is the harder half, and it is the
> prerequisite for Phase 1a rather than the other way round.
>
> **Note on seeded data:** the seed now drives COMPLETED WOs through the real lifecycle, so seeded
> fleets carry ~4 readings per WO and satisfy all four conditions comfortably. That is a reason to be
> careful, not reassured — dense seed data **hides** this hole. It must be tested with a
> deliberately sparse fixture, not just a seeded one.
2. **`wo_sum`** — otherwise, flagged. `cpk_true` is then **equal to `cpk_recovery` and is suppressed rather than shown**, because a `cpk_true` that silently falls back to the billable base is a lie with a confident label.
3. **`none`** — neither; nothing is published.

Three cases resolve to `wo_sum` permanently, and therefore never publish a `cpk_true`:

- **Sub-contracted work orders** — they never write readings (`work_order_service.py:524-529`: "*Sub-contract WOs have no odometer (not our vehicle)*").
- **Windows preceding ledger migration** — ADR-079 shipped with no backfill; a 365-day tire window straddling that date is half-blind.
- **Tenants whose drivers skip the odometer field** — every writer is conditional. A sparse ledger is not an error; it is a `cpk_recovery`-only tenant, indefinitely.

### Phase 1a — `cpk_true` for a vehicle TYPE (added 2026-07-30)

**Amendment.** Phase 1 above defines `cpk_true` per *vehicle* only. That is not enough to build
[[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]] v2, and the
gap is not an edge case: `trip_cost_service.estimate_trip_cost_for_type` loops every ACTIVE
owned/leased vehicle of a type, estimates per vehicle, and averages — and that path serves every
type-mode Pricing Console trip and **every** VRP unspecified slot ([[ADR-090 — Typed Tractor Slot]]).
A type whose vehicles resolve unevenly has no rate under Phase 1 as written.

Neither obvious option is acceptable. Averaging only the resolvers silently changes *which
population* the rate describes — the label says "this type's true unit cost" but it means "the true
unit cost of the subset we happen to instrument well", and that subset is not random (newer trucks,
yard-based routes, drivers who bother recording odometers). Averaging with per-vehicle fallback to
`cpk_recovery` does exactly what Phase 1 §2 forbids. The first is a quieter version of the same lie.

**Rule.**

1. Resolve `cpk_true` per vehicle exactly as Phase 1 specifies. Never substitute `cpk_recovery` for
   an individual vehicle inside a type aggregate.
2. A type publishes `cpk_true` only when the resolving vehicles account for at least
   **`TYPE_CPK_TRUE_MIN_KM_COVERAGE`** of the type's total ledger-window kilometres. Coverage is
   measured in **km, not vehicle count** — a rate is a per-km quantity, so km is what decides
   whether the resolved subset represents the type. Proposed starting value **0.80**; see open
   question 5.
3. Aggregation over the resolving vehicles is the **unweighted mean**, identical in form to today's
   type average. Keeping the aggregation shape unchanged is deliberate: `cpk_true` and
   `cpk_recovery` for the same type must differ only by basis, never also by weighting, or the
   difference stops being attributable.
4. Below the threshold the type's `cpk_true` is **suppressed entirely**. The consumer falls back to
   `cpk_recovery` and `cost_basis` reports `cpk_recovery`, so every label downstream follows the
   basis automatically — including ADR-125's upper-bound caveat, which must keep showing for that
   trip.
5. Every type-level payload carries the coverage it was computed from:
   `cpk_true_coverage: {vehicles_resolved, vehicles_total, km_resolved, km_total, km_coverage_pct}`.
   A published type rate always states its own basis population. This is the type-level equivalent
   of `distance_source`.
6. A type with exactly one ACTIVE in-house vehicle publishes `cpk_true` iff that vehicle does —
   coverage is trivially 0 or 1.
7. `_type_cpk_fallback` (no in-house vehicle of the type at all) never publishes `cpk_true`. It is
   built from VehicleType defaults, which are configured rates, not measured ones.

**Added while implementing (2026-07-31) — coverage resolves PER BUCKET.** Rules 1-7 above read as
though a type has one coverage figure. It has two. Maintenance carries a 180-day lookback and
`tire_repair` a 365-day one, so the same vehicle can resolve for one bucket and not the other, and
pooling them into a single figure would blend two different measurements. Each bucket therefore gets
its own resolution pass, its own `cpk_true_coverage`, and its own threshold test — and the **type
publishes only when both buckets publish**. That mirrors the all-or-nothing rule already applied per
vehicle, for the same reason: a trip total must never claim a basis that only part of its own number
was computed on.

**Consequence worth stating plainly:** on a mixed fleet, many types will not publish a `cpk_true`
for a long time, and ADR-125 v2 will therefore run on `cpk_recovery` for those trips indefinitely.
That is the correct outcome under this ADR's own doctrine — a suppressed rate costs nothing, a
confidently-wrong one costs a mispriced lane.

### Phase 2 — consumers, and which basis each reads

| Consumer | Basis | Change |
|---|---|---|
| `wo_cost_service` → `variable_cost` at close | `cpk_recovery` | **none** |
| Pricing Console, Rate Cards, Spot Quote, VRP estimates | `cpk_recovery` | **none** |
| `compute_event_cpk` payload | both | gains `cpk_true`, `distance_source` beside existing fields |
| `get_observed_kmpl_for_vehicle` | both | gains a ledger-basis km/L; the WO-basis one stays |
| `vehicle_dashboard_service` fleet rollup | `cpk_recovery` | unchanged; `cpk_true` shown as a second column |
| [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]] deadhead delta | `cpk_true` | **only its two derived-rate components** — maintenance CPK and the `tire_repair` add-on — stop double-counting. Fuel (configured km/L), tire amortization (lifecycle rate), driver per-km and subcontract per-km are contractual or configured, already true unit rates, and stay on their existing rate whatever the basis. See ADR-125 §Context's corrected component table. Also see ADR-125 Open Question 4 on how the delta composes once two rates are in play, and §Phase 1a above for type-mode |
| [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] | WO km | unchanged — see Non-goals |

**Because no costing consumer moves, none of the following happens:** no step change in reported margin, no cold-start flips, no `definition_version` bump on the P&L family, no re-derivation sweep, no per-tenant kill switch on the costing path. The first draft's entire risk section was a consequence of replacing the basis rather than adding one.

`cpk_true` still gains a per-tenant visibility toggle — not because it is dangerous, but because a tenant with a sparse ledger should not be shown a column that is permanently blank.

## Non-goals

- **`cpk_recovery` does not move.** Its denominator is the billable base by design.
- **ADR-106 overhead allocation stays on WO km.** It is a *share* with a conservation property; changing the key would newly burden a vehicle that ran zero WOs but real maintenance km, contradicting ADR-106's stated tradeoff that "*a vehicle that idles all month shows zero overhead burden… that is the chosen key's behaviour, not a bug*." Separate ADR if ever wanted.
- **ADR-097's ActualCost fuel rate is untouched.** Already correct, and already the two-rate pattern. Its §4 containment sanity check stands.
- **No change to the credibility model, buckets, windows, or `K`.** ADR-099's structure is sound.
- **No backfill of the ledger.** ADR-079's no-backfill stance holds.
- **No telematics or GPS-derived readings.** The ledger stays operator-fed. A tenant whose drivers do not record odometers keeps `cpk_recovery` and loses nothing.
- **No retroactive restatement.** Nothing to restate — no historical number changes.
- **No persisted yard stops.** ADR-112 §6 is reaffirmed; §Context explains why the close-point variance it produces is a feature.

## Consequences

**Good**

- Both questions get a correct answer, and each rate's name says which one it answers.
- Absorption stays exact: `cpk_recovery × Σ WO_km = total spend`, unchanged and unbroken.
- ADR-125's LSP view gets a rate it can legitimately multiply by a deadhead-inclusive distance; its "upper bound" disclaimer retires for trips with a `cpk_true`.
- Non-WO running becomes visible for the first time — as a *measurement*, without disturbing costing.
- The odometer ledger acquires a consumer, which is the only thing that ever makes such data correct. The five Phase 0 defects get fixed regardless.
- `vehicle_distance` / `vehicle_fuel_consumption` / `carbon_footprint` stop being the only surfaces that disagree with the cost engine about how far a truck went — they are now explicitly the `cpk_true`-basis family.
- Zero migration risk on the costing path. Phase 1 can be abandoned mid-flight with no rollback.

**Costs and risks**

- **Two rates invite the wrong one being used.** The single largest risk here, and it replaces a set of much worse ones. Mitigation: distinct field names everywhere (never a bare `cpk`), a documented rule — *costing and pricing read `cpk_recovery`; efficiency and deadhead read `cpk_true`* — and **two separate provenance fields on every payload that carries a rate**:
  - `distance_source ∈ {ledger, wo_sum, none}` — where the *denominator distance* came from;
  - `cost_basis ∈ {cpk_recovery, cpk_true}` — which *rate* was multiplied.

  They are different facts and answer different questions. A consumer deciding whether to show an upper-bound disclaimer needs `cost_basis`; one deciding whether to trust the km needs `distance_source`. Overloading either for the other is the most likely way this decision gets mis-implemented.
- Operators will ask why two numbers disagree. The `return_leg_km` diagnostic is the explanation, and it should ship alongside.
- The ledger's data quality is unvalidated. Phase 0 plus the reconciliation gate exist for this, and the gate may show `cpk_true` is not offerable for a given tenant — which is now an acceptable outcome rather than a blocker.
- Two windowing conventions coexist (`WorkOrder.date` vs `recorded_at`), so the two rates can disagree at month boundaries for reasons unrelated to deadhead.
- Every `create_reading` moves `cpk_true`, requiring the cache-bust hooks — delivered by ADR-127 §2.

## Open questions

1. ~~Should `resolve_vehicle_distance` become the one distance authority…?~~ **Answered 2026-08-01: yes, and it was not display-only.** The question assumed three reports "preferring odometer distance" in slightly different ways, needing only a shared vocabulary. Investigation found otherwise: `vehicle_distance` computed `MAX(odometer_end) − MIN(odometer_start)` over WorkOrder columns — the form §The aggregate rejects, and blind to the ledger, so it never saw a `MAINTENANCE_TRIP`, `FUEL_LOG` or `MANUAL` reading; `vehicle_fuel_consumption` had the same `MIN`/`MAX` shape over `FuelLog.odometer_km`; and `carbon_footprint` was on the WO basis entirely. **The swap fixed arithmetic, not vocabulary.** Shipped in `b6091a9` with migration `a139adr126vdist`. The user-facing `distance_source` param is unchanged and maps onto the cascade; only the output field's value vocabulary moved. `carbon_footprint`'s `total_co2_kg` is untouched — only its per-km denominator moved, with the WO-basis allocation weight retained so emissions cannot leak between views.

   **A second finding, worth keeping:** ADR-069 calls `definition_version` "an audit witness", but nothing read it. `report_service` stamps `ReportRun` from the `m_report_definition` DB row, which was set to `1` at seed time and had never been bumped by any migration; the module-level `VERSION` constant is read by nothing at all. So a report's output could change materially and every run, before and after, would record version 1. `a139adr126vdist` bumps the DB column — the first migration ever to do so, and now the precedent.
2. What is the reconciliation gate's pass criterion in numbers? Candidate: ledger ≥ WO-sum for ≥95% of vehicle-months, and readings present for ≥90% of days in the window. Lower stakes than in the first draft, since failing the gate now withholds a new column rather than corrupting a live rate. **This is the fleet-level, operator-facing gate only — do NOT reuse it as the per-vehicle cascade predicate.** It measures against the calendar, so a vehicle that works eight days a month fails it while being perfectly well instrumented. The per-vehicle predicate is defined in §Phase 1 rule 1 and measures against activity instead. Conflating the two was the original hole.
3. **ADR-125 Open Question 2, answered:** the LSP figure moves when it switches to `cpk_true`, so a saved pricing draft's `computed_at_save` will not reproduce. Since `_build_draft_payload` re-derives on save and a draft is a sandbox artefact rather than an audit record, versioning the basis inside `scenario_json` is **not** warranted — but the compute response must carry `cost_basis` (and `distance_source`) so an operator comparing drafts can see why the number moved.
4. Does `cpk_true` belong in [[Report — Vehicle Distance]]'s existing 20% band vocabulary, or does it need its own flag set? The band is a *display* heuristic there; here a 20%+ gap is the finding, not the anomaly.
5. ~~**What is `TYPE_CPK_TRUE_MIN_KM_COVERAGE`?**~~ **Answered — see 7.** The reasoning that led there still stands and is worth keeping: set it too low and the rate describes an unrepresentative subset; too high and no type ever publishes. Once coverage per type is visible on a real tenant, the evidence for revisiting it is the threshold at which the resolved subset's `cpk_true` stops moving materially as more vehicles resolve.
6. ~~**What are `LEDGER_MAX_LEG_SHARE` and `LEDGER_MIN_READINGS`?**~~ **Answered 2026-07-31 from measured data.**

   **`LEDGER_MIN_READINGS = 6`**, derived rather than picked: a vehicle needs **at least two work orders** before the ledger can contain any inter-WO repositioning, and that repositioning is the entire quantity distinguishing `cpk_true` from `cpk_recovery`. With one WO, `ledger_km ≈ wo_sum_km` and both rates measure the same trip. The minimum realistic WO (one stop) writes 3 readings — `WO_START`, one `WO_STOP`, `WO_COMPLETE` — so two WOs is 6.

   **`LEDGER_MAX_LEG_SHARE = 0.80`**, on **headroom** grounds. *(Correction: this entry first claimed the measured 0.566 and 0.678 fell "inside 0.70's rejection band" and that 0.70 "would have produced false suppressions". That was wrong — the test is `max_leg_share <= threshold`, so both values pass at 0.70. The real argument follows.)*

   Measured across a seeded fleet, vehicles at or above the reading floor top out at **0.566**, and a legitimately-instrumented single-WO vehicle sits at **0.678** — leaving a 0.70 ceiling barely **0.02** of headroom above an honest value, on a *synthetic* fleet whose trip lengths are near-uniform. A real fleet mixing one long haul with several short runs spreads wider, so 0.70 would begin rejecting real vehicles. The vehicles showing `share = 1.0` were all maintenance-only two-reading ledgers, already rejected by the floor *and* by condition 2.

   The principle behind keeping it loose: **a large leg share can mean genuine non-WO driving, which is the signal `cpk_true` exists to capture, not noise.** Condition 2 is the primary guard; this one should only catch "the ledger is essentially one span".

7. ~~**What is `TYPE_CPK_TRUE_MIN_KM_COVERAGE`?**~~ **Answered 2026-07-31: 0.80**, as a tenant system setting. All four thresholds — this, `LEDGER_MAX_LEG_SHARE`, `LEDGER_MIN_READINGS`, `LEDGER_WO_READING_COVERAGE_MIN` — become system settings, following the precedent ADR-099 §1a set for the credibility constant `K`.

8. Should a type-level `cpk_true` be recomputed when a vehicle joins or leaves the type, or is the 5-minute TTL enough? A type aggregate is sensitive to fleet membership in a way a per-vehicle rate is not — adding one well-instrumented truck can flip a type across the coverage threshold and change every quote for that type. Leaning TTL-only for consistency with the rest of `cost_cache`, but the flip is discontinuous rather than gradual, which is the argument against.

## Amendments to existing ADRs

**[[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]]** — §6.1's conclusion stands. Its stated reason, "*the odometer ledger counts every km, empty or loaded*", is imprecise: the CPK denominator counts **billable** km, and how much empty running sits inside it varies per trip with the operator's close point. The absorption still works — `cpk_recovery` is spend ÷ billable km, so empty running is recovered on the km that are billed — but the sentence should read "*the rate absorbs empty running because the spend it causes is divided by the billable kilometres*." §6's rejection of persisted yard stops is reaffirmed, and §Context above supplies the additional argument that close-point discretion is a modelling requirement, not a tolerance.

**[[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]]** — its undefined denominator is now named `cpk_recovery` and defined as `Σ WorkOrder.total_distance_actual_km` over COMPLETED / CLOSED_PARTIAL WOs. Unchanged in value; it simply has a name and a sibling.

**[[ADR-079 — Odometer Reading Ledger]]** — §4's "*no backfill*" and the migration-date coverage boundary become load-bearing for `cpk_true`'s cascade. See also ADR-127 for the correction-path amendments.
