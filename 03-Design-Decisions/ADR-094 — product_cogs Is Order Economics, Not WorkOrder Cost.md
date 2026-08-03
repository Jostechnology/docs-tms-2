# ADR-094 — product_cogs Is Order Economics, Not WorkOrder Cost

#decision #module/cost-ledger #module/sales #module/work-order #status/active

## Status

Accepted — 2026-06-14. Resolves the `events_cost` open item left by [[ADR-093 — product_cogs Cost Classification is one_off]]. Stops `product_cogs` `CostEvent`s from carrying `work_order_id`, so COGS never enters a WorkOrder's `events_cost`. COGS remains attributed to its Order solely via `source_ref` (the path settled in [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] L5 and [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]]). Includes a one-time backfill.

## Context

`product_cogs` is a goods purchase tied to one Order. It is **margin economics**, not the operating cost of running a trip. But in `sourced` mode the shipped emitter sets `work_order_id` on the COGS event (`app/services/sourcing_allocation_execution_service.py`, `_emit_product_cogs`), and that pulls it into the WorkOrder cost machinery where it does not belong.

**Verified current behaviour (2026-06-14):**

1. `work_order_repository.get_events_cost_for_wo` sums **all** `CostEvent`s by `work_order_id` with no `cost_type`/classification filter — so `product_cogs` is included in `wo.events_cost`.
2. `wo_cost_service._compute_per_stop_breakdown` splits `events_cost` **evenly across every stop** (`events_per_stop = events_cost / n`), with **no** filter on stop type or `OrderLocation.purpose`. The COGS amount is spread across both the procurement-pickup stops and the transport drop stop.
3. `wo_cost_service.compute_estimated_cost_for_order_line` adds the **full** `wo.cost` (including that `events_cost`) once per distinct WO touching the line — a deliberate planning-view over-estimate.

**Consequences as it stands:**

- **Category error (real today):** a goods COGS inflates the **transport** OrderLine's cost. Goods cost is rendered as trip operating cost.
- **Latent double-count (fires on build):** the moment the gross-margin view from ADR-075/092 is implemented — `revenue − Σ product_cogs − transport_cost` — COGS is subtracted **twice**: once as its own term, once because it already rode `events_cost` into the transport cost.
- **Cross-Order mis-attribution (latent):** one WO serves drops from multiple Orders. If/when the ADR-023 roll-up (`OrderLocation.cost` → `OrderLine.cost` → `Order.cost`) is implemented, the evenly-spread COGS would land on the **wrong** Orders' lines. *(Note: ADR-023 is currently design-only — `Order.cost` is an uncomputed column. So this specific harm is dormant, not active. See Open.)*

The root cause is using the lossy `events_cost` spread (even split across stops, full-WO-cost per line) to carry a cost that has an **exact, single owner**. COGS already knows its Order precisely via `source_ref`; routing it through `work_order_id` throws that precision away.

`record_only` mode (ADR-092) already emits `work_order_id = NULL` and is therefore already correct. This ADR brings `sourced` mode into line.

## Decision

**`product_cogs` `CostEvent`s are emitted with `work_order_id = NULL` in both modes. COGS is attributed to its Order exclusively through `source_ref`. It never contributes to any WorkOrder's `events_cost`, per-stop cost breakdown, or OrderLine cost.**

### Emit change (`sourced` mode)

In `_emit_product_cogs`, stop passing `work_order_id`. The event keeps `entity_type = SUPPLIER`, `entity_id = supplier_id`, `cost_type = 'product_cogs'`, `cost_classification = one_off` (ADR-093), `source_type = sourcing_allocation`, `source_ref = sourcing_allocation_id`. `record_only` (ADR-092) is unchanged.

Because `get_events_cost_for_wo` filters by `work_order_id`, a NULL `work_order_id` is automatically excluded — **no change needed in `get_events_cost_for_wo`, the per-stop breakdown, or the OrderLine cost function.** The fix is purely at emission.

### Operational provenance is preserved (indirectly)

Dropping `work_order_id` does not lose "which trip executed the purchase." It is recoverable: `source_ref` → `SourcingAllocation` → `pickup_order_location_id` → the `WorkOrderStop`(s) at that `OrderLocation` → WorkOrder. The link moves from a denormalised column to a join, consistent with COGS being Order-owned, not WO-owned.

