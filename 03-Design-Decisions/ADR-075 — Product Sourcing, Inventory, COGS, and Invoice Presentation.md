# ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation

#decision #module/sales #module/inventory #module/order-mgmt #module/billing #status/active

> [!warning] Amended — 2026-07-20 — stocked inventory retired ([[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]])
> The **L3 inventory layer** originally designed here (Flow A: `ProductStock`, `StockMovement`, goods receipts, drawdowns) is **retired — the entities are deleted**. `spot_purchase` is the only sourcing type; spot execution is stock-free (no shadow receipts/movements). `Supplier` and `SupplierSite` survive as vendor master data for spot pickups. This file has been edited in place to the spot-only shape; removed sections carry inline amendment notes. See ADR-115 for the rationale and the order-creation sourcing extension.

## Status

Accepted — 2026-05-25. Extends [[ADR-049 — Product Sales Extension (Model B)]] without mutating it. Lifts ADR-049's "no products on pickup stops" rule for procurement pickups, adds operator-as-buyer sourcing, per-supplier inventory, COGS tracking, and per-line invoice presentation. **Amended 2026-07-20 by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]** — the per-supplier inventory layer (L3) is retired; sourcing is spot-only.

## Context

ADR-049 established `OrderProductLine` for the **customer-delivers-goods** pattern: the operator sells goods (already owned or notionally owned by the operator) and delivers them. Products only appeared on drop stops — pickup stops were explicitly excluded ("products are delivered, not picked up by operator").

A real operator in the field (sand and aggregate trade) breaks that assumption. Their flow:

1. Customer orders **3 tons of sand**.
2. The operator does not own sand-on-hand. They either:
    - **Flow A (stocked)** — *retired by ADR-115, never used in production* — pre-buy sand at supplier sites; sand sits there until drawn down for an order.
    - **Flow B (just-in-time)** — truck drives to the supplier site, buys sand on the spot, delivers immediately. **The only surviving flow.**
3. The 3-ton requirement may be **mixed across supplier sites**: 1T bought at site A, 1T at site B, 1T at site C. Three pickup stops, one drop.
4. The operator wants the **COGS** (purchase price from supplier) tracked separately from the delivery price billed to the customer, with both contributing to the order's margin picture.
5. The customer may want the invoice presented two ways:
    - **Itemised** — "Sand 3T = 9,000฿ · Delivery = 3,000฿ · Total 12,000฿".
    - **All-in** — "Sand 3T (delivered) = 12,000฿". Delivery is folded into the per-unit product price; no separate delivery line.

None of this is in ADR-049. Adding it as one tightly-coupled flow ("buy then deliver") would be wrong — different operators want different subsets:

- A pure-transport operator wants none of it.
- A drop-shipper (no stock) wants spot-purchase + COGS, no inventory.
- A stocked operator (the sand case) wants inventory + drawdown + spot-purchase + mixing. *(This subset never materialised in production — [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] retired it.)*

The design must be **layered**: each capability plugs in independently. No layer is mandatory above L1.

## Decision

