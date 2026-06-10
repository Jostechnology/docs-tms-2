# ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation

#decision #module/sales #module/inventory #module/order-mgmt #module/billing #status/active

## Status

Accepted — 2026-05-25. Extends [[ADR-049 — Product Sales Extension (Model B)]] without mutating it. Lifts ADR-049's "no products on pickup stops" rule for procurement pickups, adds operator-as-buyer sourcing, per-supplier inventory, COGS tracking, and per-line invoice presentation.

## Context

ADR-049 established `OrderProductLine` for the **customer-delivers-goods** pattern: the operator sells goods (already owned or notionally owned by the operator) and delivers them. Products only appeared on drop stops — pickup stops were explicitly excluded ("products are delivered, not picked up by operator").

A real operator in the field (sand and aggregate trade) breaks that assumption. Their flow:

1. Customer orders **3 tons of sand**.
2. The operator does not own sand-on-hand. They either:
    - **Flow A (stocked)** — pre-buy sand at one or more supplier sites; sand sits at those sites until drawn down for an order. Then the truck picks up from the supplier site and delivers.
    - **Flow B (just-in-time)** — truck drives to the supplier site, buys sand on the spot, delivers immediately.
3. The 3-ton requirement may be **mixed across supplier sites**: 1T drawn from site A's stock, 1T drawn from site B's stock, 1T bought fresh at site C. Three pickup stops, one drop.
4. The operator wants the **COGS** (purchase price from supplier) tracked separately from the delivery price billed to the customer, with both contributing to the order's margin picture.
5. The customer may want the invoice presented two ways:
    - **Itemised** — "Sand 3T = 9,000฿ · Delivery = 3,000฿ · Total 12,000฿".
    - **All-in** — "Sand 3T (delivered) = 12,000฿". Delivery is folded into the per-unit product price; no separate delivery line.

None of this is in ADR-049. Adding it as one tightly-coupled flow ("buy then deliver") would be wrong — different operators want different subsets:

- A pure-transport operator wants none of it.
- A drop-shipper (no stock) wants spot-purchase + COGS, no inventory.
- A stocked operator (the sand case) wants inventory + drawdown + spot-purchase + mixing.

The design must be **layered**: each capability plugs in independently. No layer is mandatory above L1.

## Decision

**Six independent layers extending ADR-049. Each layer is optional above L1. The planner is the consumer of the sourcing layer and the producer of pickup stops. Tables for unused layers exist in schema but stay empty — zero runtime cost.**

### Layer map

| Layer | Concern | Entities | Required when |
|---|---|---|---|
| **L1 — Demand** | Customer wants N units of product P at location X by date Y | `OrderProductLine` (existing, [[ADR-049]]) | Any product order |
| **L2 — Sourcing decision** | How will L1 demand be fulfilled? List of `(source_type, source_ref, qty)` summing to demand qty | `SourcingAllocation` | When the operator procures goods at all (any non-warehouse-pickup product flow) |
| **L3 — Inventory** | What stock exists at which supplier site? Receipts add, drawdowns deduct | `Supplier`, `SupplierSite`, `ProductStock`, `GoodsReceipt`, `StockMovement` | Only when operator holds stock at supplier sites (Flow A). Drop-shippers skip entirely |
| **L4 — Route execution** | Materialize pickup + drop stops on the Work Order from allocations | existing `WorkOrderStop`, existing `OrderLocation` (with new `purpose` discriminator) | When the WO is built |
| **L5 — Cost** | Track COGS for margin reporting and ledger truth | `cogs_unit_price` + `supplier_id` on `OrderProductLine` (planned); `CostEvent` with `event_type = product_cogs` (actual) | Whenever the operator pays a supplier for goods |
| **L6 — Invoice presentation** | Render goods + delivery as two lines or one rolled-up line on the customer invoice | `invoice_mode` enum on `OrderProductLine` | Always (defaults to `itemised`) |

**Composition rules:**

