---
tags: [concept, module/order-mgmt, status/proposed]
---

# Order Adjustment

#concept #module/order-mgmt #status/proposed

> A **subtractive** entry on an [[Order]] — a negotiated discount, a volume deal, a goodwill concession. The revenue-side **negative mirror** of [[Order Additional Charge]] (and so of [[Cost Event]]): a point-in-time instance that snapshots its facts and never recomputes. Introduced by [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]]. **Proposed — Phase 1 of ADR-181** (ad-hoc manual adjustments + the recognition-path wiring are the keystone).

## Definition

An entry that reduces the recognized revenue of an Order, with its own reason, size, and timing. It never mutates `OrderLine.revenue` or `Order.revenue` (the frozen quote, [[ADR-006 — Revenue Lives on Order, Not Work Order]]); it is a subtractive layer over the base, exactly as an [[Order Additional Charge]] is an additive one. The order's **billable total = max(0, base + Σ active surcharges − Σ active discounts)**, computed on read and — crucially — recognized into `Order.billable_revenue` through **every** write-path, settled or not (see §Recognition).

An adjustment is created either **ad-hoc** (operator types it, no policy behind it) or **from a [[Discount Rule]]** (the rule resolves and pre-fills it). Either way the facts are **copied onto the row** at creation, so a later edit/close/replace of the rule never moves a historical adjustment.

Table `m_order_adjustment`. Tenant-scoped (`GroupScopedMixin`), audited (`AuditMixin`).

## Key Fields

| Field | Type | Description |
|---|---|---|
| `order_adjustment_id` | int | PK |
| `order_id` | int FK | → `m_order`, `ON DELETE CASCADE` |
| `source_rule_id` | int FK? | → [[Discount Rule]], **nullable**, `ON DELETE SET NULL`. NULL = ad-hoc with no policy. |
| `discount_type` | enum | `PROMOTIONAL \| VOLUME \| CONTRACT \| GOODWILL \| OTHER` (shared with [[Discount Rule]]) |
| `label` | string | Human/Thai-facing name; copied from the rule, or set directly |
| `method` | enum | `FLAT` or `PERCENT` |
| `amount` | decimal(14,4)? | The frozen ฿ magnitude for `FLAT` (NULL for `PERCENT`). A positive number that **subtracts**. `> 0`. |
| `rate` | decimal(6,4)? | The frozen fraction for `PERCENT` (NULL for `FLAT`). `∈ (0, 1]`. Magnitude is computed on read as `rate × base-in-context`. |
| `source` | enum | `MANUAL` (ad-hoc) or `RULE_APPLIED` (from a rule) |
| `note` | text? | Operator's reason / reference for this specific adjustment |
| `occurred_at` | datetime | When the discount was agreed (default: now, Bangkok) |
| `voided_at` | datetime? | Soft-remove. Append-only in spirit — **void, never hard-delete** |

**`FLAT` freezes an amount; `PERCENT` freezes a rate.** This is the one deliberate divergence from [[Order Additional Charge]] (which freezes a computed ฿ amount). A percentage discount is relative, so `PERCENT` carries its `rate` forward and resolves the ฿ figure against the base that each reader sees — the live base on the Order detail, the settled base at settlement, the invoice's own base on the draft. "5% off" always means 5% of what is actually recognized; there is no stale snapshot after a post-work reprice. See [[Discount Rule]].

## Recognition (the load-bearing part)

`Order.billable_revenue` is what P&L reads ([[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]]). An adjustment is netted into it through **one shared helper** (`net_billable(recognized_base, order) = max(0, base + Σ surcharge − Σ discount)`) that **every** writer calls, so recognition never depends on whether the operator settled:

- `_compute_billable_revenue` (declined / policy close, [[ADR-011 — Partial Invoice Policy per Customer]])
- `settle_order_revenue` / `resettle_order_revenue` ([[ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)]]) — on the actual repriced base
- the manual-override floor

The same helper fixed a pre-existing gap: surcharges previously reached `billable_revenue` only at settlement. **Floor at zero** — applying an adjustment (or voiding a surcharge) that drives the recognized figure below 0 is rejected with `DISCOUNT_EXCEEDS_BILLABLE` (dual-locale, [[ADR-114]]). **Ops income** follows: discounts ride a **pro-rata-by-base negative layer** on [[Work Order]] `display_revenue`, the surcharge treatment with the opposite sign.

## Lifecycle

**Create (manual)** — operator adds an adjustment: `discount_type`, `label`, `method`, `amount`/`rate`. `source = MANUAL`, `source_rule_id = NULL`.

**Create (from rule)** — operator applies a [[Discount Rule]] for a `discount_type`; the effective rule resolves (order shadows customer), and an adjustment is snapshotted with `source = RULE_APPLIED`.

**Void** — sets `voided_at`. A voided adjustment drops out of the net total and is not re-suggested for invoicing. No hard delete.

**Guards** — an adjustment cannot be added to a `CANCELLED` order (`COMPLETED` is allowed — a post-trip concession is a real case). `amount > 0` / `rate ∈ (0,1]`.

## How an adjustment reaches the invoice

At [[Customer Invoice]] draft composition, each active adjustment on an in-scope order becomes a **suggested negative** [[Invoice Line]] (a free line, `order_id = NULL`, `amount = −(resolved magnitude)`, with `source_order_adjustment_id` provenance and `order_code` for display). Because the transport suggestion reads the base and surcharges ride as their own lines, the invoice total `= base + Σ surcharge − Σ discount` matches the Order's `billable_revenue`, counted once. Finance edits or removes it — the invoice line is the billing truth ([[ADR-153 — Operator-Driven Invoicing off Delivery Truth]]). Redraft is idempotent.

## Related

- [[Discount Rule]] — the policy that pre-fills an adjustment
- [[Order]] — the adjustment's home; billable total = base + Σ surcharge − Σ discount
- [[Order Additional Charge]] — the additive mirror on the revenue side
- [[Invoice Line]] — where an active adjustment is suggested (negative free line + provenance)
- [[Cost Event]] — the structural analog on the cost side
- [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]]
- [[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]] — the invariant this makes whole
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — the frozen base this layer protects
- [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]] — the mutable invoice lines an adjustment feeds
