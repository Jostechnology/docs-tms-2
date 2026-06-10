# Supplier

#concept #module/inventory #module/sales #status/active

> Vendor the operator buys goods from for resale. Sister entity to [[Customer]]. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Definition

A Supplier is an organisation the operator buys goods from for resale to customers. Each Supplier owns one or more [[Supplier Site]]s where stock is held or picked up.

Independent of [[Customer]] and [[Subcontractor]] — a distinct commercial relationship, separate table. An organisation that happens to be both a customer and a supplier appears as two rows in two tables.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `supplier_id` | integer | Unique identifier |
| `code` | string(50) UNIQUE | Operator-assigned short code (e.g. "SARA-PIT") |
| `name` | string(200) | Display name |
| `tax_id` | string(50)? | |
| `contact_phone` | string(50)? | |
| `contact_email` | string(200)? | |
| `status` | enum | `active` / `inactive` |
| audit fields | | created_by, updated_by, created_date, updated_date |

## Lifecycle

Operator-owned master data. Created when the vendor relationship is established; deactivated (not deleted) when the relationship ends. Existing [[Supplier Site]]s, [[Product Stock]], [[Goods Receipt]]s, and [[Sourcing Allocation]]s remain readable after deactivation.

## Related

- [[Supplier Site]] — physical pickup/stock points
- [[Goods Receipt]] — purchases from this supplier
- [[Customer]] — the AR-side counterparty pattern
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