- L1 alone = current ADR-049 (customer-owned-goods case, unchanged).
- L1 + L5 = drop-shipper without inventory. Allocations may exist (L2) or not — without L3, every allocation is `source_type = spot_purchase`.
- L1 + L2 + L5 = drop-shipper with explicit sourcing decisions but no stock.
- L1 + L2 + L3 + L5 = full sand-trader pattern. Mixing across sites is native.
- L6 sits orthogonal — applies whenever invoices are issued.

**Layer dependency graph:**

```mermaid
flowchart TB
    L1["<b>L1 — Demand</b><br/>OrderProductLine"]
    L2["<b>L2 — Sourcing Decision</b><br/>SourcingAllocation"]
    L3["<b>L3 — Inventory</b><br/>Supplier · SupplierSite<br/>ProductStock · GoodsReceipt · StockMovement"]
    L4["<b>L4 — Route Execution</b><br/>WorkOrderStop · OrderLocation.purpose"]
    L5["<b>L5 — Cost</b><br/>CostEvent product_cogs"]
    L6["<b>L6 — Invoice Presentation</b><br/>invoice_mode tag per line"]

    L1 -->|"demand drives sourcing"| L2
    L2 -->|"drawdown reads/writes stock"| L3
    L2 -->|"allocations spawn pickup stops"| L4
    L2 -->|"executed allocation emits CostEvent"| L5
    L1 -.->|"tag per line, orthogonal"| L6

    classDef required fill:#cce5ff,stroke:#004085,color:#000
    classDef optional fill:#fff3cd,stroke:#856404,color:#000
    class L1,L4,L6 required
    class L2,L3,L5 optional
```

Blue = required for any product order. Yellow = optional, adopt per operator need.

### L2 — `m_sourcing_allocation`

One row per `(OrderProductLine, source)`. Multiple rows per line allowed.

| Field | Type | Notes |
|---|---|---|
| `sourcing_allocation_id` | integer PK | |
| `order_product_line_id` | integer FK → m_order_product_line CASCADE | Parent line |
| `source_type` | enum | `stock_drawdown` \| `spot_purchase` |
| `supplier_site_id` | integer FK → m_supplier_site RESTRICT | Where the pickup happens. Required for both source types |
| `product_stock_id` | integer FK → m_product_stock RESTRICT NULLABLE | NULL for `spot_purchase`. Required for `stock_drawdown` |
| `qty` | decimal(12,3) NOT NULL | Portion of line qty fulfilled by this source |
| `cogs_unit_price` | decimal(14,4) NULLABLE | Planned/quoted COGS per unit. Snapshot at allocation time. `spot_purchase` may leave NULL until truck reports actual |
| `pickup_order_location_id` | integer FK → m_order_location RESTRICT | Pickup stop that picks up this allocation. See L4 below |
| `status` | enum | `planned` \| `executed` \| `cancelled` |
| audit fields | | |

**Invariants (service-layer):**

- `Σ qty across allocations for one OrderProductLine == OrderProductLine.qty` once status leaves `draft` on the parent Order.
- `source_type = stock_drawdown` ⇒ `product_stock_id IS NOT NULL` AND `ProductStock.supplier_site_id == this.supplier_site_id`.
- `source_type = spot_purchase` ⇒ `product_stock_id IS NULL`.
- Drawdown creates a `StockMovement` row (see L3) with negative qty.

**Planner ownership:** Allocations are created by the planner at WO planning time, not at order creation. Order creation produces a bare `OrderProductLine` (demand only); the planner reads available `ProductStock`, decides the mix, persists allocations, then builds WO stops from them. This is the late-binding case from the design questions.

### L3 — Inventory entities

#### `m_supplier`

| Field | Type | Notes |
|---|---|---|
| `supplier_id` | integer PK | |
| `code` | string(50) UNIQUE | Operator-assigned short code |
| `name` | string(200) NOT NULL | |
| `tax_id` | string(50) NULLABLE | |
| `contact_phone` | string(50) NULLABLE | |
| `contact_email` | string(200) NULLABLE | |
| `status` | enum | `active` \| `inactive` |
| audit fields | | |

