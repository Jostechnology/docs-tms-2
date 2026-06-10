# ADR-048 — Order Can Stand Alone, Quotation Optional

#decision #module/order-mgmt #status/active

## Status

Accepted — 2026-05-07. Extended 2026-05-07: `Order.quotation_id` fully removed (not just nullable). See "Extension" section below.

## Context

Today, [[Order]] is structurally bound to [[Quotation]]:

- `Order.quotation_id` is `NOT NULL`.
- `OrderLine.quotation_service_id` is `NOT NULL`. Each line's `PriceRule`, `AllocationRule`, and `quoted_distance_km` are snapshots copied from a [[Quotation Service]] at order creation.
- `OrderLine.service_id` is `NOT NULL`. The line's [[Order Location]]s are seeded from the referenced [[Service]]'s template stops.

This was a deliberate early design. It bought three things:

1. **Snapshot convenience.** Operator picks a quotation lane → price + locations populate.
2. **Audit chain.** Every Order traces to a signed contract.
3. **Order-time price determinism** ([[ADR-040 — Single Active QuotationService per Customer Lane]]) — a `(customer, service, vehicle_type)` lane resolves to exactly one active QS, and therefore one price.

In practice, the binding turns out to be a policy, not a data-model necessity. Several legitimate flows do not fit:

- **Spot transport.** A walk-in customer, an emergency one-off, a lane the customer's existing Quotation does not cover. Operator wants to quote inline and ship — no Quotation creation step.
- **Internal / test moves.** Same shape as spot — no contract.
- **Repeat customers' off-catalog lanes.** Customer has a Quotation for their main routes but occasionally needs an unusual run.
- **Product sales (forthcoming).** A customer who sells goods (Model B per the product-extension discussion) may place an order containing only product lines and no transport line at all, or a transport line whose pricing is a flat delivery fee not tied to a per-lane Quotation. See "Forward compatibility" below.

The current schema cannot represent any of these without forcing a fake Quotation, which dirties the catalog and undermines [[ADR-040]]'s invariant for the lanes that actually do appear in real Quotations.

What an Order *actually* requires is: a customer, locations, and revenue inputs. Quotation/Service/QuotationService are *one source* for those values; the schema should not pretend they are the *only* source.

## Decision

**An Order may exist without a Quotation. Quotation linkage is optional, not required, on Order and on OrderLine. The same data-model invariants that protect snapshot integrity continue to hold whether the source was a Quotation Service or operator-authored inline at order time.**

### Schema changes

| Column | Before | After |
|---|---|---|
| `Order.quotation_id` | `NOT NULL` | **DROPPED** — see Extension below |
| `OrderLine.quotation_service_id` | `NOT NULL` | `NULLABLE` |
| `OrderLine.service_id` | `NOT NULL` | `NULLABLE` |

### Extension — Order.quotation_id fully removed

After further review, `Order.quotation_id` was dropped entirely rather than made nullable. Rationale:

1. **Redundant.** Traceability to the source Quotation is already available via `OrderLine.quotation_service_id → QuotationService.quotation_id`. Storing it on Order was denormalization with no unique benefit.
2. **Ambiguous in mixed-line orders.** An Order can carry lines from QSs under different Quotations (ADR-040 allows one active QS per lane across any Quotation). `Order.quotation_id` cannot meaningfully point to a single Quotation when multiple are involved.
3. **Simplifies UX.** Order creation flow changes from "pick customer → pick quotation → pick QS" to "pick customer → pick active QS for customer directly". [[ADR-040]] guarantees at most one active QS per lane — the quotation picker was always selecting from a set of one.
4. **Invoice policy.** The Quotation step in [[ADR-011]]'s resolution order is removed. Policy now resolves as `Order.invoice_policy_override ?? Customer.default_invoice_policy`.

Migration: `b3c4d5e6f7a8` drops the column. New endpoint `GET /api/customers/{id}/active_quotation_services` replaces the need to fetch a Quotation before listing its QSs.

