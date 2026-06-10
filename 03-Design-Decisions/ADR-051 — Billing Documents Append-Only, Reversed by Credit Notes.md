# ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes

#decision #module/billing #status/active

## Status

Accepted. Once a [[Customer Invoice]] / [[Subcontractor Bill]] / [[Driver Payout]] is `issued`, its lines and amounts are immutable. Corrections happen via [[Credit Note]] (AR + AP) or a reversing payout (driver), never by editing the original document.

## Context

Billing documents go to counterparties — customers, subs, drivers. Once issued, the counterparty has a copy. If we let the system mutate amounts after issue, the customer's copy disagrees with ours, audit trails break, and tax filings (VAT) become unreliable.

This is the same problem that [[ADR-001 — Close and Replace, Never Mutate]] solves for [[Cost Rule]] and [[ADR-017 — Append-Only CostEvents]] solves for `CostEvent`. The same philosophy applies here.

Three correction scenarios occur:

1. **Disputed amount** — customer says "the actual delivered quantity was 8, not 10; please bill us for 8." We need to either reduce the original or issue a credit note for 2.
2. **Wrong counterparty / mistakes** — invoice was issued to the wrong customer. Need to void and reissue.
3. **Late adjustment** — a cost component was missing on a sub bill. Add a positive adjustment.

For each, the choice is between:

- **(a)** Mutate the original document
- **(b)** Issue a separate, formally-numbered correction document that nets against the original

(a) is operationally simpler in the short run but breaks the immutability contract that VAT auditors expect. It also makes the document numbering meaningless ("invoice INV-2026-0042" no longer means a single fixed amount over time).

(b) is the standard accounting practice and matches platform philosophy.

## Decision

**Once `issued_at` is set, the document and its lines are immutable. Corrections happen via:**

1. **`CreditNote`** (for AR + AP) — a separately-numbered document that points at the original and reduces or fully reverses it. Acts as a `Payment` with `method = credit_note` for status math.
2. **Adjustment line on the next document** (for Driver Payout) — a positive or negative `DriverPayoutLine` with `line_type = adjustment` on the next month's payout, with a reference to the prior period it corrects.
3. **Cancel before issue** (any document) — while still in `draft`, the document can be edited or deleted freely. After issue, no more.

### Allowed pre-issue mutations

In `draft`:
- Add / remove / edit lines
- Adjust period
- Adjust VAT rate
- Delete the document entirely

In `issued`:
- No field on the document or lines may be mutated
- A `cancelled_at` may be set if the document was issued in error and no payment has been received (full credit note for AR/AP; for driver payout, a cancel + re-issue if no payment yet)

### Credit Note shape

```
CreditNote
──────────
credit_note_id         PK
credit_note_code       string (unique, doc-number sequence)
document_type          enum: customer_invoice | subcontractor_bill
original_document_id   int (FK enforced via service-layer validation)
issued_at              datetime
amount                 decimal (always positive — it's the magnitude of the credit)
vat_rate               decimal (mirrors original; or override if credit is for VAT-only adjustment)
vat_amount             decimal
total_amount           decimal
reason                 enum: disputed | duplicate | error | goodwill | other
notes                  text
audit fields
```

A credit note **cannot exceed** the original document's `total_amount` minus any prior credit notes. The system rejects over-credit attempts.

On insert, a `Payment` row is auto-created:

```
Payment(
    direction           = (opposite of original's settling direction),
    document_type       = original.document_type,
    document_id         = original.id,
    method              = credit_note,
    amount              = credit_note.total_amount,
    reference_no        = credit_note.credit_note_code,
    paid_at             = credit_note.issued_at,
)
```

This way, the document's `paid_amount` math naturally reflects the credit. A fully-credit-noted invoice ends up with `paid_amount = total_amount` and `status = credit_noted` (a special status for "settled by credit" vs. "settled by cash" — see status logic in [[ADR-050]]).

### Operational cost-ledger footprint at AP issue and credit-note reversal

At [[Subcontractor Bill]] issue, each line emits one `CostEvent`:

- **WO line** (has `work_order_id`) → `cost_type = subcontract_payout`, `entity_type = VEHICLE`, `entity_id = tractor_vehicle_id`. Existing behaviour from [[ADR-015]].
- **Adjustment line** (no `work_order_id` — fuel surcharges, damage deductions, etc.) → `cost_type = subcontract_adjustment`, `entity_type = SUBCONTRACTOR`, `entity_id = subcontractor_id`.

The `SUBCONTRACTOR` value was added to `CostEntityType` in migration `b4c5d6e7f801` (2026-05-12). Previously adjustment lines emitted no CostEvent and the operational ledger silently under-counted AP cost; this gap is now closed.

Credit notes against an AP bill emit pro-rata **reversing** events (`sign = -1`) across **all** positive-amount lines on the original bill, weighted by `line.amount`. Each reversal carries the same `cost_type` / `entity_type` as the line it reverses, with the credit-note code as `source_ref`. VAT is **not** in the proration pool — credit-note VAT is a finance concern, not an operational cost one.

AR credit notes have no operational cost-ledger footprint — `Order.revenue` is not a `CostEvent` — so AR credit notes only affect the Payment ledger.

### Driver Payout adjustments (no credit notes)

Driver payouts are not VAT documents and don't go to a third party in the same formal sense. A correction is implemented as an `adjustment` line on the next period's payout, which can be positive or negative. The line's `description` and `notes` reference the prior period.

```
DriverPayoutLine(
    line_type   = 'adjustment',
    amount      = -2500,   -- negative if we overpaid last month
    description = 'Adjustment: 2026-04 trip rate corrected (DRV-001 / WO-1234)',
    source_ref  = NULL or work_order_id of the over-charged WO
)
```

Cleaner than crediting a closed payout, and matches typical payroll practice.

### What this DOES NOT prevent

- A new document can supersede a fully-credit-noted one. The new document gets a fresh number and represents the corrected amount.
- A counterparty can have multiple open documents simultaneously (e.g. April invoice issued, May invoice draft). Append-only is per-document, not per-counterparty.

## Consequences

- **Good:** Document numbers are meaningful — `INV-2026-0042` is one fixed amount forever.
- **Good:** VAT-audit-friendly — every issued document has a permanent record; corrections are separately numbered.
- **Good:** Counterparty records always agree with ours after issuance — neither side mutates after the fact.
- **Good:** Reuses [[ADR-001]] / [[ADR-017]] philosophy across the platform.
- **Tradeoff:** "I just want to fix a typo on this invoice" requires a credit note + new invoice rather than an in-place edit. UX must make this fluent so operators don't dread corrections.
- **Tradeoff:** Drafts allow edits but the moment the operator clicks "issue" the door closes. UX needs a clear confirmation step + preview.

## UX implications

- The "Issue" button on a draft document must show a confirmation modal: "After issuing, this document cannot be edited. Corrections require a credit note. Proceed?"
- The document detail screen should never show "edit" buttons for issued docs. Only "Cancel" (if no payments) and "Issue Credit Note".
- The credit-note creation screen should pre-populate from the original (lines, VAT rate, customer) and let the operator choose: full credit or partial credit (specify amount or specific lines).

## Related

- [[Billing — Overview]]
- [[Customer Invoice]] · [[Subcontractor Bill]] · [[Driver Payout]] · [[Credit Note]]
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-017 — Append-Only CostEvents]]
