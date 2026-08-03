# ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap

#decision #module/cost-ledger #module/reports #status/proposed

## Status

Proposed — 2026-07-24 (owner-decided in discussion: the unabsorbed remainder is a **reported line, never allocated**; `burden_uplift` and `burdened_cost` are unchanged; no ADR-005 amendment required).

**Implements [[ADR-005 — Finance vs Operations Cost Views]]#The Gap Is Information** — that section named the measure and gave a worked example, but specified no computation, no entity filter, and no surface. Nothing was ever built. This ADR supplies the missing definition.

## Context

Vehicle fixed cost — depreciation ([[ADR-004 — Vehicle Purchase Depreciation Spread]]), insurance, tax, พ.ร.บ., lease — is recorded as [[Cost Rule]] with `entity_type=vehicle, cost_classification=fixed_time`, and it accrues **every calendar day** regardless of whether the vehicle moves.

It reaches the books in exactly one place: `wo_cost_service._compute_fixed_share`, which fires only when a Work Order runs, and only for OWNED / LEASED tractors ([[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] zeroes the sub-contract case).

Meanwhile the overhead pot in [[Monthly Operational Cost]] is `entity_type ∈ {user, facility}` **by design** — vehicle rules are deliberately excluded there so that per-WO fixed share is not double-counted.

The consequence: **on any day a vehicle does not run, its fixed cost is charged to nothing.** It is not in `Σ wo.cost`. It is not in the overhead pot. It is absent from every number the system currently displays.

Three surfaces read as complete but are not:

- `burdened_cost` in [[Report — WO Burdened P&L]] and the per-WO burden endpoint reads as *fully loaded*. It absorbs office and facility overhead only.
- `vehicle_pl` presents a per-vehicle P&L that excludes that vehicle's own idle ownership cost. A truck that ran three trips all month shows a healthy margin.
- The Operation Cost page shows the overhead pot and the uplift, with no indication that fleet ownership cost exists at all.

ADR-005 anticipated this precisely and framed the difference as a utilization signal rather than a defect:

```
Finance total for May:      285,000
Sum of delivery allocations: 241,000
Idle/unallocated cost:        44,000 (15.4% — fleet utilization signal)
```

That framing is correct and is retained. What is missing is the number. Every read of `CostEntityType.VEHICLE` combined with `FIXED_TIME` in the codebase resolves to one caller — `_vehicle_daily_fixed`, per WO, per day. No aggregate over a window exists anywhere.

## Decision

**Compute fleet fixed cost incurred over a window, compute how much of it was absorbed into Work Orders, and report the difference as a named line. Never allocate the difference to a Work Order, a vehicle, or a price.**

### Three measures

```
fleet_fixed_incurred(window) =
    Σ CostRule (entity_type = vehicle,
                cost_classification = fixed_time,
                vehicle.ownership ∈ {owned, leased})
      day-prorated per [[ADR-003 — Month-by-Month Proration]]

fleet_fixed_absorbed(window) =
    Σ fixed_cost_share over WOs with status = completed
      and driving_started_at ∈ window
      — ACTIVE ActualCost snapshot when one exists ([[ADR-043]]),
        else the [[ADR-023]] CPK recompute; i.e. exactly the
        resolution `wo.cost` itself uses

fleet_fixed_idle = fleet_fixed_incurred − fleet_fixed_absorbed
idle_pct         = fleet_fixed_idle / fleet_fixed_incurred
```

### Scope rules

| Rule | Why |
|---|---|
| `fixed_time` CostRules only — one-off vehicle CostEvents excluded | Per-WO incidentals (`entity_type=vehicle, classification=one_off, work_order_id` set) already land in `events_cost` per [[ADR-015 — Per-WO Cost Events]]. Counting them here double-counts. |
| OWNED / LEASED vehicles only | Sub-contracted assets can never absorb fixed cost ([[ADR-029]]), so their rules would manufacture permanent phantom idle that no operational change could ever close. |
| Absorbed drawn from the same WO population as `direct_cost` | `compute_direct_cost` uses `status=completed` + `driving_started_at ∈ window`. If absorbed used a different set, the gap would not be a difference of like things. |
| Global; not yard-split in v1 | The yard migrations from [[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]] are not applied. Per-yard idle is a follow-up once they are. |

### What does not change

- `burden_uplift = monthly_operational_cost(window) / Σ wo.cost` — same numerator, same denominator, same value.
- `burdened_cost = direct_cost × (1 + burden_uplift)` — unchanged in [[Report — WO Burdened P&L]] and in the per-WO burden endpoint. Existing rows still tie out.
- Nothing is persisted. No new column, no new table, no migration.
- ADR-005's disjoint-views discipline stands. This measures the gap that ADR already named; it does not close it.

### Surfaces

**`GET /api/operations/overhead_snapshot`** gains four fields alongside the existing overhead block:

| Field | Description |
|---|---|
| `fleet_fixed_incurred` | Σ vehicle fixed_time rules, day-prorated over the window |
| `fleet_fixed_absorbed` | Σ `fixed_cost_share` across the window's completed WOs |
| `fleet_fixed_idle` | Difference — the unabsorbed remainder |
| `idle_pct` | `fleet_fixed_idle / fleet_fixed_incurred`, null when incurred is 0 |

**Operation Cost FE page** gains a block beneath the overhead totals:

```
Operation Cost — 2026-07
────────────────────────────────────────────
Office overhead (user + facility)    285,000
Fleet fixed incurred                 412,000
  ├ absorbed into work orders        368,000
  └ idle / unabsorbed                 44,000   (10.7%)

burden_uplift = 285,000 / Σ wo.cost           (unchanged)
```

Thai labels per [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]]: ต้นทุนคงที่รถ (เกิดขึ้นจริง) / (ปันเข้างานแล้ว) / ต้นทุนรถว่าง.

