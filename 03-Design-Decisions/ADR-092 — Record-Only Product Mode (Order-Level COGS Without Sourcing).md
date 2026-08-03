# ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)

#decision #module/sales #module/order-mgmt #module/cost-ledger #status/active

## Status

Accepted — 2026-06-14. Amends [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] without mutating its existing layers. Adds an **order-level mode selector** that lets a product order carry a raw, directly-entered COGS per line — no [[Sourcing Allocation]], no inventory, no procurement-pickup stops, no [[Supplier]] — while still producing the **same `CostEvent product_cogs` ledger truth** that the full sourcing flow produces. Builds on [[ADR-049 — Product Sales Extension (Model B)]] (the L1 demand line) and [[ADR-017 — Append-Only CostEvents]] (correction discipline).

## Context

ADR-075 made product sourcing a six-layer extension, each layer optional above L1. But the *cheapest real-world case* is still more expensive than it needs to be.

Many tenants do not run an inventory system. They integrate TMS with a third-party ERP/WMS that already owns goods, stock, vendors, and purchasing. For TMS, all they want is:

> "OrderLine 1 → location X carries product Y, sell price 10, cost 5. Record it. Show it in margin reports. That's it."

No vendor record. No purchase order. No goods receipt. No allocation decision. The price and cost are **facts handed to TMS by the upstream system**, not values TMS discovers by executing a procurement flow.

ADR-075 already half-supports this on the demand side — `OrderProductLine` is self-contained, takes a third-party import directly (`{sku_code, name, qty, unit_price}`), and even has a `cogs_unit_price` field. The gap is on the **cost-ledger side**:

1. **COGS only reaches reports via `CostEvent`.** The Order margin formula (ADR-075 L5, [[Integration — Order × Cost Ledger]]) reads:
   ```
   Order.gross_margin = Order.revenue
                      − Σ CostEvent.amount WHERE order_id = this AND event_type = product_cogs
                      − (transport costs)
   ```
   `OrderProductLine.cogs_unit_price` is explicitly **"display-only, derived from allocations"** — no report reads it.

2. **The only emitter of `product_cogs` is sourcing.** ADR-075 emits the CostEvent at **procurement-pickup stop completion**, driven by a `SourcingAllocation`. No allocation ⇒ no procurement stop ⇒ no CostEvent ⇒ the ERP-supplied cost shows on the line but **never enters a single margin report**.

So a tenant who just wants "price 10, cost 5" today must either spin up the full L2–L4 sourcing machinery (supplier sites, allocations, procurement stops they will never drive a truck to) or accept that their margin reports are blind to COGS. Both are wrong for this segment.

### What we are *not* doing

We are **not** adding a second margin path that reads `cogs_unit_price` directly. That would make "COGS" mean two different things depending on the order, and split every cost/margin query. The whole value of the Cost Ledger is that `CostEvent` is the single source of truth (ADR-002, ADR-017). We keep that. The only thing record-only mode changes is **what emits the CostEvent and when** — not what reports read.

## Decision

**Add an order-level `product_mode` selector. In `record_only` mode, COGS is entered raw on each `OrderProductLine` and emitted as a `product_cogs` `CostEvent` at order/line confirmation — bypassing L2 (allocation) and L4 procurement-pickup stops entirely** *(and, historically, L3 inventory — that layer no longer exists for anyone since [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]])*. **The CostEvent shape is identical to ADR-075 L5, so every downstream report is mode-blind.**

This is, in ADR-075 layer terms, **L1 + L5(direct) + L6** — demand line, direct COGS, invoice presentation — with L2/L3/L4-procurement switched off.

### The mode selector — `m_order.product_mode`

| Field | Type | Notes |
|---|---|---|
| `product_mode` | enum NOT NULL DEFAULT `sourced` | `sourced` \| `record_only` |

- **`sourced`** (default): existing ADR-075 behaviour, unchanged. Product lines are fulfilled via `SourcingAllocation`; COGS emitted at procurement-pickup stop completion. Backward compatible — every existing order is `sourced` with no backfill.
- **`record_only`**: no allocations, no inventory, no procurement stops. `cogs_unit_price` is entered directly on each line. COGS emitted at confirmation.

**Why order-level (not tenant-level, not per-line):**
- *Per-line* would let one line be sourced and its sibling record-only on the same order — re-introducing the divergence trap inside a single order. Rejected.
- *Tenant-level* was considered but is needlessly rigid: a tenant that mostly runs record-only may still want one genuinely sourced order. The order is the natural unit — it is exactly the scope a `CostEvent` is keyed to (`order_id`), and the unit the operator reasons about when they create it.
- *Order-level* lets the toggle live at order creation, frozen at confirm (see invariants). Coherent reports, maximal flexibility.

### `record_only` semantics

