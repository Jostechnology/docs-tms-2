# Spare Part

#concept #module/spare-parts #status/active

> A catalog row for one stock-keeping unit (SKU). Brake pad model X, oil filter Y, tire model Z. The level the mechanic speaks at when creating a [[Picking Request]].

## Definition

A Spare Part is the catalog entry for a part. It carries identifying metadata (code, name, unit, brand/model/size for tires) and a category. Physical stock lives on [[Spare Part Detail]] rows that point back to a Spare Part.

For tires, the Spare Part captures brand, model, size, load index, and load range; one Spare Part = one SKU = one tire model.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `spare_part_id` | string | PK |
| `spare_part_code` | string | Unique code (per group) |
| `spare_part_name` | string | Display name |
| `unit` | string | "ea", "L", "kg", etc. |
| `spare_part_category_id` | string | FK to [[Spare Part Category]] |
| `is_tire` | bool | Derived from category. Forces `stock_type = serial` on detail rows. |
| `tire_brand`, `tire_model`, `tire_size`, `tire_load_index`, `tire_load_range` | string? | Tire SKUs only |
| `notes` | string | |
| `group_id` | int | Tenant scope |

## Catalog vs Detail

A Spare Part is the catalog row — used for picking, reporting, and supplier reference. [[Spare Part Detail]] is the stock-keeping row — one per consumable lot or per serialised unit. The split allows:

- A mechanic to ask for "brake pad model X" without knowing which specific lot is on the shelf
- Multiple lots / batches of the same SKU to coexist with distinct prices and dates
- Tires (one row per physical tire) and brake pads (one row per lot, aggregated count) to share the same chain

## Tire Specialisation

If `category` is `tire` (or a tire subcategory), `is_tire = true` and:

- All `SparePartDetail` rows for this Spare Part are forced to `stock_type = serial`
- Detail rows have `amount = 1`
- Issuing a tire detail row triggers [[Tire]] row creation per [[ADR-037]]

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| `reorder_point`, `safety_stock` | When PO automation lands |
| Supplier catalog cross-walk | When suppliers ship under different SKUs |
| Multi-warehouse stock view | When `location_id` is added to Spare Part Detail |
| Image / spec sheet attachments | Easy to add; not yet justified |

## Related

- [[Spare Part Detail]]
- [[Spare Part Category]]
- [[Picking Request]]
- [[Spare Part Goods Receipt]]
- [[Tire]]
- [[Spare Parts — Overview]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
