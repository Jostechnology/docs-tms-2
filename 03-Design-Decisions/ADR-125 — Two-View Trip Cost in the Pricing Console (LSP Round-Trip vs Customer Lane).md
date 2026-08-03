# ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)

#decision #module/pricing-console #module/cost-ledger #status/accepted #scope/saas

## Status

Accepted (2026-07-29), not yet built. v1 computes the LSP view on `cpk_recovery` with a conditional upper-bound label; v2 switches the deadhead delta to `cpk_true` once [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] Phase 1 lands. Amends [[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]] (lifts the "no effect on cost" non-goal, for the pricing sandbox only) and invokes the escape hatch named in [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] §6.3.

## Context

The Pricing Console prices what the **customer** sees: an ordered stop chain A→B→C. That is the correct shape for a quotation line — [[Model — Order to Work Order Chain]] is explicit that the Order layer is "the stable customer-facing record."

It is the wrong shape for deciding whether the job is worth taking. An LSP does not teleport a truck to point A. The vehicle leaves a [[Yard]], runs the customer's lane, and comes back. The money that leaves the business is the round trip. Today the console reports the lane and calls it the break-even, so every margin figure on the screen is optimistic by the cost of the empty running — and nothing on the screen says so.

### What the console does today

`route_trip` flattens `trip.stops[]` into one ordered coordinate list, makes one routing call, and returns a single `{polyline, distance_m, duration_s}`. `compute_scenario` turns that one distance and one duration into one `cost_stack` per trip. There is no leg model anywhere in the pricing path.

A yard is *already* pickable on the pricing map, but only cosmetically: the yard-pick tool drops an ordinary `PricingLocation` with `type: 'yard_origin'`. It is flattened into a normal coordinate for routing, and — this is a defect — at commit it is mapped to `stop_type='pickup'` and becomes a real `OrderLocation` on the customer's Order. That is precisely the "persisted yard stop" that ADR-112 §6 rejects. It ships today.

### A second inconsistency, already shipped

The VRP auto-route path runs the solver with `returnDepot=true`, so an auto-routed trip's `distance_m` **already contains out-and-back deadhead**. A manually-sequenced trip's does not. Two trips in the same scenario can therefore sit on two different km bases, with nothing in the UI distinguishing them. [[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]] §3 states the intent plainly — "Out-and-back from the origin includes deadhead, which is what the operator wants reflected in cost" — but only the auto path honours it. This ADR generalises ADR-096 §3 to every trip and makes the basis explicit rather than implicit.

### The rate-basis finding (load-bearing — do not skip)

ADR-112 §6.1 argues deadhead needs no explicit model because "CPK rates carry it": per-vehicle CPK is spend ÷ km, the odometer counts every km empty or loaded, "a vehicle running more empty km has a higher rate."

The conclusion is right. The stated reason is imprecise in a way that changes what may be built on top of it.

Traced through the implementation: `compute_event_cpk` divides windowed spend by `get_completed_distance_for_vehicle_in_window`, which is `Σ WorkOrder.total_distance_actual_km` over COMPLETED work orders. That column is `odometer_end − odometer_start`, and `odometer_end` is a **free operator input at WO close** (`work_order_service.py:508`) — validated only against the global monotonicity check, never pinned to the last customer stop. The identical construction backs `kmpl` in the fuel bucket.

So the denominator does **not** reliably count "every km, empty or loaded." It counts whatever the driver's odometer read when they decided the trip was over — which is at the yard on some trips and at the last drop on others, and that discretion is deliberate (it is the same reason [[Yard]] is never a [[Work Order Stop]] under §6). What the denominator reliably *is*, is the **billable-kilometre base**.

That makes CPK a **cost-recovery rate**: all spend, including empty running, divided by the kilometres actually billed. Empty running is recovered on the km that are sold. The absorption ADR-112 §6.1 relies on is real and works — it just works by division, not by counting.

The consequence for this ADR is unchanged in direction and now precisely sized: **multiplying a recovery rate by a deadhead-inclusive distance recovers part of the empty running twice.** How much depends on how that vehicle's trips are habitually closed, which the system does not currently measure. [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] names this rate `cpk_recovery`, leaves it unchanged, and adds the ledger-based `cpk_true` that this ADR's LSP view should eventually multiply instead.

