# Report — Driver Revenue

#module/reports #status/active

> Revenue contribution per driver across a period. The earning-side complement to [[Report — Driver Utilisation]] (the time-side). Used for driver performance review, bonus calculation, and "who's bringing in the money" conversations.

## Purpose

Driver economics has two distinct questions:

- "How much of the driver's available time was used?" → [[Report — Driver Utilisation]]
- "How much revenue did the driver bring in?" → this report

A high-utilisation driver running low-revenue routes is not the same as a low-utilisation driver running premium routes. Both lenses are needed.

Replaces the old system's `EmployeeRevenueSummary` view.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `driver_revenue` |
| `name` | "Driver Revenue" |
| `permission_scope` | `REPORT.driver_revenue.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Period start (anchored on `wo.driving_started_at`) |
| `to` | date | yes | — | Period end |
| `driver_id` | int | no | — | Single-driver drilldown |
| `credit_helpers` | bool | no | `false` | If true, helpers ([[ADR-012 — Multi-Driver Work Order (Main + Helpers)]]) also receive revenue credit, split equally with main |

## Revenue Allocation

Per [[ADR-006 — Revenue Lives on Order, Not Work Order]], revenue is on the Order. `wo.display_revenue` is the WO's allocated share (Σ `order_location.allocated_share` for done drops).

For driver attribution, the default rule:

- **Main driver** gets full `wo.display_revenue` credit
- **Helper drivers** get no revenue credit (their participation is recognised in utilisation, not revenue)

When `credit_helpers=true`:

- Revenue is split equally among main + helpers: each gets `wo.display_revenue / (1 + helper_count)`
- This is for the "team bonus" reading where helpers share in the revenue they helped earn

The default (no helper credit) matches the operational reality where the main driver "owns" the trip. The opt-in is the fair-share reading. Both are defensible; the report makes the choice explicit and stores it in the run metadata.

## Compute

Per driver, in window:

```
wo_count           = COUNT(WOs where driver is main, OR helper if credit_helpers)
distance_km        = Σ wo.actual_distance_km (driver's share if credit_helpers, else full)
revenue            = Σ allocated revenue per the rule above
direct_cost_share  = Σ allocated direct cost (same allocation key as revenue, for margin views)
margin_attributed  = revenue − direct_cost_share
avg_revenue_per_wo = revenue / wo_count
revenue_per_km     = revenue / distance_km
revenue_per_hour   = revenue / hours_allocated  (from [[Report — Driver Utilisation]] formula)
```

## Edge Cases

**Driver with zero WOs in window.** Excluded unless `driver_id` was set explicitly. The driver utilisation report is the place for "who's idle" — this one is the revenue lens.

**Cancelled / unbilled WOs.** WOs whose order has `billable_revenue=0` (cancelled, fully credit-noted) contribute zero revenue but still count in `wo_count` if `driving_started_at` is in window. This is honest — the driver did the work; the company just doesn't get paid for it.

**Cross-month WO.** Anchored on `driving_started_at`. Standard discipline.

**Subcontractor-driven WO.** No internal driver — does not appear in this report.

**Mismatched main/helper allocation across the window.** A WO may have driver A as main, B as helper. Default rule: A gets all revenue. With `credit_helpers=true`: 50/50. Footer notes the count of multi-driver WOs in the window so the reader knows how sensitive the numbers are to the toggle.

## Output Schema

| Column | Type | Source |
|---|---|---|
| `driver_id` | int | |
| `driver_name` | string | |
| `wo_count` | int | |
| `distance_km` | decimal | Σ (driver's share) |
| `hours_allocated` | decimal | from utilisation formula |
| `revenue` | decimal | Σ allocated |
| `direct_cost_share` | decimal | Σ allocated |
| `margin_attributed` | decimal | computed |
| `margin_pct` | decimal | margin / revenue |
| `avg_revenue_per_wo` | decimal | computed |
| `revenue_per_km` | decimal | computed |
| `revenue_per_hour` | decimal | computed |
| `as_main_count` | int | WOs where driver was main |
| `as_helper_count` | int | WOs where driver was helper (only when `credit_helpers=true`) |

**Run metadata:** allocation rule used (helper credit on/off), team-wide totals, average revenue per driver, count of multi-driver WOs in window.

## Render

**XLSX layout** — single sheet sorted by `revenue` descending. Margin column conditional-formatted (negative red). Summary footer with team totals and the allocation-rule statement: `"Helper drivers credited: {true|false}"`.

For single-driver drilldown, second sheet lists WOs with per-trip revenue and the driver's role on each.

## Related

- [[ADR-069 — Reports Module]]
- [[Report — Driver Utilisation]] — the time-side complement
- [[ADR-006 — Revenue Lives on Order, Not Work Order]]
- [[ADR-012 — Multi-Driver Work Order (Main + Helpers)]]
- [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[Integration — Order × Work Order]]
- [[Integration — Driver × Cost Ledger]]
