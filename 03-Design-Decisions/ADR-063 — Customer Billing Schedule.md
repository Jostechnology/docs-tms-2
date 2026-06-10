# ADR-063 — Customer Billing Schedule

#decision #module/order-management #module/billing #status/accepted

## Status

Accepted. Introduces an explicit, per-[[Customer]] **billing schedule** — the rules that determine *when* a closed [[Order]] becomes eligible to appear on a [[Customer Invoice]] draft and when the operator is expected to issue that invoice. This is distinct from `Customer.payment_terms_days`, which governs how long *after* an invoice is issued the customer must pay (per [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]). The two axes are independent and both flow into the dashboard pipeline introduced in [[ADR-062 — Per-Module Dashboards with Tiered Cache]].

## Context

Today the AR flow has one knob — `Customer.payment_terms_days`, which sets `due_date` at issue. There is no concept of *when* an order becomes invoice-eligible. The operator decides ad-hoc:

- "Customer A closed an order yesterday — should I bill now? Or wait?"
- "Customer B always asks me to send the invoice between the 1st and 10th of the month for everything I delivered last month — am I inside that window today?"
- "Customer C does a weekly batch — did I send Friday's already?"

Without an explicit schedule, the team relies on tribal knowledge and a spreadsheet of "remember to bill X on Y." Misses cost real money — a missed billing window can mean a 30-day cash-flow delay because the next window doesn't open until next month.

Three forces shape the need for an explicit schedule:

1. **Operators are forgetting.** Manual billing-cycle tracking does not scale past ~20 customers. As the customer count grows, "I forgot to invoice them this month" becomes a recurring cause of overdue cash.
2. **Customers have stable, well-known patterns.** Thai B2B logistics customers almost always bill on a fixed cadence — "วางบิลทุกวันที่ 1-10," weekly on Fridays, or per-order immediate. The pattern is set in the contract; it just needs a place to live.
3. **The finance dashboard already has the rails.** [[ADR-062 — Per-Module Dashboards with Tiered Cache]] introduced the finance dashboard, the per-module cache invalidation pattern, and the conventions for KPI / list payload sections. Adding "orders ready to invoice" widgets fits naturally as additional dashboard sections, not a new module.

The schedule needs to express common patterns without forcing the operator to choose between expressiveness and clarity. Six mode classes cover the vast majority of real-world arrangements; an open-ended `on_demand` escape hatch covers the rest.

## Decision

**Each [[Customer]] gets two new fields — `billing_schedule_mode` (enum) and `billing_schedule_config` (JSON) — that together define a deterministic per-order eligibility function `is_order_eligible_for_invoicing(order, as_of_date) -> (bool, reason)`. The finance dashboard surfaces three new sections — Ready to Invoice, Closing Window, and Overdue to Invoice — driven by this function. Schedule semantics are evaluated in Bangkok local time per [[bangkok_now]] convention.**

### Schedule Modes

Seven modes, ordered from "no schedule" to "most prescriptive":

| Mode | Meaning | Config keys |
|---|---|---|
| `immediate` | Order is eligible the moment it closes. Operator should invoice ASAP. | `{}` |
| `delay_days` | Eligible `N` days after the order's `completion_date`. Cooling-off period for disputes. | `{ "days_after_completion": int }` |
| `monthly_window` | Operator issues invoices once per month between day X and day Y of the issuing month. Covers a configurable prior period. | `{ "window_start_day": 1..28, "window_end_day": 1..31, "covers": "previous_month" \| "current_month" \| "previous_cutoff_to_cutoff" }` |
| `nth_of_month` | Cut-off on day X of each month. Orders completed up to (and including) day X become eligible on day Y (≥ X). | `{ "cutoff_day": 1..31, "issue_day": 1..31 }` |
| `bi_weekly` | Twice a month on fixed days. Default: 1st and 16th. Each issuance covers orders since the prior issuance. | `{ "issue_days": [1, 16] }` (exactly two ints) |
| `weekly` | Once per week on a fixed weekday. Covers prior calendar week (Mon-Sun). | `{ "weekday": 1..7 }` (ISO weekday — Mon=1, Sun=7) |
| `on_demand` | No schedule. Operator decides per-customer per-event. Eligible immediately. | `{}` |

