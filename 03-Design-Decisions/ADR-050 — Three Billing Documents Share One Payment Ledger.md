# ADR-050 — Three Billing Documents Share One Payment Ledger

#decision #module/billing #status/active

## Status

Accepted. AR ([[Customer Invoice]]), AP ([[Subcontractor Bill]]), and [[Driver Payout]] are three separate document tables, but they share a single `Payment` table that records the cash movement against any of them.

> **Amended by [[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]]** — the `DriverPayoutLine` taxonomy gains `per_stop` and a stated contract for adding future typed earning/deduction sources. The line sketch below reflects the amendment.

## Context

The platform needs to add a billing layer on top of the operational ledger. Three flows must be supported:

- **AR** — bill our customers (per [[Order]])
- **AP** — pay our subcontractors (per sub-driven [[Work Order]])
- **Driver Payout** — pay our drivers (monthly salary share + per-trip / per-km rates)

All three have the same conceptual shape: a counterparty, a period, line items pointing at source records, a total, and one or more payments that draw down the unpaid balance.

The decision is whether to:

- **(a)** Build a single polymorphic `BillingDocument` table for all three flows, distinguished by `document_type` and `counterparty_type`.
- **(b)** Build three separate document tables (`CustomerInvoice`, `SubcontractorBill`, `DriverPayout`) but share a single `Payment` table.
- **(c)** Build three completely separate stacks (three document tables and three payment tables — `CustomerPayment`, `SubcontractorPayment`, `DriverPayment`).

Option (a) is most normalised but loses type safety on counterparty references and forces indirection (the `counterparty_id` is a generic integer — no FK, no schema-level integrity). Lines are heterogeneous: AR lines reference `Order`, AP lines reference `WorkOrder`, Driver Payout lines reference either `CostRule` or `WorkOrder`. A polymorphic line table is awkward.

Option (c) is the most isolated but duplicates the same shape three times. Reconciliation queries ("show me all outstanding obligations across customers and subs") have to UNION three tables. Adding a fourth flow later (a future "Garage AP" maybe) means a fourth payment table.

Option (b) splits the documents — keeping FK integrity to `Customer` / `Subcontractor` / `Driver` and per-flow line schemas — but unifies the cash-movement layer where there genuinely is a shared concept: a payment is a payment, whether incoming or outgoing.

## Decision

**Three concrete document tables, one shared `Payment` table. The `Payment` row carries `direction` (`inbound` / `outbound`) and `document_type` (`customer_invoice` / `subcontractor_bill` / `driver_payout`) plus `document_id`, forming a discriminated reference.**

### Document tables (specialised per flow)

```
CustomerInvoice                   SubcontractorBill                DriverPayout
────────────────                  ─────────────────                ────────────
customer_invoice_id PK            subcontractor_bill_id PK         driver_payout_id PK
invoice_code (unique doc no.)     bill_code                        payout_code
customer_id   FK → m_customer     subcontractor_id FK              driver_id FK
period_from..period_to            period_from..period_to           period_from..period_to
subtotal, vat_rate, vat_amount,   subtotal, vat_rate, vat_amount,  subtotal, (no VAT — see below)
  total_amount                      total_amount                    total_amount
issued_at, due_date               issued_at, due_date              issued_at, scheduled_date
counterparty_reference (null)     counterparty_reference            (n/a)
notes                             notes                            notes
audit fields                      audit fields                     audit fields

(plus per-flow lines, see specialised line tables below)
```

VAT applies to AR (`CustomerInvoice`) and AP (`SubcontractorBill`) only. Driver payout is a payroll obligation, not a VAT-applicable supply. Driver Payout's `subtotal == total_amount`.

### Line tables (per flow)

```
CustomerInvoiceLine               SubcontractorBillLine            DriverPayoutLine
─────────────────────             ─────────────────────            ─────────────────
line_id PK                        line_id PK                       line_id PK
customer_invoice_id FK            subcontractor_bill_id FK         driver_payout_id FK
order_id FK → m_order             work_order_id FK                 line_type enum:
description                       description                        salary_share | per_trip
amount (snapshot of order's                                          | per_stop | per_km | adjustment  (ADR-141)
  billable_revenue)               amount (sub-trip cost              source_ref:
                                    snapshot)                          - cost_rule_id (salary)
                                                                       - work_order_id (rate-derived)
                                                                     description
                                                                     amount
```

Each line carries the snapshot `amount` at the moment of issue. The source records are referenced for traceability but are not consulted again after issue.

### Payment table (shared)

