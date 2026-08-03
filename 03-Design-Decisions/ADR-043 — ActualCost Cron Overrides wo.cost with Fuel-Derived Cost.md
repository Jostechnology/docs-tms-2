# ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost

#decision #module/work-order #module/cost-ledger #status/active

## Status

Accepted. **Amended by [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]]** — §Detection condition and §Fuel computation below are superseded: bracket logs must be full-tank, litres are summed across the whole interval (mid-trip refills included), and an odometer containment guard is added. The cron / overwrite / versioning / per-stop / manual machinery here is unchanged.

**Further amended by [[ADR-118 — ActualCost Creation Methods and Re-Derivation]]** on two points. (1) §Versioning's *"existing active ActualCost rows block regeneration"* now applies to **the cron path only** — a user-initiated request may explicitly REPLACE the active row (supersede + insert + rewrite `wo.cost`), via `replace: true` on `recompute` or by default on the operator-payload endpoints. The cron keeps the guard and stays idempotent. (2) §Manual override's single escape hatch is generalised into **three named creation methods** on a new `ActualCost.method` enum — `fuel_interval` (this ADR's cron derivation, as amended by ADR-097), `manual_kmpl` (this ADR's operator-supplied figures), and `fuel_entries` (new: operator-entered refill transactions, derived by the system). `generated_by` keeps its existing vocabulary and now means *who triggered it*, with the previously-unused `override:<username>` value defined as a human-triggered recompute. Everything else here — the entity, the overwrite, per-stop splitting, the one-active-row invariant, sub-contract exclusion — is unchanged.

## Context