**[[Report — WO Burdened P&L]]** gains a mandatory footer line stating that burdened cost absorbs office and facility overhead only, and that unabsorbed fleet fixed cost for the window is reported separately. The report body is unchanged.

### Reconciliation guard

The four P&L reports that carry the six-component split (`wo_p_and_l`, `wo_burdened_pl`, `vehicle_pl`, `vehicle_type_pl`) take `direct_cost` from the persisted `wo.cost` but take components from `resolve_wo_component_splits`, which recomputes. These can disagree on the same row — see the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] amendment. Each report compares `Σ components` against `direct_cost` per row and emits a row note past a tolerance, so drift is visible rather than silent. This also serves as the acceptance check that the ADR-056 fix landed.

## Alternatives Rejected

**A second uplift folded into `burdened_cost`.** `burdened = direct + office_share + idle_fleet_share` yields a genuinely fully-loaded figure, but allocates a *vehicle-specific* cost by a *fleet-wide* ratio — a truck that sat idle all month would push its own depreciation onto the trucks that ran. [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] already refused this exact move for overhead, keeping km-share as a clearly-labelled secondary lens never folded into the total. Would additionally require amending ADR-005 and would break tie-out with every burdened row already issued.

**An opt-in `include_idle_fleet` report parameter.** Two definitions of `burdened_cost` differing by a query param. The number stops being comparable across runs, and every downstream consumer has to know the param to interpret the figure. Rejected for the same reason [[ADR-069 — Reports Module]] keeps the multiplier on the run record: a reported cost figure must mean one thing.

**Widening the overhead pot to include `entity_type=vehicle`.** Double-counts outright — the absorbed portion is already inside `wo.cost`, so it would appear in both the numerator and the denominator of `burden_uplift`, deflating the uplift while inflating the pot.

**Allocating idle cost across the WOs that did run.** This is the previous system's prev-month revenue-weighted vehicle-type allocation under a new name, rejected as dishonest in [[ADR-069]]'s context section. Idle cost is caused by absence of work; charging it to the work that happened inverts the causality and makes a busy month look expensive.

## Consequences

