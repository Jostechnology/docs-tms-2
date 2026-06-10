# ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table

#decision #module/vehicle-maintenance #status/active

## Status

Accepted. Replaces the legacy single `maintenance_type_id` column on `MaintenanceOrder` with a `MaintenanceOrderItem` child table. Drops the per-type extension tables (`AccidentVehicle`, `BreakdownVehicle`) — type-specific fields move onto the item or into a small dedicated entity ([[Accident Detail]]).

## Context

Operators routinely combine fix types in one garage visit — "do the PM checklist, also fix the leaking air line, also rotate the tires." The legacy schema modelled this as one MO per fix type, forcing the operator to create three orders for one trip to the shop.

Three options were considered:

- **Keep one fix type per MO.** Mirrors the legacy schema. Simple, but every multi-fix visit is fragmented across N orders, which fragments the picking request, the parts issue, and the cost rollup.
- **Single MO with a fix-type bitmask.** Avoids extra rows but has no place to put per-type details (initial diagnosis, resolution detail, per-type price). Type-specific extras (accident driver, tire id, PM item ids) have nowhere to live.
- **MO header + items.** One header per garage visit. One item per fix type the operator selected. Each item carries its own diagnosis, resolution, price, and a small set of type-specific fields.

The third option is the only one that lets a single visit produce one cost rollup while preserving per-fix detail. It also matches how the operator thinks: "this trip to the shop covered three things."

The legacy `AccidentVehicle` and `BreakdownVehicle` tables are 1:1 children of `MaintenanceOrder`. Most of their fields duplicate the parent (vehicle_id, mileage, price, dates); only 1–2 fields are type-specific. They are inheritance noise that disappears once the item table exists — accident-only fields move to a dedicated [[Accident Detail]] entity (richer than 1–2 fields), the rest inline on the item.

## Decision

**`MaintenanceOrder` is a header per garage visit. `MaintenanceOrderItem` is a child row per fix type. The header carries vehicle, garage, and lifecycle; each item carries its own fix type, diagnosis, resolution, and per-type fields.**

### Header (`MaintenanceOrder`)

| Field | Notes |
|---|---|
| `ma_order_id`, `ma_order_code` | PK + code |
| `vehicle_id` | FK to [[Vehicle]] |
| `garage_id` | FK to [[Garage]] — exactly one garage per MO ([[ADR-035]]) |
| `mileage` | Vehicle odometer at MO open |
| `planned_date`, `started_at`, `finished_at`, `closed_at` | Lifecycle timestamps |
| `status` | Lifecycle enum — different shape per garage type, see [[ADR-035]] |
| `notes` | Free text |

No `maintenance_type` column on the header. The header has no fix type — only items do.

### Item (`MaintenanceOrderItem`)

| Field | Notes |
|---|---|
| `ma_order_item_id`, `ma_order_id` | PK + parent FK |
| `fix_type` | enum: `pm` \| `breakdown` \| `accident` \| `tire` |
| `initial_detail` | Free text at create — operator's symptom / request |
| `resolution_detail` | Free text at resolve — what was done |
| `resolved_price` | Decimal — parts + labor for this item, filled at resolve |
| `status` | enum: `pending` \| `in_progress` \| `resolved` \| `cancelled` |

**Type-specific fields, nullable, gated by `fix_type`:**

| `fix_type` | Extra fields on item | Extra entity |
|---|---|---|
| `pm` | `pm_item_ids` (array of [[Cost Event]]-orthogonal `PMItem` references for the checklist items selected) | — |
| `breakdown` | `severity` (`minor` \| `major`), `breakdown_seq` (auto-increment per vehicle for run-of-failures reporting) | — |
| `accident` | `accident_detail_id` | [[Accident Detail]] (driver, work order, location, third party, police report) |
| `tire` | `tire_id`, `tire_position`, `action` (`replace` \| `rotate` \| `repair` \| `retread`) | Drives [[Tire Position]] / [[Tire Maintenance]] writes |

A row with `fix_type = pm` must have `pm_item_ids` non-empty. A row with `fix_type = accident` must have `accident_detail_id`. A row with `fix_type = tire` must have `tire_id` + `action`. `breakdown` has no required type-specific field — `initial_detail` carries the symptom.

### Constraint summary

- An MO has at least one item.
- An item belongs to exactly one MO.
- Header `closed` requires every non-cancelled item is `resolved`.
- An MO with all items `cancelled` closes as `cancelled`.

### Cost rollup

Header cost = `Σ item.resolved_price`. The cost ledger gets one [[Cost Event]] **per item**, not one per MO — preserves bucket attribution (PM and breakdown go to the `maintenance` bucket; tire goes to the `tire` bucket; accident is excluded from CPK as `one_off`). See [[Integration — Vehicle Maintenance × Cost Ledger]].

## Consequences

- **Good:** One garage visit = one MO. Matches operator mental model.
- **Good:** Multi-fix visits don't fragment downstream — picking, issue, status all read one parent.
- **Good:** Per-item cost attribution preserves CPK bucketing (tire ≠ maintenance).
- **Good:** Type-specific fields stay on the item where they belong; no inheritance child-table noise.
- **Good:** Adding a new fix type is one enum value + one column nullability rule, not a new table.
- **Tradeoff:** Reads that want "all PM activity" must query items, not headers. A small index price.
- **Tradeoff:** Header and item statuses can drift if logic is sloppy. Mitigated by deriving header `closed` from item statuses, not letting them be set independently.

## Related

- [[Maintenance Order]]
- [[Maintenance Order Item]]
- [[Accident Detail]]
- [[Vehicle Maintenance — Overview]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
