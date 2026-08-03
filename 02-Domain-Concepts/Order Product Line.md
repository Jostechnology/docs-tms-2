# Order Product Line

#concept #module/sales #status/active

> Self-contained goods line on an [[Order]]. No FK to product master. All product fields stored inline. Part of [[ADR-049 — Product Sales Extension (Model B)]].

## Definition

Order Product Line records what the operator sold to the customer on a given Order. Each row is one product × quantity at an agreed unit price, with all product information stored directly on the line.

**No foreign key to a product catalog.** This mirrors the [[Order Location]] / [[Customer Location]] pattern — the snapshot is the source of truth for the order's lifetime. Product catalog entries are a UI convenience for prefill; they have no runtime dependency on this entity.

An Order may carry zero or more Order Product Lines alongside zero or more [[Order Line]]s (transport). The combination determines the order type:

| OrderLine[] | OrderProductLine[] | Type |
|---|---|---|
| 1..N | empty | Transport-only |
| empty | 1..N | Product-only |
| 1..N | 1..N | Bundled |

## Key Fields

| Field | Type | Description |
|---|---|---|
| `order_product_line_id` | integer | Unique identifier |
| `order_id` | integer FK | Parent [[Order]] |
| `order_location_id` | integer FK? | Drop [[Order Location]] this product is delivered to. NULL = customer picks up at warehouse. |
| `sku_code` | string(100)? | Source-system SKU. Free string, no FK. Optional. |
| `name` | string(200) | Product display name. Required. |
| `description` | text? | |
| `unit` | string(50)? | "bottle", "kg", "pallet", "box", "piece". **Deliberately permissive** — any string accepted, never validated against the [[Unit]] registry (history/imports must not break); FE shows a non-blocking warning when it mismatches the customer catalog unit ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]] §3–4) |
| `qty` | decimal(12,3) | Quantity ordered |
| `unit_price` | decimal(14,4) | Agreed price. Inline. Never mutated after creation. |
| `discount` | decimal(5,4) | 0.00–1.00. Default 0. |
| `total` | decimal(14,4) | `qty × unit_price × (1 − discount)`. Stored. |
| `delivered_qty` | decimal(12,3)? | From POD at [[Work Order Stop]]. NULL until delivery. |
| `status` | enum | `pending` → `delivered` \| `partially_delivered` \| `cancelled` |
| `cogs_unit_price` | decimal(14,4)? | COGS per unit. **Dual semantics by parent `Order.product_mode`:** in `sourced` mode = weighted-avg planned COGS **derived** from child [[Sourcing Allocation]]s (summary cache; truth on the allocations). In `record_only` mode = **directly entered** cost (manual or 3rd-party import) and is itself the truth. NULL when neither set. Added by [[ADR-075]]; dual semantics by [[ADR-092]]. |
| `supplier_id` | integer FK? | Primary [[Supplier]] when allocations all share one. NULL for multi-supplier orders — read SourcingAllocations directly. Always NULL in `record_only` mode (no vendor entity). Added by [[ADR-075]]. |
| `invoice_mode` | enum | `itemised` (default) / `all_in`. Controls invoice render: itemised shows goods + transport separately; all_in folds delivery into product price and suppresses standalone transport lines that serve this line. Added by [[ADR-075]]. |

## How product fields are populated

**Manual order (operator uses UI):**
Operator may optionally select from [[Product]] catalog → catalog values prefill `sku_code`, `name`, `unit`, and `unit_price` (from the customer's [[Customer Product]] row by `(customer, sku_code)` match, else `Product.base_sales_unit`/`base_sales_price` (renamed from `default_unit_price` by ADR-117 §5) — auto-fill only per [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]]). Operator can override any field before saving. After save, the line is independent of the catalog.

**Third-party import:**
External system sends `{sku_code, name, unit, qty, unit_price, ...}` directly. No catalog lookup needed. Line is created as-is. In `record_only` orders ([[ADR-092]]) the import also sends `cogs_unit_price` (the cost from the upstream ERP); on order confirm a `product_cogs` [[Cost Event]] is emitted from it directly — no sourcing flow required.

Both paths produce the same self-contained row.

## Delivery assignment

`order_location_id` pins this line to a specific drop stop in the Order. The driver's delivery manifest at that stop is all `OrderProductLine` rows referencing the same `order_location_id`.

Rules:
- Must reference a `stop_type=drop` OrderLocation within the same Order (when set).
- Customer-pickup stops may not be referenced.
- Procurement-pickup stops are also not referenced *here* — procurement pickups are linked via [[Sourcing Allocation]]`.pickup_order_location_id`, not this field. See [[ADR-075]].
- NULL when customer collects at operator's warehouse (no delivery stop exists).

## Revenue contribution

```
OrderProductLine.total   = qty × unit_price × (1 − discount)
Order.revenue            = Σ OrderLine.revenue + Σ OrderProductLine.total
```

`total` is stored at creation and is immutable. `unit_price` and `discount` cannot be changed after the line is saved — cancel and re-add if correction is needed.

## Billable revenue (partial delivery)

| Status | Contribution |
|---|---|
| `delivered` | `total` |
| `partially_delivered` | `(delivered_qty / qty) × total` |
| `cancelled` | 0 |

Applied independently of transport invoice policy ([[ADR-011 — Partial Invoice Policy per Customer]]).

## Cancellation

`status = cancelled`. Row is preserved for audit. Contributes 0 to revenue and billable revenue.

## Traceability

```
Order Product Line → Order (commercial)
                  → Order Location? (delivery stop)
                    → Work Order Stop (execution + POD)
                  → Sourcing Allocation[] (how it's fulfilled — ADR-075, spot-only per ADR-115)
                    → Supplier Site
                    → procurement-pickup Order Location → Work Order Stop
sku_code           → source system reference (no FK)
```

## Related

- [[Order]] — parent
- [[Order Location]] — delivery stop (and procurement-pickup stops via Sourcing Allocation)
- [[Order Line]] — transport counterpart
- [[Work Order Stop]] — reads manifest via order_location_id, records delivered_qty
- [[Sourcing Allocation]] — child fulfilment decisions (ADR-075)
- [[Product]] — optional catalog source for field prefill
- [[Customer Product]] — optional price prefill source ([[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]])
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-049 — Product Sales Extension (Model B)]]
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
- [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] — raw COGS on this line, no sourcing
