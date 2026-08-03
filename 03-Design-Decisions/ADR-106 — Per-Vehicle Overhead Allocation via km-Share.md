# ADR-106 — Per-Vehicle Overhead Allocation via km-Share (Report-Side)

#decision #module/cost-ledger #status/active

## Status

Accepted (2026-06-21)

Amends [[ADR-013 — Driver as Cost Entity, Not Employee]] and [[ADR-005 — Finance vs Operations Cost Views]]. Extends the report-side burden pattern of [[ADR-069 — Reports Module]] / [[Report — WO Burdened P&L]].

## Context

[[Monthly Operational Cost]] (per [[ADR-013]] / [[ADR-005]]) keeps overhead — office salary, rent, utilities, fleet-wide subscriptions — **deliberately unallocated** to per-trip economics. The doctrine: overhead has *"no honest allocation key to per-trip economics,"* so it is never persisted onto `work_order.cost`. The only existing way to view overhead "applied" is the **global** burden multiplier in [[Report — WO Burdened P&L]]:

```
burden_uplift = total_overhead(window) / total_direct_cost(window)
```

— one flat percentage, applied identically to every WO, **report-side only, never persisted**.

Operators asked for a sharper question the global multiplier can't answer: **"which vehicles (and vehicle types) carry the most overhead?"** A single flat % can't distinguish a truck that ran 5,000 km from one that ran 500 km — both get the same uplift. To rank vehicles by overhead burden, the overhead pot must be **distributed** across vehicles by some weight.

This is precisely the allocation the founding ADRs declined. ADR-106 reopens it **for the report surface only**, with eyes open about the tradeoff.

## Decision

**Overhead is allocated to vehicles report-side, weighted by each vehicle's share of actual kilometres driven in the window. The result is a per-vehicle (and per-vehicle-type) burden %. Nothing is persisted — `work_order.cost`, the Cost Ledger, and the per-WO calculator are untouched. This is a read-model only.**

### Why km-share

km is the operational unit overhead most defensibly tracks: a vehicle that moves more freight uses more of the dispatch office, planning, and back-office that the overhead pays for. It also reuses an existing, odometer-anchored, trustworthy number (`work_order.total_distance_actual_km`, [[ADR-079 — Odometer Reading Ledger]]) rather than inventing a new key.

Other keys were considered and rejected for v1: **equal-per-vehicle** (penalises idle/cheap trucks, ignores activity), **active-hours** (no reliable per-vehicle hours source today), **trip-count** (a 5 km milk-run counts equal to a 500 km line-haul). km-share is the best activity proxy with data already on hand.

### Formula

For a window `[start, end]` and the overhead total `O = compute_overhead(start, end)` (the existing [[Monthly Operational Cost]] sum — overhead `CostRule` fixed_time + one_off `CostEvent`, `entity_type ∈ {user, facility}`, ADR-003 day-prorated):

```
km_v        = Σ wo.total_distance_actual_km   over COMPLETED WOs attributed to vehicle v in window
ΣKM         = Σ km_v   over all own-fleet vehicles in window
overhead_v  = O × km_v / ΣKM
direct_v    = Σ wo.cost   over the same COMPLETED WOs
burden_pct_v = overhead_v / direct_v          (null when direct_v = 0)
```

Vehicle-type roll-up: sum `km_v`, `overhead_v`, `direct_v` over the type's vehicles, then `burden_pct_type = overhead_type / direct_type`.

**Conservation:** `Σ overhead_v = O` (the whole pot is distributed, no more, no less — modulo excluded WOs, see below). This is the property a flat global multiplier lacks and is the whole point of the feature.

### WO attribution rules (the three v1 decisions)

1. **Multi-vehicle WO (tractor + trailer).** A WO carries one `total_distance_actual_km` but may have several `WorkOrderVehicle` rows. The km is attributed to the **tractor / `binding`** row only (the powered, odometer-bearing unit) so distance is never double-counted across trailer rows.
2. **Own fleet only.** Overhead is own-operations cost. Subcontractor / external WOs (no own-fleet `vehicle_id`) are **excluded** from both the km pool and the burden table. Their economics are a subcontractor bill, not office overhead.
3. **Missing distance.** WOs with `total_distance_actual_km` NULL or 0 (never odometer-completed) are **excluded from the km pool**. The response reports the excluded-WO count so the operator knows the denominator is partial rather than silently understated.

