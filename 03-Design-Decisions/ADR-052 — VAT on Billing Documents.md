# ADR-052 — VAT on Billing Documents

#decision #module/billing #status/active

## Status

Accepted. [[Customer Invoice]] and [[Subcontractor Bill]] carry an explicit `vat_rate`, `vat_amount`, and `total_amount = subtotal + vat_amount`. [[Driver Payout]] is not a VAT-applicable document. The default VAT rate is 7% (Thai standard); per-counterparty VAT-exempt flag yields `vat_rate = 0`.

## Context

Thailand's standard VAT is 7%. Most B2B invoicing in Thailand requires a tax invoice (`ใบกำกับภาษี`) that breaks out subtotal, VAT, and total. Customers want their invoice to be a VAT-claimable document; we need our subs' bills to be VAT-claimable for our own input-VAT credit. Some counterparties (small operators below the VAT registration threshold) are not VAT-registered — invoicing them must produce an ordinary invoice with `vat_rate = 0`, no VAT line.

The decision is:

- **(a)** Store only `total_amount` and treat VAT as a presentational concern (compute VAT on render).
- **(b)** Store `subtotal`, `vat_rate`, `vat_amount`, `total_amount` as separate columns on the document.
- **(c)** Per-line VAT (each line carries its own VAT rate).

(a) breaks if VAT rate changes between issuance dates (tax rates do change; documents must remain correct as-of issued date). It also makes VAT reporting brittle.

(c) is needed only when a document mixes VAT-rated and zero-rated lines, which doesn't happen in our domain (a single counterparty either is or isn't VAT-registered, and our supply types are uniformly transport-of-goods which is standard-rated).

(b) — a single document-level rate, with the rate snapshotted at issue — is the right grain for our domain.

## Decision

**Document-level VAT. Each AR / AP document carries `vat_rate`, `vat_amount`, `subtotal`, `total_amount`. The rate is locked at issue time. Driver Payout has none of these — it's a payroll record, not a VAT supply.**

### Schema (AR + AP)

```
CustomerInvoice / SubcontractorBill
───────────────
subtotal         decimal (Σ line.amount)
vat_rate         decimal (e.g. 0.07; or 0 if exempt)
vat_amount       decimal (subtotal × vat_rate, locked)
total_amount     decimal (subtotal + vat_amount, locked)
```

`vat_amount` and `total_amount` are stored, not derived, so historical documents stay correct even if rate changes platform-wide.

### Resolution at draft creation

When a draft is being created, the system resolves the default VAT rate in this order:

1. `Counterparty.vat_rate_override` — if the counterparty has a per-row override, use it (e.g. specific customer with negotiated zero-rated supply).
2. `Counterparty.vat_exempt = true` → `vat_rate = 0`.
3. Tenant default `vat_rate` (currently `0.07`).

The operator can edit `vat_rate` while the document is in `draft`. Locked at issue.

### Counterparty fields added

```
Customer
────────
vat_registered    bool (default true)
vat_id            string nullable (Thai 13-digit tax ID)
vat_rate_override decimal nullable (default null = use tenant default)
```

```
Subcontractor
─────────────
vat_registered    bool (default true)
vat_id            string nullable
vat_rate_override decimal nullable
```

### Why driver payout has no VAT

A driver payout represents wages owed to an employee (or quasi-employee). Wages are not a VAT-applicable supply under Thai VAT law. A driver doesn't issue us a tax invoice for their salary. The platform reflects this by omitting VAT columns from `DriverPayout`.

If we ever pay an outsourced driver as a service provider (not an employee — e.g., a freelance contract driver who issues us tax invoices), they'd be modelled as a `Subcontractor` with one driver, not a `Driver`. The payment would flow through AP, not Driver Payout.

### Withholding tax (#v2)

Thai withholding tax (WHT) on transport services is 1%. When we pay a sub's bill, we typically withhold 1% and remit to the Revenue Department. v1 does not model WHT — it's an out-of-band reconciliation. v2 may add `wht_rate` and `wht_amount` to `Payment` rows for outbound transfers, with a corresponding "wht_remittance" entity for the monthly tax filing. Deferred.

### Rounding

VAT amount is computed as `round(subtotal × vat_rate, 2)`. Standard banker's rounding (half-to-even) is acceptable. Total = subtotal + vat_amount (post-rounding).

For per-line subtotal aggregation, sum the line amounts as decimals (not floats) and round only at the document level. This prevents `Σ round(line) ≠ round(Σ line)` drift.

## Consequences

- **Good:** Documents are self-contained — historical VAT amounts stay correct regardless of rate changes.
- **Good:** Per-counterparty VAT-exempt flag handles the small-operator case cleanly.
- **Good:** Operator can override per-document while in draft (rare cases like zero-rated export supply).
- **Good:** Driver Payout is structurally distinct — no risk of accidentally treating wages as a VAT supply.
- **Tradeoff:** Three columns instead of one. Worth it for correctness and reporting.
- **Tradeoff:** WHT is deferred. Operators handle it in spreadsheets in v1.

## Related

- [[Billing — Overview]]
- [[Customer Invoice]] · [[Subcontractor Bill]] · [[Driver Payout]]
- [[Customer]] · [[Subcontractor]]
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
