# ADR-049 — Product Sales Extension (Model B)

#decision #module/order-mgmt #module/sales #status/active

## Status

Accepted — 2026-05-07

## Context

The base TMS handles transport management: moving goods from A to B and billing the customer for the movement. The operator earns transport revenue; the goods themselves belong to the customer.

A class of operator (Model B) sells goods in addition to or instead of selling transport. Their customers place orders that include product lines (SKUs × quantities × prices) alongside or in place of transport lines. The operator needs:

1. A way to represent goods sold on an Order.
2. Revenue that aggregates both transport and product revenue.
3. A two-section invoice: goods and transport separately itemised.
4. Operational proof of delivery per product at each delivery stop.
5. The ability to import orders from third-party software that sends product data directly without a pre-existing catalog entry.

[[ADR-048 — Order Can Stand Alone, Quotation Optional]] is the precondition: it decouples Order from Quotation and establishes that Order can carry lines beyond the transport-QuotationService model.

Model B is an **optional extension module**. Pure-TMS operators never load it. Shared infrastructure (Order, OrderLine, WorkOrderStop) is extended minimally; product-specific logic is isolated in a new module.

## Decision

### Core principle — OrderProductLine is self-contained

`OrderProductLine` carries all product information inline. There is **no foreign key to a product master table**. This mirrors the relationship between [[Order Location]] and [[Customer Location]]: the snapshot is the source of truth for the order's lifetime; the master is just a source at creation time, not a runtime dependency.

Reasons:
1. **Immutability.** Product names, units, and prices change. Historical order lines must not reflect those changes.
2. **Third-party import.** External order management systems send product data directly. Requiring a pre-registered product catalog entry as a prerequisite blocks this flow entirely.
3. **Operator flexibility.** A one-off product that has never appeared in any catalog should not require catalog maintenance before it can be ordered.

### `m_order_product_line` — Goods sold on an Order

Each row is one product × qty on one Order. All product information is stored directly on the line at creation time.

| Field | Type | Notes |
|---|---|---|
| `order_product_line_id` | integer PK | |
| `order_id` | integer FK → m_order CASCADE | |
| `order_location_id` | integer FK → m_order_location RESTRICT NULLABLE | Drop stop this product is assigned to. NULL = product-only order (customer picks up at warehouse). |
| `sku_code` | string(100) NULLABLE | Source system SKU. Free string — no FK constraint. Optional. |
| `name` | string(200) NOT NULL | Product display name |
| `description` | text NULLABLE | |
| `unit` | string(50) NULLABLE | "bottle", "kg", "pallet", "box", "piece", etc. |
| `qty` | decimal(12,3) NOT NULL | |
| `unit_price` | decimal(14,4) NOT NULL | Agreed price. Inline. Never mutated after creation. |
| `discount` | decimal(5,4) DEFAULT 0 | 0.00–1.00 (e.g. 0.10 = 10% off) |
| `total` | decimal(14,4) NOT NULL | `qty × unit_price × (1 − discount)`. Stored at creation. |
| `delivered_qty` | decimal(12,3) NULLABLE | Populated from POD on WorkOrderStop. NULL until delivery. |
| `status` | enum | `pending` / `delivered` / `partially_delivered` / `cancelled` |
| audit fields | | |

`order_location_id` must reference a `stop_type=drop` OrderLocation within the same Order when set. Pickup OrderLocations may not be referenced. Validated at application layer.

### Optional product catalog

An operator who creates orders manually via UI may maintain a product catalog (`m_product` + `m_customer_product_price`) purely as a convenience layer for field prefill and autocomplete. When an operator selects a product from the catalog at order time, the catalog values (name, unit, sku_code, agreed unit_price) are copied into the `OrderProductLine` fields. After that copy, the catalog has no further role — the line is self-contained.

Operators importing from third-party software skip the catalog entirely. Their external system sends `{sku_code, name, unit, qty, unit_price, ...}` and the line is created directly.

The catalog is therefore:
- **Not required** for any order flow.
- **Not referenced by FK** from `m_order_product_line`.
- A UX affordance only.

