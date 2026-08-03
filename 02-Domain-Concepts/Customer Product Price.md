# Customer Product Price

#concept #module/sales #status/active

> Close-and-replace price-history row for a catalog price. One concept, two tables: `m_customer_product_price` (child of [[Customer Product]]) and its structural twin `m_supplier_product_price` (child of `m_supplier_product`, the supplier catalog). Introduced by the [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]] §4 amendment (2026-07-20). History only — never read at runtime; the parent row's cached price is the sole prefill source.

> [!note] File history
> This note originally held an ADR-049-era sketch (`product_id`-FK catalog rows with close-and-replace) that was never built and was superseded by ADR-116 / [[Customer Product]]. The ADR-116 §4 amendment then brought price history back into scope, and this note now documents the **real** history rows — which hang off the sku-keyed catalog parents, not off `m_product`.

## Definition

A Customer Product Price records one span of a catalog price's timeline: the agreed list price and the dates it was in force. The parent catalog row ([[Customer Product]] `unit_price`, or `m_supplier_product.default_unit_price` on the supplier side) is a **denormalized current-price cache**; the history rows underneath it answer "what list price had we agreed during period X".

Close-and-replace per [[ADR-001 — Close and Replace, Never Mutate]], as practiced by [[Driver Rate]] — at most one open row (`effective_until IS NULL`) per parent at any time. The deliberate difference from Driver Rate: a parent-side cache exists, because the parent row is the autofill fast path and prefill must not join the history table.

## Key Fields

Both tables share the shape (customer-side names shown):

| Field | Type | Description |
|---|---|---|
| `customer_product_price_id` | integer | Unique identifier (`supplier_product_price_id` on the twin) |
| `customer_product_id` | integer FK | Parent catalog row, CASCADE (`supplier_product_id` on the twin) |
| `price` | decimal(14,4) | List price per the parent's `unit` during this span |
| `effective_from` | date | Always **today** at creation — no future-dating in v1 (ADR-116 §4 Open item) |
| `effective_until` | date? | NULL = open (current) row |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin` |

## Lifecycle — side effect of the normal catalog update

There is no direct write endpoint for history rows. Editing the parent's price via `PUT /customer_products/<id>` (or `PUT /supplier_products/<id>`) drives the timeline:

- **Price changed** → open row gets `effective_until = today`; new open row inserted with `effective_from = today`; parent cache updated.
- **Same-day repeat edit** → the open row opened today is overwritten in place (no stacking of zero-day rows; intraday fumbles are not history).
- **Price cleared** → open row closed, nothing reopened; parent cache goes NULL. A timeline gap = "no agreed price during that period".
- **Non-price edits** (name, unit, notes, status) → parent only; history untouched.

## Reading

`GET /customer_products/<id>/prices` · `GET /supplier_products/<id>/prices` — the timeline for one catalog row, newest first.

**Never a runtime dependency.** No prefill, order, allocation, or invoice path reads these rows. [[Order Product Line]] and [[Sourcing Allocation]] snapshots remain the authority for what was actually charged/paid; this history is the record of the *agreed list price* only.

## Related

- [[Customer Product]] — customer-side parent (cache: `unit_price`)
- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]] — §4 amendment defines these rows
- [[ADR-001 — Close and Replace, Never Mutate]] — the pattern
- [[Driver Rate]] — reference close-and-replace practitioner (no parent cache there)
- [[Order Product Line]] · [[Sourcing Allocation]] — the actual-charge/actual-cost authorities these rows never override
