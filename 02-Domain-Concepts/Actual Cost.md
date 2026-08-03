# Actual Cost

#concept #module/work-order #module/cost-ledger #status/active

> Per-WO snapshot of cost using a real fuel figure instead of [[Cost Per Km]]. Created by daily cron when bracket fuel data exists, by an operator via one of three post-close creation methods, or typed up front at WO creation on dedicated trips ([[ADR-120 — Create-Time Manual ActualCost for Dedicated Trips]]). Overwrites `wo.cost` when persisted.

## Definition

An Actual Cost row is a snapshot of one [[Work Order]]'s cost computed at one moment, with fuel cost derived from real refill data and the other components recomputed from current Cost Ledger primitives. Per [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]], when an ActualCost is persisted, `wo.cost` is overwritten with the new total.

Rows are versioned: each generation produces a new row and supersedes the prior. The current truth for a WO is its single `active` ActualCost row (if any).

## Creation Methods (ADR-118, amended by ADR-120)

The `method` column names **how the figures were obtained**. Non-fuel components are recomputed identically for the three derivation methods; `manual_components` is the exception where every component is operator-typed.

| `method` | Figures from | Trigger |
|---|---|---|
| `fuel_interval` | Full-to-full [[Fuel Log]] bracket `F1 → F2`, litres summed over `(F1, F2]` per [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] | cron or user recompute |
| `manual_kmpl` | Operator types `fuel_efficiency_kmpl` + `avg_price_per_liter` | user only |
| `fuel_entries` | Operator enters the refill transactions ([[Actual Cost Fuel Entry]]); the system derives the rate | user only |
| `manual_components` | Operator types **all six components** as flat THB at WO creation (dedicated instant-WO flow, [[ADR-120 — Create-Time Manual ActualCost for Dedicated Trips]]); no fuel derivation — kmpl/price/litres NULL | user only, at WO creation |

`method` (how it was computed) and `generated_by` (who/what triggered it) are separate and both kept. `generated_by = cron` only ever pairs with `fuel_interval`; `override:<username>` is a human-triggered recompute (`fuel_interval`); `manual:<username>` covers the operator-payload methods.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `actual_cost_id` | int | PK |
| `work_order_id` | int | FK → [[Work Order]] |
| `generated_at` | datetime | When this snapshot was computed |
| `generated_by` | string | **Who/what triggered it** — `cron` \| `manual:<username>` \| `override:<username>` |
| `method` | enum | **How fuel was computed** — `fuel_interval` \| `manual_kmpl` \| `fuel_entries`. NOT NULL, per [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] |
| `fuel_efficiency_kmpl` | decimal | km per litre — derived from the interval, or operator input on `manual_kmpl` |
| `avg_price_per_liter` | decimal | THB per litre — derived from the interval, or operator input on `manual_kmpl` |
| `estimated_liters` | decimal | `wo.distance / fuel_efficiency_kmpl` |
| `fuel_cost` | decimal | `estimated_liters × avg_price_per_liter` |
| `interval_liters` | decimal? | Σ litres the rate was derived from — `(F1, F2]` on `fuel_interval`, `(first, last]` entries on `fuel_entries`. **NULL on `manual_kmpl`** |
| `interval_amount_thb` | decimal? | Σ baht over the same segment. **NULL on `manual_kmpl`** |
| `fuel_interval_from_log_id` | int? | FuelLog F1 — opens the interval (full-tank refill before driving). **NULL unless `fuel_interval`** |
| `fuel_interval_to_log_id` | int? | FuelLog F2 — closes the interval (full-tank refill after work ended). **NULL unless `fuel_interval`** |
| `fuel_entries` | children | [[Actual Cost Fuel Entry]] rows — ≥ 2 when `method = fuel_entries`, none otherwise. `ondelete = CASCADE` |
| `fixed_cost_share` | decimal | Same formula as ADR-023 fixed share |
| `tire_cost` | decimal | `cpk_tire × wo.distance` |
| `maintenance_cost` | decimal | `cpk_maintenance × wo.distance` |
| `driver_cost` | decimal | Sum across [[Work Order Driver]]s, same as ADR-023 |
| `events_cost` | decimal | `Σ CostEvent.amount WHERE work_order_id = wo.id` |
| `total` | decimal | Sum of all components above |
| `status` | enum | `active` \| `superseded` |
| `superseded_by_id` | int? | FK to the ActualCost row that replaced this one |
| `notes` | string? | Operator note (used on manual variant) |

## Constraints