Splitting by cost basis. **Corrected 2026-07-30** — an earlier revision of this table claimed
"fuel, maintenance, tire, driver-per-km" all double-count. Three of those four do not. Only a rate
*derived* as spend ÷ WO-km double-counts; a **configured** or **contractual** per-km rate is
already a true unit rate and is correct on a deadhead-inclusive distance. Audited against
`trip_cost_service`:

| Component | Rate source | Effect of adding yard legs |
|---|---|---|
| `fixed_cost_share` | duration | **Corrects an existing under-count.** [[Work Order]] states the ADR-019 salary/fixed duration base "includes return-to-base time after the last drop"; the console's ORS duration stops at the last drop. |
| driver salary share | duration | Same — corrects an under-count. |
| fuel | **configured** `vehicle.fuel_kmpl ?? vehicle_type.default_fuel_kmpl` (`_compute_fuel_cost`) | **Correct as-is.** A configured km/L is a true efficiency rate. The *derived* `get_observed_kmpl_for_vehicle` is analytics-only and no cost path reads it (ADR-044 / [[ADR-109 — Unify Fuel Efficiency Metric on km per Litre]]). |
| maintenance | **derived** `cost_cache.get_maintenance_cpk` = Σ spend ÷ Σ WO-km | **Double-counts.** Switches to `cpk_true` in v2. |
| tire amortization | **lifecycle** `Σ(current_cycle_cost / current_cycle_max_mileage)` (ADR-058) | **Correct as-is** — a per-km rate over a tire's rated mileage, not spend ÷ WO-km. |
| tire_repair add-on | **derived** `cost_cache.get_tire_repair_cpk` = Σ spend ÷ Σ WO-km (ADR-099 §2) | **Double-counts.** Switches to `cpk_true` in v2. |
| driver per-km | **contractual** `DriverRate.per_km` rate-book | **Correct as-is.** A driver paid per km is owed it for empty km too. |
| subcontract per-km | **contractual** `params.rate_per_km` | **Correct as-is** — same reasoning. |
| incidentals | operator-entered | Unaffected — tolls and port fees belong to the customer job. |

**So the v1 overlap is confined to maintenance CPK and the tire_repair add-on**, and it is smaller
still than that implies: maintenance CPK is credibility-blended `Z·raw + (1 − Z)·prior` with
`Z = n/(n+K)` (ADR-099 §1a), so a cold-start vehicle (`n = 0 ⇒ Z = 0`) prices maintenance at the
**configured** VehicleType prior and double-counts *nothing*. The error therefore scales with how
much real maintenance-event history a vehicle has, and is zero on a fleet with no maintenance
`variable_usage` events.

This does not change the v1 decision — the upper-bound label is still correct, and erring
conservative in a pricing sandbox is still the right direction. It does mean **v2's payoff is
narrower and more fleet-dependent than first written**, which is an argument for running the
`return_leg_km` diagnostic and checking maintenance-event density before scheduling ADR-126 Phase 1.

> **Amended 2026-07-30 — the "no maintenance history" case was a seed defect, now fixed.** The
> observation above (that a cold-start fleet double-counts nothing) was measured on seeded data
> where `_seed_vehicle_maintenance_events` emitted `cost_classification=ONE_OFF`. Only
> `variable_usage` feeds the CPK buckets, so seeded maintenance spend was excluded from the
> maintenance bucket entirely and **every** seeded vehicle sat at `n = 0 ⇒ Z = 0` — pricing
> maintenance from the VehicleType prior and exercising neither the ADR-099 credibility blend nor
> the derived-rate overlap this ADR's v2 exists to correct. [[ADR-014 — Cost Classification]] is
> explicit that repair-type spend is `variable_usage`, and the real MA close path always emitted it
> correctly (`maintenance_order_service.COST_EMISSION`: PM → `pm`, BREAKDOWN → `repair`, both
> `VARIABLE_USAGE`; `ONE_OFF` reserved for ACCIDENT). The seed was the sole outlier; fixed on
> `saas-dev` in `80e1683`.
>
> **Consequence for scheduling:** after a wipe + reseed, both halves of the v1 overlap are live —
> maintenance CPK becomes genuinely derived (`Z > 0`) and `tire_repair` already was, via the seed's
> MA REPAIR actions. So v2's payoff is now measurable on a seeded fleet, and the "check against a
> real tenant first" caveat above no longer blocks: dev data can exercise it. The `return_leg_km`
> distribution still has to come from somewhere real to size the deadhead half.

## Decision