- **Good:** Produces the first honest fleet-utilization number in the system. `idle_pct` trending up is a direct, actionable signal that the fleet is over-sized or under-sold.
- **Good:** No formula changes, no persistence, no migration. Every existing report and the WO detail page continue to tie out unchanged.
- **Good:** Makes the ADR-005 gap auditable — `incurred`, `absorbed`, and `idle` are all separately checkable against the CostRule table and the WO set.
- **Tradeoff:** The gap is only as accurate as `fixed_cost_share`. The sibling-share defect documented in the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] amendment overstates absorbed on multi-trip days and must be fixed first, or the reported idle will read artificially low.
- **Tradeoff:** `fleet_fixed_absorbed` requires per-WO component resolution across the window. `resolve_wo_component_splits` falls back to a full `compute_wo_cost` for every WO lacking an ACTIVE ActualCost, each of which loads the WO detail graph. Over a month of WOs this is slow. Mitigation: single-query read of `ActualCost.fixed_cost_share` for WOs that have an ACTIVE row, recompute only the remainder, cache via [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]].
- **Tradeoff:** A vehicle with **no** `fixed_time` rule configured contributes 0 to incurred and 0 to absorbed. The gap cannot distinguish that from a correctly-costed asset. A separate fleet-configuration completeness check is needed to catch it; out of scope here.
- **Tradeoff:** Two more numbers on a page that already carries overhead and uplift. Labelling has to make clear that idle cost is *not* part of any trip's cost and must never be added to a quoted price.

## Implementation Surface (audit 2026-07-24)

Every cost/report consumer, classified. Two independent changes flow through here: **[56]** = the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] sibling fix, **[122]** = this ADR's gap surface.

### The upstream fix — one write path, everyone downstream benefits

`wo_cost_service.finalize_wo_cost` + `_compute_fixed_share` is where **[56]** lands. Every persisted-`wo.cost` reader is corrected automatically once it's fixed — they need no per-file edit. Trigger points that must re-finalize same-day siblings:

- `work_order_service.complete_work_order` (:536) and the partial-close (:609) — already call `finalize_wo_cost`; extend to re-finalize siblings.
- `work_order_service.cancel_work_order` (:621) — **does NOT call `finalize_wo_cost` today**; a cancel leaves already-closed siblings holding a share computed against a trip that never ran. New re-finalize hook needed here.
- `work_order_cost_event_service` (:142) — already re-finalizes the event's WO; siblings ride along.
- Needs `work_order_repository.get_active_wos_for_vehicle_on_date` (exists) for the sibling set, and `_resolve_wo_distance` for sibling distance.

### Guard needed — components vs direct_cost can drift (4 reports)

Carry the six-component split via `resolve_wo_component_splits`, take `direct_cost` from persisted `wo.cost`; the two disagree until **[56]** lands. Add the per-row reconciliation note **[122]**:

| Report | File |
|---|---|
| `wo_p_and_l` | `app/reports/wo_p_and_l/compose.py` |
| `wo_burdened_pl` | `app/reports/wo_burdened_pl/compose.py` (+ mandatory footer, see body) |
| `vehicle_pl` | `app/reports/vehicle_pl/compose.py` |
| `vehicle_type_pl` | `app/reports/vehicle_type_pl/compose.py` |

### Gap surface — the new compute + payload (primary [122])

- `operation_cost_snapshot_service` — add `compute_fleet_fixed_cost(start, end)` and `compute_fleet_fixed_absorbed(start, end)`; extend `compute_snapshot` payload with `fleet_fixed_incurred / absorbed / idle / idle_pct`. This is the load-bearing new code.
- `operation_cost_snapshot_controller` (`GET /api/operations/overhead_snapshot`, :15) — pass-through, no logic.
- FE Operation Cost page — the three-line block.

### Label caveat only — reads as fully-loaded but is overhead-only ([122])

