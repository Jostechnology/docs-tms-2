# ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual

#decision #module/cost-ledger #module/vehicle-maintenance #module/spare-parts #status/active

## Status

Accepted. **Supersedes the `tire` CPK bucket** in [[ADR-016 — Cost Per Km Buckets]] for trip-cost computation only. The other buckets (`fuel`, `maintenance`) and CostEvent flow are unaffected. Builds on [[ADR-037]] (tire as operational asset), [[ADR-038]] (retread preserves identity), [[ADR-053]] (MO-centric tire ops).

## Context

Tire cost was previously computed as a vehicle-level CPK bucket: `Σ tire CostEvents ÷ Σ km in 12-month window`, blind to which physical tires were currently fitted on the vehicle. Two problems:

1. **Asset-blind costing.** A vehicle with cheap recently-mounted tires and a vehicle with premium near-end-of-life tires get the same trip cost when distance is equal. Real per-trip wear is per-tire.
2. **Lifecycle data unused.** [[ADR-037]] and [[ADR-053]] already track each physical tire — `Tire` row, `TirePosition` mount history, retread-on-same-identity per [[ADR-038]] — but nothing in cost computation reads them.

The operator expectation is straightforward: at trip cost time, look at the tires actually on the truck on that date and amortize each one against its own purchase price and expected life.

## Decision

**Trip-level tire cost is the sum, across tires currently mounted on the in-house vehicle(s) for that trip, of `(current_cycle_cost ÷ current_cycle_max_mileage) × distance_km`. Mileage is accrued onto each mounted tire when the WO closes, so each tire's remaining-life budget tracks reality.**

### Per-tire cycle state

A `Tire` row carries the *current* cycle's economics. Each retread starts a new cycle by resetting these fields. The original `purchase_price` and `max_mileage` are retained as immutable origin record.

| Field | Type | Initial | Mutated by |
|---|---|---|---|
| `current_cycle_cost` | Numeric(14,4) NOT NULL | `purchase_price` | retread close → retread cost |
| `current_cycle_max_mileage` | Numeric(12,2) DB-NULL OK | `max_mileage` | retread close → retread expected life |
| `current_cycle_km` | Numeric(12,2) NOT NULL | 0 | WO close (accrue); retread close (reset to 0) |
| `lifetime_km` | Numeric(12,2) NOT NULL | 0 | WO close (accrue); never resets |
| `retread_count` | Integer NOT NULL | 0 | retread close (+1) — already exists |

DB allows null on `current_cycle_max_mileage` to accommodate legacy/incomplete records. **Service create/update enforce NOT NULL and `> 0`. Trip-cost read raises `ValidationError` if null.** No silent zero, no cold-start fallback to `vehicle_type.default_tire_per_km` on the cost path.

History across cycles is reconstructable from `MaintenanceOrder` items (each retread is one item with its own cost + expected life); no separate cycle-history table.

### Cost formula

For both estimate (planning) and actual (WO close, ActualCost cron):

```python
mounted = open_tire_positions(vehicle_id, on_date)
if not mounted:
    raise ValidationError("vehicle has no mounted tires on date X")

tire_cost = 0
for pos in mounted:
    t = pos.tire
    if t.current_cycle_max_mileage is None or t.current_cycle_max_mileage <= 0:
        raise ValidationError(f"tire {t.tire_id} missing current_cycle_max_mileage")
    cpk_per_tire = t.current_cycle_cost / t.current_cycle_max_mileage
    tire_cost += cpk_per_tire * distance_km
```

`vehicle_type.default_tire_per_km` is **no longer read** on the cost path. The column is retained as VT-level reference data (used by tire-purchase planning UIs, not cost). Tire CPK bucket is no longer populated for trip-cost purposes; CostEvents for tire purchases keep flowing for ledger completeness, just not into the trip-cost formula.

Trailer tires follow the same logic — a `WorkOrderVehicle` with `role=TRAILER` has its own `vehicle_id` and its own `TirePosition` rows. No special case.

### Mileage accrual

Triggered exactly once when a WO transitions to `CLOSED` (irrevocable). Per WO vehicle:

```python
distance = wo.distance_for(wov)
if not distance: continue           # zero-distance WO — skip silently with warning
mounted = open_tire_positions(wov.vehicle_id, on_date=wo.date)
for pos in mounted:
    pos.tire.current_cycle_km += distance
    pos.tire.lifetime_km     += distance
```