Catalog entity design (`m_product`, `m_customer_product_price`) is documented in [[Product]] and [[Customer Product Price]] but is out of scope for the core schema. Operators who need it can enable the catalog module independently.

### Revenue extension

`Order.revenue` aggregates both transport and product revenue:

```
Order.revenue = Σ OrderLine.revenue            (transport)
              + Σ OrderProductLine.total        (goods)
```

Both computed at order-creation time and stored. Transport revenue is immutable after confirmation per existing rules. Product line totals are immutable after creation (unit_price + discount are locked). Adding, cancelling, or amending product lines re-sums `Order.revenue`.

### Billable revenue — product partial delivery

[[ADR-011 — Partial Invoice Policy per Customer]] covers transport stops. Product lines introduce a parallel policy:

| Scenario | Product billable contribution |
|---|---|
| `status = delivered` | `total` |
| `status = partially_delivered` | `(delivered_qty / qty) × total` |
| `status = cancelled` | 0 |

Applied independently of transport invoice policy. The two-section invoice bills each section on its own terms.

### Invoice — two sections

```
INVOICE
─────────────────────────────────────
SECTION A: Goods
  OIL-10W-1L  × 50 bottle × 200฿  = 10,000฿
  PALLET-EUR  × 12 pallet × 500฿  =  6,000฿
  Subtotal (goods)                   16,000฿
─────────────────────────────────────
SECTION B: Transport
  BKK → CNX  (10-wheel)             15,000฿
  BKK → LPG  (4-wheel)               8,000฿
  Subtotal (transport)               23,000฿
─────────────────────────────────────
TOTAL                                39,000฿
```

Section A absent for transport-only orders. Section B absent for product-only orders with no transport charge.

### Operational — product manifest per stop

`order_location_id` on `OrderProductLine` drives the per-stop delivery manifest:

```
WorkOrderStop (at CNX Warehouse)
  → OrderLocation (drop, CNX Warehouse, order_location_id=42)
    → OrderProductLine: OIL-10W-1L × 50  (order_location_id=42)
    → OrderProductLine: PALLET-EUR × 12  (order_location_id=42)
```

Driver reads the manifest by querying `OrderProductLine WHERE order_location_id = this stop's order_location_id`. POD records `delivered_qty` per line. Additive to existing `StopEvidence`.

### Order creation — three modes

| Mode | `lines[]` | `product_lines[]` | Notes |
|---|---|---|---|
| Transport-only | 1..N | empty | Current behavior — unchanged |
| Product-only (pickup) | empty | 1..N, `order_location_id=null` | No transport |
| Bundled | 1..N | 1..N, `order_location_id` set | Two-section invoice |

### Inventory

Out of scope for this ADR. `delivered_qty` on `OrderProductLine` supports inventory reconciliation as a later optional layer without schema changes.

### What this does *not* change

- [[Order Line]] (transport) is unchanged.
- [[Work Order Stop]] gains no new columns — manifest is a read via `order_location_id`.
- [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped]] — unchanged.
- [[ADR-040 — Single Active QuotationService per Customer Lane]] — unchanged.
- Pure-TMS operators: `m_order_product_line` exists but is always empty. Zero runtime cost.

## Consequences

- **Good:** Order can represent all three commercial patterns under one entity, one invoice, one audit trail.
- **Good:** No catalog prerequisite. Third-party imports work without pre-registration.
- **Good:** Product data is immutable on the line. Catalog changes never affect order history.
- **Good:** Catalog becomes an optional UX layer, not a load-bearing schema dependency.
- **Tradeoff:** `Order.revenue` aggregates two sources — code that assumes transport-only revenue must be audited. Operators wanting transport-only revenue filter `Σ OrderLine.revenue` explicitly.
- **Tradeoff:** No FK means no referential integrity for product identity across lines. Two lines with the same `sku_code` on different orders are only cosmetically linked — intentional.
- **Tradeoff:** Bundled order creation payload is more complex (product-to-stop assignment). See open question below.

## Order creation payload — Option A (resolved)

Products travel with their delivery location in the request payload. `products[]` is an optional field on each location block. This is natural for third-party import (external system already groups products by delivery stop) and for manual bundled order entry.

### Bundled order (transport + goods delivered) — spot-mode line

