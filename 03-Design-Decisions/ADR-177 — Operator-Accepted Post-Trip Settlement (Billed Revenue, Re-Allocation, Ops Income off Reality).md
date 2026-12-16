# ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)

#decision #module/order-mgmt #module/sales #module/work-order #status/active

> At the order completion-review gate, the operator **accepts** the post-trip repriced figure — the [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)|actual base]] **plus confirmed accessorials** — as the order's **billed revenue**. Accepting writes `billable_revenue` (the frozen `revenue`/ordered quote is left untouched), **re-runs the OrderLine's [[Allocation Rule]]** so each [[Order Location]]'s `allocated_share` reflects the settled number, and therefore the [[Work Order]]'s `display_revenue` / ops income follows — all off one operator-confirmed figure. The invoice then reads the settled number deterministically. Amends [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]], extends [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]] and [[ADR-011 — Partial Invoice Policy per Customer]], and pulls [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] / [[ADR-157 — Computed Overtime from Customer Working Hours]] into the settled figure and the ops-revenue view.

## Status

**Active — Phase 1 built 2026-12-12.** Written after operator testing of the rate-card fuel reprice: the [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)|ordered / actual]] coexistence is correct but leaves the operator with *two* numbers, and the committed per-location shares + Work Order income still reflect the *quote*, not what actually happened. The operator wants a single settled number at finish that flows to the invoice **and** to work income. This ADR is that settlement step. It does **not** overwrite the frozen quote.

**Amended by [[ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments]]** (2026-12-16): the settled formula gains a discount term — `settled = actual base + Σ surcharge − Σ discount`, floored at 0. More importantly, ADR-181 found that the **decline / COMPUTED path** here (`_compute_billable_revenue`) recognized the base only, so a completed-but-unsettled order's confirmed surcharges never reached `billable_revenue` / P&L. ADR-181 routes **every** `billable_revenue` writer — settle *and* decline — through one net `base + Σ surcharge − Σ discount` helper, so recognition no longer depends on whether the operator accepted settlement. Settlement still differs by using the *actual repriced* base and re-allocating; the decline path keeps the ordered/policy base but now recognizes surcharges and discounts too.

**Phase 1 (shipped, base `tms-2`):** `settle_order_revenue` at the completion-review accept gate — `POST /api/orders/<id>/complete-review` body `{accept_settlement, accepted_figure?}`. Writes `billable_revenue` = actual base + confirmed accessorials, `source = ACTUAL_REPRICE` (migration `a176actualreprice`), re-splits `allocated_share` on **repriced** lines over their DONE drops (fallback-priced lines keep their create-time split so partial deliveries never overbill — the delivered-only guard the build sketch glossed over), ordered `revenue` frozen. WO `display_revenue` follows for free (Σ allocated_share). Invoice `suggested_amount` reads the persisted base deterministically; surcharges stay separate charge lines (no double-count — the build sketch's "read billable_revenue" would double-count, so the transport suggestion reads the BASE). `get_order_cost_breakdown` reads stored `billable_revenue` when settled. Decline path unchanged (COMPUTED). Tests: `tests/test_adr177_settlement.py`.

**Phase 2 (shipped, base `tms-2`):** WO `display_revenue` gains a surcharge layer — for each settled order a WO serves, the WO's **pro-rata** share of that order's confirmed accessorials, weighted by its base contribution to the order's settled base (Σ over all WOs serving an order = the order's full surcharge; pre-settlement orders add nothing). This resolves the "TBD" surcharge→WO attribution: **pro-rata by base**, not per-stop attribution. Re-settle path: `resettle_order_revenue` + `POST /api/orders/<id>/resettle` re-accepts a completed, settled order after a late surcharge (guarded: COMPLETED + source ACTUAL_REPRICE). Read-only `preview_settlement` + `GET /api/orders/<id>/settlement-preview` backs the FE "accept the number shown" gate. Tests extend `tests/test_adr177_settlement.py` (10 total).

## Context

Today, after a trip:

- `Order.revenue` (ordered) is frozen at creation ([[ADR-006 — Revenue Lives on Order, Not Work Order]] / [[ADR-007 — PriceRule Mirrors CostRule]]) — the firm quote.
- [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]] computes an **actual** twin on read (delivered weight / actual distance / live fuel for rate cards) and surfaces it beside ordered. It **never** overwrites ordered — "the gap is information."
- [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]] makes the invoice an editable suggestion that pre-fills the actual where captured.
- Each [[Order Location]] carries `allocated_share` — the OrderLine revenue split across its drops by the snapshotted [[Allocation Rule]], **computed at order creation**. [[Work Order]] `display_revenue` is **computed-on-read** as `Σ allocated_share` over its DONE drops ([[ADR-006 — Revenue Lives on Order, Not Work Order]], Ops view).