Sister to `m_customer`. Independent — a vendor relationship, not a customer relationship.

#### `m_supplier_site`

| Field | Type | Notes |
|---|---|---|
| `supplier_site_id` | integer PK | |
| `supplier_id` | integer FK → m_supplier CASCADE | |
| `name` | string(200) NOT NULL | "Saraburi sand pit", "BKK warehouse" |
| `address` | text | |
| `lat`, `lng` | decimal | For routing |
| `status` | enum | `active` \| `inactive` |
| audit fields | | |

Sister to `m_customer_location`. Physical pickup point. One supplier can have many sites. Same snapshot pattern: when a pickup stop is created (via `OrderLocation`), location attributes copy from `SupplierSite` at that moment.

#### `m_product_stock`

| Field | Type | Notes |
|---|---|---|
| `product_stock_id` | integer PK | |
| `supplier_site_id` | integer FK → m_supplier_site CASCADE | |
| `sku_code` | string(100) NULLABLE | Identifier for the product. No FK to `m_product` |
| `name` | string(200) NOT NULL | Display name at stock-creation time |
| `unit` | string(50) NULLABLE | "kg", "ton", "pallet" |
| `qty_on_hand` | decimal(14,3) NOT NULL DEFAULT 0 | Computed by replaying StockMovement, persisted as cache |
| `weighted_avg_cost` | decimal(14,4) NULLABLE | COGS per unit, weighted average of receipts. Updated on every receipt |
| audit fields | | |

Unique constraint: `(supplier_site_id, sku_code)` when `sku_code` is non-null. When `sku_code` is NULL (one-off / unnamed products), the row is treated as opaque — no merge on `name`.

`qty_on_hand` is a denormalised cache. Authoritative value is `Σ StockMovement.qty` for the stock row. See [[ADR-002 — Compute on Read, Cache When Needed]].

#### `m_goods_receipt`

| Field | Type | Notes |
|---|---|---|
| `goods_receipt_id` | integer PK | |
| `supplier_id` | integer FK → m_supplier RESTRICT | |
| `supplier_site_id` | integer FK → m_supplier_site RESTRICT | Where stock is received |
| `receipt_code` | string(50) UNIQUE | Operator's receipt number |
| `received_at` | datetime NOT NULL | |
| `total_amount` | decimal(14,4) | Sum of line totals |
| `notes` | text NULLABLE | |
| audit fields | | |

Plus child `m_goods_receipt_line` with `(product_stock_id, qty, unit_cost, line_total)`. Each line emits a positive `StockMovement` row.

A GoodsReceipt is **not** a CostEvent itself. It records the operator paid a supplier and stock arrived. The CostEvent (L5) is emitted when the stock is *consumed* by an order — at allocation execution, not at receipt. Receipts that go unused for months should not show as Order COGS until they actually serve an order. (Pure cash-out tracking is a separate AP concern, out of scope for L5 — handled by [[ADR-050]] `SubcontractorBill`-equivalent for suppliers if needed later, but not designed here.)

#### `m_stock_movement`

Append-only ledger of qty changes per `ProductStock`. [[ADR-017 — Append-Only CostEvents]] philosophy.

| Field | Type | Notes |
|---|---|---|
| `stock_movement_id` | integer PK | |
| `product_stock_id` | integer FK → m_product_stock CASCADE | |
| `qty` | decimal(14,3) NOT NULL | Signed. Positive = receipt; negative = drawdown / adjustment |
| `movement_type` | enum | `receipt` \| `drawdown` \| `adjustment` \| `reversal` |
| `source_type` | enum | `goods_receipt` \| `sourcing_allocation` \| `manual` |
| `source_id` | integer NULLABLE | Typed reference per `source_type` (not an FK — pattern from [[ADR-050]] Payment) |
| `unit_cost_snapshot` | decimal(14,4) NULLABLE | For drawdowns: weighted_avg_cost at the moment of drawdown. Used by L5 |
| audit fields | | |

