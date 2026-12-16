# Billing — Overview

#module/billing #status/active

> The document layer that sits on top of [[Cost Ledger — Overview]] and [[Order Management — Overview]]. Owns three flows that turn ledger amounts into actual money obligations: AR (customer invoicing), AP (subcontractor payable), and Driver Payout. All three share a single [[Payment]] ledger.

## Context

The platform already tracks **what things cost** (Cost Ledger) and **what we charge** ([[Order]].`revenue` derived from [[Quotation Service]] / [[Price Rule]]). What it does **not** track today:

- Whether a billable amount has been turned into a sent invoice
- Whether a customer has paid (and how much)
- What we owe a subcontractor for a specific trip — and whether we've paid them
- What we owe a driver for a specific month — and whether the payout went out

Without this layer, finance has no audit trail for receivable / payable balances, no way to age invoices, and no way to mark a trip as "paid out to the sub." Operations and finance have to track this in spreadsheets that drift from the ledger.

This module adds the **document layer**: AR invoices to customers, AP bills from subs, Driver Payouts to drivers — and the [[Payment]] events that reconcile against them.

## How It Works

The billing module is intentionally **read-mostly from the rest of the platform**. It does not change how Orders compute revenue or how WO computes cost. It snapshots those numbers into documents that have their own lifecycle (issued → paid → closed) independent of the operational ledger.

> **Invariant ([[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]]):** the [[Order]] is the revenue ledger of record; a [[Customer Invoice]] is an **output document** that *reads* the settled order figure and never writes back. Invoice edits, [[Credit Note]]s, and cancellations do not alter what the Order holds. VAT / terms / discount are invoice-layer only. All P&L reads Order, never Invoice.

### Three flows, one shape

| Flow | Counterparty | Source | Direction | Document |
|---|---|---|---|---|
| **AR** (customer invoicing) | [[Customer]] | [[Order]] (revenue) | inbound (customer pays us) | [[Customer Invoice]] |
| **AP** (subcontractor payable) | [[Subcontractor]] | [[Work Order]] (sub-driven WOs only) | outbound (we pay sub) | [[Subcontractor Bill]] |
| **Driver Payout** | [[Driver]] | salary [[Cost Rule]] + [[Driver Rate]] events | outbound (we pay driver) | [[Driver Payout]] |

All three share the same conceptual shape: a *document* per counterparty per period, with *lines* that point at source operational records, plus *payments* that draw down the unpaid balance.

```
                   ┌─────────────────────────────────────────┐
                   │           BILLING DOCUMENT              │
                   │  (Customer Invoice | Sub Bill | Payout) │
                   ├─────────────────────────────────────────┤
                   │ counterparty                            │
                   │ period_from..period_to                  │
                   │ subtotal, vat_rate, vat_amount, total   │
                   │ status (draft → issued → ...)           │
                   │ paid_amount, due_amount (computed)      │
                   └────────────┬───────────────┬────────────┘
                                │               │
                       per-line │               │ per-payment
                                ▼               ▼
                  ┌────────────────────┐  ┌────────────────────┐
                  │   document line    │  │      Payment       │
                  │ (refs source op    │  │ direction in/out   │
                  │  record: Order /   │  │ document ref       │
                  │  WO / CostRule)    │  │ amount, method, ref│
                  │ amount, vat_share  │  │ paid_at            │
                  └────────────────────┘  └────────────────────┘
```

### Why one Payment ledger

A single [[Payment]] table serves all three flows, distinguished by `direction` (inbound / outbound) and `document_type`. This means:

- **One reconciliation report** — outstanding balances across customers, subs, and drivers in one query
- **Credit notes are payments too** — a credit note with `method = credit_note` offsets a document the same way cash does
- **Partial payments are first-class** — a Customer Invoice with `total_amount = 50,000` and three `Payment` rows for 20k + 20k + 10k closes naturally

See [[ADR-050 — Three Billing Documents Share One Payment Ledger]].

