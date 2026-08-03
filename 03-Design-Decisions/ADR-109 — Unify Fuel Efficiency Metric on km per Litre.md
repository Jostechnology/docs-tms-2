# ADR-109 — Unify Fuel Efficiency Metric on km per Litre

#decision #module/work-order #module/cost-ledger #module/driver-mgmt #status/active

## Status

Accepted. **Amends [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]** (§Decision — the planning consumption rate changes unit and direction) and touches [[ADR-064 — Mass-Aware Per-Leg Fuel CPK]] (calibration wording only). Leaves [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] and [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] materially unchanged — they were already km/L.

## Context

The system today carries the fuel-efficiency metric in **two opposite units on two different code paths**:

1. **Planning / CPK path — litres per km (`lpk`).** Stored config on [[Vehicle]] (`fuel_lpk`) and [[Vehicle Type]] (`default_fuel_lpk`), introduced by [[ADR-044]]. Consumed multiplicatively: `litres = resolved_lpk × distance`.
2. **Actual / reporting path — km per litre (`kmpl`).** `ActualCost.fuel_efficiency_kmpl` ([[ADR-043]]/[[ADR-097]]), the `calibrate_fuel_efficiency` endpoint inputs ([[ADR-064]]), and the [[Report — Vehicle Fuel Consumption]] KPI (`km_per_liter`). Consumed by division: `litres = distance / kmpl`.

This split is a standing bug magnet:

- The number operators actually *read and judge* — the fuel-consumption report, the calibration screen — is already km/L ("higher is better"). The L/km `lpk` is an internal cost coefficient nobody reasons about directly.
- The calibrate endpoint accepts **km/L** (`empty_fuel_efficiency_kmpl`, `loaded_fuel_efficiency_kmpl`) but the value it ultimately feeds sits beside a **L/km** stored rate. Two units, one mental model, no compiler check.
- There is **no test asserting a `fuel_lpk` magnitude** — a direction mistake in the cost engine fails silently, not loudly.

Thailand fleet operators quote fuel economy in km/L colloquially ("this truck does 3.5"). The L/km representation exists only because [[ADR-044]] picked it as the natural inverse of baht/km when it split price from consumption. There is no domain reason to keep two directions.

## Decision

**Unify the fuel-efficiency metric on km per litre (km/L) everywhere.** The stored planning coefficient flips unit and direction to match the already-km/L actual/report path.

### Field rename + unit inversion

| Table | Old (L/km) | New (km/L) |
|---|---|---|
| `m_vehicle` | `fuel_lpk` | `fuel_kmpl` |
| `m_vehicle_type` | `default_fuel_lpk` | `default_fuel_kmpl` |

Numeric precision `Numeric(10,4)` is retained — it holds both `0.3000` and `3.3333` comfortably. NULL semantics are unchanged: `Vehicle.fuel_kmpl` NULL inherits from `VehicleType.default_fuel_kmpl`; a type default of NULL (trailers — no engine) stays NULL and resolves to "no fuel configured".

The resolution chain is unchanged in shape, only in unit:

```
resolved_kmpl      = vehicle.fuel_kmpl       ?? vehicle_type.default_fuel_kmpl
resolved_fuel_type = vehicle.fuel_type_id    ?? vehicle_type.default_fuel_type_id
price_per_litre    = FuelPriceLog.get_price_at(resolved_fuel_type, wo.date)
litres             = wo.distance / resolved_kmpl          -- was wo.distance × resolved_lpk
fuel_cost          = litres × price_per_litre
```

**Every `× lpk` multiplication in the cost engine becomes `÷ kmpl` division.** This is the load-bearing consequence — it must land in the same commit as the rename, or planned fuel cost inverts silently.

### Mass-aware per-leg multiplier is UNCHANGED

[[ADR-064]]'s per-leg multiplier `1 / (1 − mass_efficiency_coef × gross_mass_on_leg)` is applied to the **output litres**, not to the base rate, and `mass_efficiency_coef` is already calibrated from a km/L pair and is dimensionless. It therefore keeps the exact same form and value:

```
litres_on_leg = (leg_distance / resolved_kmpl) × multiplier_for_leg
```

Heavier load ⇒ `multiplier > 1` ⇒ more litres — correct in both unit systems. `mass_efficiency_coef`, `curb_weight_kg`, and the `calibrate_fuel_efficiency` endpoint are **not** touched. Only [[ADR-064]]'s prose that describes the base rate as `resolved_lpk × price_per_litre` is reworded to `price_per_litre / resolved_kmpl`.

### What is already km/L and is left alone

