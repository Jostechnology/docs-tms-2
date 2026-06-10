# ADR-040 — Single Active QuotationService per Customer Lane

#decision #module/order-mgmt #status/active

## Status

Accepted. Closes the resolution gap left by [[ADR-021 — QuotationService Keyed by Vehicle Type]] when a Customer holds multiple [[Quotation]]s.

## Context

Per [[ADR-021]], [[Quotation Service]] is uniquely keyed by `(quotation_id, service_id, vehicle_type_id)` — the uniqueness is scoped *within* one Quotation. Per [[Customer]], a customer may hold many Quotations (`Customer.md` ownership chain: `Customer → N Quotation`).

Nothing in the current model prevents two simultaneously active Quotations for the same Customer from carrying overlapping `(service_id, vehicle_type_id)` rows at different prices. When that happens:

- Order-time resolution is undefined. `Quotation.md` describes "*the* customer's Quotation catalog" (singular) and `Order.quotation_id` is a single FK — but the system has no rule to choose between the two candidate QuotationServices when an operator picks a lane.
- The PriceRule and AllocationRule snapshotted onto the new [[Order Line]] could come from either source. Wrong-price risk is real.
- Mid-flight amendments under [[ADR-024 — Quotation Amendment After In-Progress]] re-resolve "the current Quotation Service" at amendment time — same ambiguity.

A global "one accepted Quotation per customer" rule is too coarse: customers legitimately hold multiple parallel contracts (e.g. domestic-routes vs export-routes) that do not overlap on lanes. The constraint we actually need is at the lane level.

## Decision

**For any `(customer_id, service_id, vehicle_type_id)` triple, at most one [[Quotation Service]] row may have `status = active` at any given moment.** The check fires when a QuotationService transitions to `active`. On conflict, the operator must explicitly supersede the prior active row(s); the system flips the conflicting rows to `inactive` atomically as part of the transition.

This is the [[ADR-001 — Close and Replace, Never Mutate]] pattern applied across Quotations, not just within one.

### When the check fires

The validation runs at QuotationService activation. In practice this means:

| Trigger | Behaviour |
|---|---|
| Parent [[Quotation]] transitions `draft → sent` or `sent → accepted` | Every QuotationService child currently `active` is checked against the global invariant. |
| A new QuotationService row is added to an already-`accepted` Quotation and saved as `active` | That row is checked. |
| An existing `inactive` QuotationService is reactivated | That row is checked. |

Drafts do not trigger the check — a `draft` Quotation is workspace and may freely overlap any number of currently-active rows. Conflict resolution is deferred to activation, when the operator is committing.

### Conflict-resolution flow

1. Operator initiates the activation transition.
2. System scans for QuotationService rows where `status = active`, the parent Quotation belongs to the same Customer, and the `(service_id, vehicle_type_id)` matches any row about to be activated.
3. If matches exist, the system presents them to the operator: the conflicting Quotation, lane, vehicle type, current PriceRule, and the new replacement.
4. Operator confirms supersession.
5. The transition is executed atomically: conflicting rows flip to `inactive` (with an audit pointer to the superseding `quotation_service_id`) and the new rows become `active` in the same transaction.
6. If the operator declines, the activation aborts and no state changes.

A pure hard-error mode (force the operator to deactivate the old rows manually first, then retry) was rejected — it adds friction without improving safety, since the auto-deactivation is identical to the manual one and the audit pointer captures intent either way.

### Snapshot invariant is preserved

Existing [[Order Line]]s already carry their own PriceRule and AllocationRule snapshots ([[ADR-007 — PriceRule Mirrors CostRule]]). Deactivating a QuotationService never alters historical OrderLine revenue — the snapshot is the source of truth for any line already created. This is the same guarantee that already protects in-Quotation re-pricing; ADR-040 just extends its scope.

### Parent Quotation lifecycle

When all QuotationService children of an `accepted` Quotation become `inactive` (e.g. fully superseded by a successor Quotation), the parent Quotation remains `accepted`. It is preserved as a historical record. No automatic transition to a new parent status is introduced; the parent's `valid_to` and explicit operator action remain the way Quotations close out.

