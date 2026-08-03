# Sourcing Allocation

#concept #module/order-mgmt #status/active

> Per-[[Order Product Line]] decision on how the demand is fulfilled. Multiple rows allowed per line — supports mixed sourcing across supplier sites. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]; spot-only since [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]].

## Definition

A Sourcing Allocation says: "of the N units the customer ordered on this OrderProductLine, M units will be bought on the spot at [[Supplier Site]] S." Spot purchase is the only source type — the stocked-inventory drawdown path was retired by ADR-115 (the entities behind it are deleted).

Multiple allocations may exist per OrderProductLine — their `qty` values sum to the parent line's `qty` once the Order leaves draft. Mixing across sites is native:

```
OrderProductLine: 3T sand
  Allocation: spot_purchase · site A · 1T
  Allocation: spot_purchase · site B · 1T
  Allocation: spot_purchase · site C · 1T
```

Each allocation is linked to a procurement-pickup [[Order Location]]; multiple allocations may share one pickup stop (one truck stop loads two SKUs from the same site).

## Ownership

Allocations are normally created by the **planner** at Work Order planning time — order creation produces a bare [[Order Product Line]] (demand only), and the planner decides the site mix and materialises pickup stops from it.

**Order-creation capture ([[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] §4):** the product-order form may carry per-line `sourcing: {supplier_site_id, cogs_unit_price?}` in the `POST /orders` payload; when present, a `planned` spot allocation for the full line qty is created right after order creation. This is a convenience for the dominant case where the operator already knows the source — the planner can still cancel and re-create it at planning time, and the stop-completion actual price still overrides the order-time snapshot. Rejected for `record_only` orders ([[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)|ADR-092]]).

## Key Fields

| Field | Type | Description |
|---|---|---|
| `sourcing_allocation_id` | integer | Unique identifier |
| `order_product_line_id` | integer FK | [[Order Product Line]] CASCADE |
| `source_type` | enum | `spot_purchase` — sole value ([[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] removed `stock_drawdown`) |
| `supplier_site_id` | integer FK | [[Supplier Site]] where pickup happens RESTRICT |
| `qty` | decimal(12,3) | Portion of line qty fulfilled by this source. **Always in selling units** — drives the coverage invariant below |
| `buy_unit` | string(50)? | Free-text supplier unit label ("คัน", "truckload"). Informational. ADR-115 §6 (2026-07-20). **Deliberately unvalidated** against the [[Unit]] registry — actuals and history must never be blocked; FE shows a non-blocking warning when it mismatches the supplier catalog unit ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]] §3–4) |
| `buy_qty` | decimal(12,3)? | Quantity purchased in buy units. Must come together with `buy_unit_price` (both or neither) |
| `buy_unit_price` | decimal(14,4)? | Price per buy unit. When the pair is present, `cogs_unit_price` is **derived** = `buy_qty × buy_unit_price / qty` (per selling unit) |
| `cogs_unit_price` | decimal(14,4)? | Planned/quoted COGS **per selling unit**. Snapshot at allocation (or order-creation) time; derived from the buy pair when present; overwritten with the resolved actual at execution |
| `pickup_order_location_id` | integer FK | Procurement-pickup [[Order Location]] RESTRICT |
| `status` | enum | `planned` / `executed` / `cancelled` |
| audit fields | | |

*(`product_stock_id` was dropped by ADR-115 along with the drawdown path.)*

## Invariants (service-layer)

- `Σ qty across allocations for one OrderProductLine == OrderProductLine.qty` once the parent Order leaves `draft`.
- `pickup_order_location_id` references an OrderLocation with `purpose = procurement_pickup` AND `supplier_site_id == this.supplier_site_id`.

## Lifecycle

| Status | Set when | Effects |
|---|---|---|
| `planned` | Planner persists the allocation — or order creation does, via the inline `sourcing` payload (ADR-115 §4) | WO stops materialise; nothing paid yet |
| `executed` | Procurement-pickup stop completes | Unit price resolved and written to `cogs_unit_price`; emits [[Cost Event]] `product_cogs` |
| `cancelled` | Planner re-plans or WO cancelled before pickup | No cost impact. Allocation preserved for audit |

## At-stop execution

Stock-free since ADR-115 (see the rewritten sequence diagram in [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] L4). At procurement-pickup stop completion, per allocation:

1. **Resolve the unit price** (chain extended by ADR-115 §6): stop-completion actual **buy pair** (`buy_qty` + `buy_unit_price` in `spot_purchase_actuals` — derived to a per-selling-unit price) → else stop-completion actual `cogs_unit_price` → else the allocation's snapshot `cogs_unit_price` → else **error**.
2. Write the resolved price to `cogs_unit_price` (a resolved buy pair also overwrites the buy fields); set `status = executed`.
3. Emit the `product_cogs` [[Cost Event]] (`amount = qty × resolved price` — `qty` in selling units, always).

The executed allocation row + the CostEvent + the `supplier_spend` report together form the purchase audit trail (no goods receipt, no stock movement).

## Related

- [[Order Product Line]] — parent demand
- [[Supplier Site]] — spot pickup site
- [[Order Location]] — procurement-pickup stop
- [[Cost Event]] — emitted at execution
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
- [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]] — spot-only; §6 buy-side fields (buy per คัน, sell per ตัน)
- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]] — picking the supplier site prefills `buy_unit` / `buy_unit_price` from `m_supplier_product` (sku match), falling back to `m_product.base_buy_unit` / `base_buy_price` ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]] §5); prefill only, always override-able
