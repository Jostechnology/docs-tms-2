# ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)

#decision #module/sales #module/order-mgmt #module/cost-ledger #status/active

## Status

Accepted — 2026-07-20. Amends [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] (retires its L3 inventory layer and rewrites spot execution stock-free), [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] (lightly — its "L3 untouched" row now reads "L3 no longer exists"), [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] (extends the inline-WO extension with a driver-rate override at creation), [[ADR-081 — Line Sequence Numbers for Human-Readable Line Codes]] (drops the `ProductGoodsReceiptLine` row), and [[ADR-049 — Product Sales Extension (Model B)]] (its forward-pointer to ADR-075 no longer includes per-supplier inventory).

**Amended 2026-07-20 — buy-side purchase fields** (§6): `SourcingAllocation` gains optional `buy_unit` / `buy_qty` / `buy_unit_price` so operators can record the purchase in the supplier's unit (per truckload/คัน) while `qty` stays in selling units; `cogs_unit_price` is derived from the pair. Extends the §3 price-resolution chain. Autofill of the buy side from `m_supplier_product` is specified in [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]].

## Context

ADR-075 designed product sourcing as six layers, with **L3 — Inventory** (`ProductStock`, `StockMovement`, `ProductGoodsReceipt` + lines) serving the "Flow A" stocked-sand-trader pattern: pre-buy at supplier sites, hold stock, draw it down per order. The layer was built, migrated, and shipped.

The customer never used it. Every real product order has run **Flow B only** — spot purchase: the truck drives to the supplier site, buys on the spot, delivers. The L3 tables held no operational data; worse, the spot path was *paying rent to the unused layer*: every spot execution fabricated a **shadow goods receipt plus two `StockMovement` rows** (receipt then drawdown, net zero) purely to keep the inventory ledger formally consistent for stock that never existed. The `qty_on_hand` drift tradeoff, the reconciliation job, and the shadow-row noise were all cost with no user.

The product owner confirmed the goods-receipt entity goes too — there is no standalone "record a supplier purchase into stock" act left once stock itself is gone. Purchases are recorded by the act of sourcing an order.

Two adjacent conveniences ride along in this ADR because they land in the same release and touch the same flows: capturing the sourcing decision **at order creation** (the product-order form knows the supplier), and setting a **driver rate override at WO creation** (the same form assigns the driver and often knows the special deal).

**Scope guard:** this retires the *product* inventory layer only. Spare Parts inventory is a deliberately parallel, independent module — ADR-075 explicitly did not share code with it, and nothing here touches it.

## Decision

### 1. Retire L3 — delete the inventory entities

`ProductStock`, `StockMovement`, and `ProductGoodsReceipt` (+ `ProductGoodsReceiptLine`) are **deleted** — models, tables, endpoints, and the domain-concept docs. Not deprecated, not left empty-in-schema: removed. The ADR-075 stance of "unused tables exist at zero cost" is reversed for L3 — the shadow-receipt mechanics proved the cost was not zero.

`Supplier` and `SupplierSite` **stay**. They are re-homed as the vendor master data for spot sourcing: a SupplierSite is now purely a spot pickup point (routing target + snapshot source for procurement-pickup `OrderLocation`s), no longer a stock holder.

### 2. Spot-only sourcing enum

`SourcingAllocation.source_type` keeps only **`spot_purchase`**. `stock_drawdown` is removed from the enum, the invariants, and the lifecycle. `SourcingAllocation.product_stock_id` is **dropped** — it existed only to point drawdowns at stock.

### 3. Stock-free spot execution

Procurement-pickup stop completion no longer touches any inventory construct. For each `spot_purchase` allocation on the completed stop, the service:

1. **Resolves the unit price**: stop-completion actual **buy pair** (`buy_qty` + `buy_unit_price` in `spot_purchase_actuals`, derived per §6) → else stop-completion actual `cogs_unit_price` (`spot_purchase_actuals` supplied by driver/dispatcher) → else the allocation's snapshot `cogs_unit_price` → else **error** (the stop cannot complete a priced-nothing allocation). *(Chain extended by the 2026-07-20 amendment, §6.)*
2. Writes the resolved price to `SourcingAllocation.cogs_unit_price`.
3. Emits the `product_cogs` [[Cost Event]] (`amount = qty × resolved unit price`) — shape, classification ([[ADR-093 — product_cogs Cost Classification is one_off|ADR-093]]), and attribution ([[ADR-094 — product_cogs Is Order Economics, Not WorkOrder Cost|ADR-094]]) all unchanged.
4. Sets allocation `status = executed`.