Never updated. Reversals are new rows with opposite sign and `movement_type = reversal`.

**Inventory + sourcing entity relationships:**

```mermaid
erDiagram
    Supplier ||--o{ SupplierSite : "owns"
    SupplierSite ||--o{ ProductStock : "holds"
    SupplierSite ||--o{ GoodsReceipt : "received at"
    GoodsReceipt ||--o{ StockMovement : "emits +qty"
    ProductStock ||--o{ StockMovement : "tracked by"

    Order ||--o{ OrderProductLine : "has"
    OrderProductLine ||--o{ SourcingAllocation : "fulfilled by"
    SourcingAllocation }o--|| SupplierSite : "picks up at"
    SourcingAllocation }o--o| ProductStock : "drawdown from"
    SourcingAllocation }o--|| OrderLocation : "pickup stop"
    SourcingAllocation ||--o{ StockMovement : "emits -qty"
    SourcingAllocation ||--o| CostEvent : "emits product_cogs"

    OrderLocation }o--o| SupplierSite : "procurement_pickup snapshots"
    OrderLocation }o--o| CustomerLocation : "customer_* snapshots"
```

### L4 — Route execution: procurement-pickup stops

ADR-049 said: "`products[]` on pickup stops is rejected (products are delivered, not picked up by operator)." **That rule is lifted** for `SourcingAllocation`-driven pickups.

Add a `purpose` discriminator to `m_order_location`:

| Value | Meaning |
|---|---|
| `customer_pickup` (default) | Existing semantics — customer's pickup point, customer's goods loaded |
| `customer_drop` (default) | Existing semantics — customer's delivery point |
| `procurement_pickup` (new) | Operator picks up goods being procured. Linked to a `SupplierSite`, not a `CustomerLocation` |

Schema impact on `m_order_location`:

- `stop_type` (`pickup` / `drop`) — unchanged.
- New: `purpose` enum, default `customer_pickup` or `customer_drop` based on `stop_type` for backward compatibility.
- New: `supplier_site_id` integer FK → m_supplier_site RESTRICT NULLABLE. Required when `purpose = procurement_pickup`. Mutually exclusive with `customer_location_id`.

**OrderLocation snapshot pattern preserved** ([[ADR-009]]): on creation, address/lat/lng copy from `SupplierSite` (procurement) or `CustomerLocation` (customer-owned). Snapshot is the source of truth thereafter.

**Procurement-pickup → Allocation linkage:** each `procurement_pickup` OrderLocation is referenced by one or more `SourcingAllocation.pickup_order_location_id`. Multiple allocations may share one pickup stop (e.g. one truck stop picks up two different SKUs from the same site).

**Planner WO build, sand example (3T mixed across three sites):**

```mermaid
flowchart LR
    O["Order<br/>Customer X · 3T sand"]
    OPL["OrderProductLine<br/>3T sand · drop at X"]

    SA1["SourcingAllocation #1<br/>stock_drawdown · 1T<br/>site A"]
    SA2["SourcingAllocation #2<br/>stock_drawdown · 1T<br/>site B"]
    SA3["SourcingAllocation #3<br/>spot_purchase · 1T<br/>site C"]

    PSA["ProductStock @ site A<br/>5T → 4T"]
    PSB["ProductStock @ site B<br/>3T → 2T"]

    WOS1["WOS 1<br/>procurement_pickup<br/>site A"]
    WOS2["WOS 2<br/>procurement_pickup<br/>site B"]
    WOS3["WOS 3<br/>procurement_pickup<br/>site C"]
    WOS4["WOS 4<br/>customer_drop · X<br/>POD: delivered_qty = 3T"]

    CE1["CostEvent<br/>product_cogs · site A"]
    CE2["CostEvent<br/>product_cogs · site B"]
    CE3["CostEvent<br/>product_cogs · site C"]

    O --> OPL
    OPL --> SA1
    OPL --> SA2
    OPL --> SA3

    SA1 -->|"executes"| WOS1
    SA2 -->|"executes"| WOS2
    SA3 -->|"executes"| WOS3

    WOS1 -->|"drawdown"| PSA
    WOS2 -->|"drawdown"| PSB

    WOS1 --> CE1
    WOS2 --> CE2
    WOS3 --> CE3

    WOS1 ==> WOS4
    WOS2 ==> WOS4
    WOS3 ==> WOS4

    classDef order fill:#cce5ff,stroke:#004085,color:#000
    classDef alloc fill:#fff3cd,stroke:#856404,color:#000
    classDef stock fill:#d4edda,stroke:#155724,color:#000
    classDef stop  fill:#f8d7da,stroke:#721c24,color:#000
    classDef cost  fill:#e2e3e5,stroke:#383d41,color:#000
    class O,OPL order
    class SA1,SA2,SA3 alloc
    class PSA,PSB stock
    class WOS1,WOS2,WOS3,WOS4 stop
    class CE1,CE2,CE3 cost
```