| Layer | In `record_only` |
|---|---|
| **L1 — Demand** (`OrderProductLine`) | Unchanged. Self-contained line; `unit_price` = sell price (revenue), `cogs_unit_price` = **directly entered** cost. |
| **L2 — Sourcing** (`SourcingAllocation`) | **Forbidden.** Zero allocation rows for any line on a `record_only` order. |
| **L3** | **No longer exists** — the inventory layer was retired for all modes by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]. No `Supplier`/`SupplierSite` required in `record_only` either way. |
| **L4 — Route execution** | **Customer-drop stops only.** No `procurement_pickup` `OrderLocation`. Delivery WO is ordinary ADR-049. |
| **L5 — Cost** | COGS emitted by the **direct emitter** below, not by stop completion. |
| **L6 — Invoice presentation** (`invoice_mode`) | Unchanged and orthogonal. `itemised` / `all_in` work exactly as ADR-075. |

### `cogs_unit_price` — dual semantics (amends ADR-075 L5)

`OrderProductLine.cogs_unit_price` now has **two source modes**, selected by the parent order's `product_mode`:

| `product_mode` | `cogs_unit_price` meaning | Source of truth |
|---|---|---|
| `sourced` | Weighted-avg planned COGS, **derived** from child `SourcingAllocation` rows (ADR-075 L5, unchanged). Display cache. | The `SourcingAllocation` set. |
| `record_only` | **Directly entered** COGS per unit (manual UI or third-party import). | The field itself — this *is* the truth on the demand side. |

`supplier_id` on the line stays **NULL** in `record_only` (no vendor entity). Operators who want a free-text supplier reference put it in line `description` or `metadata`; modelling a vendor is out of scope for this mode by design.

Immutability is preserved (ADR-049): `cogs_unit_price`, like `unit_price`, is fixed at line creation. Corrections are cancel-and-re-add, which drives the reversal path below.

### L5(direct) — the record-only COGS emitter

**Trigger.** COGS lifecycle is tied to the `OrderProductLine` lifecycle, not to stop execution:

| Event | CostEvent action |
|---|---|
| Order with product lines transitions out of `draft`/`pending` (confirm) | For each line with non-NULL `cogs_unit_price`: emit one `product_cogs` event. |
| Product line added to an already-confirmed `record_only` order | Emit on add. |
| Product line cancelled | Emit a **reversing** event (ADR-017). |
| COGS correction | Cancel + re-add the line ⇒ reversal of the old event + a fresh event. No mutation. |

**Emitted `CostEvent` — identical shape to ADR-075 L5, differing only in source and trigger:**

