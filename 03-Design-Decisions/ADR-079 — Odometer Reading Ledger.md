# ADR-079 — Odometer Reading Ledger

#decision #module/vehicle #module/work-order #module/maintenance #module/cost-ledger #status/active

## Status

Accepted. Supersedes the single-field `vehicle.current_odometer` pattern (originally established in the init migration). Affects [[ADR-046 — Work Order Stop Odometer Chain]], [[ADR-058 — Tire Amortization per Work Order]], and [[ADR-070 — Operation Cost Two-Table Model]].

**Amended 2026-07-29 by [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]]** — §4 and §7 below: corrections now propagate to cost automatically, and the human checkpoint moves to a pre-edit impact preview. **Read alongside [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]]** — its Phase 0 lists five write-path defects in this ledger that have survived because no analytics path has ever read `reading_km`.

## Context

`Vehicle.current_odometer` is a single mutable field. Every write overwrites the previous value with no history, no source attribution, and no reversal path. This creates three gaps:

1. **Outside-WO driving is invisible.** Vehicles drive to maintenance sites, between yards, and for other operational purposes outside any Work Order. Those kilometres are never recorded, so the vehicle's odometer drifts from reality between WOs.

2. **No correction mechanism.** If a driver enters `190,000` instead of `100,000`, the WO stop monotonicity check (ADR-046) catches the next stop within the same WO, but:
   - The bad reading can go undetected if it is the last stop.
   - There is no process to void the bad reading and replace it with the correct value.
   - If `accrue_wo_mileage()` (ADR-058) runs before detection, `tire.current_cycle_km` and `tire.lifetime_km` are permanently inflated.

3. **Cost integrity is silently broken.** Tire amortization, PM triggers, and any future odometer-gated cost rules all consume `vehicle.current_odometer` or WO distance. A bad reading that flows through `actual_cost_service` before correction corrupts cost data with no audit trail.

Answers to scoping questions that informed this ADR:
- Fuel logs **do** record odometer — they must feed the ledger.
- Within-WO corrections are handled via **void + replace** in the ledger (same flow as any other correction, not a direct edit).
- Maintenance trip odometer is **required on maintenance order close**.
- Costs downstream of a voided reading are **flagged dirty** — human review before recalculation.

## Decision

### 1. Replace single field with an immutable reading ledger

New table `m_vehicle_odometer_reading`:

| Column | Type | Notes |
|---|---|---|
| `id` | INT PK | |
| `vehicle_id` | FK → `m_vehicle` | |
| `reading_km` | DECIMAL(12,2) | Submitted value |
| `source_type` | ENUM | `WO_STOP`, `WO_START`, `WO_COMPLETE`, `MAINTENANCE_TRIP`, `MANUAL`, `FUEL_LOG` |
| `source_id` | INT, nullable | FK to originating record (WOS id, maintenance order id, fuel log id, etc.) |
| `recorded_at` | DATETIME | Bangkok time |
| `recorded_by` | VARCHAR | `g.username` |
| `status` | ENUM | `ACTIVE`, `VOIDED` |
| `void_reason` | VARCHAR, nullable | |
| `corrected_by_id` | FK self, nullable | Points to the replacement reading |
| `replaces_id` | FK self, nullable | Points to the reading this corrects |

Readings are **never edited or deleted** — only voided and replaced.

`vehicle.current_odometer` is retained as a **materialized cache** — updated on every new `ACTIVE` reading insert and on every void. It equals the `reading_km` of the latest `ACTIVE` reading (by `recorded_at`) for the vehicle.

### 2. Sources that write to the ledger

| Trigger | source_type | Who writes |
|---|---|---|
| WO started | `WO_START` | `work_order_service.start_work_order()` |
| WO stop marked DONE | `WO_STOP` | `work_order_service.update_stop_status()` |
| WO completed | `WO_COMPLETE` | `work_order_service.complete_work_order()` |
| Maintenance order closed | `MAINTENANCE_TRIP` | `maintenance_service.close_maintenance_order()` — odometer required field on close |
| Fuel log entry | `FUEL_LOG` | `fuel_log_service.create_fuel_log()` — if odometer field present |
| Admin manual entry | `MANUAL` | New endpoint `POST /api/vehicles/<id>/odometer_readings` |

The existing `PUT /api/vehicles/<id>` odometer field is **deprecated** — it now writes a `MANUAL` ledger entry instead of overwriting the field directly.

### 3. Monotonicity enforcement

When any new `ACTIVE` reading is created:
- Validate `reading_km >= vehicle.current_odometer` (cache).
- Exception: readings with `replaces_id` set (corrections) bypass this check — they may go back to a lower value to correct an inflation error.

### 4. Correction and void flow

1. Operator calls `POST /api/vehicles/<id>/odometer_readings/<reading_id>/void` with `void_reason`.
2. Service sets `reading.status = VOIDED`.
3. Service recomputes `vehicle.current_odometer` from remaining `ACTIVE` readings.
4. Service queries all `CostEvent` and `WorkOrder.tire_mileage_accrued_at` records whose computation used the voided reading (`source_reading_id` — see §5), marks them `needs_recalculation = true`.
5. Operator enters a replacement reading via `POST /api/vehicles/<id>/odometer_readings` with `replaces_id = <voided_id>`. This sets `voided_reading.corrected_by_id = new_reading.id`.

