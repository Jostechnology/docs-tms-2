# Vehicle Maintenance — Overview

#module/vehicle-maintenance #status/active

> Owns the maintenance lifecycle: PM checklists, breakdown repair, accident handling, and tire operations. Internal-garage flow integrates with [[Spare Parts — Overview]] for parts movement; both flows emit cost into the [[Cost Ledger — Overview]].

## Context

Maintenance is the operational layer for keeping owned and leased vehicles serviceable. It models four fix types — preventive, breakdown, accident, tire — under one [[Maintenance Order]] header, executes against an in-house or external [[Garage]], and rolls cost into the ledger per item.

Sub-contracted vehicles are out of scope for this module ([[ADR-029]]). The partner is responsible for their own maintenance.

## How It Works

### Layer 1 — Maintenance Order shape

A [[Maintenance Order]] is one garage visit for one vehicle. It has many [[Maintenance Order Item]] children — one per fix type the operator selected. Each item carries its own diagnosis, resolution, and price. See [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]].

```
MaintenanceOrder (header: vehicle, garage, mileage, status)
  └─ MaintenanceOrderItem[]
       ├─ fix_type ∈ {pm, breakdown, accident, tire}
       ├─ initial_detail   (free text at create)
       ├─ resolution_detail (free text at resolve)
       ├─ resolved_price
       └─ type-specific fields (pm_item_ids, breakdown_seq, accident_detail_id, tire_id+action)
```

One MO has exactly one [[Garage]] ([[ADR-035]]). Multi-garage visits are modelled as separate MOs.

### Layer 2 — Two flows by garage type

`Garage.is_in_house` decides the lifecycle. See [[ADR-035 — Internal vs External Maintenance Flow Split]].

**External flow:**

```
draft → awaiting_resolution → resolved → closed
```

The garage uses its own parts. The operator types `resolution_detail` and `resolved_price` per item from the invoice. No inventory movement on our side.

**Internal flow:**

```
draft → inspecting → parts_requested → parts_picked → fixing → finished → closed
```

Mechanic is a User with the mechanic permission ([[ADR-035]]). Inspection produces per-item diagnosis. Mechanic creates one or more [[Picking Request]]s for catalog-level parts. Storeroom approves and picks; that triggers a [[Spare Part Issue]] ([[ADR-036]]). Mechanic logs labor in [[Labor Log]]. At close, per-item `resolved_price = Σ issued parts cost + Σ labor cost`.

Both flows go `cancelled` from any non-terminal status. Internal-flow cancellation after parts are issued returns parts via the existing return log action.

### Layer 3 — PM checklist + daily scan

Preventive maintenance items are catalogued as [[PM Item]] rows. Per-vehicle-type intervals (km and months) plus warning buffers (warning_km, warning_months) are configured on [[PM Item Vehicle Type]]. Overdue tracking is unified with all other compliance signals through the generic [[Problem]] feed per [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]] — there is no dedicated `PMProblem` table.

**Daily scan**:

```
flask scan-problems --source pm
```

For every active in-house [[Vehicle]], the scanner walks `(pm_item, vehicle_type)` rules matching the vehicle's type, computes `last_reset = MAX(closed_at) for closed MaintenanceOrderItem with matching pm_item`, derives `remaining_km` and `remaining_months`, and emits a [[Problem]] with `problem_type = pm_overdue` at severity `warning` (within buffer) or `expired` (past due). Sub-contracted [[Vehicle]]s are skipped per [[ADR-029]].

**Selection at MO creation**: the operator may select **any** PM Items when creating an MO with `fix_type = pm` — both overdue items (where Problems exist) and not-yet-due items (early service allowed). The Problem feed is decision support, not enforcement.

**Reset on MO close**: when a MaintenanceOrderItem closes with one or more `pm_item_ids`, the next scanner pass auto-resolves the corresponding `pm_overdue` Problem(s) with `resolution_reason = 'pm_done'` and the interval clock restarts from `closed_at` and the vehicle's odometer at close.

### Layer 3.5 — Compliance scan (licences and documents)

The same scanner also produces [[Problem]] rows for [[Driver License]] and [[Vehicle Document]] expiry per [[ADR-041]]:

```
flask scan-problems --source license
flask scan-problems --source vehicle_doc
flask scan-problems --source all   # default
```

[[Vehicle Document]]s carry both an expiry date (scanner input) and a [[Cost Rule]] for the period they cover (per [[ADR-042 — Vehicle Document Auto-Creates CostRule]]). The cost flows directly into [[ADR-023]]'s `fixed_cost_share` term — no extra wiring needed beyond the Cost Rule auto-creation on document insert.

Per [[ADR-041]] none of these surface as a soft-block on assignment — they appear in the operator's Problem list only.

### Layer 4 — Breakdown and accident

| Fix type | Extra modelling |
|---|---|
| `breakdown` | `severity` (`minor` \| `major`), `breakdown_seq` (auto per vehicle for run-of-failures reporting). `initial_detail` carries symptom; `resolution_detail` carries root cause. |
| `accident` | Dedicated [[Accident Detail]] entity: driver, work order (optional), accident date, location, third party flag, police report number. If `work_order_id` is set, the cost flows to that WO as a per-WO `one_off` event ([[ADR-015]]); otherwise stays on the vehicle. |

### Layer 5 — Tire operations (MO-centric, per [[ADR-053]])

Tire fix types use `MaintenanceOrderItem.fix_type = tire` with `tire_action ∈ {mount, rotate, repair, retread, dismount, scrap}`. The **`Tire` row is born at goods receipt** for tire-category SKUs (status `new`); it persists for life of casing. The lifecycle is **cyclic** — tire moves freely between mounted ↔ dismounted, with optional retread detour. **All operational state changes happen at MO close** — no out-of-band shortcut.

