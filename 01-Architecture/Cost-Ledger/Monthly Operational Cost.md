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
| Vehicle depreciation, insurance, registration | Per-WO `fixed_cost_share` via [[Cost Rule]] (entity_type=vehicle) |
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