- `overhead_allocation_service.compute_burden_for_wo` / `_burden_by_vehicle` (:283/:340) and its controller routes (`/work_orders/<id>/burden`, `/operation_cost/burden_by_vehicle`) — `burdened_cost` here is office+facility only; same footnote as the report.
- `pricing_console_service` (:144) — `burdened_cost_total` in the scenario payload; pricing reads it as a floor, so the "overhead only, excludes idle fleet" note matters most here.
- `vehicle_pl` — **worst conceptual offender**: a per-vehicle P&L that omits that vehicle's own idle ownership cost. A truck that ran three trips all month shows a healthy margin. Needs an explicit report note beyond the reconciliation guard.
- `operation_cost_trend_service` (:102) — per-month `direct_cost` + `uplift_pct`; optional fleet-fixed/idle trend line as a follow-up, not v1.

### Inherit the [56] correction silently — no per-file work

Sum persisted `wo.cost`, no component split, so nothing to guard — they just read correct numbers once **[56]** lands:

- `operation_cost_snapshot_service.compute_direct_cost` (:178) — **the burden denominator**; the single most important beneficiary (its inflation is what deflates every `burden_uplift`).
- `dashboard/fleet_calendar_service` (:258) — per-day `Σ wo.cost`, display only.
- `driver_revenue` report (:96) — weight-shared `wo.cost`.

### Not affected — verified, no change

- `subcontractor_summary` (:52) / `subcontractor_performance` (:60) — sum `wo.cost`, but these are **sub-driven** WOs whose `wo.cost` is `events_cost` only ([[ADR-029]]); no `fixed_cost_share`, so **[56]** cannot bite and there is no idle to surface.
- `CustomerInvoiceLine` — snapshots `Order.billable_revenue`, not cost.
- `SubcontractorBillLine` — sub WOs, events-only (note: its model docstring at `con_sqlalchemy.py:3697` wrongly says it snapshots `wo.cost` — pre-existing drift, unrelated).
- `finance_accrual_service` (dashboard/, :191) — the ADR-005 **finance/incurred view**: sums *all* `fixed_time` CostRules with **no entity filter**, so vehicle fixed is already fully counted on an incurred basis. Disjoint from `wo.cost` by design; correct as-is. **Opportunity:** it already holds fleet-fixed-incurred lumped inside `cost_rules` — could expose the gap cheaply later, but no correctness issue.
- `cost_overview_service` — raw ledger explorer; includes vehicle rules in `active_rule_monthly_obligation`, makes no burden/allocation claim. Honest, no change.
- `cost_ledger_service` / `fleet_cost_service` / `vehicle_dashboard_service` — CPK (variable) only; no `wo.cost`, no `fixed_cost_share`. (`fleet_cost_service` shows a per-vehicle cost list that omits fixed cost entirely — arguably incomplete, but out of scope here.)
- `monthly_operational_cost` report — user/facility by construction; the vehicle-exclusion rationale is already documented.

## Related

- [[ADR-005 — Finance vs Operations Cost Views]] — this ADR implements its "The Gap Is Information" section
- [[Monthly Operational Cost]] — the overhead pot, deliberately disjoint from this measure
- [[Report — WO Burdened P&L]] — gains the "office overhead only" footer
- [[ADR-003 — Month-by-Month Proration]] — proration for `fleet_fixed_incurred`
- [[ADR-004 — Vehicle Purchase Depreciation Spread]] — the largest contributor to `daily_fixed`
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — where `fixed_cost_share` is defined
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — why sub-contract assets are excluded
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — absorbed reads the ACTIVE snapshot first
- [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] — the amendment this ADR depends on
- [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] — the precedent for "secondary lens, never in the total"
- [[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]] — per-yard idle, deferred
- [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] — when a tenant declares its burden rate, this ADR's overhead pot and idle gap become informational (no longer feed the uplift). Its 2026-07-25 amendment adds an **opt-in** `full_fixed_recovery` method that *deliberately allocates this idle gap onto trips* (per vehicle type) — a documented override of this ADR's "idle is a signal, never allocated" stance, available only to tenants who explicitly elect it; the default stance here is unchanged for everyone else
- [[Cost Rule]] · [[Cost Event]] · [[Vehicle]] · [[Work Order]]
