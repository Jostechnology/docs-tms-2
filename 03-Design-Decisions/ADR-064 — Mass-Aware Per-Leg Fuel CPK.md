# ADR-064 — Mass-Aware Per-Leg Fuel CPK

#decision #module/cost-ledger #module/vehicle-maintenance #module/work-order #status/active

## Status

Accepted. **Extends** the per-WorkOrderStop `variable_cost` formula in [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] for the `fuel` bucket only. Other buckets (`maintenance`, `tire`) and the WO-level cost composition are unaffected. Builds on [[ADR-016 — Cost Per Km Buckets]] (which keeps `fuel_cpk` as the per-km base rate) and [[ADR-044 — Fuel Rate Resolution]] (which resolves that base rate — read as `price / kmpl` after [[ADR-109 — Unify Fuel Efficiency Metric on km per Litre]] inverts the consumption unit). The per-leg mass multiplier here is **unchanged** by ADR-109: it multiplies output litres and `mass_efficiency_coef` is already calibrated from a km/L pair, so its form and value are unit-invariant — only the base litres term flips from `lpk × distance` to `distance / kmpl`.

## Context

Trip cost previously treated `fuel_cpk` as flat per km regardless of what the truck was carrying. Real-world fuel consumption depends on gross mass — the same 20 km leg burns more fuel when the truck is loaded than when it's running empty. For a route like `A → B → C` where both legs are 20 km, cost-back-to-OrderLocation under [[ADR-023]] assigns identical fuel cost to B and C even when B is a drop and C is a pickup, so the second leg is half-empty and the first is fully loaded. That misallocates cost between OrderLines whose stops live on the same Work Order.

The operator's mental model has always been "loaded trips cost more." The schema lacked anywhere to record by how much, so the cost flow couldn't reflect it.

A one-time **calibration** captures the relationship for each vehicle: drive empty, record km/L; drive with a known load, record km/L again. The fractional drop in efficiency divided by the gross mass at the loaded test gives a per-kg coefficient that's stable for that vehicle (engine, drivetrain, body shape). After calibration, the per-leg gross mass is known from the Work Order's pickup/drop sequence, so the multiplier is computable.

## Decision

**Per-leg fuel cost scales by the gross mass on that leg, using a per-vehicle calibration coefficient. Other variable cost buckets stay flat per km.**

### Calibration

Two new columns on `Vehicle`:

| Column | Type | Description |
|---|---|---|
| `curb_weight_kg` | `Numeric(12, 3)` | Vehicle's own dry weight, no cargo. Stored once per vehicle. |
| `mass_efficiency_coef` | `Numeric(16, 12)` | Per-kg fractional fuel-efficiency drop. Calibrated from one (empty km/L, loaded km/L, test load) trio. |

Calibration formula:

```
mass_efficiency_coef = (1 − loaded_km_per_l ÷ empty_km_per_l)
                     ÷ (curb_weight_kg + test_load_kg)
```

Units: `1/kg`. Typical magnitude for a small truck: `≈ 1e-5 to 1e-4`.

Endpoint `POST /api/vehicles/<id>/calibrate_fuel_efficiency` accepts the four inputs and persists `curb_weight_kg` + `mass_efficiency_coef`. The calibration inputs themselves (loaded km/L, test load) are **not** persisted — recalibration re-enters them.

### Per-leg multiplier

Walking a Work Order's stops in `sequence` order, cargo on board is tracked:

```
cargo_on_board[i] = Σ pickup.weight_kg WHERE stop_index < i
                  − Σ drop.weight_kg   WHERE stop_index < i
                  (floor at 0)
```

The leg ending at stop `i` carries `cargo_on_board[i]`. Gross mass on that leg:

```
gross_mass_on_leg_i = Σ curb_weight_kg (tractor + trailers) + cargo_on_board[i]
```

Multiplier:

```
multiplier_i = 1 ÷ (1 − tractor.mass_efficiency_coef × gross_mass_on_leg_i)
```

The coefficient lives on the tractor (the fuel-burning unit). Trailers contribute their `curb_weight_kg` to gross mass but no coefficient.

### Variable-cost split — fuel bucket only

The bucket split from [[ADR-023]] becomes:

```
wos.variable_cost.fuel        = fuel_cpk × wos.distance_actual_km × multiplier_i
wos.variable_cost.maintenance = maintenance_cpk × wos.distance_actual_km
wos.variable_cost.tire        = (per ADR-058)
wos.variable_cost.total       = fuel + maintenance + tire
```

`fuel_cpk` is still the base rate from [[ADR-044]] (`resolved_lpk × price_per_litre`), unchanged. `multiplier_i` is computed at cost-time from the WO's stops + the tractor's calibration.

The WO-level fuel total becomes `Σ_i (fuel_cpk × stop_i.distance × multiplier_i)` rather than `fuel_cpk × WO.distance`. Per-stop sums still aggregate exactly to the WO total because both use the same per-stop multipliers and the same per-stop distances. Per-OrderLine and per-Order cost roll-ups from [[ADR-023]] are unchanged in structure — only the per-WoS fuel inputs they aggregate are different.

### Fallback when calibration is missing

The multiplier is `1.0` (i.e. fall back to flat per-km behaviour) when any of:

- tractor has no `mass_efficiency_coef`,
- no in-house asset has a `curb_weight_kg`,
- the WO has no stops,
- `1 − coef × gross_mass` would be `≤ 0` (defensive: calibration data implausibly large, or freak overload — emits `1.0` rather than ∞ or negative).

In the missing-calibration case the new code reproduces the old behaviour exactly. This means the rollout is non-breaking: vehicles without calibration continue to cost out exactly as before.

## Consequences

- **Good:** Per-OrderLocation fuel cost reflects what the truck was actually carrying on that leg. Customer A's drop and Customer B's pickup on the same WO can now have justifiably different costs even at equal leg distances.
- **Good:** Foundation for future per-stop refinement of other buckets (e.g. maintenance proportional to gross mass — easy extension once the cargo-tracking helper exists).
- **Good:** Calibration is a one-time operator task per vehicle. After that the multiplier is derivable from data already on the WO.
- **Good:** Pre-calibration vehicles silently fall back to flat per-km — no flag-day required.
- **Tradeoff:** Calibration accuracy depends on operator discipline (same fuel grade, similar traffic, full-tank top-ups for both runs). Bad inputs produce a bad coefficient. Mitigation: re-run anytime; the endpoint overwrites.
- **Tradeoff:** Linear model. Real km/L vs. mass is roughly linear in the operating range of a vehicle's payload, but extrapolating beyond `1 / coef` kg of gross mass would produce a multiplier ≥ ∞. Defensive fallback (multiplier `1.0`) handles this without crashing cost computation.
- **Tradeoff:** Trailer calibration is not modeled — trailer adds curb weight but not a coefficient. Treating an empty-trailer leg vs. a loaded-trailer leg differently (the user-flagged future case) would require either (a) a trailer-level coefficient combined with the tractor's via some rule, or (b) modeling trailer mass changes through the same pickup/drop sequence. Deferred.
- **Tradeoff:** OrderLocations without `weight_kg` contribute zero to cargo accumulation — silently. Operators who don't populate `weight_kg` get the flat-fallback behaviour even after calibration. This is intentional: missing data shouldn't produce confidently wrong numbers.
- **Migration:** New columns are nullable. No backfill. Calibrate as needed.

## Related

- [[Vehicle]]
- [[Work Order Stop]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-044 — Fuel Rate Resolution]]
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[Model — Cost System]]
