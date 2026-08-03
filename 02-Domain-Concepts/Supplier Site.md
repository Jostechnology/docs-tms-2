# Supplier Site

#concept #module/inventory #status/active

> Physical spot-pickup location owned by a [[Supplier]]. Sister to [[Customer Location]]. Introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]; spot-only since [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]].

## Definition

A Supplier Site is a physical address at which the operator picks up goods bought on the spot from a supplier during a trip. A Supplier may have multiple Sites. *(The site's former stock-holder role — holding pre-bought inventory for drawdown — was retired by ADR-115 along with the inventory entities.)*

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

## Role

A Supplier Site is a **spot-purchase point** — the routing target referenced by `SourcingAllocation.supplier_site_id` and the snapshot source for procurement-pickup [[Order Location]]s.

## Related

- [[Supplier]] — parent
- [[Sourcing Allocation]] — spot purchases picked up here
- [[Customer Location]] — structural analog for the AR side
- [[Order Location]] — snapshots this entity when `purpose = procurement_pickup`
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]
- [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]]