No shadow receipt, no movement rows. **The purchase audit trail is now: the `SourcingAllocation` row (who/where/qty/price, audited) + the `product_cogs` CostEvent (ledger truth) + the `supplier_spend` report (aggregation).** That is one honest record per purchase instead of four rows across three tables.

### 4. Inline sourcing at order creation (softens ADR-075 "planner late-binding")

The product-order form (`/order/create` สินค้า mode) lets the user pick a **supplier site + optional initial cost/unit per product line**. The `POST /orders` payload carries, per product line:

```
sourcing: { supplier_site_id, cogs_unit_price? }
```

When present, `order_service` creates a **`planned` spot `SourcingAllocation` for the full line qty** immediately after order creation (delegating to the sourcing service per the service-composition rule). The price remains overridable at pickup-stop completion via the existing `spot_purchase_actuals` path — the order-time figure is a planned snapshot, the stop-time actual is truth.

This deliberately softens ADR-075's "allocations are created by the planner at WO planning time" stance: **allocation may now be captured at order creation as a convenience** when the operator already knows the source (the dominant spot case — "buy the sand at Saraburi pit, deliver to X"). The planner keeps full ownership afterwards: allocations can be cancelled and re-created at planning time exactly as before. Late-binding remains available; it is no longer mandatory.

Per [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)|ADR-092]], `sourcing` on a `record_only` order is **rejected** — that mode forbids allocations, unchanged.

### 5. Driver rate override at WO creation (extends ADR-112's inline WO)

`POST /api/orders/<id>/create_work_orders` (the ADR-112 chaining endpoint, already extended 2026-07-20 with inline `{vehicle_id, driver_id, trailer_vehicle_ids}`) additionally accepts:

| Body field | Rule |
|---|---|
| `rate_override_amount` | Requires `driver_id` in the same body. May be `0` (a valid "this trip pays nothing beyond salary" deal) |
| `rate_override_reason` | **Required whenever the amount is set** |

The pair is threaded onto the created **main** `WorkOrderDriver.rate_override_amount` / `rate_override_reason`. Semantics are exactly the existing per-WO override ([[Driver Rate]], locked 2026-05-13): the amount **replaces all rate-book accrual** (per_trip + per_stop + per_km) for that driver on that WO; salary share is unaffected; editable until the WO reaches a terminal status. This adds a third entry point (create-time), not a third semantics.

### 6. Buy-side purchase fields on SourcingAllocation *(amendment — 2026-07-20)*

Operators buy and sell the same material in **different units**: sand is bought per truckload (คัน) at the pit but sold to the customer per ตัน. Forcing the purchase to be entered as a per-selling-unit price meant mental arithmetic at the worst moment (stop completion) and lost the record of what was actually agreed with the supplier. Three optional columns fix this:

| Field | Type | Rule |
|---|---|---|
| `buy_unit` | string(50)? | Free-text label of the supplier's unit ("คัน", "เที่ยว", "truckload"). Informational |
| `buy_qty` | decimal(12,3)? | Quantity purchased, in buy units |
| `buy_unit_price` | decimal(14,4)? | Price per buy unit |

**Rules:**

- `buy_qty` and `buy_unit_price` **must come together** (both set or both NULL); `buy_unit` is an optional label alongside them.
- `qty` **stays in selling units** and keeps driving the coverage invariant against `OrderProductLine.qty` — the buy side never participates in coverage math.
- When the pair is present, `cogs_unit_price` is **derived, not entered**:

  ```
  cogs_unit_price = buy_qty × buy_unit_price / qty      (per selling unit)
  ```

  so the OPL weighted-average COGS summary and the `product_cogs` emission (`amount = qty × cogs_unit_price`, §3) stay consistent with zero downstream change — every consumer keeps reading a per-selling-unit price.
