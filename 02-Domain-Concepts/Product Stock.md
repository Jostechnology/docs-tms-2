# Product Stock

#concept #module/inventory #status/active

> Per-(SupplierSite × product) on-hand quantity. Authoritative qty = Σ [[Stock Movement]]; `qty_on_hand` is a cache. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Definition

Product Stock tracks how much of a given product is currently held at a specific [[Supplier Site]]. One row per (site, sku_code) combination.

**No FK to a product master table.** Same reasoning as [[Order Product Line]] under [[ADR-049 — Product Sales Extension (Model B)]]: stock can be received for a one-off product that has never been entered into a catalog. Product identity travels inline.

`qty_on_hand` is a denormalised cache. The authoritative value is the running sum of associated [[Stock Movement]] rows. Per [[ADR-002 — Compute on Read, Cache When Needed]], the cache is updated transactionally on every movement; periodic reconciliation jobs detect drift.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `product_stock_id` | integer | Unique identifier |
| `supplier_site_id` | integer FK | [[Supplier Site]] CASCADE |
| `sku_code` | string(100)? | Source-system SKU. NULL allowed for one-off / unnamed products |
| `name` | string(200) | Display name at stock-creation time |
| `unit` | string(50)? | "kg", "ton", "pallet" |
| `qty_on_hand` | decimal(14,3) DEFAULT 0 | Cache. Σ StockMovement.qty for this row |
| `weighted_avg_cost` | decimal(14,4)? | COGS per unit, weighted average of receipts. Drives planned drawdown CostEvent amounts |
| audit fields | | |

**Unique constraint:** `(supplier_site_id, sku_code)` when `sku_code IS NOT NULL`. When `sku_code` is NULL the row is opaque — no merge on `name`.

## qty_on_hand cache rules

- Updated within the same transaction that writes a [[Stock Movement]] row.
- Never edited directly via UI — only through Stock Movement events.
- Reconciliation: a periodic job compares `qty_on_hand` against `Σ StockMovement.qty`; drift triggers an `adjustment` movement and an operator alert.

## weighted_avg_cost computation

On receipt:

```
new_qty   = old_qty + receipt_qty
new_avg   = (old_qty × old_avg + receipt_qty × receipt_unit_cost) / new_qty
```

On drawdown: `weighted_avg_cost` is read as `unit_cost_snapshot` into the StockMovement row, then `weighted_avg_cost` is **not** recomputed (drawdowns don't change the per-unit average).

## Related

- [[Supplier Site]] — parent location
- [[Stock Movement]] — append-only ledger of qty changes
- [[Goods Receipt]] — receipts that add to this stock
- [[Sourcing Allocation]] — drawdowns from this stock
- [[ADR-002 — Compute on Read, Cache When Needed]]
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