`Order.customer_id` and `OrderLine.vehicle_type_id` remain `NOT NULL`. Customer is the commercial counter-party (always required). Vehicle type drives cost paths (driver rate, vehicle class allocation) regardless of pricing source.

### Two creation modes

The Order service exposes two paths to the same Order shape:

| Mode | Source | Required inputs |
|---|---|---|
| **Quotation-mode** (default for known repeat lanes) | QS snapshot | Pick `(customer, service, vehicle_type)` → resolves to active QS → snapshots PriceRule, AllocationRule, `quoted_distance_km`, OrderLocations from ServiceStops |
| **Spot-mode** | Operator inline | Customer, vehicle_type, OrderLocations (picked from CustomerLocations or ad-hoc), PriceRule authored inline (`scope_type='order_line'`), AllocationRule authored inline, `quoted_distance_km` if the chosen pricing method needs it |

Both modes produce an Order whose lines carry a complete, self-contained snapshot. Downstream code (revenue calc, invoicing, cost-back, work-order generation) does not branch on mode — it reads the snapshot.

### `PriceRule.scope_type='order_line'` is the inline-pricing path

[[Price Rule]] already defines two scope types: `quotation_service` (catalog) and `order_line` (snapshot). Quotation-mode creates an `order_line`-scoped copy of the QS rule. Spot-mode authors an `order_line`-scoped rule directly with operator-supplied params. The `order_line` scope is the carrier; the *origin* differs between modes but the carrier does not. This was already the schema's intended shape; ADR-048 ratifies it.

### Snapshot integrity preserved

- **Revenue stability.** OrderLine still carries its own immutable PriceRule + `quoted_distance_km`. Re-pricing the catalog (Quotation-mode) or the operator subsequently editing other Orders (spot-mode) cannot retroactively change historical revenue. [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped]] still holds.
- **Allocation.** OrderLine.AllocationRule is similarly snapshotted regardless of mode. [[ADR-039 — VRP Pickup Split via OrderLocation Children]] is unaffected.
- **Locations.** OrderLocation copies fields from CustomerLocation per [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] regardless of whether they were seeded via ServiceStops or picked directly.

### ADR-024 amendments under spot-mode

[[ADR-024 — Quotation Amendment After In-Progress]] specifies that amendment-time line additions price at the *current* Quotation Service. For spot-mode orders, no QS exists. The amendment path becomes:

- **Adding a new OrderLine to a quotation-mode Order** — same as today: resolve the active QS for the lane and snapshot.
- **Adding a new OrderLine to a spot-mode Order** — operator authors a fresh inline PriceRule + AllocationRule for the new line. No catalog reference.
- **Mixed amendments** — a quotation-mode Order may receive a spot-priced amendment line (e.g. an unusual extra leg). The line carries a `scope_type='order_line'` PriceRule with no QS link. This is allowed and explicit.

### ADR-040 lane-uniqueness scope

[[ADR-040]]'s invariant — at most one active QuotationService per `(customer, service, vehicle_type)` — fires only on QS activation. Spot-mode orders bypass QS entirely and therefore neither contribute to nor benefit from this invariant. This is intentional: the invariant exists to make order-time *catalog resolution* deterministic. When there is no catalog lookup, there is no ambiguity to resolve.

Operational caveat: if operators consistently spot-quote a lane that has an active QS, they are undercutting their own catalog without an audit trail back to the contract. This is a process discipline issue, not a data-model issue. UX should default known-customer-known-lane flows to quotation-mode; spot-mode is the explicit alternate path.

### Invoice policy resolution

The existing resolution order from [[ADR-011 — Partial Invoice Policy per Customer]] is:

```
1. Order.invoice_policy_override
2. Quotation.default_invoice_policy
3. Customer.default_invoice_policy   ← floor
```

Spot-mode orders skip step 2 (no Quotation). The chain still terminates at the Customer floor. No change to ADR-011 needed.