```
Payment
───────
payment_id          PK
direction           enum: inbound | outbound
document_type       enum: customer_invoice | subcontractor_bill | driver_payout
document_id         int  (refers to the row in the corresponding document table)
amount              decimal
paid_at             datetime
method              enum: bank_transfer | cash | cheque | credit_note | adjustment
reference_no        string (bank slip ref, cheque no., etc.)
counterparty_id     int (denormalised for reporting — derived from document at insert)
notes               text
audit fields
```

`document_id` is **not** an FK — it's a typed reference whose interpretation depends on `document_type`. Validation in the service layer ensures the referenced document exists.

`direction` is implicit from `document_type` (`customer_invoice → inbound`, others → `outbound`) but stored explicitly for fast filtering and to allow refund/clawback as `inbound` against an outbound document or vice versa. See "Refunds" below.

### Computed status

A document's `status` is **not stored**. Computed-on-read from `total_amount`, `paid_amount` (sum of `Payment.amount` for that document), `issued_at`, `cancelled_at`:

```
if cancelled_at:           cancelled
elif credit_noted_in_full: credit_noted
elif paid_amount >= total: paid
elif paid_amount > 0:      partially_paid
elif issued_at:            issued
else:                      draft
```

This avoids the bug class where status drifts from the real underlying numbers (a fixed observation in many AR systems). See [[ADR-002]].

### Credit notes (AR + AP only)

Credit notes are modelled as a separate table `CreditNote` that points at the original document. A credit note can be issued for a `CustomerInvoice` or `SubcontractorBill` (not `DriverPayout` — a payroll error is reversed via a negative payout line in a future period or an out-of-band clawback). A credit note has its own document number, period, lines (mirror of the originals being credited), and emits a `Payment` row with `method = credit_note` and `direction` opposite to the original document's settling direction. See [[ADR-051]].

### Refunds + clawback

A refund is a `Payment` with the inverse `direction` against the original document:

- Customer overpaid → `Payment(direction=outbound, document_type=customer_invoice, amount=overage)` reduces the document's `paid_amount` net.
- Driver overpaid → similar inverse.

The `paid_amount` formula sums signed amounts:

```
paid_amount = Σ Payment.amount * sign(direction matches document's settling direction)
```

For `customer_invoice`, settling direction is `inbound`; an `outbound` payment subtracts.

### Why not polymorphic in Postgres / MySQL

Option (a) was tempting because finance reports want one table. The blockers in concrete:

- **Counterparty FK integrity** — The three counterparty types are different tables. With a polymorphic doc table, `counterparty_id` is a bare integer. We lose ON DELETE, ON UPDATE behaviour and can have orphaned rows.
- **Line schemas diverge** — Driver Payout lines have `line_type` (salary / trip / km) and link either to a `CostRule` or a `WorkOrder`. AR lines link to `Order`. AP lines link to `WorkOrder`. Forcing one line table requires nullable type-specific FKs and CHECK constraints.
- **Document number formats are independent** — AR / AP / Payout each have their own running sequence and prefix.

Three tables with FK integrity + one shared `Payment` table gives us the reporting benefit (one query joins across all three for outstanding obligations) without losing schema-level guarantees.

## Consequences

- **Good:** FK integrity to `Customer` / `Subcontractor` / `Driver`. Per-flow line schemas reflect what each line actually points at.
- **Good:** One `Payment` table — single reconciliation query across AR / AP / payouts; aging report is a `GROUP BY document_type, document_id` on payments + outstanding balances.
- **Good:** Status is always correct because it's derived. No "marked-paid-but-no-payment-row" bug class.
- **Good:** Credit notes naturally fit as a `Payment` with `method=credit_note` — no special-case logic in the balance computation.
- **Tradeoff:** `Payment.document_id` is a typed reference, not an FK. Service layer must validate existence on insert. Net loss vs. polymorphic FK is small; gain in line-table integrity is large.
- **Tradeoff:** Three slightly-different document services. Mitigated by extracting a shared `BillingDocumentMixin` for common columns + a service-layer base class for shared lifecycle (issue, cancel, compute status).
- **Tradeoff:** Adding a fourth flow (e.g. "Garage AP" if we ever bill garage maintenance separately) requires a new document table + extending `Payment.document_type` enum. Acceptable — adds happen rarely.

## Related

- [[Billing — Overview]]
- [[Customer Invoice]] · [[Subcontractor Bill]] · [[Driver Payout]] · [[Payment]] · [[Credit Note]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
- [[ADR-052 — VAT on Billing Documents]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-002 — Compute on Read, Cache When Needed]]
- [[ADR-017 — Append-Only CostEvents]] (reversing-event philosophy reused)