The MO Item carries the mechanic's decision: `source_tire_id`, `target_vehicle_id`, `target_position_index` (per [[ADR-053]]).

| Action | Effect at MO close |
|---|---|
| `mount` | Open [[Tire Position]] at `target_vehicle_id`+`target_position_index`. `Tire.status = mounted`. If source was `new`, flip its [[Spare Part Detail]] to `issued`. Source can be `new` / `dismounted` / `retreaded`. |
| `rotate` | `source_tire_id`'s open position closes; new position opens at `target_vehicle_id`+`target_position_index` (may be different vehicle for cross-truck swaps). Stays `mounted`. |
| `repair` | Source stays at its current position. Cost only. |
| `retread` | Source's open position closes (if still mounted). `retread_count += 1`, status → `retreaded` (per [[ADR-038]]). |
| `dismount` | Source's open position closes. Status → `dismounted`. |
| `scrap` | Source's open position closes (if mounted). Status → `scrapped` (terminal). |

The operator-facing "replace this tire" UX emits **two MO Items** (a `dismount` of the old + a `mount` of the new). FE shoulders the convenience; backend has no `replace` enum.

Direct `/api/tires/<id>/...` endpoints remain in code but are **internal-only** — used by cron / system corrections, not user flow.

### Layer 6 — Cost emission

On MO close, one [[Cost Event]] per [[Maintenance Order Item]]. Bucket assignment per fix type:

| Fix type | classification | bucket | WO link |
|---|---|---|---|
| `pm` (ad-hoc) | `variable_usage` | `maintenance` | none |
| `pm` (under contract) | already a [[Cost Rule]], no event | — | — |
| `breakdown` | `variable_usage` | `maintenance` | none |
| `accident` (no WO) | `one_off` | excluded from CPK | none |
| `accident` (WO known) | `one_off` | excluded | `work_order_id` set |
| `tire` (replace / repair / retread) | `variable_usage` | `tire` | none |
| `tire` (per-trip blowout on a WO) | `one_off` | excluded | `work_order_id` set |

Detailed in [[Integration — Vehicle Maintenance × Cost Ledger]].

### Layer 7 — Three operational roles (per [[ADR-053]])

Maintenance work is divided across three roles with bounded decision authority. In small shops the same person may wear multiple hats; the screens stay distinct.

| Role | Surface | Decisions |
|---|---|---|
| **Operator** | MO Create form | Vehicle, garage, mileage, planned_date, notes. Per item: `fix_type` + `initial_detail` (free text — symptom, request reason). Plus PM checklist / accident details where applicable. **Does not** pick tire actions, positions, or specific tires. |
| **Mechanic** | MO Detail (during `inspecting`) | For each tire item: `tire_action`, `target_vehicle_id`, `target_position_index`, `source_tire_id`, `new_spare_part_id`. Then creates [[Picking Request]] for consumables. For non-tire items: fills `initial_detail` with diagnosis, etc. |
| **Storeroom** | [[Picking Request]] detail | Approve PR. Pick a [[Spare Part Detail]] (serial / lot) per line. **Does not** touch vehicle / position — those decisions were made upstream and live on the linked MO Item. |

The PR pick body is therefore minimal — `picking_request_item_id`, `spare_part_detail_id`, `picked_amount`. Backend looks up `vehicle_id` / `position_index` from the linked MO Item at MO close (not at pick).

## Key Design Principles

1. **One MO per garage visit.** Not one per fix type. Multi-fix visits stay together.
2. **Items carry the type detail.** Header is fix-type-agnostic. Items branch.
3. **Garage type decides the flow.** External is invoice-shaped; internal is inventory-shaped.
4. **Mechanic is a permission on User, not a separate entity.** Same auth surface as controllers.
5. **Picking is two stages.** Mechanic asks at catalog; storeroom commits at detail. Inventory decrements only on commit.
6. **Tire is both inventory and asset.** Inventory path is uniform with all parts; operational identity is preserved on a separate row.
7. **Retread preserves tire identity.** Same row, lifecycle event. Per-cycle and lifetime CPK both derive from one row.
8. **Cost emits per item.** Bucket attribution stays clean (tire ≠ maintenance) and per-WO accident cost lands on the right WO.

## Key Decisions

- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
- [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]]
- [[ADR-014 — Cost Classification]]
- [[ADR-015 — Per-WO Cost Events]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] (sub-contract carve-out)

## Connects To

- [[Spare Parts — Overview]] — internal flow consumes parts via the picking → issue chain
- [[Cost Ledger — Overview]] — every closed item emits a cost event or feeds an existing rule
- [[Work Order — Overview]] — per-trip incidents (accident / blowout) attach via `work_order_id`
- [[Vehicle]] — the asset under maintenance; status `active ↔ in_maintenance` driven by MO lifecycle
- [[Integration — Vehicle Maintenance × Cost Ledger]]
- [[Integration — Maintenance × Spare Parts]]

## Open Questions #v2

- **Mid-fix re-request.** v1 does not allow new picking requests after `fixing`. v2 may relax this; needs an audit pattern first.
- **Mechanic skill / certification gating.** Some shops require certified mechanics for accident or brake work. Add a per-fix-type or per-PM-item certification check when the user/role data is rich enough.
- **Photo evidence on inspection.** Mechanic capturing damage photos during inspection. Same shape as [[Stop Evidence]] when added.
- **External garage quote → approve → invoice.** v1 jumps straight to "type the resolved price." A formal quote-then-approve gate is a v2 feature.
- **Warranty tracking on parts and repairs.** Surface as a claim workflow when warranty disputes become real.
- **Labor rate origin.** v1: per-resolve manual entry on [[Labor Log]]. v2: per-mechanic, per-garage, or per-tenant rate table.
