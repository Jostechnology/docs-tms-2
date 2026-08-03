# ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)

#decision #module/sales #module/order-mgmt #status/active

## Status

Accepted — 2026-07-20. Builds on [[ADR-049 — Product Sales Extension (Model B)]] (the catalog-as-convenience stance) and [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]] (whose §6 buy-side fields this feeds). Gives the existing `m_supplier_product` catalog a second job (sourcing buy-side autofill) and adds a new customer-side twin, `m_customer_product`. **Supersedes the ADR-049-era `m_customer_product_price` sketch** ([[Customer Product Price]]) — that entity was documented but never built; this ADR replaces its design rather than implementing it.

**Amended 2026-07-20 — unit registry + product-base fallback** ([[ADR-117 — Unit Registry (Verified Units, Not UoM)|ADR-117]]): both catalogs' `unit` fields are now **hard-validated** against the per-tenant unit registry (registered + active required); the order-line and allocation fields they prefill stay permissive, with FE mismatch warnings instead. And the autofill precedence gains a **product-base fallback tier**: `m_product.base_sales_unit`/`base_sales_price` (renamed from `default_unit`/`default_unit_price`) on the sell side, new `m_product.base_buy_unit`/`base_buy_price` on the buy side — consulted when no catalog row matches, before falling to empty. The §1 auto-fill-only invariant is unchanged.

**Amended 2026-07-20 — catalog price history** (§4): the owner explicitly reversed the "no price history" non-goal the same day this ADR was accepted. Both catalogs gain a close-and-replace price-history child table (`m_supplier_product_price` / `m_customer_product_price`) per [[ADR-001 — Close and Replace, Never Mutate]], with the parent price column kept as a denormalized current-price cache for the autofill fast path. The [[Customer Product Price]] concept note is resurrected as the real concept for these history rows (its old `product_id`-FK sketch stays superseded — the new rows hang off the sku-keyed catalog parents).

**Amended 2026-07-21 — FE enforces master-pick for catalog entry.** Catalog rows are now created in the UI only by picking from the `m_product` master (searchable dropdown); name/sku are no longer hand-typed in the catalog modals, and identity is read-only after creation. Products missing from the master must be added there first. This is a **UX constraint only** — the BE contract is unchanged: catalog rows still store sku/name/unit as free-string snapshots with no FK to `m_product`, and API callers may create rows the FE could not.

**Same day — order forms follow with an escape hatch.** Order-side product entry (order-creation product tables, and the add-product-line modal on order detail) also defaults to master-pick. The add-line modal is picker-only; the order-form tables keep a per-row **off-catalog toggle** (สินค้านอกแคตาล็อก) that re-enables free-typed name (and sku where applicable) — preserving ADR-049's one-off-product allowance without it being the default path. UX-only, same rationale as above.

## Context

Order-time product selling prices and sourcing buy prices have been typed from memory. The operator sells the same SKUs to the same customers at agreed prices, and buys the same materials from the same supplier sites at known prices — but every order form and every sourcing allocation started blank. The owner wants **per-vendor and per-customer price memory**.

The vault already contained a customer-side sketch: `m_customer_product_price` (ADR-049 §"Optional product catalog"), keyed by a `product_id` FK with close-and-replace history per [[ADR-001 — Close and Replace, Never Mutate]]. It was never implemented. Meanwhile the supplier side *was* built (`m_supplier_product`, ADR-049/075 era) and is live in code — sku_code, name, unit, default_unit_price, lead_time_days, min_order_qty per supplier.

## Decision

### 1. Central invariant — auto-fill only, never authority

Both catalogs are **prefill memory, not a pricing authority**. Order-time and allocation-time values are snapshots copied onto the line/allocation and are **always override-able by the operator before saving**; after the copy the catalog has no further role (the ADR-049 self-contained-line contract, unchanged). No runtime read ever resolves a price through a catalog after creation.

This is deliberately the **opposite** of [[ADR-085 — Pricing Suite]] rate cards for transport pricing: a rate card is an authority a quotation *binds to* and prices *from*; these product catalogs merely remember what was typed last time so it need not be typed again. A catalog row being wrong, stale, or absent never blocks or invalidates an order.

### 2. Supplier side — `m_supplier_product` exists; now also feeds sourcing buy-side autofill

`m_supplier_product` (in code today; group-scoped, audited) carries per supplier:

| Field | Notes |
|---|---|
| `sku_code` | Unique per supplier (`uq_supplier_product_supplier_sku`); free string, catalog `m_product` may or may not share it |
| `name` | Required |
| `unit` | The **supplier's selling unit** — often a truckload/คัน, not the customer-facing unit *(registry-validated per ADR-117)* |
| `default_unit_price` | Price per `unit` *(current-price cache — history in `m_supplier_product_price`, §4)* |
| `lead_time_days`, `min_order_qty`, `notes`, `status` | Vendor-ops metadata |

**New role:** when the user picks a [[Supplier Site]] for a product line (order-creation inline `sourcing` per ADR-115 §4, or planner allocation), the system resolves site → supplier → `m_supplier_product` by `sku_code` match against the [[Order Product Line]], and prefills the allocation's buy-side fields (ADR-115 §6):

```
buy_unit       ← m_supplier_product.unit
buy_unit_price ← m_supplier_product.default_unit_price
```

No sku match (or no catalog row) → fields stay blank and the operator types them, exactly as before. *(ADR-117 §5 later added a middle tier: `m_product.base_buy_unit`/`base_buy_price` prefill on a sku miss, before falling to blank.)* The prefilled values are snapshots on the [[Sourcing Allocation]]; the stop-completion actual still wins (ADR-115 §3/§6 precedence).

### 3. Customer side — new `m_customer_product`

A per-customer selling-price catalog, mirroring `m_supplier_product`'s shape:

| Field | Type | Notes |
|---|---|---|
| `customer_product_id` | integer PK | |
| `customer_id` | integer FK | [[Customer]], CASCADE |
| `sku_code` | string(100) | Unique per customer; free string, no FK to `m_product` |
| `name` | string(200) | Required |
| `unit` | string(50)? | Selling unit ("ตัน", "bottle", …) *(registry-validated per ADR-117)* |
| `unit_price` | decimal(14,4)? | **Selling** price per unit for this customer *(current-price cache — history in `m_customer_product_price`, §4)* |
| `notes` | text? | |
| `status` | enum | `active` / `inactive` |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin` |

**Prefill at order creation:** when the operator enters a product line for a customer, a `(customer_id, sku_code)` match prefills `OrderProductLine.unit_price` (and `name`/`unit` on sku pick). Fallback: `m_product.default_unit_price` *(renamed `base_sales_price` by ADR-117 §5, alongside `base_sales_unit`)*. Override always allowed; the saved line is self-contained.

**CRUD, mirroring the supplier_product endpoints:**

| Endpoint | Purpose |
|---|---|
| `GET /customer_products` | Group-wide list (paginated, search) |
| `GET /customers/<id>/products` | One customer's price list |
| `POST /customers/<id>/products` | Add row |
| `GET /customer_products/<id>` | Detail |
| `PUT /customer_products/<id>` | Edit in place |
| `DELETE /customer_products/<id>` | Remove |

Managed on the **Customer detail page** (a price-list section), the same way supplier products are managed on the supplier side.

**Differences from the superseded `m_customer_product_price` sketch:** keyed by `sku_code` (matching how `OrderProductLine` and `m_supplier_product` already identify products) instead of a `product_id` FK. ~~And **plain mutable master data — no close-and-replace**, because price history is an explicit non-goal (below). ADR-001 governs transactional records; a prefill memo does not need a validity timeline.~~ *(Struck by the 2026-07-20 amendment — the price does get a close-and-replace history child, §4. The catalog row itself — sku, name, unit, notes, status — remains plain mutable master data.)*

### 4. Catalog price history — close-and-replace child tables *(amendment — 2026-07-20)*

The owner reversed the no-history non-goal: "what list price did we agree with this customer / this supplier during period X" must be answerable from the catalog. Both catalogs gain a price-history child table:

| Table | Parent | Cached current price on parent |
|---|---|---|
| `m_supplier_product_price` | `m_supplier_product` | `default_unit_price` |
| `m_customer_product_price` | `m_customer_product` | `unit_price` |

Each history row carries `(price, effective_from, effective_until)` with `effective_until IS NULL` = the open (current) row; group-scoped (`GroupScopedMixin`) + audited (`AuditMixin`). At most one open row per parent at any time.

**Parent stays the read path.** The parent price column is a **denormalized current-price cache**: every prefill lookup (order-creation selling price, sourcing buy-side autofill per §2/§3) keeps reading the parent column exactly as specified above — no runtime read ever joins the history table. This is the one deliberate deviation from the [[Driver Rate]] shape (which has no parent cache): the catalog parent row *is* the autofill fast path, so it keeps the current value inline.

**Write semantics — history is a side effect of the normal update path** (`PUT /supplier_products/<id>`, `PUT /customer_products/<id>`; no separate price-editing endpoint):

- **Price changed** → auto-close the open history row (`effective_until = today`), insert a new open row (`effective_from = today`, `effective_until = NULL`), update the parent cache. Classic ADR-001 close-and-replace, as practiced by [[Driver Rate]].
- **Repeat edit the same day** → overwrite the price on the open row that was opened today instead of stacking zero-day rows. The timeline records at most one row per day; intraday fumbles are not history.
- **Price cleared** (set to NULL) → close the open row without opening a new one; parent cache goes NULL. A gap in the timeline means "no agreed price during that period".
- **Non-price edits** (name, unit, notes, status) → touch the parent only; no history activity.

**Read endpoints:**

| Endpoint | Purpose |
|---|---|
| `GET /supplier_products/<id>/prices` | Price timeline for one supplier-catalog row |
| `GET /customer_products/<id>/prices` | Price timeline for one customer-catalog row |

**Boundary — history is still not an authority.** The §1 invariant is unchanged: order lines and sourcing allocations snapshot their prices at creation, and those snapshots remain the sole authority for what was actually charged/paid. Catalog history answers "what was the agreed *list* price during period X" only; it is never consulted at runtime and never reconciled against order lines.

**Open (v1 restriction):** no future-dated prices — `effective_from` is always today; the API accepts no effective-date input. Pre-announcing a price change ("600 starting next month") is not expressible yet; revisit if it becomes a need.

## Non-Goals

- ~~**No price history / versioning** — editing a row overwrites it. If history ever becomes a need, revisit close-and-replace then.~~ **Reversed by the 2026-07-20 amendment (§4)** — price history is now in scope via close-and-replace child tables.
- **No approval flow** — any user with the module permission edits prices.
- **No link to invoicing** — invoices render from order-line snapshots, never from a catalog.
- **Not a UoM system** — `unit` is a free-text label on both sides; ADR-115 §6's buy/sell bridge is the deliberate minimal alternative, and a full UoM ADR remains a possible future. *(ADR-117, same day: catalog `unit` values must now come from the per-tenant unit registry — verified spellings only. Still not UoM: no conversions, no dimensions.)*

## Consequences

- **Good:** The two most-retyped numbers in daily operation (what this customer pays per unit; what this supplier charges per load) are remembered and prefilled, with zero change to the snapshot/override contract every downstream consumer relies on.
- **Good:** Supplier side ships with no new schema — `m_supplier_product` already exists; only the autofill wiring is new.
- **Good:** The never-built `m_customer_product_price` design is retired before it could fork the sku-vs-FK identity question.
- **Tradeoff:** sku-string matching means a typo'd sku silently misses the prefill. Acceptable — the failure mode is "operator types the price like before", never a wrong charge.
- ~~**Tradeoff:** No history means "what did we quote them last quarter" is unanswerable from the catalog. Order lines themselves remain the historical record.~~ *(Resolved by the 2026-07-20 amendment, §4 — the catalog now answers "agreed list price during period X"; order lines remain the record of what was actually charged.)*

## Related

- [[ADR-049 — Product Sales Extension (Model B)]] — catalog-as-convenience stance; its `m_customer_product_price` sketch superseded here
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — `Supplier`/`SupplierSite` master data the supplier catalog hangs off
- [[ADR-085 — Pricing Suite]] — **contrast**: rate cards are a transport-pricing authority; these catalogs are never an authority
- [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]] — §6 buy-side fields are the autofill target
- [[ADR-001 — Close and Replace, Never Mutate]] — the §4 history pattern; [[Driver Rate]] is the reference practitioner
- [[ADR-117 — Unit Registry (Verified Units, Not UoM)]] — catalog units registry-validated; autofill gains the product-base fallback tier
- [[Customer Product]] — new concept · [[Customer Product Price]] — price-history row concept (old `product_id`-FK sketch superseded; rewritten for the §4 amendment, covers both catalogs' history rows)
- [[Product]] · [[Order Product Line]] · [[Sourcing Allocation]] · [[Supplier Site]] · [[Customer]]