**Idempotency.** A new column `tire_mileage_accrued_at` (timestamp, nullable) on `WorkOrder` records when accrual ran. Set on first accrual; subsequent calls (re-runs of ActualCost cron, manual reposting) skip. ActualCost cron does **not** re-accrue on overrides — it is read-only on tire state.

Mid-WO mount/dismount is operationally rare; accrual uses the snapshot of open `TirePosition` rows at compute time.

### Retread close — reset cycle

When a `MaintenanceOrderItem` with `fix_type = TIRE`, `tire_action = RETREAD` closes:

```python
tire.current_cycle_cost        = item.retread_cost
tire.current_cycle_max_mileage = item.retread_max_mileage
tire.current_cycle_km          = 0
tire.retread_count            += 1
tire.status                    = RETREADED
```

**Why reset, not stack.** At retread, the original carcass is fully written down — its `purchase_price` has already been amortized (or written off if scrapped early). The retread is a new investment with its own expected life. Stacking (`(price + retread_cost) / unchanged_life`) misrepresents reality and breaks once a tire goes through 2nd or 3rd retread.

Two new fields on `MaintenanceOrderItem` carry the inputs:

| Field | Required when | Validation |
|---|---|---|
| `retread_cost` | `tire_action = RETREAD` | `> 0` |
| `retread_max_mileage` | `tire_action = RETREAD` | `> 0` |

Mechanic enters both at MO close. Drawn from MO item explicit input rather than the spare-part catalog (different vendors quote different lives; per-event override matters).

### Mileage at retread

Pre-retread cycle's accumulated `current_cycle_km` is observable from the moment of retread close in the audit log; we keep `lifetime_km` rolling. No need for a separate "lifetime cycles" log — `MaintenanceOrder` items + `lifetime_km` + `retread_count` reconstruct history.

## Consequences

- **Good:** Trip cost now reflects which physical tires are wearing on this trip — premium-tire trucks cost more per km, value-tire trucks cost less, and the difference shows up in planning estimates.
- **Good:** Retread economics are honest — fresh investment, fresh life budget, no carry-over distortion.
- **Good:** Tire mileage tracking surfaces "tire X has 92% of expected life consumed" naturally on the tire admin page; replacement decisions get data-driven.
- **Good:** Trailer tires costed identically — no fork in the cost path.
- **Tradeoff:** Hard requirement on `current_cycle_max_mileage`. Operator must set it on every tire (admin can backfill from `max_mileage`); cost computation raises until set. This is intentional — silent zeros hide mis-config.
- **Tradeoff:** The `tire` CPK bucket in [[ADR-016]] is no longer used for trip cost. CostEvents for tire purchases still exist in the ledger but no longer feed CPK. Reporting that referenced `tire_cpk` per vehicle should switch to per-tire amortization aggregates.
- **Tradeoff:** Idempotency relies on a single timestamp flag. Manual reset of that flag (admin action) is the recovery path if tire mileage was accrued against the wrong tires (e.g. a misdated WO close); should be rare.

## Schema deltas

```sql
ALTER TABLE t_tire
    ADD COLUMN current_cycle_cost        DECIMAL(14,4) NOT NULL DEFAULT 0,
    ADD COLUMN current_cycle_max_mileage DECIMAL(12,2) NULL,
    ADD COLUMN current_cycle_km          DECIMAL(12,2) NOT NULL DEFAULT 0,
    ADD COLUMN lifetime_km               DECIMAL(12,2) NOT NULL DEFAULT 0;

UPDATE t_tire
   SET current_cycle_cost        = COALESCE(purchase_price, 0),
       current_cycle_max_mileage = max_mileage;

ALTER TABLE t_ma_order_item
    ADD COLUMN retread_cost        DECIMAL(14,4) NULL,
    ADD COLUMN retread_max_mileage DECIMAL(12,2) NULL;

ALTER TABLE t_work_order
    ADD COLUMN tire_mileage_accrued_at DATETIME NULL;
```

`m_vehicle_type.default_tire_per_km` retained.

## Related

- [[ADR-016 — Cost Per Km Buckets]] — tire bucket superseded for trip cost
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
- [[ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]]
- [[Tire]]
- [[Tire Position]]
- [[Cost Event]]
