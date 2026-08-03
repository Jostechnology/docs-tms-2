# ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair

#decision #module/cost-ledger #module/vehicle-maintenance #status/active

## Status

Accepted. **Amends [[ADR-016 — Cost Per Km Buckets]]** (CPK is computed on read, not persisted; the manual `refresh` endpoint and the `t_cost_per_km` snapshot table are removed) **and [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]]** (trip-level tire cost is now per-mounted-tire amortization **plus** a `tire_repair` per-km add-on, reversing ADR-058's "tire CostEvents do not feed trip cost" tradeoff for repair events only).

Neither ADR is voided. ADR-016's per-bucket model, lookback windows, classification filter, and cold-start fallback all stand. ADR-058's per-mounted-tire amortization, mileage accrual, retread-resets-cycle, and the `current_cycle_*` fields all stand unchanged. This ADR changes only **where the numbers are stored** (nowhere — computed on read) and **what the tire rate sums** (amortization + repair).

## Context

Two defects surfaced while verifying [[Cost Ledger]] against the ADRs after the [[ADR-097 — Full-to-Full Fuel Interval for ActualCost|fuel rework]]:

### 1. The persisted CPK snapshot contradicts ADR-016/ADR-002

ADR-016 §Reporting and §Consequences explicitly specify *"compute on read, cache when needed"* per [[ADR-002 — Compute on Read, Cache When Needed]], smoothed by the [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL|5-minute read-through cache]]. The v2 build instead grew a **persisted `t_cost_per_km` table** populated by a **manual `POST /api/vehicles/<id>/cost_per_km/refresh`** endpoint. Consumers (`wo_cost_service`, `trip_cost_service` via `cost_cache`) read that snapshot row. The snapshot is only as fresh as the last manual refresh — a vehicle never refreshed silently falls back to the VehicleType default, and a vehicle refreshed months ago prices new work on stale history. The endpoint name ("refresh") implies it is a display action, but it actually writes the numbers that drive WO cost and planning estimates. This is a cache masquerading as a source of truth, and it deviates from the ADR.

### 2. Tire repair spend is orphaned

Post-[[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual|ADR-058]], the only tire cost a WO sees is smooth amortization of each *mounted* tire's purchase/retread cost over its rated mileage (`current_cycle_cost ÷ current_cycle_max_mileage × distance`). The `tire` CPK bucket — which used to absorb tire CostEvents — was retired. But tire **repair** events (a puncture patch, a valve, a balance) are emitted as `tire_repair` CostEvents ([[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations|MO close]], `entity_type=VEHICLE`) and now flow into **nothing**: they sit in the ledger, get rolled into the dead tire CPK bucket on `refresh`, and are read by no cost calculation. Real tire economics = wear (amortization) **+** in-service repairs; the system was capturing only the first.

## Decision

### 1. Cost Per Km is computed on read — no persisted snapshot

The `t_cost_per_km` table, the `cost_per_km_repository.upsert` path, the `refresh_vehicle_cost_per_km` service function, and the `POST /api/vehicles/<id>/cost_per_km/refresh` route are **removed**. CPK is computed from CostEvents at read time and cached for 5 minutes per [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]].

`cost_cache` becomes the single compute-and-cache point. Its CPK loaders change from *"read the snapshot row"* to *"compute from events"*; the TTL and `bust_cpk` invalidation are unchanged. Invalidation moves from `refresh` time to **CostEvent-emit time**: emitting a `variable_usage` vehicle cost event busts that vehicle's CPK cache.

**The cache key gains the window anchor.** The persisted snapshot was date-blind (one "current" row), but a computed rate is a function of its window — maintenance over `[as_of − 180d, as_of]`. The two consumers call with **different** anchors: planning at *today*, WO close / ActualCost at *`wo.date`*. The current key `cpk:bucket:{vehicle_id}:{bucket}` carries no date, so the two contexts would collide and serve each other a wrong-window rate for the TTL. The key therefore becomes `cpk:bucket:{vehicle_id}:{bucket}:{as_of}` — exactly the pattern the tire-amortization loader already uses (`tire_amort:{vehicle_id}:{date}`). `bust_cpk` widens to the matching prefix.

