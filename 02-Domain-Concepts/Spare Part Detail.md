# Spare Part Detail

#concept #module/spare-parts #status/active

> A stock-keeping unit. One row per consumable lot (aggregated `amount`) or per serialised unit (`amount = 1`). The level the storeroom commits at when picking parts for a [[Maintenance Order]].

## Definition

A Spare Part Detail is the inventory row. A consumable like a brake pad has one Detail per SKU per lot, with `amount` decremented as parts are issued. A serialised part — every tire — has one Detail row per physical unit, with `amount = 1` and a `serial_number`. The storeroom resolves a [[Picking Request]] from catalog ([[Spare Part]]) to specific Detail rows at pick time.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `spare_part_detail_id` | string | PK |
| `spare_part_id` | string | FK to [[Spare Part]] |
| `spare_part_detail_name`, `spare_part_detail_code` | string | Display copies |
| `serial_number` | string? | Required when `stock_type = serial` |
| `lot_number` | string? | Optional batch identifier |
| `amount` | int | Current stock count. Always `1` when `stock_type = serial`. |
| `visual_amount` | int? | What was last counted at cycle count |
| `price_per_unit` | decimal | Acquisition price; carried forward to consuming events |
| `stock_type` | enum | `aggregate` \| `serial` |
| `latest_confirmed_date` | datetime? | Last cycle-count confirmation |
| `group_id` | int | Tenant scope |

Constraint: `amount >= 0`. For `stock_type = serial`, `amount ∈ {0, 1}`.

## Aggregate vs Serial

| Mode | Use | Granularity |
|---|---|---|
| `aggregate` | Consumables — bolts, oil filters, brake pads | One Detail per SKU per lot; `amount` is the count |
| `serial` | Serialised parts — tires (forced), engine modules (optional) | One Detail per physical unit; `amount = 1`; `serial_number` set |

A Spare Part with `is_tire = true` forces all its Details to `stock_type = serial` per [[ADR-037]].

## Inventory Movement

Every change to `amount` writes a [[Spare Part Detail Log]] row capturing `before_amount`, `after_amount`, `action`, `ref_type`, `ref_code`, `price_per_unit`, `timestamp`. The log is append-only; it is the source of truth for "where did this stock come from / go."

| Action | Source |
|---|---|
| `รับสินค้า` (receive) | [[Spare Part Goods Receipt]] confirm |
| `เบิกสินค้า` (issue) | [[Spare Part Issue]] confirm (triggered by [[Picking Request]] `picked`) |
| `คืนสินค้า` (return) | Reversal of issue (MO cancellation) |
| Stock-count adjustment | Cycle count discrepancy resolution |

## Tire Detail → Tire Row

When a Detail with `stock_type = serial` and parent `Spare Part.is_tire = true` is issued for a [[Maintenance Order Item]] with `fix_type = tire, action = replace`:

1. Issue decrements the Detail (`amount = 0`).
2. A [[Tire]] row is created with `source_spare_part_detail_id = this.id`.
3. Brand, model, size, serial, manufactured_date, purchase_price are copied to the Tire row as a snapshot.
4. The catalog [[Spare Part]] is **not** updated; the snapshot is read once.

The Detail row is retained (not deleted) for audit. Its `amount = 0` and the Tire row carries the lifecycle from here.

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| `location_id` | Multi-warehouse |
| `expiry_date` | When parts have shelf-life concerns (rare for tires/mech parts) |
| Soft-reserve flag | If concurrent picking becomes contentious |

## Related

- [[Spare Part]]
- [[Spare Part Detail Log]]
- [[Spare Part Goods Receipt]]
- [[Spare Part Issue]]
- [[Picking Request]]
- [[Tire]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
