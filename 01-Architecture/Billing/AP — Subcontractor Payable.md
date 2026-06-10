# AP — Subcontractor Payable

#module/billing #status/active

> The AP flow records what we owe each subcontractor for trips their tractors performed, draws down via outbound [[Payment]]s, and ages the unpaid balance.

## Source contract

The single input is the cost of [[Work Order]]s where the active tractor is sub-contracted (`Vehicle.ownership = sub_contracted`). For these WOs, `WorkOrder.cost` is computed via [[Subcontractor Rate]] resolution at WO close — see [[Cost Ledger — Overview]] Layer 3.

AP does not recompute the trip cost. It snapshots `WorkOrder.cost` (or, for AP-relevant cases, the sub-rate-derived figure) into a [[Subcontractor Bill]] line at draft time and freezes it at issue.

> **Note:** the WO cost computation for sub-driven WOs uses sub rates (per-trip / per-km / fixed table), not the in-house cost stack (CPK + driver salary share + variable buckets). The AP snapshot is the same number that's recorded in `WorkOrder.cost` at close.

## Eligibility

A Work Order is eligible for AP billing when:

- The active tractor on the WO has `ownership = sub_contracted`
- `WorkOrder.status` is in `{ completed, closed_partial }`
- `WorkOrder.cost > 0`
- The WO is not already on an issued (or open-draft) `SubcontractorBillLine`

The operator selects a subcontractor + period; the system shows all eligible WOs for that sub in that period.

## Lifecycle

```
[Pick subcontractor + period]
    ↓ operator
Eligible-WOs picker (excludes already-billed WOs)
    ↓ select WOs → "Create Draft Bill"
SubcontractorBill (draft)
    ├─ Lines: one per WO, amount = WorkOrder.cost snapshot
    ├─ subtotal = Σ lines.amount
    ├─ vat_rate, vat_amount, total_amount per sub's VAT settings
    ↓ operator may add / remove lines, edit dates, add adjustments
    ↓ "Issue"
SubcontractorBill (issued)
    ├─ bill_code generated
    ├─ issued_at = now
    ├─ due_date set per sub's payment_terms (default = +30 days)
    ↓
    ├──→ [we pay sub]
    │       Payment(direction=outbound, document_type=subcontractor_bill, ...)
    │       paid_amount catches up to total_amount → status = paid
    │
    └──→ [dispute / error]
            CreditNote(original_document_id=this) → reduces effective owed amount
```

Statuses (computed, see [[ADR-050]]):
- `draft` / `issued` / `partially_paid` / `paid` / `credit_noted` / `cancelled`

## Sub's invoice vs. ours

In practice, the subcontractor will issue **their** invoice to **us**. Their invoice number is what their accounts use; ours (`bill_code`) is what our accounts use. We capture both:

```
SubcontractorBill
─────────────────
bill_code               string (our doc number, e.g. AP-2026-0001)
counterparty_reference  string (the sub's invoice number — input field)
counterparty_doc_url    string (optional, link to sub's PDF if uploaded)
```

This means a sub's invoice maps 1:1 to our `SubcontractorBill`. We don't sum multiple sub invoices into one of ours; if the sub issues two invoices for the period, we record two AP bills.

> **Workflow variant:** some operators prefer to **proactively bill** subs (i.e. we issue them our own statement of what we owe and pay against that). In this mode `counterparty_reference` is null. v1 supports both modes via the optional field — operator decides.

## Lines

```
SubcontractorBillLine
─────────────────────
line_id              PK
subcontractor_bill_id FK
work_order_id        FK → m_work_order
work_order_code      string (denormalised, frozen)
description          string (default = "Trip {date}: {route summary}")
amount               decimal (snapshot of WorkOrder.cost)
notes                text
```

The default description is auto-built from the WO's date + route (origin → destination) for display on the bill.

### Adjustment lines

The operator may add lines that aren't tied to a WO — e.g. a fuel-price escalation surcharge agreed with the sub, or a deduction for a damage claim:

```
SubcontractorBillLine(work_order_id = NULL,
                      description = "April fuel surcharge",
                      amount = 1500)
```

These count toward the subtotal normally. Used sparingly.

## VAT

Per [[ADR-052]]:
- VAT rate from `Subcontractor.vat_rate_override` ?? tenant default (typically 7%)
- VAT-exempt subs: `vat_rate = 0`
- Locked at issue

## Payment matching

Outbound. Operator records:
- `amount`, `paid_at`
- `method` — bank_transfer / cash / cheque
- `reference_no` — our bank slip / cheque number
- `notes`

`Payment(direction=outbound)` row created; status follows.

### Withholding tax (#v2)

For Thailand, transport services from corporate subs typically carry 1% WHT. v1 records the gross amount we pay (`Payment.amount = full bill total`); WHT remittance is out-of-band. v2 may add `wht_amount` on `Payment` rows. See [[ADR-052]] for deferral.

## Credit notes (AP)

Per [[ADR-051]]:
- Issued against an issued (not draft) bill
- Reasons: `disputed | duplicate | error | goodwill | other`
- Auto-creates a `Payment(method=credit_note, direction=inbound)` to settle our liability

The "inbound" direction here means the credit reduces what we owe — flip of the original outbound flow.

## Aging report

Same shape as AR aging:

```
For each issued, non-paid, non-cancelled SubcontractorBill:
    days_overdue = max(0, today - due_date)
    bucket = current | 1-30 | 31-60 | 61-90 | 90+
Group by bucket; sum balance.
```

For AP this is a "what we owe" report — overdue means we're late paying.

## UX outline

### List
- Filters: subcontractor, status, issued range, due range, overdue
- Columns: bill_code | sub | period | total | paid | balance | status | days_overdue
- Action: Create new

### Create draft
- Pick subcontractor (typeahead)
- Pick period (date range)
- Eligible WOs table: wo_code, date, vehicle (sub-tractor plate), route, cost, [include]
- Already-billed WOs grey-out with link
- Optional: enter `counterparty_reference` upfront if the operator already has the sub's invoice in hand
- "Create Draft"

### Detail (draft)
- Editable: lines (incl. add adjustment line), period, due_date, vat_rate, counterparty_reference, notes
- "Issue" → confirmation modal

### Detail (issued)
- Read-only body
- Payments + "Record Payment"
- Credit notes + "Issue Credit Note"
- Counterparty doc link if uploaded

## Endpoints (proposed)

| Method | Path | Purpose |
|---|---|---|
| GET  | `/api/subcontractor_bills` | List |
| GET  | `/api/subcontractor_bills/<id>` | Detail |
| GET  | `/api/subcontractors/<id>/eligible_work_orders?from=&to=` | Sub-tractor WOs eligible for billing |
| POST | `/api/subcontractor_bills` | Create draft |
| PUT  | `/api/subcontractor_bills/<id>` | Edit draft |
| POST | `/api/subcontractor_bills/<id>/issue` | Draft → issued |
| POST | `/api/subcontractor_bills/<id>/cancel` | Cancel (no payments) |
| DELETE | `/api/subcontractor_bills/<id>` | Delete (draft only) |
| POST | `/api/subcontractor_bills/<id>/payments` | Record outbound payment |
| POST | `/api/subcontractor_bills/<id>/credit_notes` | Issue credit note |
| GET  | `/api/ap_aging?as_of=` | Aging |

## Related

- [[Billing — Overview]]
- [[Subcontractor Bill]] · [[Credit Note]] · [[Payment]]
- [[Subcontractor]] · [[Subcontractor Rate]] · [[Work Order]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-050]] · [[ADR-051]] · [[ADR-052]]
- [[Integration — AP × Work Order]] (to be written)
