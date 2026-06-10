# AR — Customer Invoicing

#module/billing #status/active

> The AR flow turns closed [[Order]]s into [[Customer Invoice]] documents that get issued to customers, drawn down by inbound [[Payment]]s, and aged via computed-on-read reports.

## Source contract

The single input is `Order.billable_revenue`. This number is already computed by [[Order Management — Overview]] per [[ADR-011 — Partial Invoice Policy per Customer]]:

- For `all_or_nothing` policy: `billable_revenue = order.revenue` if all eligible drops are `done`, else `0`.
- For `per_stop` policy: `billable_revenue = Σ order_location.allocated_share` for done drops.
- For manual close: operator-set value.

AR does not recompute. It snapshots `billable_revenue` at draft-line creation and freezes it at issue.

## Eligibility

An Order is eligible for AR invoicing when:

- `Order.status` is in `{ completed, closed_partial, manual_close }` — the operational lifecycle has finished
- `Order.billable_revenue > 0`
- The Order is not already on an issued (or open-draft) `CustomerInvoiceLine`

The operator selects a customer + period; the system shows all eligible Orders for that customer in that period and lets the operator choose which to include. Default = include all.

## Lifecycle

```
[Pick customer + period]
    ↓ operator
Eligible-orders picker (excludes already-invoiced orders)
    ↓ select orders → "Create Draft Invoice"
CustomerInvoice (draft)
    ├─ Lines: one per Order, amount = billable_revenue snapshot
    ├─ subtotal = Σ lines.amount
    ├─ vat_rate, vat_amount, total_amount computed from customer's VAT settings
    ↓ operator may add / remove lines, edit dates, change VAT rate
    ↓ "Issue"
CustomerInvoice (issued)
    ├─ invoice_code generated
    ├─ issued_at = now
    ├─ due_date set per customer payment_terms (default = +30 days)
    ↓
    ├──→ [counterparty payment received]
    │       Payment(direction=inbound, document_type=customer_invoice, ...)
    │       paid_amount catches up to total_amount → status = paid
    │
    └──→ [dispute / error]
            CreditNote(original_document_id=this) → reduces effective owed amount
```

Statuses:
- `draft` — editable, no `issued_at`
- `issued` — locked, awaiting payment
- `partially_paid` — `0 < paid_amount < total_amount`
- `paid` — `paid_amount >= total_amount`
- `credit_noted` — fully credited (settled by credit note rather than cash)
- `cancelled` — cancelled before any payment / credit
- (never stored — all derived; see [[ADR-050]])

## Period semantics

The document's `period_from..period_to` is the operator-chosen span of the Orders being invoiced. Typically a calendar month. The system uses this period to:

- Filter eligible Orders (Order's `closed_at` falls within period)
- Display on the invoice header ("Invoice for services rendered: 2026-04-01 to 2026-04-30")

Periods may overlap across invoices for the same customer (rare but allowed) — the eligibility filter is by Order, not by date alone, so an Order is included on at most one issued invoice.

## Lines

```
CustomerInvoiceLine
───────────────────
line_id              PK
customer_invoice_id  FK
order_id             FK → m_order  (snapshot reference)
order_code           string (denormalised for display, frozen)
description          string (default = "Service for {date} — {locations}")
amount               decimal (snapshot of order.billable_revenue at draft)
notes                text
```

Description default is auto-built from the Order's WorkOrder routes / dates. Operator can edit while draft.

### What about per-stop detail?

The customer's tax invoice typically lists one line per Order, not per stop. Per-stop detail is available in the Order itself (drill-down). v1 keeps lines per-Order; if a customer needs per-stop billing for partial-policy invoices, the description can be elaborated.

## VAT

Per [[ADR-052]]:
- VAT rate snapshotted at draft creation from `Customer.vat_rate_override` ?? tenant default
- `vat_exempt = true` → `vat_rate = 0`
- Locked at issue
- VAT-registered customers must have `vat_id` populated (validation warning, not block, in v1)

## Payment matching

Manual in v1. Operator records:
- `amount` — exact amount received (may be less than total for partial)
- `paid_at` — when received
- `method` — bank_transfer / cash / cheque
- `reference_no` — bank slip ref, cheque number
- `notes` — free text

`Payment` row created; document `paid_amount` recomputes; status follows.

## Credit notes (AR)

Per [[ADR-051]]:
- Issued against an issued (not draft) invoice
- Document number sequenced separately (`CN-2026-XXXX`)
- Auto-creates a `Payment(method=credit_note, direction=outbound)` to settle the original

Reasons: `disputed | duplicate | error | goodwill | other`. Operator picks one.

## Aging report

Computed-on-read:

```
For each issued, non-paid, non-cancelled CustomerInvoice:
    days_overdue = max(0, today - due_date)
    bucket =
      "current"   if today <= due_date
      "1-30"      if 1..30
      "31-60"     if 31..60
      "61-90"     if 61..90
      "90+"       otherwise

Group by bucket; sum (total_amount - paid_amount).
```

No materialised table — recompute per request. See [[ADR-002]].

## UX outline

### Customer Invoice list
- Filters: customer, status, issued date range, due date range, overdue (computed)
- Columns: invoice_code | customer | period | total | paid | balance | status | days_overdue (if applicable)
- Action: Create new

### Create draft
- Pick customer (typeahead)
- Pick period (date range, defaults to current month)
- Eligible Orders table appears: order_code, dates, locations, billable_revenue, [include checkbox]
- Already-invoiced Orders for this customer in this period shown grey-out with link to the existing invoice
- "Create Draft" → goes to detail screen

### Detail (draft)
- Editable: lines, period, due_date, vat_rate, notes
- "Issue" button (with confirmation modal — see [[ADR-051]])
- "Delete" button (only while draft, no payments)

### Detail (issued)
- Read-only document body
- Payments section (list of recorded payments + "Record Payment" button)
- Credit notes section (list + "Issue Credit Note" button)
- Status banner shows `issued / partially_paid / paid / credit_noted / cancelled`
- Days-overdue indicator if past due_date and not paid

## Endpoints (proposed)

| Method | Path | Purpose |
|---|---|---|
| GET  | `/api/customer_invoices` | List, filter by customer/status/period/overdue |
| GET  | `/api/customer_invoices/<id>` | Detail |
| GET  | `/api/customers/<id>/eligible_orders?from=&to=` | Orders billable for a customer in a period |
| POST | `/api/customer_invoices` | Create draft |
| PUT  | `/api/customer_invoices/<id>` | Edit draft (lines, period, vat_rate, notes) |
| POST | `/api/customer_invoices/<id>/issue` | Draft → issued |
| POST | `/api/customer_invoices/<id>/cancel` | Cancel (only if no payments) |
| DELETE | `/api/customer_invoices/<id>` | Delete (only while draft) |
| POST | `/api/customer_invoices/<id>/payments` | Record inbound payment |
| POST | `/api/customer_invoices/<id>/credit_notes` | Issue credit note |
| GET  | `/api/ar_aging?as_of=` | Aging report (computed) |

## Related

- [[Billing — Overview]]
- [[Customer Invoice]] · [[Credit Note]] · [[Payment]]
- [[Order]] · [[Customer]]
- [[ADR-050]] · [[ADR-051]] · [[ADR-052]]
- [[ADR-006 — Revenue Lives on Order, Not Work Order]]
- [[ADR-011 — Partial Invoice Policy per Customer]]
- [[Integration — AR × Order Mgmt]] (to be written)
