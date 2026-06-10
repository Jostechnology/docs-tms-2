# Payment

#concept #module/billing #status/active

> A single record of cash movement. Used by AR ([[Customer Invoice]] inbound), AP ([[Subcontractor Bill]] outbound), and [[Driver Payout]] (outbound). Discriminated by `direction` and `document_type`. Locked by [[ADR-050]].

## Definition

A Payment is the settlement event that draws down a [[Customer Invoice]] / [[Subcontractor Bill]] / [[Driver Payout]] balance. Multiple Payments per document support partial settlement; a payment with negative direction (relative to the document's settling direction) acts as a refund or clawback.

Credit notes also create Payment rows (`method = credit_note`), so the document's `paid_amount` math is uniform regardless of whether settlement is cash or a credit.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `payment_id` | int | PK |
| `direction` | enum | `inbound` (customer pays us) / `outbound` (we pay sub or driver) |
| `document_type` | enum | `customer_invoice` / `subcontractor_bill` / `driver_payout` |
| `document_id` | int | Typed reference (no FK — service validates existence) |
| `amount` | decimal | Always positive — the magnitude. Sign comes from `direction` mapping to document's settling direction. |
| `paid_at` | datetime | When the cash actually moved |
| `method` | enum | `bank_transfer` / `cash` / `cheque` / `credit_note` / `adjustment` |
| `reference_no` | string? | Bank slip ref, cheque number, credit note code, etc. |
| `counterparty_id` | int | Denormalised at insert (`customer_id` / `subcontractor_id` / `driver_id`) for fast reporting |
| `notes` | text? | |
| audit fields | | |

## Direction semantics

Each document has a *settling direction* — the direction in which its `paid_amount` increases:

| Document type | Settling direction |
|---|---|
| `customer_invoice` | `inbound` (we receive) |
| `subcontractor_bill` | `outbound` (we send) |
| `driver_payout` | `outbound` |

A Payment with **matching** direction increments `paid_amount`. A Payment with **opposite** direction decrements it (refund / clawback).

The document's `paid_amount`:

```
paid_amount = Σ Payment.amount × (+1 if direction matches settling, -1 otherwise)
```

## Method semantics

| Method | Direction | Effect |
|---|---|---|
| `bank_transfer` | matches settling | Standard inbound/outbound cash |
| `cash` | matches settling | Cash receipt or disbursement |
| `cheque` | matches settling | Cheque receipt or disbursement |
| `credit_note` | opposite of settling for AR/AP credit issuance | Auto-created when a CreditNote is issued; settles by reducing the balance |
| `adjustment` | either | Manual operator entry for misc settlement (write-off, rounding) |

## Validation

- `document_id` must point at an existing row in the table named by `document_type`
- The referenced document must be `issued` (or `partially_paid`); cannot pay against `draft` or `cancelled`
- Cumulative paid_amount cannot exceed `total_amount × 1.5` (soft cap to prevent runaway data-entry errors; configurable)
- For `method = credit_note`, the system inserts the row automatically when a `CreditNote` is issued — no manual creation

## Related

- [[Customer Invoice]] · [[Subcontractor Bill]] · [[Driver Payout]] · [[Credit Note]]
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
