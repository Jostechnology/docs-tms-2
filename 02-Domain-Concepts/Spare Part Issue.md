# Spare Part Issue

#concept #module/spare-parts #status/active

> The committed handover of parts from storeroom to mechanic, generated when a [[Picking Request]] reaches `picked`. Performs the inventory decrement and provides the per-item cost contribution to a [[Maintenance Order Item]].

## Definition

A Spare Part Issue is the inventory commit step. It is created automatically when a [[Picking Request]] transitions `approved → picked`; one Issue per request, with one `SparePartIssueItem` per `PickingRequestItem` that was actually picked (not cancelled). Locked by [[ADR-036 — Picking Request as Stage Before Spare Part Issue]].

External-flow MOs do not produce Issues — they have no inventory link.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `issue_id` | string | PK |
| `issue_code` | string | Document code |
| `picking_request_id` | string | FK to [[Picking Request]] (one-to-one) |
| `ma_order_id` | string | FK to [[Maintenance Order]] (denormalised from picking request) |
| `vehicle_registration` | string | Denormalised plate for paperwork |
| `status` | enum | `confirmed` \| `returned` (for full reversals) |
| `confirmed_date` | datetime | When the issue was committed |
| `group_id` | int | Tenant scope |

```
SparePartIssueItem
  ├─ issue_item_id, issue_id
  ├─ spare_part_detail_id   FK to [[Spare Part Detail]]
  ├─ amount                 quantity issued (≤ requested)
  ├─ price_per_unit         snapshot from Detail at issue time
  └─ ma_order_item_id       FK to [[Maintenance Order Item]] this part was for
```

`ma_order_item_id` on the line is what lets per-item cost rollup be exact. A multi-item request must distribute items per MaintenanceOrderItem.

## Inventory Effect

On creation:
- For each `SparePartIssueItem`, the linked [[Spare Part Detail]].`amount` is decremented by `amount`.
- A [[Spare Part Detail Log]] row is written with `action = เบิกสินค้า`, `ref_type = issue`, `ref_code = issue.issue_code`.
- For tire details (`stock_type = serial` + `Spare Part.is_tire = true`) when the consuming MO item has `fix_type = tire, action = replace`, a [[Tire]] row is created and a [[Tire Position]] is opened ([[ADR-037]]).

## Cost Contribution

Per [[Maintenance Order Item]]:

```
item.parts_cost = Σ SparePartIssueItem.amount × price_per_unit
                  WHERE issue_item.ma_order_item_id = item.ma_order_item_id

item.resolved_price = item.parts_cost + Σ LaborLog.amount (for this item)
```

External-flow items skip this calculation; their `resolved_price` is typed in directly.

## Returns

Cancelling an internal MO before `fixing` triggers returns. A return reverses one or more `SparePartIssueItem` rows:
- The linked [[Spare Part Detail]].`amount` is incremented back.
- A [[Spare Part Detail Log]] row is written with `action = คืนสินค้า`, `ref_type = issue`, `ref_code = issue.issue_code`.
- For tire issues that already created a [[Tire]] row: the Tire is set `status = scrapped` only if the operator marks it as such; otherwise the Tire row goes back to `mounted = false, current_position_id = null` and the SparePartDetail is restored. (This case is rare; usually a returned tire was never mounted.)

## Related

- [[Picking Request]]
- [[Spare Part Detail]] · [[Spare Part Detail Log]]
- [[Maintenance Order Item]]
- [[Tire]] · [[Tire Position]]
- [[Spare Parts — Overview]]
- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