### Data flow at a glance

#### AR (customer)

```
closed Order(s) for Customer A in period
   ↓ operator triggers invoice run
Customer Invoice (draft) with N InvoiceLines, one per Order
   ↓ operator reviews + issues
Customer Invoice (issued) — counterparty receives PDF/email (out of scope here)
   ↓ payment received
Payment (direction=inbound, method=bank_transfer)
   ↓ document.paid_amount catches up to total → status=paid
Customer Invoice (paid)
```

#### AP (sub)

```
closed Work Order with sub-contracted tractor in period
   ↓ operator triggers bill run (or sub sends an invoice we record)
Subcontractor Bill (draft) with lines, one per WO
   ↓ operator verifies + approves
Subcontractor Bill (issued) — represents what we owe
   ↓ we pay
Payment (direction=outbound, method=bank_transfer)
   ↓ status=paid
Subcontractor Bill (paid)
```

#### Driver Payout

```
month rolls over for Driver D
   ↓ operator triggers payout run for D for month M
Driver Payout (draft) with lines:
   - 1× salary share (computed from CostRule type=salary, prorated for duration on roster)
   - N× per-trip / per-km lines (one per WO with this driver in the period)
   ↓ operator reviews + issues
Driver Payout (issued) — represents what we owe driver
   ↓ payroll runs
Payment (direction=outbound, method=bank_transfer)
   ↓ status=paid
Driver Payout (paid)
```

### Source-of-truth contract

Billing **never recomputes** revenue or cost. It snapshots:

- AR Invoice line `amount` = `Order.billable_revenue` (already computed per [[ADR-011]])
- AP Bill line `amount` = sub-trip cost = `WorkOrder.cost` for sub WOs (per [[Subcontractor Rate]] resolution)
- Driver Payout line `amount` = either `CostRule.amount` (salary share) or per-WO driver-cost components (per [[ADR-019 — Driver Salary Allocation by Duration Share]])

If a source value changes after the line is snapshotted, the document is **not** auto-updated. The operator either issues a credit note + new document, or (if still in draft) regenerates. This matches [[ADR-001 — Close and Replace, Never Mutate]] — once issued, billing documents are immutable except via reversing entries.

## Layered model

```
┌─ Layer 1: Source of truth (existing modules — no change) ────────┐
│  Order.revenue (AR input)                                        │
│  WorkOrder.cost on sub-driven WOs (AP input)                     │
│  CostRule type=salary + Driver Rate × WO (Driver Payout input)   │
└──────────────────────────────────────────────────────────────────┘
                            ▼
┌─ Layer 2: Documents (this module) ───────────────────────────────┐
│  Customer Invoice + lines     (AR)                               │
│  Subcontractor Bill + lines   (AP)                               │
│  Driver Payout + lines        (payroll)                          │
│  Credit Note                  (reversing for AR + AP)            │
└──────────────────────────────────────────────────────────────────┘
                            ▼
┌─ Layer 3: Settlement (this module) ──────────────────────────────┐
│  Payment (inbound/outbound, ref to any document type)            │
└──────────────────────────────────────────────────────────────────┘
                            ▼
┌─ Layer 4: Aging + Reports (computed-on-read) ────────────────────┐
│  AR aging (overdue customer invoices)                            │
│  AP aging (overdue sub bills)                                    │
│  Outstanding payouts                                             │
│  Cashflow projection                                             │
└──────────────────────────────────────────────────────────────────┘
```

Layer 4 is computed-on-read per [[ADR-002 — Compute on Read, Cache When Needed]]. No materialised aging tables.

## Key Design Principles

1. **Documents are append-only.** Once issued, a billing document is not edited. To correct, issue a [[Credit Note]] (AR/AP) or a reversing payout (driver). Matches [[ADR-001]] philosophy. See [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]].

2. **One Payment ledger across flows.** Avoids duplicating the same shape three times. See [[ADR-050]].