**At-stop semantics:**

- `procurement_pickup` stop completion triggers:
    - For `stock_drawdown` allocations on that stop: emit negative `StockMovement` rows; set allocation `status = executed`.
    - For `spot_purchase` allocations on that stop: prompt driver/operator to confirm actual paid amount; emit a `GoodsReceipt` shadow (single-line, immediate-consume), then immediately emit the drawdown movement and CostEvent. Net stock impact zero.
- `customer_drop` stop completion: existing ADR-049 POD flow — records `delivered_qty` on each `OrderProductLine`.

**Stop completion sequence:**

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant WOS as WorkOrderStop
    participant SA as SourcingAllocation
    participant PS as ProductStock
    participant SM as StockMovement
    participant CE as CostEvent
    participant OPL as OrderProductLine

    Note over Driver,OPL: procurement_pickup stop
    Driver->>WOS: mark stop complete

    loop each SourcingAllocation on this stop
        alt source_type = stock_drawdown
            WOS->>SA: status = executed
            SA->>SM: insert(qty=-alloc.qty, type=drawdown,<br/>unit_cost_snapshot = PS.weighted_avg_cost)
            SM->>PS: qty_on_hand -= alloc.qty
            SA->>CE: insert(event_type=product_cogs,<br/>amount = alloc.qty × unit_cost_snapshot)
        else source_type = spot_purchase
            WOS->>Driver: prompt actual paid unit price
            Driver->>SA: confirm cogs_unit_price
            SA->>SM: insert(qty=+alloc.qty, type=receipt, source=spot)
            SA->>SM: insert(qty=-alloc.qty, type=drawdown)
            Note right of SM: net stock impact = 0
            SA->>CE: insert(event_type=product_cogs,<br/>amount = alloc.qty × actual_unit_price)
        end
    end

    Note over Driver,OPL: customer_drop stop (later)
    Driver->>WOS: mark stop complete · POD
    WOS->>OPL: set delivered_qty per line<br/>(ADR-049 flow, unchanged)
```

### L5 — COGS storage

**On `OrderProductLine`** (planned/quoted, summary):

| New field | Type | Notes |
|---|---|---|
| `cogs_unit_price` | decimal(14,4) NULLABLE | Weighted-avg planned COGS per unit across allocations. Display-only — derived from `Σ (SourcingAllocation.cogs_unit_price × qty) / OrderProductLine.qty` at allocation persist time. NULL until allocations exist |
| `supplier_id` | integer FK → m_supplier RESTRICT NULLABLE | The primary supplier when there is exactly one. NULL when allocations span multiple suppliers (multi-supplier orders are reported via the `SourcingAllocation` rows directly) |

These fields are cosmetic conveniences for fast read; the source of truth is the set of `SourcingAllocation` rows.

**As `CostEvent`** (actual, ledger truth):

New `CostEvent.event_type` value: **`product_cogs`**. Mapping:

| CostEvent field | Source |
|---|---|
| `event_type` | `product_cogs` |
| `cost_classification` | `direct_variable` (cost tied to specific revenue-generating order) |
| `amount` | `qty × unit_cost_snapshot` from the drawdown StockMovement |
| `order_id` | The Order this allocation belongs to |
| `work_order_id` | The WO that executed the procurement stop |
| `source_type` / `source_id` | `sourcing_allocation` / `sourcing_allocation_id` |

Emitted at procurement-stop completion (per L4). Margin per Order:

```
Order.gross_margin = Order.revenue
                   − Σ CostEvent.amount WHERE order_id = this AND event_type = product_cogs
                   − (existing transport costs flowing through Cost Ledger)