Recalculation of flagged cost records is **manual and operator-triggered**, not automatic. Costs that have already been invoiced must be reviewed before recalculation.

> **Amended 2026-07-29 by [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]].** This paragraph no longer holds for `wo.cost`. A correction now runs `finalize_wo_cost` automatically on the affected WO and its [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] same-day siblings, and busts the CPK cache. The human checkpoint moves *before* the edit, to a read-only impact preview endpoint.
>
> The invoice concern above does not survive scrutiny: `t_customer_invoice_line.amount` is frozen at issue from `Order.billable_revenue`. **Invoices bill revenue; cost is not on them.** A cost recompute cannot alter a number a customer has been sent — it moves reported margin, which the preview discloses rather than blocks.
>
> **Tire recalculation is not affected** and remains manual per §5 — see ADR-127 §3 for why the blast radius differs.

### 5. Cost record traceability

`accrue_wo_mileage()` (tire_service) receives `vehicle_distance_pairs` derived from WO odometer readings. Each pair must now also carry the `reading_id` of the `WO_COMPLETE` reading that determined the distance. This is stored on a new nullable column `WorkOrder.odometer_reading_id` FK → `m_vehicle_odometer_reading`.

When that reading is voided, the WO is flagged: `WorkOrder.tire_mileage_needs_recalculation = true`.

### 6. WO start anchoring

`work_order_service.start_work_order()` previously accepted `odometer_start` from the request body and stored it directly. Under this ADR:

1. Driver submits `odometer_start` (from request body, as before).
2. Service validates it is >= `vehicle.current_odometer` cache.
3. Service writes a `WO_START` ledger entry.
4. `WorkOrder.odometer_start` is set from the ledger entry's `reading_km`.

This ensures WO start is always anchored to a ledger reading, not a free-floating field.

### 7. Corrections propagate back to the originating WO fields

A correction (`create_correction`, §4 step 5) replaces a voided reading with a new `reading_km`. The WO fields that were written from the *original* reading must be updated to the corrected value, so the WO display and the ledger never diverge.

When the **voided** reading has a WO-derived source, propagate the new `reading_km` to the originating columns based on `source_type` / `source_id`:

| Voided `source_type` | `source_id` | Columns updated |
|---|---|---|
| `WO_START` | `work_order_id` | `WorkOrder.odometer_start`; recompute `total_distance_actual_km` if `odometer_end` present |
| `WO_COMPLETE` | `work_order_id` | `WorkOrder.odometer_end`; recompute `total_distance_actual_km` if `odometer_start` present; repoint `WorkOrder.odometer_reading_id` to the new reading |
| `WO_STOP` | `work_order_stop_id` | `WorkOrderStop.odometer_end` |

Notes:
- `total_distance_actual_km` is recomputed as `odometer_end − odometer_start` only when both anchors are present (mirrors the creation-time logic).
- ~~This is **display/anchor propagation only**. It does not re-run tire amortization or other downstream cost — those remain governed by the `tire_mileage_needs_recalculation` dirty flag and operator-triggered recalculation (§4–§5).~~ **Amended 2026-07-29 by [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]] §1.** Propagation is no longer display-only: after the column writes above, the correction calls `finalize_wo_cost` on each affected WO, which repairs `wo.cost`, `wo.fixed_cost_share`, every `stop.cost`, and the ADR-056 sibling cascade. Tire amortization alone stays on the dirty-flag path (ADR-127 §3).
- A `WO_STOP` correction may break stop-chain monotonicity relative to neighbouring stops (corrections deliberately bypass the monotonicity check). The dirty flag on the parent WO signals the operator to review the chain.

### 8. What this does NOT change

- The WO stop odometer chain logic (`_resolve_previous_odo`) is unchanged in structure — it still resolves the anchor from prior stop readings or WO start, reading from `WorkOrderStop.odometer_end` and `WorkOrder.odometer_start`.
- Tire amortization cost-per-km formula (ADR-058) is unchanged.
- Maintenance PM trigger thresholds are unchanged.

## Consequences

**Positive**
- Full audit trail of every odometer reading: who entered it, when, from what source.
- Correction path exists without destroying history.
- Outside-WO driving (maintenance trips, fuel logs) feeds the vehicle's true odometer.
- Cost records can be traced to specific odometer readings; bad readings can be flagged before they corrupt invoiced costs.

**Negative / Costs**
- Adds write overhead: every odometer-touching service must now also insert a ledger row.
- `vehicle.current_odometer` cache must be kept in sync — any bug in the sync logic produces silent drift.
- Maintenance order close gains a required field; mobile and web forms must be updated.
- Existing WO history has no ledger entries — historical data starts from migration date only.

## Migration

1. Create `m_vehicle_odometer_reading` table.
2. Add `WorkOrder.odometer_reading_id` (nullable FK).
3. Add `WorkOrder.tire_mileage_needs_recalculation` (BOOLEAN DEFAULT FALSE).
4. `vehicle.current_odometer` column is kept; its value is frozen as of migration date and then maintained by the new ledger logic going forward.
5. No backfill of historical WO odometer data into the ledger — historical rows remain as-is; ledger coverage begins at migration date.
