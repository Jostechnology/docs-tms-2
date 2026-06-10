# Product

#concept #module/sales #status/active

> Optional UI convenience catalog. Operator-owned SKUs for field prefill at order time. **Not required** for order creation. Part of [[ADR-049 — Product Sales Extension (Model B)]].

## Definition

A Product is an entry in the operator's sales catalog. It exists purely as a **UI convenience layer** — when an operator selects a product at order time, its fields prefill the [[Order Product Line]]. After that prefill, the catalog has no further role.

**`OrderProductLine` carries no FK to `Product`.** Orders can be created with product lines that reference no catalog entry at all (e.g. third-party imports, one-off items). See [[ADR-049 — Product Sales Extension (Model B)]].

Operators who never create orders manually (fully automated import) have no use for this entity.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `product_id` | integer | Unique identifier |
| `sku_code` | string(50) UNIQUE | Short business code — e.g. "OIL-10W-1L" |
| `name` | string(200) | Display name |
| `description` | text | |
| `unit` | string(50) | "bottle", "kg", "pallet", "box", "piece" |
| `default_unit_price` | decimal | Fallback when no [[Customer Product Price]] exists for this customer |
| `status` | enum | `active` / `inactive` |

## Pricing prefill

At manual order creation:
1. Operator picks Product from catalog.
2. System looks up [[Customer Product Price]] for `(customer, product)`. If found, uses that `unit_price`.
3. If no customer-specific price, falls back to `Product.default_unit_price`.
4. Values are copied to `OrderProductLine.unit_price` (and other fields).
5. Operator can override before saving.

The copied values become independent. Subsequent catalog changes do not propagate.

## Related

- [[Customer Product Price]] — per-customer pricing
- [[Order Product Line]] — goods-sold line (no FK back to this entity)
- [[ADR-049 — Product Sales Extension (Model B)]]