| CostEvent field | `record_only` value |
|---|---|
| `event_type` | `product_cogs` *(same as ADR-075)* |
| `cost_classification` | same value ADR-075 L5 assigns to `product_cogs` *(see Open — L5 uses a label not yet in the ADR-014 enum)* |
| `amount` | `OrderProductLine.qty × OrderProductLine.cogs_unit_price` |
| *(Order link)* | Not a column — resolved via `source_ref` → `OrderProductLine` → Order (see attribution note below) |
| `work_order_id` | **NULL** — COGS is a commercial fact known at order time, not tied to delivery WO execution, and WO → Order is one-to-many so it could not key the Order anyway |
| `source_type` / `source_ref` | **`order_product_line`** / `order_product_line_id` *(new source_type; parallel to ADR-075's `sourcing_allocation`)* |

> **Attribution is via `source_ref`, not a column (resolved — no `order_id` column added).** `CostEvent` has no `order_id`; the discriminator is `cost_type = 'product_cogs'`, a string, not `event_type`. A COGS event resolves to its Order by `source_ref` → `OrderProductLine` → Order (in `sourced` mode, one extra hop through `SourcingAllocation`). Adding an `order_id` column was rejected: it would make COGS events shape-inconsistent with every other CostEvent (fuel/driver costs are WO-keyed and Order-attributed by distribution, never by a column). Crucially, `work_order_id` is **not** the COGS attribution path either — one WO serves drops from multiple Orders, so WO → Order is one-to-many. That is exactly why `record_only` setting `work_order_id = NULL` is **correct, not provisional**: COGS ownership never depended on `work_order_id`.

Resolving the event to its Order by `source_ref` as above, the margin sum has no report fork. A `record_only` order's gross margin is:
```
Order.gross_margin = Order.revenue
                   − Σ CostEvent.amount WHERE order_id = this AND event_type = product_cogs
                   − (transport costs)
```
— the exact same query that serves a `sourced` order. **Reports are mode-blind.**

`work_order_id = NULL` means this COGS does not roll into any `WorkOrder.events_cost` bucket and is not smoothed into Cost Per Km — correct, since record-only COGS is order economics, not vehicle operating cost.

### Mode-switch safety — "nothing breaks when the user changes it"

The guarantee the operator asked for, made structural:

1. **Same schema both modes.** `record_only` adds no table and no column beyond `m_order.product_mode`. It *uses fewer* of the ADR-075 tables, never different ones.
2. **Same ledger truth both modes.** Both terminate in a `product_cogs` `CostEvent` resolved to its Order via `source_ref` → `OrderProductLine` → Order. Every cost/margin/invoice report reads that, never the mode.
3. **Mode is editable only while the order is `draft`/`pending` (pre-confirm).** Before confirm, no CostEvent and no allocation exists, so flipping the toggle is free. **At confirm the mode freezes** for that order's lifetime.
4. **Confirmed orders are never retroactively rewritten.** Changing a *future* order's mode, or a tenant default, leaves every already-emitted CostEvent untouched. History stays valid.

A confirmed `record_only` order that later genuinely needs sourcing is not flipped in place — it is cancelled and re-created (or handled as a new order). Accepted; flipping mid-life would mean reconciling raw COGS against allocation COGS, which is exactly the divergence this ADR avoids.

### Validation (service-layer)

- `product_mode = record_only` ⇒ **no `SourcingAllocation`** may reference any of the order's product lines (reject at allocation create).
- `product_mode = record_only` ⇒ **no `procurement_pickup` `OrderLocation`** on the order.
- `product_mode` is mutable only while `status` ∈ {`pending`/draft}; immutable after confirm.
- L6 `all_in` revenue rules (ADR-075) apply unchanged regardless of mode.

## Consequences

- **Good:** The cheapest real case — "carry product, price, cost; report margin" — needs L1 + a flag, nothing else. No vendor, no PO, no GR, no allocation.
- **Good:** Third-party ERP integration is trivial: push `{sku_code, name, qty, unit_price, cogs_unit_price}` to the line; confirm the order; COGS is in the ledger. No procurement choreography to drive from outside.
- **Good:** One margin/cost query serves both modes. No report forks, no `cogs_unit_price`-vs-`CostEvent` reconciliation.
- **Good:** ADR-075 unmutated. `sourced` is the default; every existing order keeps its behaviour with no backfill.
- **Good:** Mode-switch safety is structural (shared schema + shared ledger truth + freeze-at-confirm), not a runtime special-case.
- **Tradeoff:** `cogs_unit_price` now means two things depending on `product_mode`. Mitigated by the freeze-at-confirm rule and the dual-semantics table above; readers must check `product_mode` before treating the field as a derived cache.
- **Tradeoff:** A new `CostEvent.source_type` value (`order_product_line`) and a second emit trigger for `product_cogs`. Two code paths produce the same event_type; both must keep the shape identical or reports drift. Concentrated in one emitter, testable by asserting shape-equality across modes.
- **Tradeoff:** `record_only` COGS carries `work_order_id = NULL`, so it is invisible to per-WO cost views by construction. Intended (it is order economics, not WO operating cost), but per-WO product-cost analysis is simply not available in this mode.
- **Tradeoff:** No in-place upgrade from `record_only` to `sourced` after confirm. Operators who outgrow the mode re-create the order.

## Open

- **`product_cogs` cost_classification is unspecified in the enum.** ADR-075 L5 labels the COGS event `cost_classification = direct_variable`, but the controlled enum from [[ADR-014 — Cost Classification]] is `fixed_time | variable_usage | one_off` — `direct_variable` is not a member. This ADR deliberately does **not** resolve it (out of scope; would change `sourced` behaviour too). Both modes must use whatever value the codebase actually emits for `product_cogs` today so they stay identical. Flagged for a dedicated ADR-014/ADR-075 reconciliation: COGS is order-tied and must **not** be smoothed into Cost Per Km, which argues for `one_off` (with `order_id` set, `work_order_id` optional) rather than any `variable_usage` mapping.
- **Tenant default for `product_mode`.** This ADR scopes the toggle to the order. A per-tenant *default* (so a record-only shop does not pick the mode on every order) is a settings/feature-flag concern, parallel to ADR-075's deferred "per-tenant module enablement UI." Deferred.
- **Free-text supplier on record-only lines.** Some ERPs send a supplier name string without TMS owning a `Supplier`. Currently parked in `description`/`metadata`. If it becomes a reporting need, add an optional `supplier_name` snapshot string to `OrderProductLine` (string, not FK) — does not require the L3 `Supplier` entity. Deferred.

## Related

- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — the six-layer parent this amends; `sourced` mode *is* ADR-075
- [[ADR-049 — Product Sales Extension (Model B)]] — the L1 self-contained `OrderProductLine` both modes share
- [[ADR-017 — Append-Only CostEvents]] — reversal/correction discipline for the direct emitter
- [[ADR-014 — Cost Classification]] — the enum the `product_cogs` classification must reconcile to (see Open)
- [[ADR-002 — Compute on Read, Cache When Needed]] — why margin reads `CostEvent`, not the line cache
- [[Integration — Order × Cost Ledger]] — the mode-blind margin formula
- [[Order]] · [[Order Product Line]] · [[Cost Event]] · [[Sourcing Allocation]]