3. **Snapshot at issue, never auto-recompute.** The line amount is frozen at the moment the document is issued. If the source `Order.revenue` changes later, it doesn't retroactively change the invoice — operator decides whether to credit-note + reissue.

4. **Status via paid_amount, not stored.** `status = computed_from(total_amount, paid_amount, issued_at, cancelled_at)`. There's no separate "mark paid" mutation — record the payment and status follows.

5. **VAT first-class.** Each document carries `vat_rate` and `vat_amount` explicitly. VAT-exempt counterparties have `vat_rate = 0`. See [[ADR-052 — VAT on Billing Documents]].

6. **Period locked at issue.** A document's `period_from..period_to` defines what it covers. Operator picks the period; system pulls eligible source records (orders / WOs / WO+rate combos) into the draft for review. Once issued, the period is locked — re-running for the same period will not re-include records already invoiced.

## Module boundaries

What this module owns:
- `CustomerInvoice`, `CustomerInvoiceLine`
- `SubcontractorBill`, `SubcontractorBillLine`
- `DriverPayout`, `DriverPayoutLine`
- `CreditNote`
- `Payment`
- AR/AP/payout aging + reconciliation reports

What this module does NOT own (delegates):
- Revenue computation → [[Order Management — Overview]]
- Cost computation → [[Cost Ledger — Overview]]
- Driver rate / salary definitions → [[Driver Management — Overview]]
- PDF rendering / email delivery → external service (FE or downstream)
- Bank-statement parsing → out of scope v1 (manual payment recording)

## Sub-modules

- [[AR — Customer Invoicing]]
- [[AP — Subcontractor Payable]]
- [[Driver Payout]]

## Connects To

- [[Order Management — Overview]] — Order is the source for AR
- [[Work Order — Overview]] — Sub-driven WOs are source for AP; in-house WOs feed Driver Payout per-trip lines
- [[Cost Ledger — Overview]] — `CostRule type=salary` feeds Driver Payout salary lines
- [[Driver Management — Overview]] — Driver Rate feeds per-WO lines on Driver Payout
- [[Subcontractor Rate]] — per-WO cost computation feeds AP

## Key Decisions

- [[ADR-050 — Three Billing Documents Share One Payment Ledger]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
- [[ADR-052 — VAT on Billing Documents]]
- [[ADR-001 — Close and Replace, Never Mutate]] (philosophy reused)
- [[ADR-002 — Compute on Read, Cache When Needed]] (aging is computed)
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] (AR source identification)
- [[ADR-011 — Partial Invoice Policy per Customer]] (billable_revenue derivation)
- [[ADR-019 — Driver Salary Allocation by Duration Share]] (driver payout share math)

## Open Questions #v1

- **PDF generation** — Out of scope. FE renders or a downstream service consumes the API. Could change if a "preview before issue" UX needs server-side rendering.
- **Tax invoice vs. receipt** — Thailand distinguishes these for VAT purposes. v1 treats `CustomerInvoice` as the tax invoice; receipts are a downstream rendering concern (same data, different doc number / template).
- **Multi-currency** — Deferred. All amounts stored as THB. Adds `currency`, `fx_rate`, `fx_locked_at` if needed.
- **Period overlap detection** — When generating a Customer Invoice for "April 2026", should the system warn if April's orders are partially already on a previous (open or issued) invoice? v1 yes — show what's already invoiced for this customer in the eligible-records picker.
- **Sub-invoice representation** — A subcontractor will often hand us *their* invoice (their AR is our AP). Do we capture their invoice number / PDF reference on our `SubcontractorBill`? v1 yes — a `counterparty_reference` field captures their doc number.
- **Driver payout cancellation after payment** — If we accidentally pay a driver and need to claw back, the cleaner path is a negative payment (refund) plus the original payout's status moves back to `partially_paid` automatically via the paid_amount math. v1 treats clawback as out-of-band reconciliation.
- **Bank reconciliation** — Manual payment recording in v1. Bank-feed import / matching is a v2 enhancement.
