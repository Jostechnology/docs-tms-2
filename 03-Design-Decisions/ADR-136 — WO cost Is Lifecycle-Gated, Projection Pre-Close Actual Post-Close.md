# ADR-136 — WO /cost Is Lifecycle-Gated: Projection Pre-Close, Actual Post-Close

#decision #module/cost-ledger #module/work-order #status/accepted #scope/saas

## Status

**Accepted — built and committed on saas-dev this session (BE + FE).** Refines the read-model of [[ADR-002 — Compute on Read, Cache When Needed]] for `GET /api/work_orders/<id>/cost`: it fixes *that* the engine computes on read, this fixes *which basis* it computes on before the WO is finalized. Leaves the terminal path — [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] and [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] — unchanged. Leaves the separate planning estimate ([[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]] / `trip_cost_service`) unchanged. This ADR supersedes an earlier accrual-based draft of ADR-136 (per-stop "earned-so-far") — see Rejected alternatives.

## Context

### The symptom

For an IN_PROGRESS WorkOrder that has barely moved, `GET /work_orders/<id>/cost` returns numbers that cannot both be true:

```
driver_cost      0        ← "nothing earned yet"
variable_cost    ~1000    ← priced for the full planned trip
fixed_cost_share ~21
```

Driver reads **zero** while fuel/maintenance/tyre read the **whole trip**. On a WO whose stops are all still PLANNED, one component insists the trip hasn't happened and the other bills it in full.

### The root cause — every component picks its own basis, and they disagree

`compute_wo_cost` (`wo_cost_service.py:90`) computes each component independently, and each one silently answers the question *"do I have real execution data yet?"* differently:

| Component | Behaviour mid-trip | Basis it lands on |
|---|---|---|
| variable (fuel/maint/tyre) | `_resolve_wo_distance` returns actual only when `total_distance_actual_km` is set — written **only at close** (`work_order_service.py:520`); until then it falls back to **planned route km** (`wo_cost_service.py:69`) | **planned** |
| fixed | full-day DEDICATED share off the same planned km (`:894`) | **planned** |
| driver — per_trip | atomic 1200, but fires only when a stop is DONE/FAILED (`:1318`) | **actual** |
| driver — salary | duration-weighted, needs `work_ended_at` — null mid-trip → 0 (`_wo_duration_seconds`, `:1506`) | **actual (→ 0)** |
| events | logged CostEvents only | **actual** |

So mid-trip the response is a **mixed-basis chimera**: capacity costs projected off the plan, labour costs waiting for execution that hasn't happened. Neither a clean projection nor a clean actual. That is the whole defect — not any single wrong number, but that the components disagree about which world they live in.

### Why we do NOT fix this by routing /cost through the estimate engine

The obvious idea — "make pre-close `/cost` just *be* the planning estimate" — was traced and rejected. `/cost` (`compute_wo_cost`) and the estimate (`trip_cost_service.estimate_trip_cost` → `_estimate_in_house`, `trip_cost_service.py:497`) are **two structurally different cost models**, not the same computation at two distances:

| # | Component | Estimate (`trip_cost_service`) | `/cost` (`compute_wo_cost`) |
|---|---|---|---|
| 1 | **trailers** | single vehicle only | loops `in_house_assets` — every trailer adds maintenance CPK + tyre amortization (`:1109`, `_compute_tire_amortization_for_wo`) |
| 2 | **driver scope** | DEFAULT scope only (`trip_cost_service.py:868-887`) | customer > service > default resolution (`_resolve_driver_rate:1390`) |
| 3 | **events** | no events term at all | `_compute_events_cost` (`:122`) |
| 4 | **fuel** | flat `distance/kmpl` | per-leg [[ADR-064 — Mass-Aware Per-Leg Fuel CPK]] mass multiplier (`:1138-1141`) |
| 5 | **normalize** | weekly `/7`, yearly `/365` | no weekly branch, yearly `/366` on leap (`:988-998`) |
| 6 | **data layer** | `cost_cache` (5-min TTL) | live ORM |

The estimate is deliberately **thinner** — a trip calculator that trusts the trip *shape* it is handed (`distance_km`, `duration_seconds`, `stop_count`) and prices it against real rate data, single-vehicle, no events. It is the right input for VRP and Pricing Console. Routing `/cost` through it would **understate** any multi-trailer, event-bearing, or customer-scoped-driver WO. The two answer different questions and must stay separate.

### The insight

`/cost` is already the one full cost model. Its only defect is *when* it claims to be actual. Pre-close it has no finalized km, fuel, or duration — so it should not run some components on real data and others on planned. It should run **all of them on planned**, and become actual only when the WO closes and real inputs exist.

## Decision

