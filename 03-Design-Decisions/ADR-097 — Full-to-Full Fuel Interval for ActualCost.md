# ADR-097 — Full-to-Full Fuel Interval for ActualCost

#decision #module/work-order #module/cost-ledger #module/driver-mgmt #status/active

## Status

Accepted. **Amends [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]** — supersedes its §Detection condition and §Fuel computation, and resolves two of its §Out-of-scope items ("validation that bracket FuelLogs are full-tank refills" and "fuel cost allocation when bracket refills span multiple WOs").

**Amended by [[ADR-118 — ActualCost Creation Methods and Re-Derivation]]** — §6's closing sentence *"Manual-variant rows leave all four NULL as today"* is refined now that there are three named creation methods. It remains true for `method = manual_kmpl`. For the new `method = fuel_entries`, `interval_liters` / `interval_amount_thb` **are populated** (they are real measured sums over the operator-entered refills) while `fuel_interval_from_log_id` / `fuel_interval_to_log_id` stay **NULL**, since no [[Fuel Log]] participates. ADR-118 §4 mirrors §3's segment-sum arithmetic and §4's containment guard exactly, so the two derived methods agree on the same physical refills. This ADR's own `fuel_interval` derivation is otherwise unchanged.

ADR-043 is **not voided**. Everything else it decides stands unchanged: the [[Actual Cost]] entity, the `flask scan-actual-costs` cron, the `wo.cost` + per-stop overwrite, active/superseded versioning, the distance-proportional per-stop fuel split, and the manual / recompute endpoints. This ADR changes only **how the fuel interval is chosen and how litres consumed is measured**.

## Context

ADR-043 derives per-trip fuel cost from two [[Fuel Log]]s bracketing the WO: `F1` (most recent refill before driving) and `F2` (earliest refill after work ended). Its formula is:

```
fuel_efficiency_kmpl = (F2.odometer − F1.odometer) / F2.liters
avg_price_per_liter  = F2.amount_thb / F2.liters
```

This is only correct under a **brim-to-brim** assumption — `F1` and `F2` are both full-tank fills with **no refills in between**. ADR-043 acknowledged the hole twice (its "topped-up assumption … operator discipline", and two out-of-scope lines) and shipped it as v1 debt.

Two real failure modes follow:

1. **Mid-trip refills.** A long-haul WO refuels two or three times between `F1` and `F2`. `F2.liters` captures only the *last* top-up — not the fuel burned over `F2.odo − F1.odo`. Litres are under-counted → efficiency over-stated → **fuel cost under-stated**, often badly.
2. **No full-tank anchoring.** `F1`/`F2` are picked purely by time. A partial splash-fill before driving, or a small top-up after, becomes a "boundary" and corrupts the interval. The system has no way to know a refill was partial — there is no field for it.

The **previous system already solved this correctly**. `jos-tms-api/services/fuel_refill_service/fuel_refill_service.py` carried a `full_tank` boolean on every refill and a `_build_full_to_full_intervals` routine that:

- anchored each interval between two **full-tank** refills, and
- summed the litres/cost of **every refill in the segment** (intermediate partials included),
- then only costed a WO whose odometer span fell **entirely inside** the interval.

The v2 rebuild dropped both the `full_tank` flag and the segment-sum, keeping only the two-point time bracket. ADR-097 restores the proven design, adapted to v2's odometer ledger ([[ADR-079 — Odometer Reading Ledger]]) and per-stop cost model ([[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]).

## Decision

### 1. `FuelLog` gains `full_tank` (boolean)

| Field | Type | Notes |
|---|---|---|
| `full_tank` | boolean | NOT NULL, default `true` |

`full_tank = true` means the refill brought the tank to full. Captured at entry (mobile + web). Default `true` is the pragmatic backfill for existing rows: it preserves ADR-043's prior "every refill is topped up" assumption rather than inventing partial-ness retroactively. New entries record the real value.

### 2. Bracket boundaries must be full-tank

`F1` and `F2` are still selected by time, but now **additionally require `full_tank = true`**:

```
F1 = latest active FuelLog with  odometer_km IS NOT NULL  AND full_tank = true
     AND vehicle = tractor  AND refilled_at <= wo.driving_started_at
F2 = earliest active FuelLog with odometer_km IS NOT NULL AND full_tank = true
     AND vehicle = tractor  AND refilled_at >= wo.work_ended_at
```

A WO with no full-tank refill on one side is **skipped this pass** (re-evaluated next pass / next refill), exactly as ADR-043 skips on a missing bracket.

### 3. Litres and cost are summed across the whole interval

The consumption interval is `(F1, F2]` — every active FuelLog after `F1` up to and including `F2`. Intermediate refills need **not** be full-tank and need **not** carry an odometer; they only contribute litres and baht:

```
segment        = active FuelLogs, vehicle = tractor,
                 F1.refilled_at < refilled_at <= F2.refilled_at      -- includes F2
interval_liters = Σ segment.liters
interval_amount = Σ segment.amount_thb

fuel_efficiency_kmpl = (F2.odometer_km − F1.odometer_km) / interval_liters
avg_price_per_liter  = interval_amount / interval_liters
```

This is the brim-to-brim identity: between two full tanks, total fuel added equals total fuel burned over the odometer span, regardless of whether the intermediate fills were full or partial. When the segment is exactly `[F2]` (no mid-trip refills) the formula collapses to ADR-043's — so single-refill trips are unchanged.

> **The distance in the rate is the interval span `F2.odo − F1.odo`, NOT the WO's own `odo_end − odo_start`.** This is the load-bearing detail. The litres are accumulated over the whole `F1 → F2` span, so the distance must be measured over that *same* span for the ratio to be a true km/L. If `F2` is days away and the truck keeps driving on partial refills, litres grow — but so does `F2.odo − F1.odo`, and efficiency stays stable. Using the WO's own (fixed) distance as the numerator while litres accumulate would make efficiency collapse and the fuel cost explode — the classic error this rule exists to prevent. The WO's own distance is used **only** in §4's allocation step, never in the rate. The rate depends solely on FuelLog odometers + litres; it does not read the WO's odometer at all.

### 4. Per-WO cost and the odometer containment guard

```
estimated_liters = wo.total_distance_actual_km / fuel_efficiency_kmpl
fuel_cost        = estimated_liters × avg_price_per_liter
```

`estimated_liters` scales with the WO's **own** distance, so an interval that brackets several WOs still costs each one correctly — the interval distance lives only in the rate (§3), the WO distance only here.

Because `F1` is selected before `driving_started_at` and `F2` after `work_ended_at`, the WO's odometer span sits inside `[F1.odo, F2.odo]` by construction. We still assert it as a **data-integrity sanity check**, catching inconsistent odometer capture (a WO reading that contradicts the fuel-log readings):

```
sanity-check  wo.odometer_start >= F1.odometer_km
        AND   wo.odometer_end   <= F2.odometer_km
```

If it fails, skip with reason *"WO odometer inconsistent with fuel interval"* (bad data, not a real bracket). If `wo.odometer_start`/`odometer_end` are NULL (legacy WO, missing capture), the check is skipped and a warning is recorded on the snapshot note — availability does not regress versus ADR-043.

### 5. Every Work Order is its own world

There is **no global interval partition and no straddler special-case**. Each WO independently finds its own bracket and rate:

- `F1` = latest full-tank refill before it starts, `F2` = earliest full-tank refill after it ends, litres summed over `(F1, F2]` (§3).
- A full-tank refill done **mid-WO** is simply a `+X L` intermediate point inside *that* WO's interval — it raises `interval_liters` and contributes its odometer span to the rate, nothing more. The **same** full-tank refill is independently the start anchor `F1` for the **next** WO. One physical event, read two ways by two WOs; neither needs to know about the other.
- A full-to-full interval that happens to cover several WOs gives each of them the same rate (they each select the same `F1`/`F2`), and each is costed by its **own** `wo.total_distance_actual_km`. No litres are divided between WOs — efficiency is a *rate* (km/L) every covered WO reuses; only the per-WO distance differs.

The cost of this independence is that two WOs can derive rates from overlapping litre pools (when one WO's interior full is another's boundary), so `Σ WO.fuel_cost` across a span need not exactly equal the litres paid. This is accepted by design — the per-WO number is a faithful brim-to-brim rate applied to that WO's real distance, which is what the P&L view needs; exact fleet-level litre conservation is not a goal of ActualCost.

### 6. ActualCost snapshots the interval

Two nullable columns are added so the derivation is immutable even if a FuelLog is later edited:

| Field | Type | Notes |
|---|---|---|
| `interval_liters` | decimal? | `Σ segment.liters` at generation time |
| `interval_amount_thb` | decimal? | `Σ segment.amount_thb` at generation time |

`fuel_interval_from_log_id` / `fuel_interval_to_log_id` continue to mark `F1` / `F2`. The audit answer becomes "this fuel cost came from the full-to-full interval F1→F2 totalling `interval_liters` L for `interval_amount_thb` ฿". Manual-variant rows leave all four NULL as today.

### 7. Unchanged from ADR-043

Other components (`fixed_cost_share`, `tire_cost`, `maintenance_cost`, `driver_cost`, `events_cost`), the `total`, the `wo.cost` + per-stop overwrite with distance-proportional fuel share, versioning, the manual and recompute endpoints, and sub-contract exclusion are all exactly as ADR-043 specifies.