[[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] computes `wo.cost` as a sum across four components, with `variable_cost` derived from per-vehicle [[Cost Per Km]] across the fuel / maintenance / tire buckets. The CPK approach smooths historical events into a per-km rate — robust, auditable, computable for any vehicle on any date.

For fuel specifically the smoothed rate is the weakest link. CPK's lookback window (90 days for fuel) blurs the rate across many trips with different load profiles, traffic conditions, and seasonal price changes. When [[Fuel Log]] data brackets a [[Work Order]] cleanly — a refill before driving, a refill after work ended, both with odometer captured — the **actual** fuel cost for that trip is computable to high precision: `(odometer_diff / liters_after_fill) × (price_paid / liters_after_fill) × wo.distance`.

The previous-system equivalent (`fuel_refill_auto_create_service.py` in the legacy codebase) ran a cron that detected this condition and created a `TMSCost` row carrying the actual-fuel computation alongside the rest of the cost components. The result was the per-WO cost figure operators trusted for profit/loss reports. The CPK figure was the system-side fallback.

This ADR formalises that pattern in v2:

- A new entity [[Actual Cost]] holds the per-WO snapshot with **fuel from real refill data** and the other components recomputed at the same moment.
- A cron command detects "fuel-satisfied" WOs and generates ActualCost rows.
- When ActualCost lands, it **overwrites** `wo.cost` so the canonical cost figure reflects the most accurate available number.

Two alternatives were considered and rejected:

1. **Two parallel cost columns** (`wo.cost` from CPK, `wo.actual_cost` from ActualCost). Two numbers per WO, ambiguous in reports, doubles the audit surface. Rejected because every consumer needs to know which column to read.
2. **CPK-only cost throughout, ActualCost as a separate report** with no overwrite. Easier to reason about (`wo.cost` is always one thing) but loses the precision win — the operator's "real cost" view permanently diverges from the system column. Rejected because the value of ActualCost is precisely that it improves on CPK.

## Decision

**A daily cron command `flask scan-actual-costs` detects WOs with bracketing [[Fuel Log]]s on the tractor vehicle, computes an [[Actual Cost]] snapshot, persists it, and overwrites `wo.cost` and per-stop `wos.cost` with the snapshot values. ActualCost rows are versioned (active / superseded) for audit.**

### Detection condition

A WO is "fuel-satisfied" and eligible for ActualCost generation when:

```
WorkOrder.status IN (COMPLETED, CLOSED_PARTIAL)
AND tractor vehicle.ownership IN (OWNED, LEASED)        -- sub-contract excluded per ADR-029
AND no active ActualCost row exists for this WO
AND ∃ FuelLog F1 (status=ACTIVE):
       vehicle_id = tractor
       odometer_km IS NOT NULL
       refilled_at <= WO.driving_started_at
       (most recent before driving_started_at)
AND ∃ FuelLog F2 (status=ACTIVE):
       vehicle_id = tractor
       odometer_km IS NOT NULL
       refilled_at >= WO.work_ended_at
       (earliest after work_ended_at)
```

If any condition fails, the WO is skipped this pass and re-evaluated next pass.

### Fuel computation

```
fuel_efficiency_kmpl = (F2.odometer_km - F1.odometer_km) / F2.liters
avg_price_per_liter  = F2.amount_thb / F2.liters
estimated_liters_for_wo = WO.total_distance_actual_km / fuel_efficiency_kmpl
fuel_cost = estimated_liters_for_wo × avg_price_per_liter
```

The interval is anchored at `F2` because that refill measures consumption across the WO. `F1` only contributes its odometer reading (the start of the consumption interval).

The "topped-up" assumption: both `F1` and `F2` are taken to be full-tank refills. v1 does not validate this; if the operator records partial refills, `fuel_efficiency_kmpl` becomes meaningless and the resulting ActualCost will be wrong. Operator discipline.

### Other components

Snapshotted at generation time using the same primitives that feed `compute_wo_cost`:

- `fixed_cost_share` — same as ADR-023 fixed share computation
- `tire_cost` — `cpk_tire × wo.distance`
- `maintenance_cost` — `cpk_maintenance × wo.distance`
- `driver_cost` — same as ADR-023 driver cost
- `events_cost` — `Σ CostEvent.amount WHERE work_order_id = WO.id`

Tire and maintenance stay on CPK per Q4 of the design — the precision win on fuel does not extend to them, and per-event derivation would require fuel-log-equivalent quality data we do not have for tire/maintenance work.

### Total

```
ActualCost.total = fixed_cost_share
                 + fuel_cost                      ← from interval, NOT from CPK
                 + tire_cost                      ← from CPK
                 + maintenance_cost               ← from CPK
                 + driver_cost
                 + events_cost
```

### wo.cost overwrite

After ActualCost is persisted:

```
wo.cost = ActualCost.total
for each WoS:
    wos.variable_cost portion uses (cpk_tire + cpk_maint) × wos.distance + fuel_per_stop_share
    wos.fixed_share / driver_share / events_share unchanged from ADR-023
    wos.cost recomputed and persisted
```

Per-stop fuel is split proportionally by stop distance:
```
wos.fuel_share = ActualCost.fuel_cost × (wos.distance_actual_km / Σ wos.distance_actual_km)
```

Even split (as ADR-023 uses for fixed/driver/events) does not apply to fuel — fuel scales with distance, not stop count.

### Versioning

ActualCost rows are immutable history. Re-running the cron when conditions change (corrected FuelLog odometer, late CostEvent, manual recompute request) produces a **new** ActualCost row and marks the prior row `status = superseded` with `superseded_by_id` set.

`wo.cost` is overwritten with the new total each time. Historical totals are recoverable by joining through superseded ActualCost rows.

### Manual override

A manual endpoint `POST /api/work_orders/<id>/actual_costs/recompute` triggers ActualCost generation outside the cron schedule. Same detection check applies — if the WO is not fuel-satisfied, the request returns `409 Conflict` with the missing condition. No partial generation.

A separate `POST /api/work_orders/<id>/actual_costs/manual` accepts operator-supplied fuel figures (manual override of `fuel_efficiency_kmpl` and `avg_price_per_liter`) for cases where the bracket FuelLogs do not exist. This is the escape hatch for cash-card refills, missing receipts, or pre-system trips. Marked `generated_by = 'manual:<username>'`.

### Cron command

```
flask scan-actual-costs [--vehicle-id N] [--date YYYY-MM-DD] [--dry-run]
```

- No flags → scan all eligible WOs across all vehicles since last scan
- `--vehicle-id` → restrict to one vehicle
- `--date` → restrict to WOs with `wo.date = given date`
- `--dry-run` → log eligibility decisions, no DB writes

Idempotent. Re-running with no new fuel data is a no-op (existing active ActualCost rows block regeneration).

### Out of scope (v1)

- Validation that bracket FuelLogs are full-tank refills.
- Multi-tractor trips (currently one tractor per WO per [[ADR-030]]).
- Trailer fuel (trailers do not consume fuel — `is_trailer = true` excludes them from the fuel CPK bucket per [[Vehicle Type]]).
- Fuel cost allocation when bracket refills span multiple WOs on the same vehicle. Cron picks the **earliest** F2 after `WO.work_ended_at`; the consumption interval may include another WO entirely. v1 acceptable: per-stop fuel shares stay proportional to distance, so multi-WO consumption-window error is bounded.
- Currency assumption: THB only.

## Consequences

- **Good:** `wo.cost` becomes the single canonical cost number, accurate when fuel data permits, fallback-accurate via CPK when not.
- **Good:** ActualCost row preserves the derivation — operator can always see "this number came from these two refills."
- **Good:** Versioning + supersede pattern allows late corrections without losing history.
- **Good:** Cron + manual + override endpoints cover the realistic operating cases (auto-detect, force recompute, no-fuel-data fallback).
- **Tradeoff:** Two write paths to `wo.cost` (close-time and ActualCost cron). Anyone reading must know that the value may shift hours after WO close as fuel data is processed. Mitigated by the explicit ActualCost row — the audit answer is always at hand.
- **Tradeoff:** Per-stop fuel share is distance-proportional but the bracket-refill consumption window may include other WOs. The error is small in typical operation (one WO per vehicle per fuel interval) and bounded in atypical operation. Not worth chasing in v1.
- **Tradeoff:** Operator discipline required on full-tank refills. Without it ActualCost is wrong. Documentation and UI nudges; no system enforcement.

## Related

- [[Actual Cost]]
- [[Fuel Log]]
- [[Cost Per Km]]
- [[Work Order]]
- [[Work Order Stop]]
- [[Cost Ledger — Overview]]
- [[Work Order — Overview]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-005 — Finance vs Operations Cost Views]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]]
- [[Integration — Fuel Log × Cost Ledger]]

## Amendment — 2026-07-22 ([[ADR-120 — Create-Time Manual ActualCost for Dedicated Trips]])

The `wo.cost` + per-stop overwrite can now also happen **from WO creation** when a dedicated trip attaches a create-time `manual_components` snapshot — not only after close. Planned stops carry no actual distance, so the per-stop split uses the even-split fallback. Versioning, the one-active-row invariant, and the cron's ALREADY_EXISTS guard stand unchanged; the create-time row is simply the ACTIVE row from day 0, superseded later only by an explicit human recompute-with-replace.
