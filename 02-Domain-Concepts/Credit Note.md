# Credit Note

#concept #module/billing #status/active

> A separately-numbered correction document that reverses (fully or partially) an issued [[Customer Invoice]] or [[Subcontractor Bill]]. Acts as a [[Payment]] with `method = credit_note` for status math. Driver Payouts do not use credit notes (see [[ADR-051]]).

## Definition

A Credit Note is the standard accounting mechanism to correct an issued billing document without mutating it. A typo, a disputed line, an over-charge — these all become a Credit Note that nets against the original. The original document remains unchanged with its original number; the credit note has its own number; both are permanent.

Locked by [[ADR-051]].

## Key Fields

| Field | Type | Description |
|---|---|---|
| `credit_note_id` | int | PK |
| `credit_note_code` | string | Unique doc number (e.g. CN-2026-0001) |
| `document_type` | enum | `customer_invoice` / `subcontractor_bill` |
| `original_document_id` | int | The doc being credited (typed reference, validated) |
| `issued_at` | datetime | |
| `amount` | decimal | Magnitude (subtotal portion) of the credit, always positive |
| `vat_rate` / `vat_amount` | decimal | Mirrors original, or zero if credit is for a non-VAT line |
| `total_amount` | decimal | `amount + vat_amount` |
| `reason` | enum | `disputed` / `duplicate` / `error` / `goodwill` / `other` |
| `notes` | text | |
| audit fields | | |

## Constraints

- `total_amount` of all Credit Notes against an original cannot exceed the original's `total_amount`. Service-layer validation rejects over-credit.
- A Credit Note can only be issued against a document with `status IN { issued, partially_paid }` — not against `draft` (just edit the draft) or `cancelled`.
- `vat_rate` defaults to the original's; operator can override only if the credit is specifically for a VAT-only adjustment (rare).

## Effect

On insert, the system auto-creates a `Payment` row:

```
Payment(
    direction      = (opposite of original document's settling direction),
    document_type  = original.document_type,
    document_id    = original.id,
    amount         = credit_note.total_amount,
    paid_at        = credit_note.issued_at,
    method         = 'credit_note',
    reference_no   = credit_note.credit_note_code,
)
```

This is what makes the original document's `paid_amount` reflect the credit. Once cumulative settlements (cash + credits) reach `total_amount`, the document becomes `paid` (cash) or `credit_noted` (mostly credits) by the status logic in [[ADR-050]].

## Lifecycle

```
[Original document is issued or partially_paid]
    ↓ operator: Create Credit Note
CreditNote (new doc, immediately final — no draft phase for credit notes)
    ↓ system auto-inserts Payment(method=credit_note)
Original document's paid_amount catches up
    ↓ if cumulative settlements >= total
Original status → paid or credit_noted
```

There is no "draft" state for Credit Notes in v1 — the operator confirms in a modal, then it's issued. (Could add a draft phase later if needed for multi-step approval.)

## Why no Driver Payout credit notes

Per [[ADR-051]]: payroll corrections happen via an `adjustment` line on the next period's payout, not via a credit note. Cleaner for payroll and matches typical practice.

## Related

- [[Customer Invoice]] · [[Subcontractor Bill]] · [[Payment]]
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
- [[ADR-001 — Close and Replace, Never Mutate]] (philosophy)