`on_demand` is the escape hatch for VIP / negotiated customers and the migration default for existing rows (so historical customers keep working unchanged).

### Coverage / Period Semantics

For modes that issue in batches (`monthly_window`, `nth_of_month`, `bi_weekly`, `weekly`), the issued [[Customer Invoice]] covers a specific date range. That range materialises as `period_from` and `period_to` on the invoice — fields that already exist on `t_customer_invoice` and are used by the existing draft flow.

| Mode | period_from (inclusive) | period_to (inclusive) |
|---|---|---|
| `monthly_window` covers=`previous_month` | 1st day of prior month | last day of prior month |
| `monthly_window` covers=`current_month` | 1st day of current month | day before `window_start_day` (rolling tail) |
| `monthly_window` covers=`previous_cutoff_to_cutoff` | day after prior `window_end_day` | day before current `window_start_day` |
| `nth_of_month` | day after prior `cutoff_day` | current `cutoff_day` |
| `bi_weekly` | day after prior issue_day | day before current issue_day |
| `weekly` | most recent Monday before current weekday | day before current weekday |

For `immediate` and `delay_days` the order is invoiced individually and the invoice covers exactly that order's `completion_date` (single-day `period_from == period_to`).

Month-end clamping: if `window_end_day = 31` and the month has 30 days, clamp to the last actual day of the month. Same for `cutoff_day` and `issue_day`.

### Eligibility Function

A single pure function `is_order_eligible_for_invoicing(order, as_of_date) -> (eligible: bool, reason: str)` lives in `app/services/billing_schedule_service.py` and is the only place that interprets the schedule.

It returns:

- `(True, "")` — order is eligible as of `as_of_date`
- `(False, reason)` — not yet eligible, with a human-readable Thai reason for UI display

Decision logic per mode:

- `immediate` — eligible iff order is closed (`status` is one of the closure-type statuses per [[ADR-006 — Revenue Lives on Order, Not Work Order]])
- `delay_days` — eligible iff closed AND `as_of_date >= completion_date + N days`
- `monthly_window` — eligible iff closed AND `as_of_date` is within `[window_start_day, window_end_day]` of the current month AND order's `completion_date` is inside the coverage period
- `nth_of_month` — eligible iff closed AND `as_of_date >= current_month.issue_day` AND order's `completion_date <= current_month.cutoff_day` (or last month's if before current cutoff)
- `bi_weekly` — eligible iff closed AND `as_of_date` is on or after the most recent `issue_day` AND order's `completion_date` is within that issuance's coverage range
- `weekly` — eligible iff closed AND today is the configured weekday or later in the same week AND order's `completion_date` is within that week's coverage
- `on_demand` — eligible iff closed

The function never makes an "issued vs not issued" judgement — that's the existing `customer_invoice_repository.get_eligible_orders` job. Eligibility is purely "is this order *ready* to appear in a draft today."

### Dashboard Surfaces

Three new payload sections on `GET /api/finance/dashboard` (per [[ADR-062]]), under a top-level `billing_pipeline` key:

```json
"billing_pipeline": {
  "ready_to_invoice": [
    {
      "customer_id": ...,
      "customer_code": ...,
      "customer_name": ...,
      "schedule_mode": "monthly_window",
      "order_count": 12,
      "total_amount": "...",
      "earliest_completion_date": "...",
      "latest_completion_date": "..."
    },
    ...
  ],
  "closing_window": [
    {
      "customer_id": ...,
      "schedule_mode": "monthly_window",
      "window_end_date": "2026-05-10",
      "days_remaining": 2,
      "uninvoiced_order_count": 12,
      "total_amount": "..."
    },
    ...
  ],
  "overdue_to_invoice": [
    {
      "customer_id": ...,
      "schedule_mode": "monthly_window",
      "missed_window_end_date": "2026-04-10",
      "days_overdue": 31,
      "uninvoiced_order_count": 8,
      "total_amount": "..."
    },
    ...
  ]
}
```