**`GET /work_orders/<id>/cost` uses a single engine (`compute_wo_cost`) with one lifecycle gate. Pre-close every component is a projection off the planned trip; post-close every component is actual. The two bases are never mixed within one response.**

### 1. Lifecycle gate

```
if wo.status in TERMINAL:      basis = 'actual'      # today's path — unchanged
else:                          basis = 'projection'  # all components off planned
```

`TERMINAL = {COMPLETED, CLOSED_PARTIAL}` (the existing `_TERMINAL_WO_STATUSES`). The gate lives at the top of `compute_wo_cost` and threads a `basis` argument into the component helpers.

### 2. Projection mode (pre-close) — every component off the plan

- **variable** — unchanged in shape; already runs off `_resolve_wo_distance` = planned route km pre-close. Stays.
- **fixed** — unchanged; already the projected full-day DEDICATED share off planned km. Stays.
- **driver** — **this is the one real code change.** A projection variant that assumes the trip runs, instead of gating on executed stops:
  - **per_trip** — counted once (do not require a DONE/FAILED stop).
  - **per_stop** — counted for **all** planned stops (not just executed ones).
  - **per_km** — `rate × planned per-stop distance` (even split of planned route km), not actual leg km.
  - **salary** — duration-weighted off the **planned route duration** (`route.estimated_duration_min × 60` — the real persisted column; there is no `total_duration_s`), since `work_ended_at` does not exist yet. Falls back to 0 only when there is no planned duration. *Note:* `compute_estimated_breakdown` (`wo_cost_service.py:607`) previously read a non-existent `total_duration_s` for the planning estimate, which silently zeroed the estimate's salary term (and any working_hours/continuous fixed-cost mode) in production. Fixed in the same session as this ADR — both the projection here and that estimate seam now read `estimated_duration_min × 60`. **Consequence:** quotes/VRP estimates produced under those modes before the fix understated fixed/labour cost. See the build log.
  - **scope** — keep `/cost`'s own customer > service > default resolution (`_resolve_driver_rate`). We are NOT reconciling to the estimate's DEFAULT-only shape; this is `/cost`'s richer model, merely projected. It follows that pre-close `/cost` driver need not equal the estimate's driver — by design (see the divergence table).
- **events** — logged CostEvents still count when present (they are real spend already incurred; a projection does not erase a cost that has genuinely happened). This is the single deliberate carve-out and it only ever adds real money, never removes it.

### 3. Actual mode (post-close) — unchanged

The terminal branch of `get_wo_cost_breakdown` (`:316-355`) and the ActualCost override (`:331-345`) are untouched. Real distance (`total_distance_actual_km`, written at close), measured fuel from the ActualCost snapshot, executed-stop driver accrual, ADR-056 sibling cascade — all as today. ADR-043 / ADR-118 keep sole ownership of the frozen number.

### 4. `basis` is surfaced in the response

The payload gains an explicit `basis ∈ {projection, actual}` (alongside the existing `from_cache`). The operator and the FE never reverse-engineer which world the number came from — the payload says so. "~1000 variable, ~1587 driver, basis: projection" reads as *predicted whole-trip cost*; a terminal WO reads `basis: actual`.

### What the operator sees — before and after

WO with a 100 km planned route, 2 stops, driver on 12000/mo salary + 1200 per_trip, not yet moved:

| Component | Today (mixed) | This ADR (projection) | At close (actual) |
|---|---|---|---|
| fixed | ~21 | ~21 | final share |
| variable | ~1000 | ~1000 | actual km / measured fuel |
| driver | **0** | **~1587** (1200 + planned-duration salary) | executed-stop accrual |
| events | 0 | 0 (or real, if logged) | real + ActualCost |
| **total** | ~1021 *(incoherent)* | **~2608** *(predicted trip)* | actual |
| `basis` | — | `projection` | `actual` |

The impossible "0 driver next to 1000 variable" cannot occur: pre-close the driver is projected on the same planned basis as everything else.

```mermaid
flowchart TD
    A[GET /cost] --> B{wo.status terminal?}
    B -->|yes| C["basis = actual<br/>real km · measured fuel · executed-stop driver<br/>+ ActualCost override — UNCHANGED"]
    B -->|no| D["basis = projection<br/>every component off the PLAN"]
    D --> E[variable = cpk × planned km — as today]
    D --> F[fixed = projected full-day share — as today]
    D --> G["driver = PROJECTED (per_trip + all stops<br/>+ planned-duration salary) — the one new path"]
    D --> H[events = real logged spend, if any]
    E & F & G & H --> I["total = coherent predicted trip cost"]
```

## Rejected alternatives