### Consistency with ADR-015

[[ADR-015 — Per-WO Cost Events]] says a `one_off` event **with** `work_order_id` is a per-WO incidental that sums into `events_cost`. By emitting `product_cogs` with `work_order_id = NULL`, COGS is a `one_off` **non-WO** event — it does not become a per-WO incidental, and the ADR-015 rule needs **no exception**. (This is why "drop `work_order_id`" was chosen over "keep it but special-case `cost_type = 'product_cogs'` out of `get_events_cost_for_wo`": the latter would carve a permanent exception into the ADR-015 taxonomy. Rejected.)

### Backfill

One-time migration: `UPDATE t_cost_event SET work_order_id = NULL WHERE cost_type = 'product_cogs'`.

`work_order_id` is a provenance reference, not a financial amount — nulling it changes no `SUM(amount)` and is not an [[ADR-017 — Append-Only CostEvents]] violation (same reasoning as ADR-093's tag backfill). It **will** change derived views: any WorkOrder that hosted a procurement pickup will see its `events_cost` (and thus `wo.cost`, per-stop `cost`, and the `compute_estimated_cost_for_order_line` estimate for lines on that WO) **drop by the COGS amount**. That is the correction — those numbers were inflated. Affected WOs in terminal state have a locked-in `wo.cost` from `finalize_wo_cost`; the backfill should re-run cost finalization for those WOs (or accept the locked historical figure and apply the correction only to the live estimate path). **Decision: re-finalize affected terminal WOs** so stored `wo.cost` reflects the corrected (COGS-free) operating cost.

## Consequences

- **Good:** COGS is cleanly separated from trip operating cost. A transport OrderLine's cost no longer absorbs goods COGS.
- **Good:** The ADR-075/092 gross-margin view can be implemented without a double-count — COGS lives in exactly one place (its own term, attributed by `source_ref`).
- **Good:** Both modes emit identical-shaped `product_cogs` events (`work_order_id = NULL`). No mode fork.
- **Good:** No special-case filter added to the cost-rollup code; the fix is one line at emission plus a backfill.
- **Tradeoff:** "Which trip bought these goods" becomes a join through `SourcingAllocation.pickup_order_location_id` rather than a direct column. Acceptable — COGS is Order-owned.
- **Tradeoff:** Backfill restates `events_cost`/`wo.cost` for historical WOs with procurement pickups (downward). Requires re-finalizing affected terminal WOs. One-time, and it corrects an over-statement.

## Open

- **ADR-023 roll-up and `Order.cost` are not implemented.** `Order.cost`/`OrderLocation.cost` are uncomputed columns; `compute_estimated_cost_for_order_line` is the only live cost-to-line path and it intentionally over-estimates (full WO cost per line, no apportionment). This ADR removes COGS from that path but does **not** implement the canonical roll-up. The cross-Order mis-attribution risk stays dormant until ADR-023 ships; whoever implements it must apportion `events_cost` per stop/order, not spread evenly. Flagged for the ADR-023 implementation.
- **`events_cost` even-split across all stops.** Independent of COGS, `_compute_per_stop_breakdown` splits incidentals evenly across stops regardless of which stop the incidental actually belongs to. Out of scope here; noted for a future per-stop cost-attribution review.
- **Gross-margin view still unbuilt.** No `gross_margin` implementation exists yet (ADR-075/092 specify it notionally). When built, it must read `product_cogs` via `source_ref` (ADR-093 resolution) and rely on this ADR to keep COGS out of transport cost.

## Related

- [[ADR-093 — product_cogs Cost Classification is one_off]] — left this as its open item; also sets `one_off`
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — `sourced` emit path being changed
- [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] — already emits `work_order_id = NULL`; now matched by sourced mode
- [[ADR-015 — Per-WO Cost Events]] — `one_off` + `work_order_id` = per-WO incidental; COGS deliberately stays a non-WO event
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — design-only roll-up; must apportion when implemented
- [[ADR-017 — Append-Only CostEvents]] — why the provenance backfill is not a violation
- [[Cost Event]] · [[Sourcing Allocation]] · [[Work Order]]