Because the swap happens behind the cache key, the dict shape handed to callers is identical to the snapshot world — so consumers that already route through `cost_cache` need no change. `trip_cost_service` already reads maintenance via `cost_cache.get_all_cpk_for_vehicle` and is unaffected (aside from passing `as_of`). `wo_cost_service` currently reads `cost_per_km_repository.get_by_vehicle_and_bucket` **directly**, bypassing the cache and ignoring `wo.date`; it is repointed to the cache and now anchors on `wo.date`. (This is a single-code-path / caching change, **not** a consistency fix — once the rate is date-windowed, planning at *today* and WO close at *`wo.date`* are *supposed* to differ when the dates differ.)

The base compute is unchanged from ADR-016 — it was already the formula `refresh` ran; it simply runs on read now instead of on a manual button:

```
raw_maintenance_cpk(vehicle, as_of) = Σ maintenance variable_usage events in 180d window
                                      ÷ Σ completed km in same window
```

> **Clarification — 2026-07-29.** This ADR never defined "**Σ completed km**". In implementation it is `work_order_repository.get_completed_distance_for_vehicle_in_window` = `Σ WorkOrder.total_distance_actual_km` over COMPLETED / CLOSED_PARTIAL work orders, i.e. `odometer_end − odometer_start` per WO. `odometer_end` is a **free operator input at WO close** (`work_order_service.py:508`) — nothing pins it to the last customer stop, and how much empty running sits inside it varies per trip with where the driver decided the trip ended. It is therefore the **billable-kilometre base**, and the rate it produces is a **cost-recovery rate**: all spend, including empty running, divided by the kilometres actually billed. That is how [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] §6 absorbs deadhead without modelling it. The convention works; the term was simply never written down.
>
> [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] names this denominator **`cpk_recovery`** and leaves it **unchanged**, adding a second read-only rate (`cpk_true`, ledger-based) beside it for efficiency and deadhead questions. An earlier draft of ADR-126 proposed *replacing* this denominator with ledger distance; that was rejected — it would have broken the absorption identity `cpk_recovery × Σ WO_km = total spend` and stranded the cost of non-WO running. Credibility/`K`, the buckets, the windows, the zero-km guard and the cold-start subsumption are unaffected by either rate.

### 1a. Low-confidence maintenance rates shrink to the type prior (credibility)

