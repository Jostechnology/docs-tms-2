# Report — WO P&L

#module/reports #status/active

> Per-Work-Order direct P&L (revenue − direct cost). The baseline operational P&L view — no burden, no overhead allocation. The honest "what did this trip make us?" answer using only data the operator can attribute.

## Purpose

Operators and pricing want to see:

- "Was this trip profitable on direct cost alone?"
- "Which routes/customers have the thinnest direct margins?"
- "Did the actual cost from [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] change the picture vs. CPK estimate?"

This is the report-side surface of `wo.display_margin` from [[Integration — Order × Cost Ledger]]. Pair with [[Report — WO Burdened P&L]] when finance needs the fully-loaded view.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `wo_p_and_l` |
| `name` | "Work Order P&L (Direct)" |
| `permission_scope` | `REPORT.wo_p_and_l.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Inclusive lower bound on `driving_started_at` per [[ADR-033 — Work Order Date Anchored on driving_started_at]] |
| `to` | date | yes | — | Inclusive upper bound |
| `customer_id` | int | no | — | Restrict to orders for one customer |
| `vehicle_type_id` | int | no | — | Restrict to one vehicle type |
| `vehicle_id` | int | no | — | Restrict to one vehicle |
| `include_open` | bool | no | `false` | Include WOs not yet `done` (uses computed `wo.cost` live) |
| `include_negative_margin_only` | bool | no | `false` | Filter to losing trips — for triage |

## Compute

Direct from the existing data:

```
direct_cost         = work_order.cost
revenue             = work_order.display_revenue          (Σ allocated_share)
contribution_margin = revenue − direct_cost
margin_pct          = contribution_margin / revenue       (null when revenue=0)
```

No multiplier, no allocation, no derived numerator/denominator. The report reads `wo.cost` live — which means ActualCost overrides per [[ADR-043]] are reflected for fuel-satisfied WOs.

## Edge Cases

**WO with `revenue = 0`.** Subcontractor leg or pickup-only stop per [[ADR-039 — VRP Pickup Split via OrderLocation Children]]. Row included; `margin_pct` is null; margin equals negative direct cost. Summary flags zero-revenue count.

**Open WO with `wo.cost = 0`.** Only if `include_open=true`. Row notes "direct cost not yet computed"; margin equals `revenue`.

**Cross-month WO.** Anchored on `driving_started_at` — included if started in window, regardless of end date. Mirrors [[Report — WO Burdened P&L]] discipline.

**Subcontracted WO.** Subcontractor pay sits in `wo.cost` per [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]] and the subcontractor integration. No special handling — the cost is real and counted.

## Output Schema

Identical to [[Report — WO Burdened P&L]] minus the burden columns:

| Column | Source |
|---|---|
| `wo_id` | `work_order.id` |
| `wo_code` | `work_order.code` |
| `driving_started_at` | `work_order.driving_started_at` |
| `vehicle_plate` | joined |
| `vehicle_type` | joined |
| `main_driver` | joined |
| `distance_km` | `work_order.actual_distance_km` |
| `customer_name` | joined via Order |
| `direct_cost` | `work_order.cost` |
| `revenue` | `work_order.display_revenue` |
| `contribution_margin` | computed |
| `contribution_margin_pct` | computed |
| `cost_source` | `cpk_formula` (close-time compute) or `actual_cost` (ADR-043 override) |

**Run metadata:** window dates, row count, grand totals (Σ direct_cost, Σ revenue, Σ margin), average margin %, count of negative-margin rows, count of zero-revenue rows.

## Render

**XLSX layout** — single sheet sorted by `driving_started_at`. Negative margins in red. Summary footer with grand totals. Header row frozen.

If `include_negative_margin_only=true`, the sheet is named "Losing Trips" instead of "WO P&L".

## Related

- [[ADR-069 — Reports Module]]
- [[Report — WO Burdened P&L]] — the burdened counterpart
- [[Integration — Order × Cost Ledger]]
- [[Integration — Order × Work Order]]
- [[ADR-005 — Finance vs Operations Cost Views]]
- [[ADR-006 — Revenue Lives on Order, Not Work Order]]
- [[ADR-033 — Work Order Date Anchored on driving_started_at]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
