# Maintenance Order Item

#concept #module/vehicle-maintenance #status/active

> One fix-type line on a [[Maintenance Order]]. Carries diagnosis, resolution, price, and type-specific fields. The unit of cost emission to the [[Cost Ledger — Overview]].

## Definition

A Maintenance Order Item is one fix-type entry within an MO. An MO has at least one item. Items carry the operational and financial detail; the MO header carries the visit metadata. Locked by [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]].

## Key Fields

| Field | Type | Description |
|---|---|---|
| `ma_order_item_id` | string | PK |
| `ma_order_id` | string | FK to [[Maintenance Order]] |
| `fix_type` | enum | `pm` \| `breakdown` \| `accident` \| `tire` |
| `initial_detail` | string | Free text at create — operator's symptom or scope of work request |
| `resolution_detail` | string? | Free text at resolve — what was done, root cause if known |
| `resolved_price` | decimal? | Parts + labor for this item, finalised at resolve |
| `status` | enum | `pending` \| `in_progress` \| `resolved` \| `cancelled` |
| `resolved_at` | datetime? | When the item was marked resolved |
| `group_id` | int | Tenant scope |

### Type-specific fields

Nullable, gated by `fix_type`. The constraint is on the fix_type, not stored as a SQL `CHECK` (validation lives in the service layer).

| `fix_type` | Required type-specific data |
|---|---|
| `pm` | `pm_item_ids` (array of `PMItem` references — the checklist items being executed) |
| `breakdown` | `severity` (`minor` \| `major`), `breakdown_seq` (auto-increment per vehicle for run-of-failures reporting). `initial_detail` carries symptom; `resolution_detail` carries root cause. |
| `accident` | `accident_detail_id` → [[Accident Detail]] (driver, work order, accident date, location, third party flag, police report) |
| `tire` | `tire_action`, plus action-specific tire fields below (per [[ADR-053]]) |

A `pm` item must have non-empty `pm_item_ids`. An `accident` item must have `accident_detail_id`. A `tire` item must have `tire_action`; remaining fields gated by action.

### Tire-action field requirements (per [[ADR-053]])

The mechanic sets these during `inspecting`. Operator does not see them at MO create.

`tire_action` ∈ `{mount, rotate, repair, retread, dismount, scrap}`. There is no `replace` enum value — the operator-facing "replace tire" UX emits two MO Items (a `dismount` of the old + a `mount` of the new). FE shoulders the convenience.

| `tire_action` | Required | n/a |
|---|---|---|
| `mount` | `source_tire_id`, `target_vehicle_id`, `target_position_index` | — |
| `rotate` | `source_tire_id`, `target_vehicle_id`, `target_position_index` | — |
| `repair` | `source_tire_id` | `target_*` |
| `retread` | `source_tire_id` | `target_*` |
| `dismount` | `source_tire_id` | `target_*` |
| `scrap` | `source_tire_id` | `target_*` |

`source_tire_id` is always required — every tire action operates on a specific [[Tire]] row, which exists from goods receipt onward (per [[ADR-053]]). For `mount`, the source tire's status must be `new`, `dismounted`, or `retreaded`. Tire state changes (open/close [[Tire Position]], status flips) happen at MO close.

## Status Lifecycle

```
pending → in_progress → resolved
                  ↓
              cancelled (from pending or in_progress)
```

| Status | Meaning |
|---|---|
| `pending` | Created; not yet being worked |
| `in_progress` | Mechanic working on this item (internal) or garage working (external — usually skipped client-side) |
| `resolved` | `resolution_detail` and `resolved_price` filled |
| `cancelled` | Item dropped from this MO |

Header `closed` requires every non-cancelled item is `resolved`.

## PM Item Resolution

When `fix_type = pm` and item closes as `resolved`:
- For each id in `pm_item_ids`, the corresponding `PMProblem` row (if any) is set `active = false`.
- The interval clock resets — next due date / km is recomputed from `MaintenanceOrder.mileage` + `MaintenanceOrder.closed_at` against `PMItem_VehicleType.pm_period_remind_month` and `pm_mileage_remind`.
- An item being PM'd that is **not** currently overdue (early service, allowed per [[Vehicle Maintenance — Overview]]) creates no `PMProblem` write — only resets the next-due calculation.

## Accident Item Resolution

When `fix_type = accident` and item closes:
- If `accident_detail.work_order_id` is set, the cost event has `work_order_id` populated and lands as per-WO `events_cost` on that WO ([[ADR-015]]).
- Otherwise the cost event is vehicle-level, classification `one_off`, excluded from CPK ([[ADR-014]]).

## Tire Item Resolution

Driven by `tire_action`. Per [[ADR-037]] (inventory-asset split), [[ADR-038]] (retread identity), and [[ADR-053]] (cyclic lifecycle, MO close as single trigger). [[Tire]] row + [[Tire Position]] mutations all happen at **MO close**, using fields stored on the item.

| Action | PR / inventory at pick | Tire / position write (MO close) |
|---|---|---|
| `mount` | None — Tire already exists from goods receipt | Open [[Tire Position]] at `target_vehicle_id`+`target_position_index`. Set `Tire.status = mounted`. If source tire was `new`, also flip its [[Spare Part Detail]] from `available` → `issued`. |
| `rotate` | None | Close source's open position; open new at target. Status stays `mounted`. |
| `repair` | Optional (patch kit, valve stems via PR) | None — tire stays put. Cost only. |
| `retread` | None | Close source's open position (if still mounted); status → `retreaded`; `retread_count += 1` |
| `dismount` | None | Close source's open position; status → `dismounted` |
| `scrap` | None | Close source's open position (if still mounted); status → `scrapped` (terminal) |

For the operator-facing "replace tire" UX, FE emits two items (a `dismount` of the old + a `mount` of the new). Both close in the same MO transaction.

## Cost Emission

On item close, exactly one [[Cost Event]] is created:

| `fix_type` | `cost_classification` | `cost_type` | bucket |
|---|---|---|---|
| `pm` (ad-hoc) | `variable_usage` | `pm` | `maintenance` |
| `pm` (under contract) | — | — | rule, no event |
| `breakdown` | `variable_usage` | `repair` | `maintenance` |
| `accident` (no WO) | `one_off` | `accident` | excluded from CPK |
| `accident` (WO known) | `one_off` | `accident` | excluded; `work_order_id` set |
| `tire` (replace/repair/retread) | `variable_usage` | `tire_replacement` / `tire_repair` / `tire_retread` | `tire` |
| `tire` (per-trip blowout, WO known) | `one_off` | `tire_replacement` | excluded; `work_order_id` set |

`event.amount = item.resolved_price`. `entity_type = vehicle`, `entity_id = ma_order.vehicle_id`. `event_date = ma_order.closed_at::date`.

## Related

- [[Maintenance Order]]
- [[Accident Detail]]
- [[Tire]] · [[Tire Position]]
- [[Cost Event]]
- [[Spare Part Issue]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
- [[ADR-014 — Cost Classification]]
- [[ADR-015 — Per-WO Cost Events]]
- [[ADR-016 — Cost Per Km Buckets]]