### Cross-customer reporting

[[Customer]] cross-customer reporting groups on `service.name` (per [[ADR-020 — Service Is Per-Customer]]). Spot-mode OrderLines have nullable `service_id`. Cross-customer reports bucket these as `service_id=NULL` ("ad-hoc") rather than try to fabricate a synthetic service. Existing per-customer reports that filter `service_id IS NOT NULL` continue to work; reports that want to include spot lines must opt in.

### Forward compatibility — Model B (product sales)

A future Sales/Catalog extension introduces `OrderProductLine` for sold goods. Such lines are not transport jobs and do not need a Quotation Service. ADR-048's nullability on `Order.quotation_id` is the precondition that allows a Model B order to have:

- Only `OrderProductLine` rows (pure product sale, customer collects)
- Only `OrderLine` rows (current TMS shape)
- Both (bundled invoice — products + transport)

Model B itself is out of scope for ADR-048 and will land in a separate ADR. ADR-048 only ensures the Order entity does not block its arrival.

### What this does *not* change

- Customer is still required on every Order.
- VehicleType is still required on every OrderLine.
- OrderLine still carries its own immutable PriceRule + AllocationRule + `quoted_distance_km` snapshot.
- OrderLocation still snapshots from CustomerLocation per ADR-009.
- WorkOrder layer is unchanged — it consumes OrderLocations regardless of how they got there.
- ADR-040's invariant is unchanged in scope (still QS-only).

## Consequences

- **Good:** Spot transport, internal moves, off-catalog one-offs, and Model B product orders are all expressible without dummy quotations or schema bypasses.
- **Good:** Quotation reverts to its proper role — a *catalog optimization for repeat business*, not a structural prerequisite.
- **Good:** Snapshot integrity, revenue stability, and the trace test are unchanged. All downstream invariants survive.
- **Good:** `PriceRule.scope_type='order_line'` finally has a first-class authoring path.
- **Tradeoff:** Audit chain weakens for spot-mode orders. There is no contract document to point at; the audit becomes "operator X authored price P at time T". UX must capture authoring intent (operator, optional free-text justification, optional link to customer email/phone request).
- **Tradeoff:** Operators may abuse spot-mode to bypass the quotation discipline. UX should make quotation-mode the friction-free default for known lanes, and spot-mode require an explicit choice.
- **Tradeoff:** Cross-customer reporting needs an explicit policy for null-service lines. One-time decision; not load-bearing.
- **Migration:** Three columns become nullable. No data backfill. Code paths in order-creation must branch by mode; downstream paths do not.

## Implementation Notes

- Migration: a single Alembic revision flipping the three columns to nullable. No data change.
- Service layer: `create_order` accepts a `mode` discriminator (`quotation` | `spot`) and dispatches. Both producers terminate in the same persistence path. Validation is mode-specific.
- PriceRule writer: spot-mode constructs `PriceRule(scope_type='order_line', scope_id=order_line_id, ...)` with operator-supplied `method` + `params`. Quotation-mode copies from QS as today.
- AllocationRule writer: same pattern.
- Order schema serialiser: `quotation_id`, `quotation` nested, `quotation_service_id`, `service_id`, `service` nested all become `allow_none=True` on read.
- Reporting: existing cross-customer service.name groupings filter `service_id IS NOT NULL` explicitly to preserve current behavior; a new view "ad-hoc spot lines" surfaces the null bucket.

## Related

- [[Order]]
- [[Order Line]]
- [[Quotation]]
- [[Quotation Service]]
- [[Price Rule]]
- [[Allocation Rule]]
- [[Customer]]
- [[ADR-007 — PriceRule Mirrors CostRule]]
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-011 — Partial Invoice Policy per Customer]]
- [[ADR-020 — Service Is Per-Customer]]
- [[ADR-021 — QuotationService Keyed by Vehicle Type]]
- [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]]
- [[ADR-040 — Single Active QuotationService per Customer Lane]]