**The Pricing Console computes and displays two cost views for every trip: the *customer lane* (A→B→C, unchanged from today) and the *LSP round trip* (yard→A→B→C→yard). The LSP view is the break-even that price and margin are measured against. Yard legs are attributes of a trip, never stops, and never survive commit.**

### 1. Yard legs are trip attributes

A trip gains three fields. No new location kind, no synthetic stop:

```
trip.origin_yard_id   : int | null      -- yard the vehicle departs from
trip.return_policy    : 'none' | 'origin' | 'yard'
trip.return_yard_id   : int | null      -- required iff return_policy == 'yard'
```

`return_policy: 'origin'` means back to `origin_yard_id`. `'yard'` supports open-jaw (start Bangna, finish Lat Krabang) and mixed-yard fleets. `'none'` with an `origin_yard_id` set gives a one-way LSP view — outbound deadhead only, which is the honest shape when the truck is expected to pick up a backhaul.

Per-trip, not per-scenario: a scenario may mix vehicles homed at different yards, and ADR-119 V2 already reframes the solver contract around per-vehicle start/end for exactly that reason.

`origin_yard_id: null` ⇒ no LSP view for that trip; it reports the customer view only, and the scenario totals say so. This is the default for every existing saved draft — **nothing recomputes retroactively**.

### 2. Additive routing — the customer number does not move

The existing customer-lane routing call is unchanged: same stops, same provider, same `{polyline, distance_m, duration_s}`. Deadhead is priced with up to two additional two-point routing calls (`yard→first stop`, `last stop→yard`), each returning its own distance, duration and polyline.

Rejected: one full-route call split by ORS `segments[]` / OSRM `legs[]`. It is one fewer call, but it makes the customer distance a derived subtraction that can drift from the number saved in existing drafts, and the two providers expose leg geometry differently (ORS gives `way_points` offsets, OSRM gives none without `steps=true`), which would leave the map unable to draw the deadhead distinctly on one of them. Separate calls cost ≤2 small requests per trip, only when a yard is configured, and buy exact per-leg geometry on both providers plus a provable zero-regression guarantee on the customer figure.

Route shape becomes additive — top level keeps today's meaning:

```
trip.route = {
  polyline, distance_m, duration_s,          -- CUSTOMER LANE (unchanged semantics)
  deadhead: {                                 -- null when no origin_yard_id
    out:  { polyline, distance_m, duration_s } | null,
    back: { polyline, distance_m, duration_s } | null,
    origin_yard_id, return_yard_id,
  } | null,
}
```

Old drafts deserialise with `deadhead: null` and behave exactly as before.

### 3. Gross-up basis, with the overlap declared not hidden

The LSP stack is the **same cost formula run over the full route**: `distance = customer + deadhead`, `duration = customer + deadhead`, `stop_count` unchanged (a yard is not a stop, so per-stop and per-trip driver terms do not inflate).

```
cost_stack_customer = stack(km_cust,          s_cust,          stop_count)
cost_stack_lsp      = stack(km_cust + km_dh,  s_cust + s_dh,   stop_count)
deadhead_delta      = cost_stack_lsp − cost_stack_customer     -- component-wise
```

Deriving the deadhead part as a component-wise difference of two runs of one formula — rather than as a separate formula — guarantees the two views can never disagree about what they share.

The rate-basis overlap from §Context is **accepted and documented in v1, not corrected**. Multiplying `cpk_recovery` by a deadhead-inclusive distance overstates the km-based components. Two reasons that is the right call for v1:

1. It errs conservative. A pricing sandbox that overstates cost loses a marginal deal; one that understates it wins a loss-making deal.
2. The alternative — leaving km-based components on the customer distance while extending only duration — produces a screen where adding 80 km of deadhead does not move the fuel line. Operators would read that as a bug, correctly conclude the tool is untrustworthy, and stop using the number.

**v2 resolves it by switching basis, not by changing the customer rate.** [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] publishes `cpk_true` — the same spend over ledger kilometres — alongside the unchanged `cpk_recovery`. The LSP view's km-based components then multiply `cpk_true`, which is the rate a deadhead-inclusive distance is entitled to, and the overlap disappears without any costing surface moving. ADR-126 Phase 1 is the dependency; it is gated on odometer-ledger integrity work ([[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]] and ADR-126 Phase 0).