- One **active** row per `work_order_id` at any time. Generation closes the prior active (`status = superseded`, `superseded_by_id = new.id`). This invariant is reaffirmed by [[ADR-118 — ActualCost Creation Methods and Re-Derivation]].
- `fuel_interval_from_log_id` and `fuel_interval_to_log_id` required when `method = fuel_interval`; NULL for the other methods.
- `fuel_efficiency_kmpl` and `avg_price_per_liter` are operator-supplied (required inputs) when `method = manual_kmpl`; derived on the interval methods; **NULL when `method = manual_components`** (no fuel derivation at all — [[ADR-120 — Create-Time Manual ActualCost for Dedicated Trips]]).
- ≥ 2 [[Actual Cost Fuel Entry]] children required when `method = fuel_entries`; none permitted otherwise.
- `fuel_efficiency_kmpl > 0`, `avg_price_per_liter > 0`, `estimated_liters >= 0` — on the three derivation methods; all three NULL on `manual_components`.
- WO status must be COMPLETED/CLOSED_PARTIAL for the three ADR-118 methods; the ADR-120 create-time path is the sole exception (PLANNED WO, creation-transaction only).
- WO's tractor [[Vehicle]] must be in-house (`ownership ∈ {owned, leased}`); sub-contract excluded per [[ADR-029]]. On the ADR-120 path this additionally requires a **bound** vehicle — a typed slot cannot prove ownership.

## Cron Eligibility (per ADR-043, amended by ADR-097)

```
Eligible WO when:
  wo.status IN (COMPLETED, CLOSED_PARTIAL)
  AND tractor vehicle is in-house
  AND no active ActualCost exists for this WO
  AND ∃ full-tank FuelLog F1 with odometer_km, vehicle = tractor, refilled_at ≤ wo.driving_started_at
  AND ∃ full-tank FuelLog F2 with odometer_km, vehicle = tractor, refilled_at ≥ wo.work_ended_at
```

The cron picks the **most recent full-tank** F1 before driving and the **earliest full-tank** F2 after work ended, then sums every refill in `(F1, F2]` (§Fuel computation). Per [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] the rate uses the interval span `F2.odo − F1.odo`, not the WO's own distance. A WO whose odometer span is inconsistent with `[F1.odo, F2.odo]` is skipped as bad data.

## Generation Path (`fuel_interval`)

1. Detect eligibility (above)
2. Compute `fuel_efficiency_kmpl`, `avg_price_per_liter`, `estimated_liters`, `fuel_cost`
3. Recompute `fixed_cost_share`, `tire_cost`, `maintenance_cost`, `driver_cost`, `events_cost` from current ledger state
4. Sum to `total`
5. If a prior active row exists for this WO → mark it `superseded`
6. Insert new row, `status = active`
7. Update `wo.cost = total`
8. Recompute and persist per-stop costs (fuel_share is distance-proportional; fixed/driver/events stay even per [[ADR-023]])

## Generation Path (`fuel_entries`) — ADR-118

The operator submits the refills that actually happened; the system does the brim-to-brim arithmetic. Steps 3–8 above are **identical** — only step 2's fuel derivation differs.

1. Validate the submitted [[Actual Cost Fuel Entry]] set (≥ 2 entries; first and last full-tank with odometer; strictly increasing time and odometer; positive litres; WO odometer containment — warn-only when the WO odometers are NULL). Failures **reject** the request; they never silently skip, because a human is waiting.
2. Derive, mirroring [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] §3 over the `(first, last]` segment:
   ```
   interval_liters      = Σ liters      over entries after the first
   interval_amount_thb  = Σ amount_thb  over the same
   fuel_efficiency_kmpl = (last.odometer_km − first.odometer_km) / interval_liters
   avg_price_per_liter  = interval_amount_thb / interval_liters
   estimated_liters     = wo.total_distance_actual_km / fuel_efficiency_kmpl
   fuel_cost            = estimated_liters × avg_price_per_liter
   ```
   The rate's distance is the **entry-interval odometer span**, never the WO's own distance.
3.–8. As above. `method = fuel_entries`, entries persisted as children, log-id columns NULL.

The entries are **not** [[Fuel Log]]s: no [[Cost Event]], no [[Cost Per Km]] contribution, no appearance in fuel reports.

## wo.cost Overwrite

```
wo.cost ← ActualCost.total
for each WoS in wo.stops:
    wos.cost ← (cpk_tire + cpk_maint) × wos.distance
              + (ActualCost.fuel_cost × (wos.distance / wo.distance))   ← fuel proportional
              + ActualCost.fixed_cost_share / N
              + ActualCost.driver_cost      / N
              + ActualCost.events_cost      / N
```