**Six independent layers extending ADR-049. Each layer is optional above L1. The planner is the consumer of the sourcing layer and the producer of pickup stops. Tables for unused layers exist in schema but stay empty — zero runtime cost.** *(Amended: the empty-tables stance is reversed for the retired L3 inventory tables — they are deleted outright by ADR-115; the spot path's shadow-receipt mechanics proved their runtime cost was not zero.)*

### Layer map

| Layer | Concern | Entities | Required when |
|---|---|---|---|
| **L1 — Demand** | Customer wants N units of product P at location X by date Y | `OrderProductLine` (existing, [[ADR-049]]) | Any product order |
| **L2 — Sourcing decision** | How will L1 demand be fulfilled? List of `(source_type, source_ref, qty)` summing to demand qty | `SourcingAllocation` | When the operator procures goods at all (any non-warehouse-pickup product flow) |
| **L3 — Vendor master data** *(inventory retired — ADR-115)* | Who are the suppliers and where are their pickup sites? | `Supplier`, `SupplierSite` | Any procurement flow — spot purchases pick up at a `SupplierSite` |
| **L4 — Route execution** | Materialize pickup + drop stops on the Work Order from allocations | existing `WorkOrderStop`, existing `OrderLocation` (with new `purpose` discriminator) | When the WO is built |
| **L5 — Cost** | Track COGS for margin reporting and ledger truth | `cogs_unit_price` + `supplier_id` on `OrderProductLine` (planned); `CostEvent` with `event_type = product_cogs` (actual) | Whenever the operator pays a supplier for goods |
| **L6 — Invoice presentation** | Render goods + delivery as two lines or one rolled-up line on the customer invoice | `invoice_mode` enum on `OrderProductLine` | Always (defaults to `itemised`) |

**Composition rules:**

- L1 alone = current ADR-049 (customer-owned-goods case, unchanged).
- L1 + L2 + L5 = the sourcing pattern: every allocation is `source_type = spot_purchase` (the sole type since [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]). Mixing across supplier sites is native.
- L6 sits orthogonal — applies whenever invoices are issued.

**Layer dependency graph:**

```mermaid
flowchart TB
    L1["<b>L1 — Demand</b><br/>OrderProductLine"]
    L2["<b>L2 — Sourcing Decision</b><br/>SourcingAllocation"]
    L3["<b>L3 — Vendor Master Data</b><br/>Supplier · SupplierSite"]
    L4["<b>L4 — Route Execution</b><br/>WorkOrderStop · OrderLocation.purpose"]
    L5["<b>L5 — Cost</b><br/>CostEvent product_cogs"]
    L6["<b>L6 — Invoice Presentation</b><br/>invoice_mode tag per line"]

    L1 -->|"demand drives sourcing"| L2
    L2 -->|"picks up at a supplier site"| L3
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
| `source_type` | enum | `spot_purchase` — sole value; `stock_drawdown` retired by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] |
| `supplier_site_id` | integer FK → m_supplier_site RESTRICT | Where the pickup happens. Required |
| `qty` | decimal(12,3) NOT NULL | Portion of line qty fulfilled by this source |
| `cogs_unit_price` | decimal(14,4) NULLABLE | Planned/quoted COGS per unit. Snapshot at allocation (or order-creation, ADR-115 §4) time. May stay NULL until the truck reports the actual at stop completion |
| `pickup_order_location_id` | integer FK → m_order_location RESTRICT | Pickup stop that picks up this allocation. See L4 below |
| `status` | enum | `planned` \| `executed` \| `cancelled` |
| audit fields | | |

**Invariants (service-layer):**

- `Σ qty across allocations for one OrderProductLine == OrderProductLine.qty` once status leaves `draft` on the parent Order.

*(The `stock_drawdown` consistency invariants and the drawdown → `StockMovement` rule formerly listed here were removed with the L3 retirement — ADR-115.)*

**Planner ownership (softened by ADR-115 §4):** Allocations are normally created by the planner at WO planning time — order creation produces a bare `OrderProductLine` (demand only), the planner decides the site mix, persists allocations, then builds WO stops from them. Since [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] the order-creation payload may additionally carry per-line `sourcing: {supplier_site_id, cogs_unit_price?}`, in which case a `planned` spot allocation for the full line qty is created right after order creation as a convenience — the operator often already knows the source. The planner retains ownership: order-time allocations can be cancelled and re-created at planning time, and the stop-completion actual still overrides the order-time price. Late-binding remains available; it is no longer mandatory. Rejected for `record_only` orders ([[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)|ADR-092]]).

### L3 — Vendor master data

> [!note] Amendment (2026-07-20) — the inventory entities that lived in this section (`m_product_stock`, `m_goods_receipt` + `m_goods_receipt_line`, `m_stock_movement`) are **deleted** by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]. Only the vendor master data below survives, re-homed as the spot-sourcing address book.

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

**Vendor + sourcing entity relationships:**

```mermaid
erDiagram
    Supplier ||--o{ SupplierSite : "owns"

    Order ||--o{ OrderProductLine : "has"
    OrderProductLine ||--o{ SourcingAllocation : "fulfilled by"
    SourcingAllocation }o--|| SupplierSite : "picks up at"
    SourcingAllocation }o--|| OrderLocation : "pickup stop"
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

    SA1["SourcingAllocation #1<br/>spot_purchase · 1T<br/>site A"]
    SA2["SourcingAllocation #2<br/>spot_purchase · 1T<br/>site B"]
    SA3["SourcingAllocation #3<br/>spot_purchase · 1T<br/>site C"]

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

    WOS1 --> CE1
    WOS2 --> CE2
    WOS3 --> CE3

    WOS1 ==> WOS4
    WOS2 ==> WOS4
    WOS3 ==> WOS4

    classDef order fill:#cce5ff,stroke:#004085,color:#000
    classDef alloc fill:#fff3cd,stroke:#856404,color:#000
    classDef stop  fill:#f8d7da,stroke:#721c24,color:#000
    classDef cost  fill:#e2e3e5,stroke:#383d41,color:#000
    class O,OPL order
    class SA1,SA2,SA3 alloc
    class WOS1,WOS2,WOS3,WOS4 stop
    class CE1,CE2,CE3 cost
```

**At-stop semantics** *(rewritten stock-free by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]; the former `stock_drawdown` branch and spot shadow-receipt mechanics are gone)*:

- `procurement_pickup` stop completion triggers, for each `spot_purchase` allocation on that stop:
    1. **Resolve the unit price**: stop-completion actual (`spot_purchase_actuals` from driver/dispatcher) → else the allocation's snapshot `cogs_unit_price` → else **error** (the stop cannot complete an unpriced allocation).
    2. Write the resolved price to `SourcingAllocation.cogs_unit_price`; set `status = executed`.
    3. Emit the `product_cogs` CostEvent, `amount = qty × resolved unit price`. No receipt, no stock movement.
- `customer_drop` stop completion: existing ADR-049 POD flow — records `delivered_qty` on each `OrderProductLine`.

**Stop completion sequence:**

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant WOS as WorkOrderStop
    participant SA as SourcingAllocation
    participant CE as CostEvent
    participant OPL as OrderProductLine

    Note over Driver,OPL: procurement_pickup stop
    Driver->>WOS: mark stop complete<br/>(may carry spot_purchase_actuals)

    loop each SourcingAllocation on this stop
        WOS->>SA: resolve unit price<br/>(actual → snapshot cogs_unit_price → error)
        SA->>SA: cogs_unit_price = resolved<br/>status = executed
        SA->>CE: insert(event_type=product_cogs,<br/>amount = alloc.qty × resolved unit price)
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
| `cost_classification` | `one_off` per [[ADR-093 — product_cogs Cost Classification is one_off]] (point-in-time purchase tied to a specific order; must not be smoothed into Cost Per Km). *Originally mislabelled `direct_variable` here — a value that never existed in the enum; shipped code emitted `variable_usage` until ADR-093.* |
| `amount` | `qty × actual paid unit price` — resolved at stop completion (actual → allocation snapshot → error, [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]) |
| `order_id` | The Order this allocation belongs to |
| `work_order_id` | The WO that executed the procurement stop |
| `source_type` / `source_id` | `sourcing_allocation` / `sourcing_allocation_id` |

Emitted at procurement-stop completion (per L4) — **for `sourced` orders**. [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] adds a `record_only` order mode where this same `product_cogs` event is emitted **directly from the `OrderProductLine` at order confirm** (raw entered cost, no allocation/inventory/stop). The CostEvent shape is identical; only `source_type` (`order_product_line` vs `sourcing_allocation`), trigger, and `work_order_id` (NULL in record-only) differ. Margin per Order:

```
Order.gross_margin = Order.revenue
                   − Σ CostEvent.amount for this Order's product_cogs events
                   − (existing transport costs flowing through Cost Ledger)
```

**Order attribution is via `source_ref`, not a column.** `CostEvent` has no `order_id` (and the discriminator is `cost_type`, a string, not `event_type`). A `product_cogs` event is owned by exactly one Order and resolves to it by `source_ref`: in `sourced` mode `source_ref` → `SourcingAllocation` → `OrderProductLine` → Order; in `record_only` mode ([[ADR-092]]) `source_ref` → `OrderProductLine` → Order. **`work_order_id` is deliberately *not* the attribution path** — one WO serves drops from multiple Orders, so WO → Order is one-to-many and cannot disambiguate COGS ownership. `work_order_id` on a COGS event is operational provenance only ("which trip executed the purchase"), never the margin key. (See [[ADR-093 — product_cogs Cost Classification is one_off]] for the classification and the events_cost open question.)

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
- Spare Parts inventory ([[ADR-036]]) — independent module. Its patterns (receipt, drawdown, append-only movements) were deliberately *not* shared with this module, which is precisely why retiring the sales-side inventory (ADR-115) leaves Spare Parts untouched.
- VRP planning — sees procurement-pickup stops as ordinary pickups with a `purpose` flag the optimiser may use to constrain time windows.

## Consequences

- **Good:** Six clean layer boundaries. Operators adopt only the layers they need; no orphan code paths for unused capabilities.
- **Good:** Mixing across supplier sites is native — `SourcingAllocation` is many-rows-per-line by construction.
- **Good:** Planner late-binding keeps the sourcing decision revisable up to planning time. *(Since ADR-115 §4, order-time capture is also allowed as a convenience; the planner can still cancel and re-create.)*
- **Good:** COGS is in the Cost Ledger via `CostEvent` — margin reports already consume it without new joins.
- **Good:** Invoice presentation is a per-line toggle, allowing real-world mixed invoices.
- **Good:** Snapshot pattern preserved everywhere. `OrderLocation` snapshots `SupplierSite` the same way it snapshots `CustomerLocation`. `OrderProductLine` snapshots product info the same as ADR-049.
- **Good:** ADR-049 not mutated — its contract holds. ADR-075 extends, doesn't replace.
- **Tradeoff:** `OrderLocation.purpose` adds a discriminator existing code must respect. Existing code paths that assumed pickup ⇒ customer location must check `purpose` before accessing `customer_location_id`. Concentrated risk; mitigatable by tightening repository methods.
- **Tradeoff:** `SourcingAllocation` invariants (qty sum, source-type consistency) are service-layer, not DB constraints. Standard for this codebase; same risk class as ADR-049's `order_location_id` validation.
- *(Two tradeoffs formerly listed here — `qty_on_hand` cache drift and the spot shadow-receipt double rows — disappeared with the L3 retirement; they were part of ADR-115's motivation.)*
- **Tradeoff:** Multi-supplier `OrderProductLine.supplier_id` is NULL; consumers must fall back to reading `SourcingAllocation` for supplier breakdown. Documented limitation of the summary field.
- **Tradeoff:** `all_in` invoice mode requires the renderer to know which transport lines exist solely to serve which product lines. Heuristic ("transport stops that drop *only* `all_in` products") is well-defined but adds renderer complexity. Mixed cases fall back to itemised render.

## Open

- **AP for supplier purchases.** Spot purchases represent the operator paying a supplier. ADR-050 covers AR/AP for customer invoices, subcontractor bills, and driver payouts. A "SupplierBill" document analogous to `SubcontractorBill` is *not* designed in this ADR — operators currently track supplier AP out of band. If it becomes a need, it slots naturally into the ADR-050 pattern: new document table, extend `Payment.document_type` enum, link executed `SourcingAllocation`s to bill lines. Deferred.
- *(An "inventory across operator-owned yards" open item lived here; it was retired with L3 — ADR-115. Any future stocked-inventory need gets a fresh design, not an un-delete.)*
- **Per-tenant module enablement UI.** The schema exists for everyone; the UI to enable/show product-sales features per tenant is a separate permission/feature-flag concern, not in this ADR.

## Related

- [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]] — retires the L3 inventory layer; adds order-creation sourcing capture
- [[ADR-049 — Product Sales Extension (Model B)]] — base layer this extends
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] — snapshot pattern reused for SupplierSite
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]] — invoice presentation operates on CustomerInvoice
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] — invoice immutability holds
- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — structural analog (multi-site sub-organisation)
- [[Supplier]] · [[Supplier Site]] · [[Sourcing Allocation]]
- [[Order Product Line]] · [[Order Location]] · [[Work Order Stop]] · [[Cost Event]]