**The UI must state the basis, and the statement is conditional.** Where a trip's vehicle has no `cpk_true` — sparse ledger, sub-contract, pre-migration window — the deadhead line carries the upper-bound note: empty-running cost is already partly reflected in the per-km rate. Where `cpk_true` resolves, the figure is not an upper bound and must not be labelled as one. Silent approximation is what this ADR exists to end; so is a disclaimer that outlives the thing it disclaims.

**The label reads off `cost_basis`, not `distance_source`.** These are two different facts and overloading one for the other is a bug waiting to happen. ADR-126's `distance_source ∈ {ledger, wo_sum, none}` says where the *rate's denominator distance* came from. This label needs which *rate* the LSP stack multiplied — `cost_basis ∈ {cpk_recovery, cpk_true}`. The compute response carries both, per trip.

**Implementation note — leave a basis seam in v1.** `trip_cost_service.estimate_trip_cost*` resolves rates internally via `cost_cache`. v1 must thread an optional basis parameter through that call even though it only ever passes `cpk_recovery`, so that v2 is a parameter change rather than a refactor of the pricing path.

### 4. Burden splits by basis, per method

[[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] resolves a method per vehicle type. Each view is burdened on its own basis:

| Method | Customer view | LSP view | Deadhead carries overhead? |
|---|---|---|---|
| `computed`, `percent_of_direct` | `rate × direct_cust` | `rate × direct_lsp` | Yes, proportionally |
| `flat_per_km` | `rate × km_cust` | `rate × (km_cust + km_dh)` | Yes, proportionally |
| `flat_per_trip` | `rate` | `rate` | **No** — identical by construction |
| `full_fixed_recovery` | live rate × its own base | same rate, LSP base | Follows the base |

The asymmetry under `flat_per_trip` is correct, not a defect: a declared per-trip overhead is per *trip*, and a return leg does not create a second trip. It must be visible in the UI rather than silently producing a zero deadhead-overhead row that looks like a computation failure.

### 5. The LSP view is the break-even

`MoneyInstrument`'s ladder anchors on the LSP burdened total:

```
฿ 12,400   ราคาเสนอ
─────────────────────────────────
จุดคุ้มทุน (มุมมองเรา)      ฿ 9,850
  └ ช่วงลูกค้า              ฿ 8,100
  └ เที่ยวเปล่า/เข้าลาน      ฿ 1,750
กำไรขั้นต้น                ฿ 2,550 · 20.6%
```

Margin, markup, the target-margin helper and `SimulatorSheet`'s price band all measure against the LSP total. `CompareSheet` ranks scenarios on it. The customer-lane figure remains fully rendered as the sub-line — it is what the quotation is *about*, and it is what a rate card quotes — but it stops being called the break-even.

Trips with no yard configured contribute their customer stack to both totals, and the scenario reports how many trips lack an LSP view. A scenario must never present a total that silently mixes bases without saying so.

Permission gating is unchanged: both views sit behind `canSeeCost()`; margin rows behind `canSeeMargin()`.

### 6. Defaults are proposed, never auto-applied

The backend honours only what is in the trip dict. It never infers a yard, because inferring one would change the break-even of every existing saved draft the moment it is opened.

The frontend proposes a default when a trip's vehicle is chosen, and the operator confirms or overrides:

1. `vehicle_ref.mode == 'specific'` → that `Vehicle.yard_id` (its home yard);
2. otherwise the tenant's primary yard;
3. otherwise none.

Workspace-level defaults for newly-created trips join the existing planner settings registry under the `yards_return` group, `surface: 'pricing'`, alongside the `solver.return_depot` entry already declared there:

```
pricing.origin.default_mode   home_yard | primary | manual | none      (default: home_yard)
pricing.return_policy         origin | none                            (default: origin)
```

A yard with null coordinates cannot anchor a leg. Guarded with dual-locale codes per [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]]; inactive yards are rejected for new configuration but tolerated on load so historical drafts still resolve.

### 7. Yard legs never survive commit — hard contract

Commit maps trip stops 1:1 to `OrderLocation` rows and then to `WorkOrderStop` rows. Under this ADR:

- `origin_yard_id` / `return_yard_id` are **trip attributes and are dropped at commit.** They produce no `OrderLocation`, no `OrderLine`, no `WorkOrderStop`.
- The existing `type: 'yard_origin'` → `stop_type='pickup'` mapping is **removed**. Legacy `yard_origin` locations in saved drafts are filtered out of the commit payload rather than promoted to customer stops.
- The yard-pick tool writes `trip.origin_yard_id` instead of creating a location. `yard_origin` is deprecated as a `PricingLocation.type`, retained read-only for old drafts.