### Order-time resolution becomes deterministic

With this invariant in place, the order-creation menu (`Quotation.md:39-46`) resolves unambiguously. For any Customer × `(service, vehicle_type)`, exactly one active QuotationService exists. The Order's `quotation_id` is determined by the lane the operator picks — not by a separate "which quotation" prompt. The "which quotation does this Order belong to" UX problem disappears.

### Mid-flight amendments

[[ADR-024 — Quotation Amendment After In-Progress]] already specifies that amendment-time line additions price at the *current* Quotation Service. Under ADR-040, "current" is now unambiguous: the single active row for that lane, regardless of which Quotation it lives under. No change to ADR-024's stated semantics — only its preconditions.

### Database-level enforcement

The invariant must be enforced at the database, not only in application code. Because QuotationService does not carry `customer_id` directly (it inherits via the parent Quotation), the constraint requires either:

- A denormalised `customer_id` column on QuotationService with a partial unique index `UNIQUE (customer_id, service_id, vehicle_type_id) WHERE status = 'active'`; or
- A trigger or check function that looks up the parent Quotation's `customer_id` on insert/update.

The denormalised-column approach is preferred — `customer_id` on QuotationService is immutable for the row's lifetime (a QuotationService cannot move between Quotations of different Customers, since [[Service]] is per-customer per [[ADR-020 — Service Is Per-Customer]]) and the partial unique index is the cheapest possible enforcement.

### What this does *not* change

- The `(quotation_id, service_id, vehicle_type_id)` unique key from [[ADR-021]] is retained — it still prevents two rows for the same lane *within* one Quotation.
- The Service catalog is unchanged. Service stays per-customer, vehicle-type-free.
- The Order data model is unchanged. `Order.quotation_id` remains a single FK and is set to the parent Quotation of the lane the operator selects.
- Snapshot semantics on OrderLine are unchanged.

## Consequences

- **Good:** Order-time resolution is deterministic. The "which quotation does this lane belong to" question has exactly one answer.
- **Good:** Wrong-price risk from cross-quotation overlap is eliminated at the source — at write time, before any Order can be created against an ambiguous catalog.
- **Good:** Reuses existing primitives. `QuotationService.status` is already `active`/`inactive`; close-and-replace is already the pricing-update pattern.
- **Good:** Permits legitimate multi-quotation customers. A domestic Quotation and an export Quotation can both be `accepted` and currently valid as long as their lane sets are disjoint.
- **Good:** Database-enforced. The invariant cannot be silently violated by a buggy code path.
- **Tradeoff:** Activation is no longer a pure status flip — it may require operator confirmation and can fail. Acceptable: activation is a deliberate commercial commitment, not a high-frequency operation.
- **Tradeoff:** Customers who renegotiate one lane in a new Quotation will leave the old Quotation partially deactivated. This is intentional (preserves history) but means "the Quotation document the customer signed" can drift from "the lanes currently active under it." UX must surface this clearly when viewing a Quotation: which of its lines are still active vs superseded by which other Quotation.
- **Tradeoff:** The `customer_id` denormalisation on QuotationService adds a column that must be set on insert and never updated. Worth it for the index.

## Open Question — Multi-Quotation Orders

A separate question came up while drafting this ADR: should a single [[Order]] be allowed to span lanes from multiple Quotations (e.g. a domestic-routes Quotation and an export-routes Quotation), or must one Order map to exactly one Quotation? Today, `Order.quotation_id` is a single FK and forces one-Quotation-per-Order. This is *not* changed by ADR-040 — the lane-uniqueness invariant works under either rule. The decision is deferred to a future ADR.

## Related

- [[Quotation]]
- [[Quotation Service]]
- [[Order]]
- [[Order Line]]
- [[Customer]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-007 — PriceRule Mirrors CostRule]]
- [[ADR-020 — Service Is Per-Customer]]
- [[ADR-021 — QuotationService Keyed by Vehicle Type]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