**Ready to Invoice** — orders for which `is_order_eligible_for_invoicing(order, today) == (True, _)` AND that have not yet been included in an issued / drafted invoice. Grouped by customer.

**Closing Window** — only relevant for window-based modes (`monthly_window`, `nth_of_month`, `bi_weekly`, `weekly`). Triggers when the issuing window's end is ≤ 3 days away and the customer has uninvoiced eligible orders. Cleared once the customer has been invoiced for that window OR the window closes.

**Overdue to Invoice** — customer's issuing window has *passed* and uninvoiced eligible orders remain. The operator missed the cycle. Surfaces as a red row; matches the dashboard's existing aging-overdue visual convention.

For `immediate`, `delay_days`, and `on_demand`, only the **Ready to Invoice** widget applies. Closing Window and Overdue widgets are no-ops for those modes (no defined cycle to be late on).

### Cache + Invalidation

Per [[ADR-062 — Per-Module Dashboards with Tiered Cache]] conventions:

- `billing_pipeline` is part of the finance dashboard payload — same cache key, same tiered TTL (5 min overview / 60 s filtered).
- The eligibility function reads `Order.status`, `Order.completion_date`, and `Customer.billing_schedule_*`. Writes that change those fields bust `dashboard:finance:*`:
  - Order closure / re-open (already wired)
  - Order completion_date edit (already wired via order_service write paths)
  - Customer billing schedule edit — new bust point in `customer_service.update_customer` after commit
- Existing AR writers (`customer_invoice_service.issue_invoice`, `cancel_invoice`) already bust the pattern; once an invoice is issued for orders in a window, those orders disappear from `ready_to_invoice` on next dashboard refresh automatically.

### Data Model

```sql
ALTER TABLE m_customer ADD COLUMN billing_schedule_mode ENUM(
  'immediate', 'delay_days', 'monthly_window', 'nth_of_month',
  'bi_weekly', 'weekly', 'on_demand'
) NOT NULL DEFAULT 'on_demand';

ALTER TABLE m_customer ADD COLUMN billing_schedule_config JSON NOT NULL DEFAULT (JSON_OBJECT());
```

Migration backfills all existing customers to `on_demand` with empty config — preserves current "operator decides" behaviour exactly. No customer is forced into a new schedule without explicit opt-in.

Python `Enum` mirror:

```python
class BillingScheduleMode(enum.Enum):
    IMMEDIATE = 'immediate'
    DELAY_DAYS = 'delay_days'
    MONTHLY_WINDOW = 'monthly_window'
    NTH_OF_MONTH = 'nth_of_month'
    BI_WEEKLY = 'bi_weekly'
    WEEKLY = 'weekly'
    ON_DEMAND = 'on_demand'
```

Column declared with `values_callable=lambda x: [m.value for m in x]` per the convention established when fixing `SystemSettingValueType` and the Payment enums — values stored lowercase to match the MySQL ENUM literals.

### Config Validation

`billing_schedule_config` is JSON, so the database can't enforce shape. Validation lives in `customer_service.update_customer` and rejects malformed config at the service boundary:

| Mode | Required keys | Constraints |
|---|---|---|
| `immediate`, `on_demand` | none | config must be `{}` |
| `delay_days` | `days_after_completion` | int, 0..90 |
| `monthly_window` | `window_start_day`, `window_end_day`, `covers` | start/end ints 1..31, start ≤ end, covers in allowed enum |
| `nth_of_month` | `cutoff_day`, `issue_day` | ints 1..31, `issue_day >= cutoff_day` OR `issue_day` interpreted as "next month" if smaller |
| `bi_weekly` | `issue_days` | list of exactly two ints, both 1..28, distinct |
| `weekly` | `weekday` | int 1..7 (ISO weekday) |

Validation raises `ValidationError` with a Thai message ("รูปแบบรอบวางบิลไม่ถูกต้อง: ...").

### Timezone

