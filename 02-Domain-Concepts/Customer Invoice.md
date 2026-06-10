# Customer Invoice

#concept #module/billing #status/active

> An AR document — what we bill a [[Customer]] for one or more closed [[Order]]s in a period. Owns its own document number, VAT breakdown, and lifecycle independent of the operational ledger.

## Definition

A Customer Invoice represents one billable claim against one customer for a specific period. It snapshots the billable amount of each included Order and freezes that amount at issue. Settled by inbound [[Payment]]s; corrected via [[Credit Note]]s. Locked by [[ADR-050]] (one-payment-ledger), [[ADR-051]] (append-only), [[ADR-052]] (VAT).

External-flow MOs are out of scope for AR — billing is per-customer-Order, not per-WO.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `customer_invoice_id` | int | PK |
| `invoice_code` | string | Unique doc number (e.g. INV-2026-0042) |
| `customer_id` | int | FK to [[Customer]] |
| `period_from` / `period_to` | date | Service-rendered window covered |
| `subtotal` | decimal | Σ line.amount |
| `vat_rate` | decimal | Locked at issue, snapshotted from customer / tenant default |
| `vat_amount` | decimal | subtotal × vat_rate, locked |
| `total_amount` | decimal | subtotal + vat_amount, locked |
| `issued_at` | datetime? | NULL while draft |
| `due_date` | date? | Set at issue, default = issued_at + customer.payment_terms |
| `cancelled_at` | datetime? | Set if document was cancelled |
| `notes` | text | |
| audit fields | | |

```
CustomerInvoiceLine
  ├─ line_id, customer_invoice_id
  ├─ order_id           FK to [[Order]] — snapshot reference
  ├─ order_code         string (denormalised for display)
  ├─ description        string
  └─ amount             decimal — snapshot of order.billable_revenue at draft
```

## Status

Computed-on-read (see [[ADR-050]]):

| Status | Condition |
|---|---|
| `draft` | `issued_at IS NULL` |
| `issued` | issued, no payments, no credit notes |
| `partially_paid` | `0 < paid_amount < total_amount` |
| `paid` | `paid_amount >= total_amount` (cash settled) |
| `credit_noted` | `paid_amount >= total_amount` AND any payment had `method = credit_note` covering full balance |
| `cancelled` | `cancelled_at IS NOT NULL` |

## Lifecycle

See [[AR — Customer Invoicing]] for the full flow.

```
draft  →  issued  →  partially_paid  →  paid
                     ↓
                  credit_noted  (via Credit Note)
                     ↓
                  cancelled (only if no payments)
```

## Related

- [[AR — Customer Invoicing]]
- [[Customer]] · [[Order]] · [[Payment]] · [[Credit Note]]
- [[ADR-050]] · [[ADR-051]] · [[ADR-052]]
- [[ADR-011 — Partial Invoice Policy per Customer]]
