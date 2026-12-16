---
tags: [concept, module/order-mgmt, status/proposed]
---

# Discount Rule

#concept #module/order-mgmt #status/proposed

> The policy behind an [[Order Adjustment]] — *under what circumstance* a discount applies and its default size. The **revenue-side subtractive mirror** of [[Surcharge Rule]] (which is itself the mirror of [[Cost Rule]]): method-parameterised, time-ranged, close-and-replace, never mutated. Introduced by [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]]. **Proposed — not yet built** (Phase 2 of ADR-181; the ad-hoc [[Order Adjustment]] ships first).

## Definition

A Discount Rule describes a standing reduction — e.g. "5% contract discount" or "300฿ off" for a customer. It does not itself discount anything; an operator **applies** it to an [[Order]], which resolves the effective rule and snapshots an [[Order Adjustment]] from it. v1 is a **catalog**, not an auto-firing engine — nothing fires automatically (deferred, [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]] §4, mirroring the [[ADR-164 — Computed-Charge Resolver Registry]] shape).

A rule is scoped to a **customer** or to a single **order** (the override). Table `m_discount_rule`. Tenant-scoped (`GroupScopedMixin`), audited (`AuditMixin`).

## Key Fields

| Field | Type | Description |
|---|---|---|
| `discount_rule_id` | int | PK |
| `scope_type` | enum | `CUSTOMER` or `ORDER` |
| `scope_id` | int | Polymorphic: customer_id when `CUSTOMER`, order_id when `ORDER` (plain int, discriminated by `scope_type`) |
| `discount_type` | enum | `PROMOTIONAL \| VOLUME \| CONTRACT \| GOODWILL \| OTHER` (shared with [[Order Adjustment]]) |
| `label` | string | Human/Thai-facing name, copied onto adjustments created from this rule |
| `method` | enum | `FLAT` or `PERCENT` |
| `params` | JSON | Method-specific — see below |
| `condition_note` | text? | **Free text** describing the circumstance (v1 — not auto-evaluated) |
| `effective_from` | date | |
| `effective_until` | date? | NULL = open |
| `status` | enum | `ACTIVE` or `ARCHIVED` |

## Methods

| Method | Params | Magnitude at apply |
|---|---|---|
| `FLAT` | `{ amount }` | `amount` — a fixed ฿ reduction, frozen onto the adjustment |
| `PERCENT` | `{ rate }` | `rate` ∈ (0, 1] of the **base**; the rule stores the rate, the [[Order Adjustment]] freezes the **rate** (not a ฿ amount) and resolves its magnitude on read against the base-in-context |

**Why `PERCENT` freezes a rate, not an amount.** A percentage discount is inherently relative. If "5%" froze a ฿ figure off the ordered base at apply, a post-work reprice ([[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]]) of the base would leave a stale number. So `PERCENT` carries the rate forward and "5% off" always means 5% of what is actually recognized. See [[Order Adjustment]].

**Base of the percent (v1).** A `PERCENT` discount applies to the **base** only (`OrderLine` revenue / actual base), not to base + surcharges. "X% off the whole bill including OT" is a later rule variant ([[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]] §Open-questions).

## Resolution (order shadows customer)

The **effective** rule for an `(order, discount_type)` is the **order-scoped** open-ACTIVE rule if one exists, else the **customer-scoped** one. "Open" = `status = ACTIVE` and `effective_from ≤ today (Bangkok) ≤ effective_until | NULL`. At most **one** open rule per `(scope_type, scope_id, discount_type)` within a group — the single-active invariant, as [[Surcharge Rule]] and in the spirit of [[ADR-040 — Single Active QuotationService per Customer Lane]].

(Applying an explicit `discount_rule_id` bypasses resolution and uses that specific rule, provided it is open and scoped to the order or its customer.)

## Close and Replace

A rule's pricing is **never mutated in place**. To change it: close the current open rule (set `effective_until`) and create a successor — close-and-replace, like [[Surcharge Rule]] / [[Price Rule]] / [[Cost Rule]] ([[ADR-001 — Close and Replace, Never Mutate]]). Single-active is enforced in-service (MySQL cannot express a "unique where open" constraint); creating against an open rule is rejected rather than silently superseded. `ARCHIVED` frees the key.

## Permissions

Discount Rule CRUD is gated on the **`PRICING_CONSOLE`** permission module ([[ADR-074 — Cost and Pricing Permission Modules]]), as [[Surcharge Rule]].

## Related

- [[Order Adjustment]] — the instance a rule pre-fills
- [[Surcharge Rule]] — the additive mirror on the revenue side
- [[Cost Rule]] — the structural analog on the cost side
- [[Order]] / [[Customer]] — the two scopes a rule binds to
- [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]]
- [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] — the additive twin
- [[ADR-040 — Single Active QuotationService per Customer Lane]] — the single-active-per-key spirit
- [[ADR-074 — Cost and Pricing Permission Modules]] — the permission module