- **Per-stop accrual ("earned-and-consumed-to-date").** An earlier ADR-136 draft made pre-close `/cost` a live accrual — variable off distance-driven-so-far, salary off stops-done fraction. Rejected: (a) it produced a *third* semantic on top of projection and actual; (b) with fixed (the largest line) staying projected, the total was still projection-dominated, so "cost so far" was a false label; (c) it fought the code shape — variable is part per-leg (fuel) and part WO-level (maint/tyre), so "off distance-so-far" needed three different distance bases; (d) salary-so-far needed a duration source `_wo_duration_seconds` does not provide mid-trip; (e) it required cache invalidation on every stop event. Projection pre-close is simpler, coherent, and cacheable.
- **Route `/cost` through the estimate engine.** Rejected — loses trailers, events, mass-adjusted fuel and scoped driver rates (divergence table above). The estimate is a thinner, different model for planning consumers.

## Consequences

- **Good** — the mid-trip number means exactly one thing: *predicted whole-trip cost*, every component on the same basis, labelled `projection`. The 0-driver/1000-variable contradiction is structurally impossible.
- **Good** — one engine, one lifecycle gate. No new persisted state, no cron, no per-stop cache busting. The only new code path is a projected-driver variant; variable and fixed pre-close are already projections.
- **Good** — deterministic and cacheable. The projection changes only when the plan changes (route, stops, assigned driver), which already invalidates the WO cost cache.
- **Tradeoff** — a WO's `/cost` will *drop* when it closes, from projected whole-trip to actual (e.g. it ran short, or fuel came in low). That is correct — prediction giving way to measurement — and `basis` makes the transition legible. Anything that previously read the mixed mid-trip number as "actual so far" was reading a number that never meant that.
- **Tradeoff** — pre-close `/cost` and the planning estimate can differ (trailers, events, scope, mass). This is intended: they are different models for different questions. `basis` and the estimate endpoint stay distinct.
- **Neutral** — `trip_cost_service` and every VRP/pricing consumer are untouched.

## Amendment (2026-10-11) — Retire the WO-level estimate *surface*; the WO shows one cost

#status/accepted

This ADR left "the estimate endpoint stay distinct" (Consequences, above). Practice showed that keeping a second cost surface *on a WorkOrder* was a recurring source of confusion, not clarity — the same question had to be re-derived repeatedly (*which of `wo.estimated_cost`, `/estimated_cost`, and `/cost` is this, and why don't they reconcile?*). This amendment removes the WO-level estimate surface and lets `/cost` stand alone, directly applying this ADR's own insight: **`/cost` is the one full cost model.** Once a WorkOrder exists, its bound assets are knowable, so the thinner type-average estimate is strictly the weaker number for *that* WO — there is no reason to show it beside `/cost`.

### What is retired (WO level only)

| Surface | Fate |
|---|---|
| `GET /api/work_orders/<id>/estimated_cost` (`compute_estimated_cost_stack`) | **deleted** |
| `wo.estimated_cost` / `wo.estimated_co2_kg` (WO detail schema) | **deleted**, replaced by `projected_cost` / `projected_co2_kg` |
| `compute_estimated_cost` / `compute_estimated_co2` (thin WO wrappers) | **deleted** (no remaining callers) |
| CostModal two-column layout (estimate ∥ `/cost`) | **collapsed** to a single `/cost` view |

`projected_cost` / `projected_co2_kg` are dump-only read-model fields on the WO **detail** schema, computed by one memoized `compute_wo_cost(wo)` pass — i.e. the lifecycle-gated engine of this ADR: **projection pre-close, actual post-close.** Detail-schema only; the list schema already excludes the old estimate fields, so there is no per-row cost on list endpoints.

### What stays (unchanged)

- `trip_cost_service` — the estimate *model*. VRP, Pricing Console, planning, and rate cards still consume it for hypothetical, pre-WO routes.
- `compute_estimated_breakdown` — still the backbone of the **order-line** estimate (`line.estimated_cost`) for planned/in-progress WOs (post-close that roll-up reads the persisted per-stop `/cost`).
- `line.estimated_cost` / order economics — untouched.

The estimate is retired **only as a WorkOrder display surface**, never as an engine. The divergence rationale in this ADR (trailers, events, scope, mass) is exactly *why* the estimate remains correct for its real consumers (planning without an assigned WO) and redundant for an existing WO.

### Behaviour change (accepted)

Pre-close, the WO tile and cost modal now show the **`/cost` projection** (full model: trailers, events, customer/service-scoped driver rates) instead of the thin type-average estimate. On-screen pre-close numbers for multi-trailer or event-bearing WOs read **higher** than before. This is the more correct figure per *The insight* above; `basis: projection` continues to label it as a prediction.

### Supersedes

The Consequences line *"`basis` and the estimate endpoint stay distinct"* no longer holds at the WO level — the WO-level estimate endpoint is gone. Distinctness now applies only between `/cost` and the order-line / `trip_cost_service` estimate, which remain separate by design.