A raw rate of 0 — or near 0 — almost never means "this vehicle is free to maintain"; it means **too few events landed in the window to trust the estimate**. Rather than a hand-picked "near-zero" cutoff, the raw rate is blended with the VehicleType prior by [credibility-weighting](https://en.wikipedia.org/wiki/B%C3%BChlmann_model) (Bühlmann form):

```
maintenance_cpk = Z · raw_maintenance_cpk + (1 − Z) · vehicle_type.default_maintenance_per_km
Z = n / (n + K)
```

- `n` = event support (count of qualifying maintenance events in the window).
- `K` = credibility constant = **the prior's strength in pseudo-events** ("the type default is worth as much as `K` real events of evidence"). It is **operator-configured**, not estimated from fleet variance. A full Bühlmann estimate of `K` from between-/within-vehicle variance was rejected as over-engineered (§Consequences): for the common small-fleet tenant the variance is unestimable and would fall back to a constant anyway, so we expose that constant directly. Default `K` is a tenant setting; larger `K` = trust the type default more / demand more history before trusting a vehicle's own rate.

> **The `K` setting row carries a full operator explanation.** It is not a bare number field. The settings UI must spell out, in plain language: what credibility weighting is; that `K` means "how many months/events of a vehicle's own maintenance history before its computed rate outweighs the vehicle-type default"; that low `K` (≈1–2) trusts each vehicle's own data quickly (noisier, reacts fast), high `K` (≈8–10) leans on the type default longer (stable, slow); a worked example ("at `K=4`, a vehicle with 4 maintenance events is weighted 50/50 against its type default"); and that it never changes a vehicle with abundant history. Default and sane range shipped with the row.

This **subsumes ADR-032 cold-start**: `n = 0` (no events) gives `Z = 0` → pure type default, the same number the old cold-start branch produced. Few events → `Z` small → prior-dominated, catching the "near 0" case smoothly. Many events → `Z → 1` → the computed rate is trusted, so a genuinely-low rate backed by real history is kept. No separate cold-start code path remains.

**Zero-km guard.** `raw_maintenance_cpk` divides by Σ km, so a vehicle that drove no km in the window (even if it logged events while parked) is undefined. Independent of credibility: **`Σ km = 0 ⇒ maintenance_cpk = vehicle_type.default_maintenance_per_km`** (equivalently force `Z = 0`). The raw rate is only ever evaluated when Σ km > 0.

The tradeoff: the displayed/used maintenance rate is no longer exactly `Σ events ÷ Σ km` — it is shrunk toward the type prior by an amount that shrinks to nothing as event support grows. This is intended: it trades a small bias for much lower variance on thin data, which is the whole point.

### 2. Tire trip cost = mounted-tire amortization + `tire_repair` per-km

ADR-058's amortization term is unchanged. A second term is added:

```
tire_cost(vehicle, on_date, distance) =
      Σ over mounted tires:  (current_cycle_cost ÷ current_cycle_max_mileage) × distance   -- ADR-058, unchanged
    + tire_repair_cpk(vehicle, on_date) × distance                                          -- NEW

tire_repair_cpk(vehicle, as_of) = Σ tire_repair variable_usage events in 365d window
                                 ÷ Σ completed km in same window
```

**Only `tire_repair` events feed the add-on.** `tire_replacement` (a new tire mount — its cost is the next cycle's `current_cycle_cost`) and `tire_retread` (resets the cycle per ADR-058 §retread) are **excluded** because their spend is already captured by the amortization term. Including them would double-count the tire's capital cost. The 365-day window matches ADR-016's original tire-bucket window (repairs are spiky; a long window smooths them); it is tenant-configurable like the other buckets.

`tire_repair_cpk` is **not** credibility-shrunk (§1a) — there is no `default_tire_repair_per_km` prior to shrink toward, and a genuinely repair-free vehicle correctly contributes 0 (amortization already carries the tire's capital cost). It stays the raw `Σ events ÷ Σ km`.

The **amortization** term, by contrast, has a type prior and **floors to `default_tire_per_km`** when a mounted tire computes a near-0 cpk (a degenerate `current_cycle_cost` / `current_cycle_max_mileage` record). This extends ADR-058's existing no-tire-mounted fallback to also cover the present-but-degenerate case, so a bad tire record can't silently zero out tire cost. (Credibility does not apply here — amortization is a lifecycle ratio, not an event-count estimate.)

This applies **everywhere the rate is used** — WO close and planning estimate, the two direct consumers (`wo_cost_service`, `trip_cost_service`) — not just display. The ActualCost cron inherits it transitively: it does **not** read CPK itself but re-invokes `wo_cost_service.compute_wo_cost(wo)` (anchored at `wo.date`) and lifts `variable_cost['tire'|'maintenance']` from that breakdown. WO P&L now reflects in-service tire repairs. The amortization term keeps its hard `ValidationError` on a misconfigured `current_cycle_max_mileage` (ADR-058 §cost formula); the repair add-on has no such requirement (zero repairs in window → zero add-on, no fallback).

When tractor + trailer are both in-house, each asset contributes its own amortization **and** its own `tire_repair_cpk` (events are per-`vehicle_id`), mirroring the existing per-asset structure in `_compute_variable_cost`.

**Structural note — split by computation kind, not by bucket.** `tire_repair_cpk` is a *ledger-events* rate (`Σ events ÷ Σ km`), structurally identical to maintenance — it does **not** belong inside the amortization function. The two computation kinds map to two homes:

| Computation kind | Source | Home | Buckets |
|---|---|---|---|
| `Σ variable_usage events ÷ Σ km` over a window | CostEvents | `cost_ledger_service.compute_event_cpk(...)`, cached in `cost_cache` | maintenance, tire_repair |
| Per-mounted-tire lifecycle amortization | `Tire` / `TirePosition` | `tire_service.get_mounted_tire_amortization(...)`, cached in `cost_cache` | tire (amortization term) |

So maintenance and the tire-repair add-on share **one** generic `compute_event_cpk(vehicle_id, cost_types, window_days, as_of)` returning the raw `Σ events ÷ Σ km` (and the event count `n` for credibility). The *post-processing* differs per caller: maintenance applies credibility weighting toward `default_maintenance_per_km` (§1a); tire_repair uses the raw rate as-is (no prior). The tire amortization term keeps its own function because it reads tire lifecycle rows, not CostEvents, and applies its own `default_tire_per_km` floor (§2). Tire's total simply sums amortization + tire_repair. Uniform rule: **every rate the cost services consume is read through `cost_cache`** (date-anchored, per §1) — whether the cache loads it from the ledger or from tire lifecycle — which also removes the existing asymmetry where `trip_cost_service` caches tire amortization but `wo_cost_service` calls `tire_service` directly.

### 2b. Tire position snapshot is end-of-day (amends ADR-058)

ADR-058's `open_tire_positions(vehicle_id, on_date)` snapshotted "tires on the truck at the **start** of `on_date`" (cutoff = `on_date` 00:00). That produced a surprising gap: a tire mounted *today* does not count toward any cost until *tomorrow* — so a freshly-tired vehicle reads `default_tire_per_km` (the §2 floor) all day despite having real, costed tires on it. This bit the live Cost-Per-Km display, planning, and same-day WO close alike.

`get_open_positions_for_vehicle_on_date` now snapshots at the **end** of `on_date` (cutoff = `on_date` 23:59:59): a tire mounted at any time during `on_date` counts for `on_date`. A `datetime` argument is still used as-is. This is the minimal change that makes "tires currently on the truck" cost immediately, and it keeps display / planning / WO close consistent (they all anchor on a date). Tradeoff: a tire mounted late on a historical WO's date now counts for that WO (rare; the error is small and arguably more correct than excluding it).

### 3. Fuel unchanged

Fuel CPK is unchanged: planning uses resolved LPK × price ([[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog|ADR-044]] / [[ADR-064 — Mass-Aware Per-Leg Fuel CPK|ADR-064]]), actuals use the full-to-full interval ([[ADR-097 — Full-to-Full Fuel Interval for ActualCost|ADR-097]]). Fuel is not a stored CPK bucket and never was, and it keeps its own `vehicle.fuel_lpk ?? vehicle_type.default_fuel_lpk` fallback chain — credibility shrinkage (§1a) does not apply. The observed-LPK analytics endpoint is unaffected.

### 4. The Cost-Per-Km display becomes a read-through view

`GET /api/vehicles/<id>/cost_per_km` now returns **computed** buckets (maintenance, tire = amortization + repair, fuel) rather than reading snapshot rows. The FE Cost-Per-Km tab is unchanged in shape — same cards — but every value is live as of request time (cached 5 min). There is no longer a "refresh" action because there is nothing to refresh; the page is always current.

## Flow

```mermaid
flowchart TD
    R["GET /vehicles/:id/cost_per_km<br/>(display)"] --> C
    W["wo_cost_service<br/>(WO close)"] --> C
    P["trip_cost_service<br/>(planning estimate)"] --> C
    C["cost_cache (5-min TTL)"] -->|miss| K[compute from CostEvents]
    K --> M["maintenance_cpk<br/>Σ maint events / Σ km, 180d"]
    K --> T["tire_cost<br/>Σ mounted amortization<br/>+ tire_repair_cpk × dist"]
    K --> F["fuel: resolved LPK × price<br/>(ADR-044/064)"]
    E["CostEvent emit<br/>(variable_usage, vehicle)"] -->|bust_cpk| C
```

## Consequences

- **Good:** CPK matches ADR-016/ADR-002 as intended — always current, no stale-snapshot or never-refreshed failure mode, no misleading manual button.
- **Good:** Tire cost is now honest: capital wear (amortization) **plus** in-service repairs. Tire repair spend stops being orphaned.
- **Good:** No double-count — `tire_replacement`/`tire_retread` stay in amortization only; `tire_repair` is the sole add-on.
- **Good:** Low-confidence maintenance rates no longer collapse to ~0 on a quiet window — credibility weighting (§1a) leans on the type prior exactly in proportion to how little data exists, with no hand-tuned threshold, and folds ADR-032 cold-start into the same formula.
- **Tradeoff:** The maintenance rate is now a shrinkage estimate, not raw `Σ events ÷ Σ km` — operators reading the Cost-Per-Km card see a prior-adjusted number on thin-data vehicles. The adjustment vanishes as event support grows. The credibility constant `K` is an operator setting (a single pseudo-event count), **not** estimated from fleet variance — a deliberate simplification (the variance estimate is unestimable for small fleets and would collapse to a constant anyway), at the cost of one more setting the operator must understand (mitigated by the explanatory setting row, §1a).
- **Good:** One compute path feeds display, WO close, and planning — no divergence between "what the card shows" and "what the WO is costed at."
- **Good:** Less code and one fewer table; cache invalidation tied to the real signal (a new cost event), not a human remembering to click refresh.
- **Tradeoff:** WO close and planning now run a CostEvent aggregation on cache miss instead of a single-row read. Bounded by the 5-min cache and per-vehicle key; acceptable at fleet scale (the ADR-016 §69 tradeoff, accepted there).
- **Tradeoff:** **Tire cost numbers rise** for vehicles with repair history — WO P&L and planning estimates shift upward versus pre-ADR-099. Historical ActualCost rows are not auto-recomputed (same stance as ADR-097); `recompute` pulls a WO onto the new rate.
- **Tradeoff:** `Σ tire_repair_cpk × distance` across WOs need not equal repair baht paid (it is a smoothed rate, like every CPK), consistent with the per-WO P&L philosophy of [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost|ADR-043]]/ADR-097.
- **Tradeoff:** One destructive migration (`DROP TABLE t_cost_per_km`). The data is reconstructable from CostEvents on read, so no history is lost.

## Schema deltas

```sql
DROP TABLE t_cost_per_km;
```

Plus a new tenant **setting row** for the credibility constant `K` (§1a) — a single positive number with default and explanatory copy, in whatever org/tenant settings table the system already uses (not a new table). `m_vehicle_type.default_maintenance_per_km` retained — it is now the credibility **prior** (§1a), not a cold-start-only value. `default_tire_per_km` retained as VT reference data (ADR-058 §) and the amortization floor (§2).

**Code removed alongside the table** (full blast radius): the `CostPerKm` model (`con_sqlalchemy.py`), `CostPerKmSchema` (`ma_sqlalchemy.py`) and its sensitivity-map entry (`utils.py:134`), `cost_per_km_repository.py`, the `refresh_vehicle_cost_per_km` service fn, the `POST .../cost_per_km/refresh` route + controller fn, and the `refresh` calls in `cli/seed_full_stack.py`, `cli/cost_pipeline.py`, `cli/cost_assertions.py`. The `GET .../cost_per_km` route and its controller/service are **kept** but repointed to the compute path.

## Related

- [[ADR-016 — Cost Per Km Buckets]] — amended: compute-on-read, snapshot/refresh removed
- [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]] — amended: tire rate += `tire_repair` add-on
- [[ADR-002 — Compute on Read, Cache When Needed]] — the pattern this restores
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — cache layer (unchanged)
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]] — subsumed: cold-start is now the `n=0` case of credibility shrinkage (§1a)
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] · [[ADR-064 — Mass-Aware Per-Leg Fuel CPK]] · [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] — fuel (unchanged)
- [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]] — source of `tire_repair` CostEvents
- [[Cost Per Km]] · [[Cost Event]] · [[Tire]] · [[Tire Position]]