Two gaps the operator hit:

1. **Two numbers, no settlement.** Ordered 330 vs actual 355 coexist forever; nothing makes the actual *the* billed figure in one confirmed act.
2. **Ops income is stale.** `allocated_share` and WO `display_revenue` are splits of the **ordered** quote. After a real trip they do not reflect the money actually earned — "the work income needs to change as well."

There is already a natural home for the act: the order **completion-review gate** (`PENDING_REVIEW` → `complete-review`), where completion side-effects fire, `billable_revenue` is computed ([[ADR-011 — Partial Invoice Policy per Customer]]), and **POST_TRIP accessorials are confirmed** ([[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] / [[ADR-157 — Computed Overtime from Customer Working Hours]]).

## Decision

**Add an operator-accepted settlement to the completion-review gate. Accepting writes the settled figure to `billable_revenue`, re-allocates it across drops, and lets ops income derive from that — the frozen `revenue`/ordered quote is never mutated. The invoice reads the settled figure.**

### The settled figure = reprice **+ confirmed surcharges**

The number the operator accepts is **not** the bare base reprice. It is:

```
settled = actual base (ADR-158 reprice: delivered weight / actual distance / live fuel)
        + Σ confirmed accessorials (ADR-154: detention, motorway, computed OT per ADR-157, …)
```

This is the same `billable_total = base + Σ accessorials` shape [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] already attaches on read; settlement **freezes the operator-confirmed version of it**. Surcharges must therefore be confirmed at or before the accept step, and — crucially — **the Work Order / ops-revenue view must include surcharges too**, not just the base, so ops margin reflects the full billed amount (not only the lane base).

### On accept (at the review gate)

```mermaid
flowchart TD
    G["Completion-review gate<br/>(PENDING_REVIEW)"] --> C["Confirm POST_TRIP surcharges<br/>(ADR-154 / ADR-157)"]
    C --> S["Show ordered vs settled<br/>(actual base + Σ surcharges)"]
    S -->|operator ACCEPTS| A1["1. Settle<br/>billable_revenue = settled<br/>source = ACTUAL_REPRICE<br/>revenue (ordered) UNTOUCHED"]
    A1 --> A2["2. Re-allocate<br/>re-run snapshotted AllocationRule<br/>→ update allocated_share on DONE drops"]
    A2 --> A3["3. Ops income derives<br/>WO.display_revenue = Σ allocated_share<br/>(compute-on-read, no WO write)"]
    A3 --> A4["4. Invoice reads billable_revenue<br/>(deterministic pre-fill)"]
    S -->|operator declines| K["Keep ordered as billed<br/>(no re-allocation)"]
```

1. **Settle.** `order.billable_revenue = settled`; `billable_revenue_source = ACTUAL_REPRICE` (new [[ADR-011 — Partial Invoice Policy per Customer]] source). `Order.revenue` (ordered) stays frozen — the quote, kept for audit, dispute ("quoted vs billed"), and reproducibility ([[ADR-006 — Revenue Lives on Order, Not Work Order]] / [[ADR-007 — PriceRule Mirrors CostRule]]).
2. **Re-allocate.** Re-run the OrderLine's **snapshotted** [[Allocation Rule]] on the settled base across its DONE drop [[Order Location]]s → overwrite `allocated_share` — **for repriced lines only** (per_weight/per_km/rate_card, whose actual is delivered-only); fallback-priced lines keep their create-time split so a partial delivery is never overbilled. (Surcharges do **not** touch `allocated_share` — build decision: they add a **pro-rata-by-base** layer on the WO side and ride as separate invoice charge lines. See Status.)
3. **Ops income derives for free.** [[Work Order]] `display_revenue` = `Σ allocated_share` is compute-on-read, so it now reflects the settled number with **no Work Order write**. This is how "the work income changes too" without a second source of truth.
4. **Invoice reads the settled figure.** The invoice line pre-fills `billable_revenue` deterministically (operator may still edit the line, but it no longer re-derives from a live reprice). This amends [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]]: the invoice reads the **settled** number, not a per-read suggestion.

### Operator-in-the-loop, quote preserved