- **Execution precedence (§3 step 1, extended):** stop-completion `spot_purchase_actuals` may supply the buy pair as the actual ("paid 3,200 for 2 loads"). Resolution order: **actual buy pair → actual `cogs_unit_price` → snapshot `cogs_unit_price` → error**. A resolved buy pair overwrites the allocation's buy fields and its derived `cogs_unit_price`.
- **Autofill:** picking the supplier site prefills `buy_unit` / `buy_unit_price` from `m_supplier_product` by sku match — see [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]]. Prefill only; always override-able.

**Deliberately not a UoM system.** There is no unit registry, no conversion table, no validation that "คัน" means the same thing twice. The buy side is a *recorded fact plus one division*. A full unit-of-measure ADR (typed units, conversions, per-supplier pack sizes) remains a possible future; this amendment is the minimal alternative chosen for now. **(Open/Deferred.)** *(Partially resolved 2026-07-20 by [[ADR-117 — Unit Registry (Verified Units, Not UoM)]]: a minimal per-tenant unit registry now hard-validates catalog/master units — but `buy_unit` here stays permissive free text with an FE mismatch warning only, and conversions/typed units remain deferred.)*

### What is unchanged

| Layer | Status |
|---|---|
| **L1 — Demand** (`OrderProductLine`) | Unchanged |
| **L2 — Sourcing** (`SourcingAllocation`) | Kept, minus `product_stock_id` and the `stock_drawdown` enum value; gains optional buy-side fields (§6, 2026-07-20) |
| **L4 — Route execution** | `procurement_pickup` `OrderLocation`s + stops unchanged |
| **L5 — Cost** | `product_cogs` CostEvent shape, trigger-at-stop-completion, `source_ref` attribution — unchanged |
| **L6 — Invoice** | `invoice_mode` itemised/all-in — unchanged |
| Reports | `supplier_spend` and `product_pl` unchanged (they read allocations + CostEvents, not stock). **`stock_valuation` is retired** with its subject matter |
| [[ADR-092]] `record_only` mode | Unchanged (it never touched L3) |
| Spare Parts inventory | Untouched — separate module by design |

## Consequences

- **Good:** The spot path — the only path anyone uses — sheds three tables, the shadow-receipt fiction, the `qty_on_hand` drift class of bugs, and the reconciliation job. What remains is exactly the data the business generates.
- **Good:** The common case ("buy at site S, deliver to X") is captured in one act at order creation instead of a mandatory later planner session; the planner still owns re-planning.
- **Good:** Special driver deals are recorded at the moment they are agreed (WO creation), so `work_order.cost` (its `driver_cost` term) is correct from WO close with no PATCH round-trip. (Driver pay is never a CostEvent — it is the computed `driver_cost` component of `work_order.cost`; see [[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]].)
- **Consequence (FE):** the order-detail page now reads `GET /api/orders/<id>/cost` and displays **product COGS separate from transport cost**, per [[ADR-094 — product_cogs Is Order Economics, Not WorkOrder Cost|ADR-094]]'s separation mandate.
- **Tradeoff:** If a stocked-inventory operator ever materialises, L3 must be re-designed, not un-deleted — and ADR-075's own "Open" item (operator-owned yards would break `SupplierSite` semantics anyway) suggests a fresh design would be needed regardless. Accepted.
- **Tradeoff:** Order-time sourcing snapshots a price days before pickup. Mitigated: the stop-completion actual always wins, and the allocation remains cancellable pre-execution.
- **Tradeoff:** Two conveniences (sourcing capture, rate override) now live in order-creation flows, thickening the create payload. Both are optional fields; omitting them yields exactly the prior behaviour.

## Related

- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — the six-layer parent; L3 retired here, banner added there
- [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] — the no-sourcing sibling mode, unaffected in substance
- [[ADR-093 — product_cogs Cost Classification is one_off]] · [[ADR-094 — product_cogs Is Order Economics, Not WorkOrder Cost]] — COGS ledger rules, unchanged and now the whole audit story
- [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] — inline-WO extension gains the rate override
- [[ADR-081 — Line Sequence Numbers for Human-Readable Line Codes]] — PGRC line-code row removed
- [[ADR-049 — Product Sales Extension (Model B)]] — L1 base, unchanged
- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]] — `m_supplier_product` prefills the §6 buy-side fields
- [[Sourcing Allocation]] · [[Supplier]] · [[Supplier Site]] · [[Order Product Line]] · [[Cost Event]] · [[Driver Rate]]
