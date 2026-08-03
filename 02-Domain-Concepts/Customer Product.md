# Customer Product

#concept #module/sales #status/active

> Per-customer selling-price memory for products, keyed by sku. Auto-fill only — prefills [[Order Product Line]] at order creation; never a pricing authority. Introduced by [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]]. Supersedes the never-built product_id-FK sketch that originally occupied [[Customer Product Price]] — that note is now the concept for this entity's price-history rows (ADR-116 §4 amendment).

## Definition

A Customer Product records the agreed selling price (and name/unit) of one sku for one specific [[Customer]]. It is consulted only at **manual order creation**: a `(customer_id, sku_code)` match prefills `OrderProductLine.unit_price` (and `name`/`unit` on sku pick). The operator can override any prefilled value before saving; after save, the line is self-contained and the catalog has no further role (the [[ADR-049 — Product Sales Extension (Model B)]] snapshot contract).

The descriptive fields (sku, name, unit, notes, status) are plain mutable master data, but the **price carries close-and-replace history** (ADR-116 §4 amendment, 2026-07-20): `unit_price` on this row is a **denormalized current-price cache**, and every price change is journaled in the [[Customer Product Price]] child table (`m_customer_product_price` — price, effective_from, effective_until NULL = open). Editing the price through the normal `PUT` auto-closes the open history row and opens a new one; same-day repeat edits overwrite the open row; clearing the price closes without reopening. Prefill always reads the cached `unit_price` here — never the history table. Timeline read: `GET /customer_products/<id>/prices`. Group-scoped and audited. Structurally the customer-side twin of `m_supplier_product` (the supplier catalog, which prefills the sourcing buy side per ADR-115 §6 / ADR-116, and has the same price-history arrangement via `m_supplier_product_price`).

## Key Fields

| Field | Type | Description |
|---|---|---|
| `customer_product_id` | integer | Unique identifier |
| `customer_id` | integer FK | [[Customer]] CASCADE |
| `sku_code` | string(100) | Unique per customer. Free string — no FK to `m_product` |
| `name` | string(200) | Display name |
| `unit` | string(50)? | Selling unit ("ตัน", "bottle", "pallet") — must be a registered, active [[Unit]] ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]]) |
| `unit_price` | decimal(14,4)? | Agreed **selling** price per unit — current-price cache; history in [[Customer Product Price]] |
| `notes` | text? | |
| `status` | enum | `active` / `inactive` |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin` |

## Prefill lookup

At manual order creation, for the order's customer:

```
SELECT unit_price, name, unit FROM m_customer_product
WHERE customer_id = ? AND sku_code = ? AND status = 'active'
```

If not found → falls back to `m_product.base_sales_unit` / `base_sales_price` (renamed from `default_unit`/`default_unit_price` by ADR-117 §5). Either way the operator can override; the saved line never references this table.

## Management

Maintained on the **Customer detail page** (price-list section). CRUD mirrors the supplier_product endpoints:

`GET /customer_products` · `GET`+`POST /customers/<id>/products` · `GET`+`PUT`+`DELETE /customer_products/<id>` · `GET /customer_products/<id>/prices` (price timeline)

## Related

- [[Customer]] — owner
- [[Product]] — group-wide catalog; `base_sales_price` is the prefill fallback
- [[Unit]] — `unit` here is registry-validated ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]])
- [[Order Product Line]] — prefill target (no FK back here)
- [[Customer Product Price]] — price-history child rows (`m_customer_product_price`, ADR-116 §4); the file's original product_id-FK sketch stays superseded
- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]]
- [[ADR-049 — Product Sales Extension (Model B)]]
