# Report — Revenue by Customer

#module/reports #status/active

> Revenue, order count, average order value, and AR aging per customer across a window. The customer-side P&L companion to [[Report — WO P&L]] (which is per-trip) and [[Report — WO Burdened P&L]] (which is fully-loaded per-trip). Replaces the old `report-customer-summary` view.

## Purpose

Sales and finance need a customer-level view answering:

- "Who are our top revenue customers this quarter?"
- "Which customers are aging out on payment?"
- "How does average order value trend per customer over time?"

This was previously two reports in the old system (`ReportCustomerSummary` + `CustomerSummaryDetails`). They're folded here — the same definition produces either a top-N summary or a single-customer drilldown depending on params.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `revenue_by_customer` |
| `name` | "Revenue by Customer" |
| `permission_scope` | `REPORT.revenue_by_customer.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Order date lower bound (inclusive) |
| `to` | date | yes | — | Order date upper bound (inclusive) |
| `customer_id` | int | no | — | If set, return one customer's detail; otherwise return all customers |
| `include_zero_revenue` | bool | no | `false` | Include customers with orders in window but zero billable revenue (cancelled, full credit-noted) |
| `sort_by` | enum | no | `total_revenue` | `total_revenue`, `order_count`, `ar_total`, `customer_name` |
| `sort_desc` | bool | no | `true` | Descending sort by default |

## Compute

Per customer, sum across the window:

```
total_revenue       = Σ order.billable_revenue WHERE order.order_date ∈ [from, to]
order_count         = COUNT(orders in window)
average_order_value = total_revenue / order_count
last_order_date     = MAX(order.order_date in window)
```

AR aging buckets read from [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] — invoice + credit note net per customer, bucketed by `(today - invoice.due_date)`:

| Bucket | Range |
|---|---|
| `ar_current` | `due_date >= today` |
| `ar_30` | `1..30 days overdue` |
| `ar_60` | `31..60 days overdue` |
| `ar_90` | `61..90 days overdue` |
| `ar_90_plus` | `> 90 days overdue` |

`ar_total = sum of buckets`. AR is **not** windowed by report `from`/`to` — it's always "as of now," since aging is point-in-time.

## Edge Cases

**Customer has no orders in window but has open AR from prior periods.** Included only if `include_zero_revenue=true`. Otherwise filtered out — the report is "active customers in window," not "everyone with a balance."

**Customer with full credit-note reversal** (revenue = 0 net). Same handling as above.

**Cancelled orders.** Per [[ADR-006 — Revenue Lives on Order, Not Work Order]], cancelled orders have `billable_revenue = 0`. They count in `order_count` only if not soft-deleted.

**`customer_id` not found.** `ValidationError`.

## Output Schema

| Column | Type | Source |
|---|---|---|
| `customer_id` | int | `customer.id` |
| `customer_name` | string | `customer.name` |
| `order_count` | int | count of orders in window |
| `total_revenue` | decimal | Σ `order.billable_revenue` |
| `average_order_value` | decimal | `total_revenue / order_count` (null if zero) |
| `first_order_date` | date | MIN(order_date) in window |
| `last_order_date` | date | MAX(order_date) in window |
| `last_payment_date` | date | MAX(`payment.received_at`) ever — not windowed |
| `ar_current` | decimal | bucketed AR |
| `ar_30` | decimal | bucketed AR |
| `ar_60` | decimal | bucketed AR |
| `ar_90` | decimal | bucketed AR |
| `ar_90_plus` | decimal | bucketed AR |
| `ar_total` | decimal | sum of buckets |
| `days_since_last_payment` | int | computed from `last_payment_date` |

**Run metadata:** window dates, sort key, total rows, grand totals (sum of revenue, order count, AR across all rows).

## Render

**XLSX layout** — single sheet, sorted per `sort_by`. Grand totals in a footer row. AR buckets formatted with thousand separators and conditional formatting (red on `ar_90_plus > 0`).

For single-customer mode (`customer_id` set), a second sheet lists the customer's orders in window: order_code, order_date, status, billable_revenue, paid_amount, outstanding.

## Related

- [[ADR-069 — Reports Module]]
- [[ADR-006 — Revenue Lives on Order, Not Work Order]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
- [[ADR-007 — PriceRule Mirrors CostRule]]
- [[Integration — Order × Cost Ledger]]