This deviates from the pure-CPK breakdown in [[ADR-023]] by replacing the fuel bucket portion with the proportional share of the actual fuel cost. Tire and maintenance buckets remain CPK-derived per stop.

## Manual Override

When bracket FuelLogs do not exist (cash refills, missing receipts, pre-system trip), operator can call:

```
POST /api/work_orders/<id>/actual_costs/manual
{
  "fuel_efficiency_kmpl": 3.5,
  "avg_price_per_liter": 32.00,
  "notes": "estimated from driver report — receipt lost"
}
```

Same generation path, but `method = manual_kmpl`, `interval_liters` / `interval_amount_thb` / both log-id columns stay NULL, `generated_by = 'manual:<username>'`. Audit trail captures the operator who entered the figures. **Replaces the active row by default.**

## Fuel Entries (ADR-118)

When the refills happened but never reached the fuel ledger (cash card, late receipt, subcontracted driver), the operator enters the transactions themselves and the system derives the rate:

```
POST /api/work_orders/<id>/actual_costs/fuel_entries
{
  "entries": [
    {"refilled_at": "2026-07-01T06:00:00", "odometer_km": 210000, "liters": 150, "amount_thb": 4800, "full_tank": true},
    {"refilled_at": "2026-07-01T15:30:00", "odometer_km": 210320, "liters": 40,  "amount_thb": 1300, "full_tank": false},
    {"refilled_at": "2026-07-02T18:45:00", "odometer_km": 210720, "liters": 45,  "amount_thb": 1485, "full_tank": true}
  ],
  "notes": "รวบรวมจากใบเสร็จของคนขับ"
}
```

`method = fuel_entries`, `generated_by = 'manual:<username>'`, `interval_liters` / `interval_amount_thb` populated, both log-id columns NULL. **Replaces the active row by default.** See [[Actual Cost Fuel Entry]].

## Eligible-WO picker

```
GET /api/work_orders/eligible_for_actual_cost?page&per_page&search&vehicle_id&date_from&date_to
```

Paginated list of closed WOs (COMPLETED / CLOSED_PARTIAL, in-house tractor) that have **no active ActualCost yet** — the entry point for creating one from scratch by any method. It deliberately does **not** require bracket fuel data: those WOs are exactly the ones needing `manual_kmpl` or `fuel_entries`.

## Recompute and Re-Derivation (ADR-118)

To force regeneration with current ledger state (after corrected FuelLog odometer, late CostEvent, etc.):

```
POST /api/work_orders/<id>/actual_costs/recompute        { "replace": true }   ← optional
```

Re-runs the eligibility check and generates a new row. If conditions are no longer met (e.g. F2 was deleted), returns `409 Conflict` and the prior active row stays in place — `wo.cost` does not regress.

**Who may replace an existing active row:**

| Path | On an existing ACTIVE row |
|---|---|
| `flask scan-actual-costs` (cron) | **blocked** (`COST_RECOMPUTE_ALREADY_EXISTS`) — idempotent, never overwrites operator input |
| `recompute` without `replace` | blocked, `409` |
| `recompute` with `replace: true` | **replaces** |
| `manual` · `fuel_entries` | **replaces by default** — submitting an operator payload is already the explicit act |

`replace: true` waives **only** the already-exists guard; every per-method legitimacy check still runs, and a failed request supersedes nothing.

**Switching methods is expected** — `manual_kmpl` today, `fuel_interval` next week once the fuel logs land. Each switch is a new row; `superseded_by_id` chains the full history, and every superseded row keeps its own `method`, `generated_by`, `generated_at` and children.

## Related

- [[Work Order]]
- [[Work Order Stop]]
- [[Fuel Log]] — source of bracket interval data for `fuel_interval`
- [[Actual Cost Fuel Entry]] — operator-entered refills behind `fuel_entries`; **not** a Fuel Log
- [[Cost Per Km]] — supplies tire/maintenance cost
- [[Cost Event]] — supplies events_cost
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — the formula this overrides for fuel
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract exclusion
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] — the full-to-full segment-sum rate
- [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] — the `method` discriminator, `fuel_entries`, explicit replace, and the cost detail page (`/actual_cost/detail/:actual_cost_id`)
- [[Integration — Fuel Log × Cost Ledger]]
- [[Cost Ledger — Overview]]
- [[Work Order — Overview]]