- `ActualCost.fuel_efficiency_kmpl` — computed `odometer_diff / interval_liters` per [[ADR-097]]. Historically correct in km/L; **not** re-derived, **not** backfilled. After this ADR its name finally matches the config field's direction.
- `Report — Vehicle Fuel Consumption` (`km_per_liter`, worst-first ascending sort, `delta < −5%` = degrading) — already km/L; sort/highlight semantics stay correct.
- `Carbon Footprint` report — sums raw litres; unit-direction-agnostic.
- Raw `FuelLog.liters`, `odometer_km`, `FuelPriceLog.price_per_litre` — volumes/prices, not rates.

### Observed efficiency analytics

`cost_ledger_service.get_observed_lpk_for_vehicle` (compute-on-read, nothing stored) inverts its formula `total_liters / total_km` → `total_km / total_liters` and is renamed `get_observed_kmpl_for_vehicle`. The endpoint `GET /api/vehicles/<id>/observed_lpk` becomes `/observed_kmpl`. No data migration — it is derived live.

## Consequences

### Positive

- One unit across the whole domain. The stored config, the ActualCost snapshot, the calibration input, and the operator-facing report all read km/L. No mental inversion.
- The calibrate endpoint's km/L inputs now write a km/L field directly — the unit mismatch flagged in Context disappears.
- Naming stops lying: `fuel_kmpl` beside `fuel_efficiency_kmpl` beside `km_per_liter`.

### Negative

- A backfill that inverts every non-null stored rate — see below. Get it wrong and every WO fuel cost is off by the square of the intended factor.
- Weak existing test coverage on the config rate (none). This ADR mandates new tests (below) as part of the change, not after.
- Every downstream `× lpk` site must flip in lockstep. Enumerated in the implementation checklist so none is missed.

### Backfill

Two columns hold live L/km magnitudes and **must be inverted** (`new = 1 / old`) for every non-null row, in the same migration that renames them:

- `m_vehicle.fuel_lpk` → `m_vehicle.fuel_kmpl = 1 / fuel_lpk`
- `m_vehicle_type.default_fuel_lpk` → `m_vehicle_type.default_fuel_kmpl = 1 / default_fuel_lpk`

Rules:

- **NULL stays NULL** — do not `1 / NULL` (trailers and unconfigured classes rely on NULL to mean "no fuel").
- Guard division by zero defensively even though a `0` L/km rate is already nonsensical.
- The migration chains off the current single head `a109fuelgroupscope`. `downgrade()` reverses the rename and re-inverts (`fuel_lpk = 1 / fuel_kmpl`).
- **Do NOT touch** `ActualCost.fuel_efficiency_kmpl`, `mass_efficiency_coef`, `interval_liters`, `price_per_litre`, or any FuelLog volume — they are already correct.

### Implementation surface (BE)

Rename + unit flip lands across: model columns (`con_sqlalchemy.py`), Marshmallow schemas (`ma_sqlalchemy.py`), the cost engine multiply→divide sites (`trip_cost_service`, `wo_cost_service._resolve_fuel_cpk` + litres accumulation, `cost_pipeline` / `cost_assertions.expected_fuel_cost`, `rate_card_service` linear term), the observed-analytics inversion (`cost_ledger_service`), cost-cache keys + bust (`cost_cache`), import adapters (spec key, Thai label `ลิตร/กม.` → `กม./ลิตร`, re-authored example rows), and seed data (all `0.30–0.45` L/km → their km/L inverses). New tests must assert a known `fuel_kmpl` value produces the expected litres/cost in both the assigned-vehicle and typed-tractor-slot ([[ADR-090]]) paths, so a future multiply/divide slip fails loudly.

## Alternatives Rejected

- **Leave `lpk` as L/km; only rename for clarity.** Keeps two directions in the domain — the exact bug magnet this ADR exists to remove.
- **Invert only the report/actual side to L/km.** Backwards: the actual/report side is what operators read, and km/L is the colloquial unit. Would also require re-deriving historically-correct ActualCost snapshots.
- **Add a computed km/L view column, keep L/km stored.** Two representations of the same fact, guaranteed to drift. The whole point is one unit.
- **Do nothing.** The unit mismatch at the calibrate endpoint and the silent-failure risk in the cost engine remain.

## Related

- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] — introduced `default_fuel_lpk` / `fuel_lpk`; this ADR flips their unit and direction
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — already km/L; unchanged
- [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] — already km/L; unchanged
- [[ADR-064 — Mass-Aware Per-Leg Fuel CPK]] — multiplier unchanged; only base-rate prose reworded
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] — typed-slot estimation prices off `default_fuel_kmpl` alone; a required test path
- [[Vehicle]] — `fuel_lpk` → `fuel_kmpl`
- [[Vehicle Type]] — `default_fuel_lpk` → `default_fuel_kmpl`
- [[Actual Cost]] — `fuel_efficiency_kmpl` untouched
- [[Report — Vehicle Fuel Consumption]] — already km/L; sort/highlight semantics preserved
- [[Cost Per Km]] — fuel term derivation flips multiply → divide
