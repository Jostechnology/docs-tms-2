# Sourcing Allocation

#concept #module/inventory #module/order-mgmt #status/active

> Per-[[Order Product Line]] decision on how the demand is fulfilled. Multiple rows allowed per line — supports mixed sourcing across supplier sites. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Definition

A Sourcing Allocation says: "of the N units the customer ordered on this OrderProductLine, M units will be fulfilled by source S." S is either an existing [[Product Stock]] row (drawdown) or a spot purchase at a [[Supplier Site]].

Multiple allocations may exist per OrderProductLine — their `qty` values sum to the parent line's `qty` once the Order leaves draft. Mixing across sites and source types is native:

```
OrderProductLine: 3T sand
  Allocation: stock_drawdown · site A · 1T
  Allocation: stock_drawdown · site B · 1T
  Allocation: spot_purchase  · site C · 1T
```

Each allocation is linked to a procurement-pickup [[Order Location]]; multiple allocations may share one pickup stop (one truck stop loads two SKUs from the same site).

## Ownership

Allocations are created by the **planner** at Work Order planning time, not at order creation. Order creation produces a bare [[Order Product Line]] (demand only). The planner reads available [[Product Stock]] across [[Supplier Site]]s, decides the mix, persists allocations, then materialises pickup stops from them.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `sourcing_allocation_id` | integer | Unique identifier |
| `order_product_line_id` | integer FK | [[Order Product Line]] CASCADE |
| `source_type` | enum | `stock_drawdown` / `spot_purchase` |
| `supplier_site_id` | integer FK | [[Supplier Site]] where pickup happens RESTRICT |
| `product_stock_id` | integer FK? | NULL for spot_purchase. Required for stock_drawdown. RESTRICT |
| `qty` | decimal(12,3) | Portion of line qty fulfilled by this source |
| `cogs_unit_price` | decimal(14,4)? | Planned/quoted COGS per unit. Snapshot at allocation time. spot_purchase may leave NULL until truck reports actual |
| `pickup_order_location_id` | integer FK | Procurement-pickup [[Order Location]] RESTRICT |
| `status` | enum | `planned` / `executed` / `cancelled` |
| audit fields | | |

## Invariants (service-layer)

- `Σ qty across allocations for one OrderProductLine == OrderProductLine.qty` once the parent Order leaves `draft`.
- `source_type = stock_drawdown` ⇒ `product_stock_id IS NOT NULL` AND `ProductStock.supplier_site_id == this.supplier_site_id`.
- `source_type = spot_purchase` ⇒ `product_stock_id IS NULL`.
- `pickup_order_location_id` references an OrderLocation with `purpose = procurement_pickup` AND `supplier_site_id == this.supplier_site_id`.

## Lifecycle

| Status | Set when | Effects |
|---|---|---|
| `planned` | Planner persists the allocation | WO stops materialise but no stock movement yet |
| `executed` | Procurement-pickup stop completes | Emits [[Stock Movement]] (drawdown). Emits [[Cost Event]] `product_cogs`. For spot_purchase: also emits a shadow receipt movement |
| `cancelled` | Planner re-plans or WO cancelled before pickup | No stock impact. Allocation preserved for audit |

## At-stop execution

See sequence diagram in [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] L4 "Stop completion sequence". Summary:

- **stock_drawdown:** insert StockMovement (−qty), decrement ProductStock.qty_on_hand, emit CostEvent at `unit_cost_snapshot`.
- **spot_purchase:** prompt driver for actual paid price; insert shadow GoodsReceipt + StockMovement (+qty) then drawdown StockMovement (−qty) — net stock zero; emit CostEvent at actual paid price.

## Related

- [[Order Product Line]] — parent demand
- [[Product Stock]] — drawdown source
- [[Supplier Site]] — pickup site
- [[Order Location]] — procurement-pickup stop
- [[Stock Movement]] — emitted at execution
- [[Goods Receipt]] — shadow receipt on spot_purchase
- [[Cost Event]] — emitted at execution
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
