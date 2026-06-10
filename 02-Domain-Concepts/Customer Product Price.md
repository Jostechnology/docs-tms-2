# Customer Product Price

#concept #module/sales #status/active

> Optional per-customer unit price for a [[Product]]. Close-and-replace. Used only as a prefill source at manual order creation — not a runtime dependency of [[Order Product Line]].

## Definition

Customer Product Price sets the agreed unit price between the operator and one specific customer for one specific product. It is consulted only during **manual order creation** to prefill `OrderProductLine.unit_price`. After prefill, the line is self-contained.

Operators using third-party import bypass this entirely — unit price arrives inline from the external system.

Close-and-replace per [[ADR-001 — Close and Replace, Never Mutate]]. One open record (effective_until IS NULL) per `(customer_id, product_id)` at any time.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `customer_product_price_id` | integer | Unique identifier |
| `customer_id` | integer FK | [[Customer]] |
| `product_id` | integer FK | [[Product]] |
| `unit_price` | decimal(14,4) | Agreed price per unit |
| `effective_from` | date | |
| `effective_until` | date? | NULL = currently active |

## Prefill lookup

At manual order creation, system queries:
```
SELECT unit_price FROM m_customer_product_price
WHERE customer_id = ? AND product_id = ?
AND effective_until IS NULL
```
If not found → falls back to `Product.default_unit_price`.

## Related

- [[Product]]
- [[Order Product Line]] — prefill target (no FK back here)
- [[Price Rule]] — structural analog for transport pricing
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-049 — Product Sales Extension (Model B)]]