```json
{
  "quotation_id": null,
  "invoice_policy_override": null,
  "lines": [
    {
      "mode": "spot",
      "vehicle_type_id": 7,
      "delivery_date": "2026-05-10",
      "pricing": { "method": "flat", "params": { "amount": 15000 } },
      "allocation": { "method": "equal", "eligible_stop_types": ["drop"] },
      "locations": [
        {
          "customer_location_id": 12,
          "stop_type": "pickup",
          "sequence": 1
        },
        {
          "customer_location_id": 19,
          "stop_type": "drop",
          "sequence": 2,
          "products": [
            { "sku_code": "OIL-10W-1L", "name": "Engine Oil 1L", "unit": "bottle", "qty": 50, "unit_price": 200, "discount": 0 },
            { "name": "EUR Pallet", "unit": "pallet", "qty": 12, "unit_price": 500 }
          ]
        }
      ]
    }
  ]
}
```

`products[]` on pickup stops is rejected (products are delivered, not picked up by operator).

### Bundled order — quotation-mode line

`location_overrides` is keyed by `customer_location_id`. `products[]` is added as an optional key alongside existing override fields:

```json
{
  "quotation_id": 123,
  "lines": [
    {
      "mode": "quotation",
      "quotation_service_id": 456,
      "location_overrides": {
        "19": {
          "weight_kg": 500,
          "products": [
            { "name": "Engine Oil 1L", "unit": "bottle", "qty": 50, "unit_price": 200 }
          ]
        }
      }
    }
  ]
}
```

### Product-only order (customer picks up at warehouse — no delivery stop)

Products with no location assignment go in a top-level `product_lines[]`. No transport lines.

```json
{
  "lines": [],
  "product_lines": [
    { "sku_code": "OIL-10W-1L", "name": "Engine Oil 1L", "unit": "bottle", "qty": 100, "unit_price": 200 },
    { "name": "EUR Pallet", "unit": "pallet", "qty": 20, "unit_price": 500 }
  ]
}
```

`order_location_id` will be `null` on these lines.

### Rule summary

| Products with delivery stop | `products[]` nested in drop location block |
| Products without delivery stop (pickup) | top-level `product_lines[]` |
| Both in one order | both blocks present — valid |

Server creates `OrderProductLine` rows with `order_location_id` set (from nested block) or `null` (from top-level). Both paths in a single transaction.

### Same CustomerLocation appearing twice as a drop

**Spot-mode:** not ambiguous. `locations[]` is an array; each entry is a distinct stop instance with its own `products[]`, distinguished by position and `sequence`. Two entries with the same `customer_location_id` produce two separate `OrderLocation` rows and two separate sets of `OrderProductLine` rows.

```
locations[seq=2, cl=19] → OrderLocation A → OrderProductLines for XYZ
locations[seq=3, cl=19] → OrderLocation B → OrderProductLines for 123
```

VRP sees two stops at location 19, orders them consecutively. Driver's manifest shows two separate delivery tasks at the same physical address. This is intentional and acceptable.

**Quotation-mode:** `location_overrides` is a dict keyed by `customer_location_id` — dict key collision if the Service template has the same CustomerLocation twice as a drop. Service templates rarely repeat a location; if detected at order-creation time, reject with a clear validation error: `"location_overrides cannot resolve ambiguously — CustomerLocation {id} appears more than once as a drop in this Service. Use spot-mode for this line."` The operator can switch to a spot-mode line or remove the duplicate from the Service template.

## Extensions

- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — lifts the "no products on pickup" rule for procurement pickups, adds operator-as-buyer spot sourcing, COGS tracking via Cost Ledger, and per-line invoice presentation (itemised vs all-in). *(Its per-supplier inventory layer was later retired by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] — sourcing is spot-only.)* The base ADR-049 contract for customer-owned-goods orders is unchanged.

## Related

- [[Order]]
- [[Order Product Line]]
- [[Product]]
- [[Customer Product Price]]
- [[Order Line]]
- [[Work Order Stop]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-011 — Partial Invoice Policy per Customer]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
- [[ADR-048 — Order Can Stand Alone, Quotation Optional]]
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
