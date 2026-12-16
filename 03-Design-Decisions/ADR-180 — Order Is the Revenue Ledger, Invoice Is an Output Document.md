# ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document

#decision #module/order-mgmt #module/sales #module/billing #status/active

> The [[Order]] is the **sole ledger of record for recognized revenue, profit, and ops income**. A [[Customer Invoice]] is a **downstream output document**: it *reads* the settled order figure and never writes back. Accounting actions on an invoice — edits, [[Credit Note]]s, cancellation — do not alter what the Order holds. All P&L reporting reads Order, never Invoice. This names an invariant the system already honors (ADR-006 / ADR-153 / ADR-177) but never stated on its own.

## Status

**Active — 2026-12-15.** Codifies existing, shipped behaviour; no code or migration follows from it. Consolidates and makes explicit a rule split implicitly across [[ADR-006 — Revenue Lives on Order, Not Work Order]], [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]], [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]], and [[ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)]]. [[ADR-006 — Revenue Lives on Order, Not Work Order]] is amended with a pointer here (its "Canonical (Finance / Invoice)" heading conflated two roles this ADR separates).

## Context

The question that forced this: with post-order price computation ([[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]], [[ADR-165 — Price Resolver Registry and First-Class Rate-Card Method]]) and accessorial [[Surcharge Rule]]s ([[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]]) layering onto a price, where does revenue actually *live*, and does tax / discount handling on the invoice feed back into it?

It does not, and that is deliberate. Two lenses exist and they run one direction only:

- **Revenue / profit truth — reads Order.** `finance_accrual_service` computes `income = Σ Order.billable_revenue` (per ADR-006), `margin = income − cost`. The order dashboard and `revenue_by_customer` read the same field. [[Work Order]] `display_revenue = Σ OrderLocation.allocated_share` derives *downward* from the Order. No revenue figure is ever read from an invoice.
- **Invoice — a downstream reader.** [[ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)]] settlement writes the settled figure onto `Order.billable_revenue`; the [[Customer Invoice]] *reads* it deterministically. `finance_dashboard_service` touches invoice tables **only** for AR aging / DSO / cash collection — never to produce TMS revenue.

Tax (VAT), payment terms, and discount / goodwill lines are **invoice-layer concerns** ([[ADR-153 — Operator-Driven Invoicing off Delivery Truth]]): they shape the document handed to accounting, not the revenue the Order recognizes. That is why VAT lives on `CustomerInvoice` / `CustomerInvoiceLine` and only as an optional `vat_rate_override` hint on the Order — it is never part of recognized revenue.

This separation is the reason **additive entries belong on the Order** ([[Order Additional Charge]]): a confirmed accessorial is revenue the moment it settles into `billable_revenue`, regardless of whether, when, or how an invoice is ever cut for it.

## Decision

**The Order is the revenue ledger of record. The Invoice is an output document that reads it. Value flows Order → Invoice only, never back.**

```mermaid
flowchart LR
  subgraph ORDER["Order — revenue ledger of record"]
    REV["revenue (frozen quote)"]
    BR["billable_revenue (settled)"]
    AC["Σ OrderAdditionalCharge (additive)"]
    AS["allocated_share"]
  end
  subgraph REPORT["P&L / ops — read Order"]
    ACC["finance_accrual: income = Σ billable_revenue"]
    WO["WO display_revenue = Σ allocated_share"]
  end
  subgraph OUT["Invoice — output document for accounting"]
    INV["CustomerInvoice (reads settled figure)"]
    VAT["VAT / discount / terms (invoice-only)"]
    CN["Credit Note / cancel (accounting)"]
  end
  REV --> BR
  AC --> BR
  BR --> AS
  BR --> ACC
  AS --> WO
  BR -->|read, deterministic| INV
  INV --- VAT
  INV --- CN
  OUT -. never writes back .-x ORDER
```

### What the invariant means in practice

1. **Revenue, `billable_revenue`, margin, and ops income are read from Order fields only.** Every P&L surface (accrual dashboard, revenue-by-customer, WO profitability) sources Order, never `CustomerInvoice`.
2. **The invoice is a read + a collections record.** It snapshots the settled order figure, adds tax / terms / adjustment lines for accounting, and tracks payment. It is a document *about* revenue, not the revenue itself.
3. **Nothing on the invoice side mutates the Order.** Editing an invoice line, issuing a [[Credit Note]], or cancelling an invoice changes the AR document and the cash/AR view — it leaves `Order.revenue` and `Order.billable_revenue` untouched. Accounting can credit-memo to oblivion; the Order keeps what it holds.
4. **Tax and payment terms are output-layer, not revenue.** VAT and payment terms live on the invoice ([[ADR-153 — Operator-Driven Invoicing off Delivery Truth]]). Recognized revenue is pre-tax and set on the Order. **(Amended by [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]], 2026-12-16 — discounts were originally scoped here as invoice-only; they now have a first-class Order home (`OrderAdjustment`) and reduce recognized `billable_revenue`, because a negotiated discount is a reduction of earned revenue. Only VAT and payment terms remain invoice-only. A pure accounting goodwill credit on an already-issued invoice still belongs to the invoice/credit-note side.)**
5. **Additive charges are the operator's call on the Order.** [[Order Additional Charge]] rows settle into `billable_revenue`; they are TMS revenue independent of invoicing.

## Alternatives Considered

- **Treat the issued invoice as the revenue figure (bill-what-you-invoiced).** Rejected. Couples recognized revenue to a document that accounting edits freely; a credit note or a re-cut invoice would silently restate TMS revenue and break reproducibility. The Order must hold the truth the invoice merely reports.
- **A separate `t_order_pricing` / revenue table re-deriving tax + totals.** Rejected. Duplicates the invoice's tax authority and creates a second source of truth for the same number — the exact drift this ADR exists to prevent. Revenue already lives on the Order; tax already lives on the invoice; neither needs a third home.
- **Leave it implicit across ADR-006 / 153 / 177.** Rejected. The rule was real but unstated; ADR-006's "Canonical (Finance / Invoice)" heading even reads as if invoice were co-authoritative. A named invariant is cheap insurance against a future change wiring an invoice back into revenue.

## Consequences

- **Good:** One source of truth for revenue. Reporting, disputes, and audit all point at the Order.
- **Good:** The invoice layer is free to be messy (edits, credit notes, re-issues) without touching recognized revenue.
- **Good:** Post-order pricing and accessorials have an unambiguous home — the Order — and tax stays an output concern.
- **Tradeoff:** "Invoiced revenue" (AR view) and "recognized revenue" (Order view) can differ in a period; that gap is intentional signal (collections vs earned), surfaced by `finance_dashboard_service` vs `finance_accrual_service`, not a reconciliation bug.

## Related

- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — the base revenue-ownership decision this sharpens (Order vs Work Order; this ADR adds Order vs Invoice)
- [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]] — the invoice as an editable, operator-driven output
- [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]] — ordered/actual coexistence; the base never overwritten
- [[ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)]] — settlement writes `billable_revenue`; the invoice reads it
- [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] — additive charges on the Order
- [[Order]] / [[Customer Invoice]] / [[Credit Note]] — the entities on each side of the one-way flow
