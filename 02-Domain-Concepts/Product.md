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
| `base_sales_unit` | string(50)? | Sell-side fallback unit — must be a registered, active [[Unit]] ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]]). *Renamed from `default_unit`* |
| `base_sales_price` | decimal? | Sell-side fallback price — used when no [[Customer Product]] row matches this customer + sku. *Renamed from `default_unit_price`* |
| `base_buy_unit` | string(50)? | Buy-side fallback unit — registered, active [[Unit]] required. *New in ADR-117* |
| `base_buy_price` | decimal? | Buy-side fallback price — used when no `m_supplier_product` row matches the sku. *New in ADR-117* |
| `status` | enum | `active` / `inactive` |

## Pricing prefill

Autofill precedence on both sides is **catalog match → product base → empty** ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]] §5):

**Sell side** (manual order creation):
1. Operator picks Product from catalog.
2. System looks up [[Customer Product]] for `(customer, sku_code)` ([[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]]). If found, uses that `unit_price` / `unit`.
3. If no customer-specific row, falls back to `Product.base_sales_unit` / `base_sales_price`.
4. Values are copied to `OrderProductLine.unit_price` (and other fields).
5. Operator can override before saving.

**Buy side** (sourcing allocation / order-time inline sourcing): `m_supplier_product` sku match prefills `buy_unit` / `buy_unit_price` (ADR-116 §2); if no match, falls back to `Product.base_buy_unit` / `base_buy_price`; else the fields stay blank.

The copied values become independent. Subsequent catalog changes do not propagate.

## Related

- [[Customer Product]] — per-customer pricing (prefill only; price history in [[Customer Product Price]] per ADR-116 §4)
- [[Order Product Line]] — goods-sold line (no FK back to this entity)
- [[Unit]] — the base unit fields must name registered, active units
- [[ADR-049 — Product Sales Extension (Model B)]]
- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]]
- [[ADR-117 — Unit Registry (Verified Units, Not UoM)]] — base-field rename/split + unit validation
