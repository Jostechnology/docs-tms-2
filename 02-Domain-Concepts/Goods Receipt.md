# Goods Receipt

#concept #module/inventory #status/active

> Records the operator paid a supplier and stock arrived at a [[Supplier Site]]. Emits positive [[Stock Movement]] rows. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Definition

A Goods Receipt is a header row plus one or more child lines, each describing a product received into stock. Lines emit one positive [[Stock Movement]] each at insert time, and update the target [[Product Stock]]'s `qty_on_hand` and `weighted_avg_cost`.

**A Goods Receipt is not itself a [[Cost Event]].** It records that stock arrived (and a parallel AP obligation to the supplier exists). The CostEvent for COGS is emitted only when the stock is *consumed* by an order — at [[Sourcing Allocation]] execution — not at receipt time. This prevents unsold stock from hitting Order margin reports prematurely.

Operator AP for the receipt itself (paying the supplier) is out of scope for ADR-075; tracked out of band today. See ADR-075 "Open" section.

## Key Fields

### m_goods_receipt (header)

| Field | Type | Description |
|---|---|---|
| `goods_receipt_id` | integer | Unique identifier |
| `supplier_id` | integer FK | [[Supplier]] RESTRICT |
| `supplier_site_id` | integer FK | [[Supplier Site]] where stock arrives RESTRICT |
| `receipt_code` | string(50) UNIQUE | Operator's receipt number |
| `received_at` | datetime | |
| `total_amount` | decimal(14,4) | Σ line totals |
| `notes` | text? | |
| audit fields | | |

### m_goods_receipt_line

| Field | Type | Description |
|---|---|---|
| `goods_receipt_line_id` | integer | Unique identifier |
| `goods_receipt_id` | integer FK | parent CASCADE |
| `product_stock_id` | integer FK | Target [[Product Stock]] RESTRICT. Created at the supplier site if not yet present (service-layer) |
| `qty` | decimal(14,3) | Received quantity |
| `unit_cost` | decimal(14,4) | Price paid per unit (drives weighted_avg_cost update) |
| `line_total` | decimal(14,4) | qty × unit_cost |

## Lifecycle

1. Operator records a purchase from a supplier — header + lines.
2. For each line:
   - Locate or create the target ProductStock at the given supplier site.
   - Emit a positive [[Stock Movement]] with `movement_type = receipt`.
   - Update `ProductStock.qty_on_hand` and `weighted_avg_cost`.
3. Receipt is preserved unchanged once issued. Corrections happen via reversal: either a new GoodsReceipt with negative qty (refund/return to supplier) or a manual `adjustment` Stock Movement.

## Shadow receipt — spot purchase path

When a [[Sourcing Allocation]] with `source_type = spot_purchase` executes, the system emits a **shadow** GoodsReceipt automatically (single line, qty = allocation.qty, unit_cost = driver-confirmed actual). The shadow receipt is functionally identical to a manual one but is auto-tagged for reporting clarity — these "received-and-consumed" rows show that the operator paid the supplier for goods that never sat in stock.

## Related

- [[Supplier]] · [[Supplier Site]]
- [[Product Stock]] — target of receipts
- [[Stock Movement]] — emitted ledger entries
- [[Sourcing Allocation]] — consumes stock added by receipts; triggers shadow receipts on spot purchases
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
