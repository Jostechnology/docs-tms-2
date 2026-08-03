# Monthly Operational Cost

#module/cost-ledger #status/active

> The overhead bucket. Costs of running the business that are **not** allocated to specific Work Orders — office staff salary, rent, utilities, fleet-wide subscriptions, amortized facility/equipment purchases. Captured in [[Cost Rule]] + [[Cost Event]] with `entity_type ∈ {user, facility}`; surfaced via a dedicated FE "Operation Cost" view.

## Context

Per-Work-Order cost ([[Integration — Order × Cost Ledger]]) answers "what did this trip cost?" — vehicle fixed share, variable cost (fuel/maintenance/tire), driver per-trip + per-km + salary share, per-WO incidentals (tolls, parking).

Monthly Operational Cost answers a narrower, complementary question: **"what overhead do we bear each month that isn't tied to any single trip?"**

These are the costs you'd pay even if no truck moved this month — controllers, planners, accountants, the office lease, electricity, software subscriptions. Real money, real obligations, but no honest allocation key to per-trip economics.

The two views are deliberately disjoint per [[ADR-005 — Finance vs Operations Cost Views]]. Together they cover the operating side of the business; per-trip cost + overhead = total operating cost. Cash-flow events (vehicle purchase, disposal sale) and per-trip incidentals are **not** in either view.

## What's Included

| Bucket                                                             | Source                                                                                                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Office staff salaries                                              | [[Cost Rule]] `entity_type=user, cost_classification=fixed_time` (controller, planner, accountant, owner)                                         |
| Office rent                                                        | [[Cost Rule]] `entity_type=facility, cost_classification=fixed_time`                                                                              |
| Utilities, internet, software                                      | [[Cost Rule]] `entity_type=facility, cost_classification=fixed_time`                                                                              |
| Fleet-wide subscriptions (GPS, dispatch software)                  | [[Cost Rule]] `entity_type=facility, cost_classification=fixed_time`                                                                              |
| Amortized facility/equipment purchases (e.g., building, AC system) | [[Cost Rule]] `entity_type=facility, cost_classification=fixed_time` with `effective_from`/`effective_until` window and `amount = total / months` |
| Office bonuses, one-off facility costs                             | [[Cost Event]] `entity_type ∈ (user, facility), cost_classification=one_off`                                                                      |
| Refunds, supplier rebates                                          | [[Cost Event]] same filter, negative amount per [[ADR-018]]                                                                                       |

## What's NOT Included