This is not a preference. ADR-112 §6 rejected persisted yard stops on argued grounds (`WorkOrderStop.order_location_id` stays NOT NULL; every stop consumer would need a non-revenue branch; the legacy system's yard-stop model is the named cautionary precedent). Nothing here reopens that. The deadhead lives in the sandbox and dies at the commit boundary — which is exactly the "never persisted, never stops" read model ADR-112 §6.3 nominated as the escape hatch.

The committed `WorkOrder` still records `origin_yard_id` where ADR-119 V2 already puts it — as passive attribution, consumed by no cost logic.

## Data model

**No schema change.** Everything lands in `m_pricing_scenario_draft.scenario_json`, which is opaque to the database.

`_build_draft_payload` whitelist-rebuilds the payload, so the three new trip keys and the extended `route.deadhead` object must be added there explicitly or they are silently dropped on save. This is the single highest-risk line in the implementation.

Compute response gains, per trip:

```
{
  trip_id,
  cost_stack,             -- customer lane; UNCHANGED shape and meaning
  cost_stack_lsp,         -- null when no yard configured
  deadhead: {
    distance_m, duration_s,
    out_distance_m, back_distance_m,
    cost_delta: { ...same keys as cost_stack... },
    overhead_delta,
  } | null,
  burden_method, burden_source, overhead_share, overhead_share_lsp,
}
```

and, per scenario:

```
scenario_totals {
  direct_cost_total,              -- customer basis, unchanged
  direct_cost_total_lsp,
  applied_overhead_share,         -- unchanged
  applied_overhead_share_lsp,
  burdened_cost_total,            -- unchanged
  burdened_cost_total_lsp,        -- the break-even the UI anchors on
  deadhead_distance_km,
  trips_without_yard: int,        -- basis-mixing disclosure
  ...existing fields
}
```

Every existing field keeps its current name and meaning. The FE reads the `_lsp` variants and falls back to the base fields when they are null.

CO₂ follows the same rule: `co2_kg` stays customer-basis, `co2_kg_lsp` is the real emission. [[Report — Carbon Footprint]] already holds that an empty leg's emissions count with `weight_ton_km = 0`.

## What this does NOT do

- **No change to how a delivered Work Order costs out.** `wo_cost_service`, `ActualCost`, CPK, and every report are untouched. This is a sandbox-only read model.
- **No change to CPK or kmpl denominators.** `cpk_recovery` keeps its billable-kilometre base — [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] adds `cpk_true` beside it rather than moving anything. In v1 this ADR multiplies `cpk_recovery` and labels the result an upper bound; in v2 it multiplies `cpk_true` where one resolves and drops the label for those trips.
- **No persisted yard stops, ever.** See §7.
- **No backhaul modelling.** A sold return leg remains its own Order per ADR-112 §7. This ADR prices an *empty* return; a revenue return is a different trip.
- **No per-yard P&L.** ADR-119 V2 explicitly rejects yard revenue attribution; nothing here creates it.
- **No effect on the VRP solver contract.** The auto-route path continues to solve with `returnDepot`; on accept, geometry is re-derived through the console's routing per ADR-096 §6, which now yields both views. This *removes* the manual-vs-auto basis inconsistency rather than adding to it.
- **No effect on Rate Cards or Spot Quote.** ADR-085's siblings quote a lane on one distance axis. Whether a rate card should carry a round-trip basis is a real question and a separate ADR.

## Amendments to existing ADRs

**[[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]]** — the V1 non-goal "No effect on cost, billing, or WO stop generation" and the note "Pricing Console — this is a fill-helper, not a binding" are narrowed. A Yard may now anchor a *pricing sandbox* deadhead leg and thereby affect a *quoted* number. The non-goal stands in full for billing, `wo_cost_service`, reports, and WO stop generation.

**[[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]]** — §6.3's escape hatch ("a report-side round-trip lane-profitability read model — lane revenue vs lane km including returns — never persisted, never stops") is hereby exercised, in the pricing sandbox rather than in a report. §6's rejection of persisted yard stops is reaffirmed and tightened: this ADR additionally removes the pre-existing `yard_origin → pickup` commit leak that violated it. §6.1's conclusion stands; its stated reasoning is corrected per §Context above and restated in [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] §Amendments. §6's rejection of a persisted yard stop gains a second, independent argument: the WO close point is operator discretion by design, and the km it captures are a signal about how the fleet runs, not a value to be pinned by the schema.

**[[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]]** — §3's "out-and-back from the origin includes deadhead, which is what the operator wants reflected in cost" is generalised from the auto-route path to every trip, and the basis becomes explicit in the response rather than implicit in a single blended `distance_m`.

## Consequences

**Good**

- The headline margin becomes the one an LSP can act on.
- The manual-vs-auto km-basis inconsistency disappears.
- A real defect — yard stops leaking into customer Orders — is closed.
- The duration base finally matches what [[Work Order]] says it should be.
- Operators get a named number for empty running, which is the input a sales conversation about backhauls actually needs.

**Costs and risks**

- **Every existing scenario's margin drops once a yard is set.** Expected and intended, but it will read as a regression to anyone not told. Needs a release note in Thai and a first-open explainer.
- ≤2 extra routing calls per trip when a yard is configured. Cheap on self-hosted OSRM/ORS; worth watching on a metered ORS key.
- The known km overlap means the LSP figure is an upper bound **wherever it is computed on `cpk_recovery`**. It must be labelled as such every time it is shown in that state, and the label must disappear once ADR-126 supplies a `cpk_true` for that vehicle — a stale disclaimer teaches operators to discount a number that is already correct.
- `_build_draft_payload`'s whitelist is a silent-data-loss trap for the new keys.
- Six FE surfaces read cost and all must move together, or the console will show two different break-evens on two panels: `MoneyInstrument`, `TripCostTab`, `CostDetailSheet`, `CompareSheet`, `SimulatorSheet`, `ScenarioScoreboard`.

## Open questions

1. Should `ScenarioScoreboard`'s ระยะรวม show `customer / LSP` as a pair, or the LSP total with the customer figure on hover? Leaning pair — a single number here is what caused the problem in the first place.
2. ~~When the CPK/kmpl denominator correction is eventually made, the LSP figure moves down. Does that warrant versioning the basis inside `scenario_json` so old drafts stay reproducible?~~ **Answered** in [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] §Open questions 3: no — a draft is a sandbox artefact, not an audit record, and `_build_draft_payload` re-derives on save anyway. The compute response instead carries `cost_basis` (and `distance_source`) so a moved number is explicable — see Open Question 4 for why those are two fields, not one.
3. Rate Cards quote a lane, and a lane's economics depend on the yard it is served from. Out of scope here, but the two-view idea does not obviously stop at the console.
4. **How does the v2 delta compose, once two rates are in play? Unresolved — blocks ADR-125 v2, not v1.**

   §3's guarantee — "the two views can never disagree about what they share" — holds only because v1 runs **one** formula at **one** rate over two distances. In v2 that premise breaks: if the LSP stack runs on `cpk_true` while the customer stack stays on `cpk_recovery`, then `lsp − customer` mixes a *rate* change with a *distance* change, and part of the reported "deadhead" is really the rate delta on the **shared customer kilometres**.

   The composition must therefore invert: compute the delta **directly** on deadhead km, and define `lsp = customer + delta`. v1's `lsp − customer` and v2's direct delta must return the identical shape so the swap is one function, which is what the basis seam in §3 exists for.

   That still leaves the economics unsettled, and it is the actual open question: `cpk_recovery` on the customer km **already absorbs the fleet's average empty running**. Adding this trip's *actual* deadhead at `cpk_true` on top of it counts some empty running twice again — a smaller error than v1's, in the same direction. Three candidate resolutions, none obviously right:

   - **`lsp = cpk_true × (km_cust + km_dh)`** — the true round-trip cost, internally consistent, but the customer sub-line then sits on a different basis than the LSP total it is nested under, and the two stop being related by addition at all.
   - **`lsp = customer@cpk_recovery + delta@cpk_true`** — keeps the customer line exactly as a rate card quotes it, at the cost of the residual double-count above.
   - **Deadhead priced at `cpk_true − (absorbed deadhead already in cpk_recovery)`** — theoretically the clean answer, but it requires estimating the average empty-running fraction baked into `cpk_recovery`, which is precisely what the `return_leg_km` diagnostic in ADR-126 measures. Possibly the reason to build that diagnostic before v2 rather than after.

   Decide before ADR-126 Phase 1 lands. v1 is unaffected: one rate, one formula, subtraction is sound.