All date math evaluates in Asia/Bangkok per `bangkok_now()`. Eligibility is day-granular — no hour boundary semantics. A schedule of "invoice on the 1st" means "any time during the 1st of the month in Bangkok local."

### Holidays + Weekends

Schedules ignore holidays and weekends. If `weekday=1` (Monday) lands on a public holiday, eligibility is still "from Monday onward" — the operator processes it whenever convenient. Adding holiday-aware scheduling is out of scope; the dashboard's Closing Window widget gives 3 days of grace which is sufficient buffer for any single-day holiday.

### Per-Order Override

Not added in v1. If a specific order needs a different schedule than the customer default (rare), operators can:

1. Issue manually via `on_demand` action — every mode allows manual override of "this order is eligible right now"
2. Or wait until a future ADR adds `Order.billing_schedule_override` (JSON) if real demand emerges

Starting without per-order overrides keeps the model simple and the dashboard payload small. Forecast: the override field is added only if a specific customer asks for split-schedule behaviour repeatedly.

### Frontend Surface

Two new pieces of UI:

1. **Customer edit modal** — schedule picker section. Mode dropdown reveals mode-specific config inputs (number for `delay_days`, two day pickers for `monthly_window`, etc.). Lives in the existing `AddEditCustomerModal`.
2. **Finance dashboard** — three new card / list sections rendered from `data.billing_pipeline.*`. Click-through to a filtered AR draft creation page with the customer's eligible orders preselected.

Both new sections in the dashboard follow the same `card card-flush border-0 shadow-sm` pattern + `react-bootstrap` table conventions already used in the Top Overdue tables.

## Consequences

- **Good:** Operators stop forgetting billing cycles. Cash flow becomes deterministic at the customer-cadence level.
- **Good:** The schedule is contractual data, stored once on the master record, applied consistently everywhere. No more "remember to check the spreadsheet" tribal knowledge.
- **Good:** Existing customers default to `on_demand` — no behaviour change for migration; opt-in per customer.
- **Good:** All seven modes share one eligibility function — adding a future mode (e.g. quarterly) is a single branch addition.
- **Good:** Dashboard widgets close the loop — operator sees what's ready, what's about to close, what's been missed. The "missed window" alert is what prevents the cash-flow loss this ADR is built around.
- **Good:** JSON config keeps the model open for future modes without schema churn; service-layer validation keeps it safe.
- **Good:** Independent from `payment_terms_days` — schedule (when to issue) and terms (when to be paid) compose freely.
- **Tradeoff:** Seven modes is a wide test surface. Each mode needs unit tests for the eligibility function across boundary conditions (month-end clamping, weekday wraparound, leap years). Accepted: the cost is mechanical test-writing, not architectural complexity.
- **Tradeoff:** JSON config can be set malformed by direct DB edit; the validator only fires on service-layer writes. Operators editing JSON via the UI are protected; rogue SQL is not. Same risk profile as any JSON config field; acceptable.
- **Tradeoff:** Closing Window and Overdue widgets only make sense for cyclical modes. For `immediate` / `delay_days` / `on_demand` customers, those widgets show nothing — which is correct but might confuse new operators. Mitigation: widget shows empty-state copy explaining "ลูกค้าที่มีรอบวางบิล" so the absence is explained.
- **Tradeoff:** Holiday handling is left to operator judgement. Acceptable for v1 — the grace window built into the Closing Window alert (3 days) is wider than any single Thai public holiday.
- **Tradeoff:** Per-order override not in v1. Some negotiated cases may require manual intervention until the override field lands.

## Related

- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] — defines the AR document model that this schedule front-loads
- [[ADR-011 — Partial Invoice Policy per Customer]] — orthogonal axis ([[Invoice Policy]] = what to do when some lines are incomplete; this ADR = when to even start)
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — closure semantics that gate eligibility
- [[ADR-062 — Per-Module Dashboards with Tiered Cache]] — the dashboard pattern these widgets plug into
- [[ADR-002 — Compute on Read, Cache When Needed]] — `is_order_eligible_for_invoicing` is the canonical compute-on-read function this ADR adds