Accept is an **explicit** action at the gate — never silent — honoring [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]]'s rejection of auto-rebill and [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]]'s operator-driven stance. The original quote survives as `revenue`; the gap `revenue − billable_revenue` stays first-class plan-vs-actual signal.

## Alternatives Considered

- **Overwrite `Order.revenue` (ordered) with the actual.** Rejected — destroys the firm quote, the ordered-vs-delivered dispute pair, and revenue reproducibility; explicitly rejected already by [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]]. Settling into `billable_revenue` gets the same billed number while keeping the quote.
- **Status quo (coexist + live invoice suggestion, no settlement).** Rejected — leaves two numbers and, decisively, never updates `allocated_share` / WO `display_revenue`, so **ops income stays on the quote**. The operator need is precisely that work income reflect reality.
- **Compute-on-read everything, persist nothing.** Rejected — ops income and the invoice need a **stable, operator-confirmed** figure that can be "accepted"; re-deriving every read is non-deterministic and un-acceptable (literally — there is nothing to accept).
- **Settle base only, ignore surcharges.** Rejected per the operator's note — the billed figure and the WO-side revenue must include confirmed accessorials, else ops margin understates the real income.

## Consequences

- **Good:** one operator-confirmed billed number; invoice, per-location shares, and WO/ops income all reflect reality off that one figure; the quote is preserved.
- **Good:** reuses the existing completion-review gate, `billable_revenue` + source ([[ADR-011 — Partial Invoice Policy per Customer]]), and the snapshotted [[Allocation Rule]]; WO income is derived, so no Work Order writes and no new WO-revenue store.
- **Tradeoff — `allocated_share` becomes mutable post-trip.** Today it is create-time only ([[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]] even says "do not read allocated_share for the actual path"). That note is **superseded here**: settlement re-writes it, and every reader must tolerate the re-split. Needs an audit of `allocated_share` readers.
- **Tradeoff — surcharge timing.** POST_TRIP surcharges must be confirmed at/before the accept step to land in the settled figure; a surcharge added *after* settlement needs a **re-settle** path (re-accept → re-allocate), not a silent drift.
- **Tradeoff — reopens the frozen-base invariant.** Mitigated: `revenue` stays frozen; only `billable_revenue` + `allocated_share` move, both of which are already "what's actually billed / ops view," not the quote.
- **Migration:** `billable_revenue_source` enum gains `ACTUAL_REPRICE`; no destructive migration (ordered untouched, `allocated_share` already a column).

## Build Sketch (for a later cut)

- **Service:** `settle_order_revenue(order, accepted_figure)` — set `billable_revenue` + source, re-run AllocationRule → rewrite `allocated_share` on DONE drops, bust order/WO detail caches. Called from the completion-review accept path.
- **Reprice source:** reuse `reprice_order_from_actuals` ([[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]]) for the base + `order_additional_charge` totals ([[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]]) for surcharges to form the proposed settled figure.
- **Invoice:** `customer_invoice_service.suggested_amount` reads the settled **base** deterministically when `source = ACTUAL_REPRICE` (the persisted `allocated_share` over DONE drops) instead of re-running the live reprice. **Correction (Phase 1 build):** it must NOT read `billable_revenue` directly — that figure folds in surcharges, which already ride as their own invoice charge lines (`_charge_lines_to_suggest`), so reading it would double-count the surcharge. Base-only transport suggestion + separate charge lines = `billable_revenue`.
- **WO revenue:** confirm `display_revenue` (and any ops P&L) includes the surcharge layer, not only `Σ allocated_share` base.
- **FE:** completion-review gate shows ordered vs settled (base + surcharge breakdown) with an Accept action; order detail reflects settled + keeps the ordered quote visible.

## Related

- [[ADR-158 — Post-Work Actual Reprice (Base off Delivery Truth)]] — the computed actual twin this settles; its "never overwrite" applies to `revenue`, not `billable_revenue`
- [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]] — invoice suggestion; amended to read the settled figure
- [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] / [[ADR-157 — Computed Overtime from Customer Working Hours]] — the surcharges folded into the settled figure and the WO-side revenue
- [[ADR-011 — Partial Invoice Policy per Customer]] — `billable_revenue` + source; gains `ACTUAL_REPRICE`
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] / [[ADR-007 — PriceRule Mirrors CostRule]] — the frozen quote this preserves; WO `display_revenue` = Σ allocated_share
- [[Allocation Rule]] — re-run on the settled base
- [[Order Location]] — `allocated_share` becomes mutable at settlement
- [[Work Order]] — `display_revenue` derives from the re-allocated shares
