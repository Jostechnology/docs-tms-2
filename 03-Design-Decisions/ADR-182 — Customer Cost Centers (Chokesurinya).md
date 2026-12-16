# ADR-182 — Customer Cost Centers (Chokesurinya)

> **[Chokesurinya line only]** — ships on the `chokesurinya-*` branches for this operator's per-customer accounting buckets. **Not** part of base/saas; do not port to saas-dev/iso/thaimui. First chokesurinya-only *backend* divergence.

#decision #module/customer #module/order-mgmt #module/reports #status/accepted #scope/chokesurinya-only

> A **Cost Center** is a per-customer managed list of accounting buckets (e.g. a corporate customer's departments). Each [[Order]] line may be **tagged** with one of its own customer's cost centers. For now this drives **reporting/grouping** only; a future **invoice split** (bill one invoice per cost center) is the intended direction but is **explicitly deferred** — no invoice wiring is built under this ADR. **Chokesurinya-only**: the table, the `m_order_line` column, the endpoints, the FE and the report live only on the `chokesurinya-*` line and are on its do-not-port list.

## Status

**Accepted — 2026-12-16.** Decided with the operator; backend + frontend implementation in progress on `chokesurinya-dev`. This is the **first chokesurinya-only backend divergence** — [[ADR-169 — Directly-Payable Subcontract and Individual Drivers via Pay-Routed Work Order Legs]] was a *base* capability Chokesurinya merely switched on; this one does **not** land on base. See [[Variant — Chokesurinya]] §Backend deltas.

## Context

Chokesurinya is a human-transport operator. Its corporate customers (companies running staff shuttles / charter trips) each break their own spend into internal accounting buckets — departments, projects, cost centers. The operator needs each trip (order line) attributed to the paying bucket so revenue can be **grouped and reported per cost center**, and — later — so invoicing can be split per bucket.

Nothing like this exists in the model. `m_customer` has children `m_customer_location` and `m_customer_product`; there is no accounting-bucket concept. The requirement is net-new and customer-owned, so it mirrors the existing customer-child master pattern.

Two guards shaped the design:

- **Scope.** Only Chokesurinya has asked for this, and it is accounting-granularity specific to their corporate customers. Unlike [[ADR-169 — Directly-Payable Subcontract and Individual Drivers via Pay-Routed Work Order Legs]], there is no reason to carry a dormant capability onto base. It stays on the variant branch — the column and table simply never cherry-pick to `saas-dev`/`iso`/`thaimui`.
- **Blast radius.** The operator confirmed the money wiring (invoice split) is a *later* phase. To keep this phase small and reversible, the cost center is a **tag** — a nullable FK and a reporting dimension — with **zero** [[Cost Ledger]] / [[Cost Event]] / invoice coupling.

## Decision

**A Cost Center is a per-customer managed list. An order line carries an optional tag to one of its customer's cost centers. Reporting groups by it. Invoicing and the cost ledger are untouched.**

### Data model

```mermaid
erDiagram
  Customer ||--o{ CostCenter : owns
  CostCenter ||--o{ OrderLine : "tags (optional)"
  Order ||--o{ OrderLine : contains
  Customer ||--o{ Order : places

  CostCenter {
    int cost_center_id PK
    int customer_id FK "CASCADE — meaningless without customer"
    string code "unique per (customer, group)"
    string name
    bool is_active
  }
  OrderLine {
    int order_line_id PK
    int order_id FK
    int cost_center_id FK "SET NULL — line survives without one"
  }
```

- **`m_cost_center`** — `AuditMixin` + `GroupScopedMixin`. `customer_id` FK `ondelete='CASCADE'` (a cost center is meaningless without its customer). `code` + `name` + `is_active`. Unique `(customer_id, code, group_id)`.
- **`m_order_line.cost_center_id`** — FK `ondelete='SET NULL'`, **nullable**: existing lines predate the column, and a line is valid untagged. A supplied `cost_center_id` is validated to belong to the order's own customer; mismatches are rejected.
- All relationships `lazy='noload'` per repo FK/Select policy; read endpoints eager-load `cost_center` where the detail schema needs it.

### What is built now (operator-confirmed phase 1)

1. **Master + customer-page editing** — full CRUD of a customer's cost centers (mirrors `m_customer_product`). Endpoints:
   - `GET /api/customers/<id>/cost_centers`, `POST /api/customers/<id>/cost_centers`
   - `GET|PUT|DELETE /api/cost_centers/<id>`, `GET /api/cost_centers?page&per_page&search&customer_id`
2. **Order-line tagging** — each order line gets an optional cost-center picker (sourced from the selected customer's cost centers) on Order-Create; `cost_center_id` persists on line create/update.
3. **Report** — a **bespoke** `revenue_by_cost_center` report (own module under `app/reports/`, own FE component mirroring `RevenueByCustomerDetails`), grouping order-line revenue customer → cost center. Per the bespoke-per-report rule, it is **not** a parameter bolted onto base `revenue_by_customer`.

Thai label for the UI: **Cost Center**.

### Deferred — NOT built under this ADR

- **Invoice split per cost center.** The intended future: one [[Customer Invoice]] (or invoice group) per cost center. Documented here as direction only. No invoice-layer code, no [[Order Is the Revenue Ledger]] change, no new billing fields. Revisit as its own ADR when the operator prioritises it.
- **Any [[Cost Ledger]] / [[Cost Event]] / [[Cost Rule]] attribution** by cost center.

## Scope & do-not-port

`#scope/chokesurinya-only`. The `m_cost_center` table, the `m_order_line.cost_center_id` column + its migration, the `cost_center_*` service/repo/controller, the `revenue_by_cost_center` report, and the FE surfaces are **all** chokesurinya-only. They exist only on `chokesurinya-*` branches and must **not** be cherry-picked to `saas-dev`, `iso` or `thaimui`. Added to [[Variant — Chokesurinya]] do-not-port list.

## Consequences

- First precedent for a **variant-local backend column** on a shared base table (`m_order_line`). The isolation mechanism is the branch itself — there is no runtime feature flag; the column is simply absent from other lines' schema/migrations.
- Low reversibility cost: both schema additions are nullable / cascade-safe, and no money logic depends on them.
- When invoice split is taken up, this ADR is its context; that work gets its own ADR and must not retroactively widen this one's scope.
