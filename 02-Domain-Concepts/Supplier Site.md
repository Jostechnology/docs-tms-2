# Supplier Site

#concept #module/inventory #status/active

> Physical pickup or stock location owned by a [[Supplier]]. Sister to [[Customer Location]]. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Definition

A Supplier Site is a physical address at which the operator picks up goods from a supplier — either drawing down stock that was pre-bought (Flow A) or making a spot purchase (Flow B). A Supplier may have multiple Sites; each Site can hold stock for multiple SKUs via [[Product Stock]].

Same snapshot pattern as [[Customer Location]] ([[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]): when an [[Order Location]] is created with `purpose = procurement_pickup`, address and lat/lng copy from the SupplierSite at that moment. The snapshot is the source of truth for the order's lifetime.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `supplier_site_id` | integer | Unique identifier |
| `supplier_id` | integer FK | Parent [[Supplier]] CASCADE |
| `name` | string(200) | "Saraburi sand pit", "BKK warehouse" |
| `address` | text | |
| `lat` | decimal | For routing |
| `lng` | decimal | For routing |
| `status` | enum | `active` / `inactive` |
| audit fields | | |

## Roles

A Supplier Site can simultaneously be:
- A **stock holder** — has [[Product Stock]] rows with `qty_on_hand > 0`.
- A **spot-purchase point** — referenced by `SourcingAllocation.spot_purchase` without prior stock.

The same Site can be both at once; the operator decides per allocation.

## Related

- [[Supplier]] — parent
- [[Product Stock]] — stock held at this site
- [[Customer Location]] — structural analog for the AR side
- [[Order Location]] — snapshots this entity when `purpose = procurement_pickup`
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