## Flow

### Cron generation (per WO)

```mermaid
flowchart TD
    A[Eligible WO<br/>COMPLETED / CLOSED_PARTIAL<br/>in-house tractor<br/>no active ActualCost] --> B{full-tank F1 before<br/>driving_started_at?}
    B -- no --> S1[skip: no full-tank refill before trip]
    B -- yes --> C{full-tank F2 after<br/>work_ended_at?}
    C -- no --> S2[skip: no full-tank refill after trip]
    C -- yes --> D[segment = active logs in F1, F2<br/>interval_liters = Σ liters<br/>interval_amount = Σ amount]
    D --> E{interval_liters > 0<br/>and odo_diff > 0?}
    E -- no --> S3[skip: invalid fuel interval]
    E -- yes --> F{wo odometer present?}
    F -- yes --> G{odo_start >= F1.odo<br/>and odo_end <= F2.odo?}
    G -- no --> S4[skip: WO odometer inconsistent with interval]
    G -- yes --> H
    F -- no --> H[note: time-bracket only,<br/>containment unverified]
    H --> I[efficiency = odo_diff / interval_liters<br/>price = interval_amount / interval_liters<br/>est_liters = wo.distance / efficiency<br/>fuel_cost = est_liters × price]
    I --> J[recompute fixed / tire / maint / driver / events]
    J --> K[supersede prior active row<br/>insert new ActualCost<br/>snapshot interval_liters / amount]
    K --> L[overwrite wo.cost + per-stop costs<br/>fuel split ∝ stop distance]
```

### Why the segment-sum is correct (brim-to-brim)

```mermaid
flowchart LR
    F1["F1 ⛽ FULL<br/>odo 10,000"] -->|drive| P1["partial ⛽<br/>+40 L"]
    P1 -->|drive| P2["partial ⛽<br/>+35 L"]
    P2 -->|drive| F2["F2 ⛽ FULL<br/>odo 10,600<br/>+45 L"]
    F2 -.->|"km = 600<br/>litres = 40+35+45 = 120<br/>efficiency = 5.0 km/L"| R[interval result]

    style F1 fill:#cfc
    style F2 fill:#cfc
    style P1 fill:#ffd
    style P2 fill:#ffd
```

ADR-043 would have used only `F2.liters = 45` → efficiency `13.3 km/L` → fuel cost understated ~2.7×. ADR-097 sums `120 L` → correct `5.0 km/L`.

## Consequences

- **Good:** Fuel cost is correct for multi-refill trips — the dominant real case for long-haul, which is exactly where fuel is the largest cost line.
- **Good:** Full-tank anchoring removes the silent corruption from partial splash-fills at the boundaries.
- **Good:** Restores a field-proven algorithm from the legacy system rather than inventing one; the v2 version is the same logic adapted to the odometer ledger and per-stop model.
- **Good:** Odometer containment closes the multi-WO interval gap ADR-043 left open.
- **Good:** Multi-WO handling needs no special code — each WO independently brackets itself; a mid-WO full tank is just an intermediate litre point for that WO and the start anchor for the next. WOs sharing an interval reuse the same km/L rate, each billed by its own distance.
- **Tradeoff:** Per-WO independence means `Σ WO.fuel_cost` across overlapping intervals need not equal litres paid. Accepted — ActualCost targets a faithful per-WO P&L number, not fleet-level litre conservation.
- **Good:** Single-refill trips are numerically unchanged — no surprise re-pricing of existing clean data.
- **Tradeoff:** New `full_tank` capture is operator input. Default `true` keeps the system working if drivers ignore it, but a lazily-defaulted partial fill still corrupts an interval — same discipline dependency as before, now at least *modellable* and fixable per-row.
- **Tradeoff:** One schema migration (`FuelLog.full_tank` + two nullable ActualCost columns) and a mobile/web capture field.
- **Tradeoff:** Existing ActualCost rows computed under ADR-043 are **not** auto-recomputed. They stay valid as historical snapshots; operators may `recompute` any WO to pull it onto the new method. A bulk re-scan is an operational choice, not part of this ADR.

## Related

- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — amended by this ADR (§Detection condition, §Fuel computation)
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — per-stop fuel split unchanged
- [[ADR-079 — Odometer Reading Ledger]] — source of `WorkOrder.odometer_start` / `odometer_end` used by the containment guard
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract still excluded
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] — planning-side fuel price (untouched; ActualCost uses paid price from the interval)
- [[Actual Cost]] · [[Fuel Log]] · [[Work Order]] · [[Work Order Stop]]
- [[Integration — Fuel Log × Cost Ledger]]
- Legacy reference: `jos-tms-api/services/fuel_refill_service/fuel_refill_service.py` (`_build_full_to_full_intervals`)
```