```

### L6 — Invoice presentation

New field on `m_order_product_line`:

| Field | Type | Notes |
|---|---|---|
| `invoice_mode` | enum NOT NULL DEFAULT `itemised` | `itemised` \| `all_in` |

**Renderer behaviour** on `CustomerInvoice`:

- `itemised` lines render in **Section A: Goods** with their unit_price × qty as today (ADR-049 unchanged).
- `all_in` lines also render in Section A, but with a price that *already includes* their share of associated transport. The associated transport revenue is **suppressed** from Section B for those lines.

**Transport suppression mechanic:** When an `OrderProductLine` is `all_in`, any `OrderLine` (transport) whose stops exist *only* to deliver `all_in` product lines is suppressed from Section B. Mixed transport (some `all_in` products + some `itemised` products + standalone transport) keeps the transport line; the operator chooses the per-line tag and accepts the resulting render.

Per-line granularity (vs per-invoice toggle) was chosen because a single invoice can legitimately mix: "sand at all-in price" + "concrete additives shown itemised". Forcing per-invoice would prevent this.

**Underlying revenue numbers are unchanged.** `OrderProductLine.total` retains its stored value regardless of `invoice_mode`. Only the customer-facing render changes. Internal margin reports always see the split.

**Contract — fully-all_in OrderLines must have `revenue = 0`** (operator's responsibility, enforced server-side).

The operator using `all_in` is declaring: "the delivery cost is folded into the product unit_price." The natural consequence is that the corresponding transport `OrderLine` carries no separate revenue — the customer was quoted one number, not two. The server enforces this:

| Drop composition | `OrderLine.revenue` allowed | Render |
|---|---|---|
| All drops fully `all_in` | must be `0` | Section A shows products; Section B has nothing for this line |
| Any drop has an `itemised` product | unconstrained | Section A + Section B (transport line kept) |
| Any drop has no products | unconstrained | Section A + Section B |

Validation fires at order creation, at product-line add, and at product-line cancel (cancelling an itemised OPL can leave a fully-all_in drop and reveal a violation). The error message tells the operator to set transport pricing to evaluate to `0` (e.g. `flat amount=0`), or to keep at least one product `itemised`.

Consequence: `Order.billable_revenue == Σ OrderProductLine.total` for fully-all_in orders. The render's `subtotals.render_total` matches `invoice_totals.subtotal`, and the customer pays what the printed invoice says. Operators who want an internal product-vs-transport revenue split in reports should use `itemised` and accept the two-line invoice format.

### Schema-cost stance for non-product operators

All L2–L6 tables exist in schema, always. Pure-transport operators leave them empty. Pattern follows ADR-049's `m_order_product_line` stance. No tenant-flag-gated migrations.

`OrderLocation.purpose` defaults to the existing `customer_*` values; existing rows remain valid without backfill.

### What this does *not* change

- ADR-049 base behaviour for customer-owned-goods lines (no procurement, no COGS, no stock) — unchanged.
- `OrderLine` (transport) — unchanged.
- Cost Ledger primitives (`CostRule`, `CostEvent`) — only a new `event_type` value added.
- ADR-050 billing tables — `CustomerInvoice` and its lines are unchanged; only the renderer reads `invoice_mode` per line.
- Spare Parts inventory ([[ADR-036]]) — independent module. Same patterns (receipt, drawdown, append-only movements) are deliberately *not* reused to avoid coupling sales inventory to maintenance inventory. They are parallel modules with similar shape.
- VRP planning — sees procurement-pickup stops as ordinary pickups with a `purpose` flag the optimiser may use to constrain time windows.

## Consequences

- **Good:** Six clean layer boundaries. Operators adopt only the layers they need; no orphan code paths for unused capabilities.
- **Good:** Mixing across supplier sites is native — `SourcingAllocation` is many-rows-per-line by construction.
- **Good:** Planner late-binding allows allocation to reflect *current* stock at planning time, not stock at order creation time (which may be days earlier).
- **Good:** COGS is in the Cost Ledger via `CostEvent` — margin reports already consume it without new joins.
- **Good:** Invoice presentation is a per-line toggle, allowing real-world mixed invoices.
- **Good:** Snapshot pattern preserved everywhere. `OrderLocation` snapshots `SupplierSite` the same way it snapshots `CustomerLocation`. `OrderProductLine` snapshots product info the same as ADR-049.
- **Good:** ADR-049 not mutated — its contract holds. ADR-075 extends, doesn't replace.
- **Tradeoff:** `OrderLocation.purpose` adds a discriminator existing code must respect. Existing code paths that assumed pickup ⇒ customer location must check `purpose` before accessing `customer_location_id`. Concentrated risk; mitigatable by tightening repository methods.
- **Tradeoff:** `SourcingAllocation` invariants (qty sum, source-type consistency) are service-layer, not DB constraints. Standard for this codebase; same risk class as ADR-049's `order_location_id` validation.
- **Tradeoff:** `qty_on_hand` cache on `ProductStock` can drift if `StockMovement` writes bypass the service. Detection via periodic reconciliation job; not a structural fix.
- **Tradeoff:** Spot-purchase shadow-receipt-then-drawdown produces two `StockMovement` rows for a never-stocked product. Acceptable — the rows document the path even when net stock impact is zero.
- **Tradeoff:** Multi-supplier `OrderProductLine.supplier_id` is NULL; consumers must fall back to reading `SourcingAllocation` for supplier breakdown. Documented limitation of the summary field.
- **Tradeoff:** `all_in` invoice mode requires the renderer to know which transport lines exist solely to serve which product lines. Heuristic ("transport stops that drop *only* `all_in` products") is well-defined but adds renderer complexity. Mixed cases fall back to itemised render.

## Open

- **AP for supplier purchases.** Goods Receipts represent the operator paying a supplier. ADR-050 covers AR/AP for customer invoices, subcontractor bills, and driver payouts. A "SupplierBill" document analogous to `SubcontractorBill` is *not* designed in this ADR — operators currently track supplier AP out of band. If it becomes a need, it slots naturally into the ADR-050 pattern: new document table, extend `Payment.document_type` enum, link `GoodsReceipt` to bill lines. Deferred.
- **Inventory across operator-owned yards.** This ADR scopes inventory to supplier sites only. If the operator wants to hold stock at their own yard (not at a supplier site), `SupplierSite` semantics break. The cleanest extension is to make stock-holding locations a polymorphic concept (`StockLocation` super-type with `SupplierSite` and `OperatorYard` as variants). Deferred until needed.
- **Per-tenant module enablement UI.** The schema exists for everyone; the UI to enable/show product-sales features per tenant is a separate permission/feature-flag concern, not in this ADR.

## Related

- [[ADR-049 — Product Sales Extension (Model B)]] — base layer this extends
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] — snapshot pattern reused for SupplierSite
- [[ADR-017 — Append-Only CostEvents]] — applied to StockMovement
- [[ADR-002 — Compute on Read, Cache When Needed]] — qty_on_hand cache stance
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]] — invoice presentation operates on CustomerInvoice
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] — invoice immutability holds
- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — structural analog (multi-site sub-organisation)
- [[Supplier]] · [[Supplier Site]] · [[Product Stock]] · [[Goods Receipt]] · [[Stock Movement]] · [[Sourcing Allocation]]
- [[Order Product Line]] · [[Order Location]] · [[Work Order Stop]] · [[Cost Event]]