| Cost | Where it lives instead |
|---|---|
| Vehicle depreciation, insurance, registration | Per-WO `fixed_cost_share` via [[Cost Rule]] (entity_type=vehicle) — but **only on days a vehicle runs**; the remainder is measured separately, see [[#Fleet Fixed Cost and the Idle Gap]] |
| Fuel, maintenance, tire | Per-WO `variable_cost` via [[Cost Per Km]] |
| Driver salary | Per-WO via duration share ([[ADR-019 — Driver Salary Allocation by Duration Share]]) |
| Driver per-trip / per-km | Per-WO `driver_cost` via [[Driver Rate]] |
| Tolls, parking, port fees | Per-WO `events_cost` ([[ADR-015 — Per-WO Cost Events]]) |
| Vehicle purchase (cash event) | Cash flow only — not in any operating view |
| Vehicle disposal sale, insurance payout | Cash flow only — not in any operating view |
| Driver idle hours | Fleet utilization metric (separate dashboard line) |

## Computation

```
monthly_operational_cost(month) =
    Σ active CostRule (entity_type ∈ {user, facility}, cost_classification=fixed_time)
        prorated to days in month
  + Σ CostEvent (entity_type ∈ {user, facility}, cost_classification=one_off)
        WHERE occurred_on IN month
```

Filter is by `entity_type` AND `cost_classification`. This avoids accidentally including per-WO incidentals (`entity_type=vehicle, classification=one_off, work_order_id=...`) which belong on a specific WO.

Daily proration follows [[ADR-003 — Month-by-Month Proration]] (uses each month's actual `days_in_month` for accurate Feb-vs-Dec rates).

Amortized purchases (e.g., a 1.2M warehouse roof spread over 12 months) use the existing CostRule shape — `frequency=monthly`, `amount = total / months`, `effective_from = purchase_date`, `effective_until = purchase_date + N months − 1 day`. No separate amortization table.

## Fleet Fixed Cost and the Idle Gap

Per [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]].

This pot excludes `entity_type=vehicle` on purpose — vehicle fixed cost belongs to the per-WO view as `fixed_cost_share`. But that share is only charged **on days a vehicle actually runs a Work Order**, and only for OWNED / LEASED assets ([[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] zeroes sub-contract). Idle-day depreciation, insurance and tax therefore land in neither view.

[[ADR-005 — Finance vs Operations Cost Views]] named this deliberately — the gap is a fleet-utilization signal, not a bug — but never defined how to measure it. Three companion figures do, computed over the same window as the overhead pot and shown alongside it on the Operation Cost page:

```
fleet_fixed_incurred(window) =
    Σ CostRule (entity_type = vehicle,
                cost_classification = fixed_time,
                vehicle.ownership ∈ {owned, leased})
      day-prorated per [[ADR-003 — Month-by-Month Proration]]

fleet_fixed_absorbed(window) =
    Σ fixed_cost_share over WOs with status = completed
      and driving_started_at ∈ window
      (ACTIVE ActualCost snapshot when present, else the ADR-023 CPK recompute)

fleet_fixed_idle = fleet_fixed_incurred − fleet_fixed_absorbed
```

One-off vehicle CostEvents are **excluded** from `fleet_fixed_incurred` — those are per-WO incidentals and already sit in `events_cost`.

`fleet_fixed_idle` is reported, never allocated. It is not added to `burden_uplift`, to any trip's cost, or to any quoted price. Charging idle cost to the trips that did run inverts the causality — the cost is caused by the *absence* of work.

Surfaced on `GET /api/operations/overhead_snapshot` as `fleet_fixed_incurred`, `fleet_fixed_absorbed`, `fleet_fixed_idle`, `idle_pct`:

```
Operation Cost — 2026-07
────────────────────────────────────────────
Office overhead (user + facility)    285,000
Fleet fixed incurred                 412,000
  ├ absorbed into work orders        368,000
  └ idle / unabsorbed                 44,000   (10.7%)

burden_uplift = 285,000 / Σ wo.cost           (unchanged)
```

The accuracy of `fleet_fixed_absorbed` depends on the fixed-share fix in the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] amendment — until that lands, absorbed is overstated on multi-trip days and idle reads artificially low.

## Why CostRule + CostEvent, not a dedicated table

A dedicated `m_operation_cost_monthly` / `m_operation_cost_amortized` two-table design was briefly considered (see [[ADR-070]], **superseded**) and rejected:

1. **Per-WO cost protection is automatic.** The per-WO calculator only reads `entity_type ∈ {vehicle, driver}` per [[ADR-013]]. Overhead CostRules are invisible to that path — no extra gate needed.
2. **Amortization is built in.** `effective_from` / `effective_until` + `frequency=monthly` already handle amortized purchases without a separate table.
3. **Architectural consistency.** All cost flows through CostRule + CostEvent. Dashboards, reports, integrations all read one primitive.
4. **Office salaries fit naturally** — `entity_type=user`. The dedicated-table approach left them as an open question.

The FE surfaces this via a dedicated "Operation Cost" page that is a filtered, structured view over CostRule + CostEvent (filter: `entity_type ∈ {user, facility}`), grouped by recurring / amortized / one-off. Three-flow UX, single backend primitive.

A legacy `m_operation_cost_monthly` table exists from the previous system (depreciation_*, office_rent_cost, water_cost, electricity_cost, utility_cost columns). The `monthly_operational_cost` report does NOT read it. Legacy rows can be left in place or one-shot migrated into CostEvent entries for surfacing in the report — operator's call.

## Reports

```
GET /reports/monthly_operational_cost?period_type=month&period=2026-04
→ {
    period_label: "2026-04",
    rules_total: ...,        -- Σ active CostRule contributions
    events_total: ...,       -- Σ one_off CostEvents
    total: ...,
    by_entity_type: {
      user: { rules_total: ..., events_total: ... },
      facility: { rules_total: ..., events_total: ... },
    }
  }
```

See [[Report — Monthly Operational Cost]] for the runnable definition with XLSX export.

## Viewing overhead "applied" to per-WO economics

Finance occasionally needs a fully-loaded trip cost view (pricing decisions, external reporting). Allocating overhead back to `work_order.cost` is rejected by design — see [[ADR-013 — Driver as Cost Entity, Not Employee]] and the rejection rationale. Instead, a report-side burden multiplier is computed at run time from `Monthly Operational Cost / direct cost` for a chosen window, applied only in the report output, and never persisted to source data. See [[Report — WO Burdened P&L]] and [[ADR-069 — Reports Module]].

### Computed pot vs declared rate

The `Monthly Operational Cost / direct cost` multiplier is the **default** (`computed`) burden method. Per [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]], a tenant may instead **declare** its operating-cost rate — a flat percentage of direct cost, or baht per trip / per km, set per vehicle type with a tenant-wide default. Declared rates are stored in `t_operation_cost_burden_rule` under `OPERATION_COST`, resolved per-type at report time, and never touch `work_order.cost`.

When a tenant runs a declared method, **this pot no longer feeds the burden.** The Monthly Operational Cost totals (and the fleet-fixed incurred/absorbed/idle figures below) remain live and are still shown on the Operation Cost page, but as **informational** finance figures — the P&L burden comes from the declared rate, not this pot. A reader must not expect the two to reconcile in that mode. Nothing here changes for a tenant on the default `computed` method.

## Related

- [[Cost Ledger — Overview]]
- [[Cost Rule]]
- [[Cost Event]]
- [[Integration — User × Cost Ledger]]
- [[Integration — Order × Cost Ledger]]
- [[ADR-003 — Month-by-Month Proration]]
- [[ADR-005 — Finance vs Operations Cost Views]]
- [[ADR-013 — Driver as Cost Entity, Not Employee]]
- [[ADR-014 — Cost Classification]]
- [[ADR-018 — Negative Amounts and Disposal]]
- [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[ADR-069 — Reports Module]]
- [[ADR-070 — Operation Cost Two-Table Model]] (superseded — kept for context)
- [[Report — Monthly Operational Cost]]
- [[Reports — Overview]]

- [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] — report-side per-vehicle/type burden split (km-weighted) over this pot
- [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] — the companion measure: vehicle fixed cost incurred vs absorbed, and the unallocated remainder
- [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] — how `fixed_cost_share` is attributed per trip; its 2026-07-24 amendment is a prerequisite for accurate absorbed figures
- [[ADR-123 — Configurable Burden Method (Declared Overhead Rate)]] — lets a tenant declare its burden rate instead of computing it from this pot; config lives under `OPERATION_COST`