Only `COMPLETED` WOs with `driving_started_at` in the window count — same gate as `compute_direct_cost`. (Typed vehicle-less PLANNED slots from [[ADR-090 — Typed Tractor Slot]] never reach this path: a real `vehicle_id` is bound before completion.)

### Edge cases

- **ΣKM = 0** (no odometer-completed own-fleet WOs in window): no allocation possible → endpoint returns an empty allocation with an explanatory `error`, mirroring the `compute_snapshot` zero-direct guard. No division by zero.
- **direct_v = 0 but km_v > 0**: vehicle receives `overhead_v` but `burden_pct_v = null` (can't express as a ratio). Surfaced as `null` %, the baht figure still shows.

### Surface

- BE: `GET /api/operation_cost/burden_by_vehicle?window={closed_month|trailing_3mo}` — returns per-vehicle rows + per-type roll-up + the shared `overhead_snapshot` header (pot, window, ΣKM, excluded count). Gated `OPERATION_COST.view` + `SENSITIVE_COST` (raw decimals), consistent with the snapshot/trend endpoints.
- FE: a per-vehicle / per-type burden table on the `/operation_cost/list` page, alongside the existing recurring / amortized / one-off view.

Separately (same page, unrelated to allocation), the existing monthly **trend** table gains two columns — per-month `direct_cost` and `uplift %` (the *global* burden ratio sliced by month) — so the flat multiplier is visible over time next to the per-vehicle split.

## Consequences

- **Good:** Answers "which vehicles carry the most overhead?" — impossible under the flat global multiplier. Whole pot is conserved across vehicles.
- **Good:** Reuses trustworthy odometer km ([[ADR-079]]) and the existing overhead sum — no new persisted state, no new write path.
- **Good:** Discipline preserved — nothing touches `work_order.cost`, the Cost Ledger, or the per-WO calculator. Per-WO cost protection ([[ADR-013]]) is intact because this is a downstream read-model, not a feedback into the calculator.
- **Tradeoff — this is an *opinion*, not a truth.** ADR-013/005 are explicit that no allocation key is fully honest. km-share is a defensible **proxy**, not a recovered fact. The number must be read as "overhead *as if* distributed by distance," never as "the overhead this vehicle truly caused." FE labelling and docs must say so.
- **Tradeoff:** A vehicle that idles all month (km_v = 0) shows **zero** overhead burden under km-share, which can read as "free." That is the chosen key's behaviour, not a bug — idle cost is a separate utilization metric per [[ADR-005]]'s gap-is-information principle.
- **Tradeoff:** Excluded WOs (subcontractor, missing-odometer) mean `Σ overhead_v` can be **less** than `O`. Reported via the excluded count; the operator decides whether the coverage is good enough for the window.
- **Tradeoff:** Two burden numbers now coexist — the global flat uplift (Pricing Console, WO Burdened P&L) and this km-share per-vehicle split. They answer different questions and will not match per-vehicle. Documented here to pre-empt "why don't these tie out."

## Related

- [[ADR-013 — Driver as Cost Entity, Not Employee]] — amended; per-WO protection preserved, report-side allocation newly permitted
- [[ADR-005 — Finance vs Operations Cost Views]] — amended; adds a third, explicitly-proxied allocation lens
- [[ADR-069 — Reports Module]] — the report-side burden pattern this extends
- [[Report — WO Burdened P&L]] — the global-multiplier sibling
- [[ADR-079 — Odometer Reading Ledger]] — source of `total_distance_actual_km`
- [[ADR-090 — Typed Tractor Slot]] — why vehicle-less slots never reach this path
- [[ADR-003 — Month-by-Month Proration]] — overhead proration method
- [[Monthly Operational Cost]] — the overhead pot being allocated
- [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] — a *declared* per-type rate; distinct from this *derived* per-type km-share, which stays a labelled secondary lens
