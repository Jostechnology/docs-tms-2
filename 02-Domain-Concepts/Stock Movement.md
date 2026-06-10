# Stock Movement

#concept #module/inventory #status/active

> Append-only ledger of qty changes per [[Product Stock]]. Pattern reused from [[ADR-017 — Append-Only CostEvents]]. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Definition

Every change to `ProductStock.qty_on_hand` is mirrored as one Stock Movement row. Rows are **never updated**. Corrections take the form of new reversal rows with opposite sign and `movement_type = reversal`.

The authoritative `qty_on_hand` for a [[Product Stock]] is `Σ StockMovement.qty WHERE product_stock_id = X`. The persisted `qty_on_hand` field on ProductStock is a cache.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `stock_movement_id` | integer | Unique identifier |
| `product_stock_id` | integer FK | [[Product Stock]] CASCADE |
| `qty` | decimal(14,3) | Signed. + = receipt; − = drawdown / adjustment-down |
| `movement_type` | enum | `receipt` / `drawdown` / `adjustment` / `reversal` |
| `source_type` | enum | `goods_receipt` / `sourcing_allocation` / `manual` |
| `source_id` | integer? | Typed reference per `source_type` (not an FK — same pattern as [[Payment]] in [[ADR-050 — Three Billing Documents Share One Payment Ledger]]) |
| `unit_cost_snapshot` | decimal(14,4)? | For drawdowns: weighted_avg_cost at the moment of drawdown. Drives the matching [[Cost Event]] `product_cogs` amount |
| audit fields | | |

## Append-only rule

Rows are never `UPDATE`d. To reverse a movement: insert a new row with the opposite sign and `movement_type = reversal`. The original remains for audit.

## Cache write rules

When inserting a movement row, in the same transaction:
1. `ProductStock.qty_on_hand += qty` (signed).
2. If `movement_type = receipt`: update `ProductStock.weighted_avg_cost` per the formula in [[Product Stock]].

## Related

- [[Product Stock]] — parent
- [[Goods Receipt]] — emits positive movements
- [[Sourcing Allocation]] — emits negative movements at drawdown
- [[Cost Event]] — drawdown emits a matching product_cogs event using `unit_cost_snapshot`
- [[ADR-017 — Append-Only CostEvents]] — sister pattern in cost ledger
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
