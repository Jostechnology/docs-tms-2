# Actual Cost Fuel Entry

#concept #module/work-order #module/cost-ledger #status/active

> One refill transaction the operator typed to justify a single [[Actual Cost]] snapshot computed with `method = fuel_entries`. **Not a [[Fuel Log]]** — it never enters the fuel ledger, never emits a [[Cost Event]], never touches [[Cost Per Km]]. Introduced by [[ADR-118 — ActualCost Creation Methods and Re-Derivation]].

## Definition

An Actual Cost Fuel Entry is a child row of one [[Actual Cost]] snapshot, recording a refill the operator says happened during the trip: when, at what odometer, how many litres, how many baht, and whether it filled the tank. Two or more of them let the system derive `fuel_efficiency_kmpl` and `avg_price_per_liter` using the same brim-to-brim segment-sum arithmetic as the [[Fuel Log]]-based method ([[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] §3), instead of asking the operator to do that arithmetic on a calculator and paste one number in.

Entries exist for the case where the refills genuinely happened but never reached the fuel ledger — cash card, late receipt, subcontracted driver, pre-system trip.

> **⚠ These rows are NOT Fuel Logs.**
> They insert **no** [[Cost Event]]. They do **not** flow into the vehicle cost pool. They contribute **nothing** to any [[Cost Per Km]] bucket. They appear in **no** fuel-consumption or carbon report. They must **never** be summed at vehicle or fleet scope.
> Their only purpose is to make one Actual Cost number explainable: *"this ฿2,603 came from these four refills."*
>
> Vehicle- and fleet-scope litres come from [[Fuel Log]] and only from [[Fuel Log]] — see [[Integration — Fuel Log × Cost Ledger]].

## Key Fields

| Field | Type | Description |
|---|---|---|
| `actual_cost_fuel_entry_id` | integer | PK |
| `actual_cost_id` | integer | FK → [[Actual Cost]], **`ondelete = CASCADE`** — an entry is meaningless without its snapshot |
| `refilled_at` | datetime | When the refill happened. Strictly increasing across the set |
| `odometer_km` | decimal? | Odometer at the refill. **Required on the first and last entry**; optional on intermediates (they only contribute litres and baht) |
| `liters` | decimal | Volume, `> 0` |
| `amount_thb` | decimal | Total paid, `>= 0` |
| `full_tank` | boolean | NOT NULL, default `true`. **First and last must be `true`** — they are the brim-to-brim anchors |
| `notes` | string(255)? | Station, slip number, "จ่ายสด" |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin`, same as the parent snapshot |

## Derivation (ADR-118 §4)

Entries are sorted by `refilled_at`. The **first** entry is the opening anchor and contributes **only its odometer** — its litres and baht are excluded. The segment summed is `(first, last]`:

```
interval_liters      = Σ liters      over entries after the first
interval_amount_thb  = Σ amount_thb  over the same

fuel_efficiency_kmpl = (last.odometer_km − first.odometer_km) / interval_liters
avg_price_per_liter  = interval_amount_thb / interval_liters

estimated_liters     = wo.total_distance_actual_km / fuel_efficiency_kmpl
fuel_cost            = estimated_liters × avg_price_per_liter
```

The rate's distance is the **entry-interval odometer span**, never the WO's own distance — the same load-bearing rule as [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] §3. The WO's distance appears only in the `estimated_liters` allocation step.

`interval_liters` / `interval_amount_thb` are snapshotted onto the parent [[Actual Cost]] (they are real measured sums), while `fuel_interval_from_log_id` / `fuel_interval_to_log_id` stay NULL — no [[Fuel Log]] participates.

## Constraints

Validated at submission and **rejected** (not silently skipped — this is an interactive user action):

- At least **2** entries.
- First and last both `full_tank = true` and both have `odometer_km`.
- `refilled_at` strictly increasing; `odometer_km` strictly increasing across entries that carry one.
- `liters > 0`, `amount_thb >= 0` on every entry.
- `interval_liters > 0` and `last.odo − first.odo > 0`; resulting km/L and ฿/L both `> 0`.
- **Odometer containment:** `wo.odometer_start >= first.odometer_km` AND `wo.odometer_end <= last.odometer_km`. Skipped with a warning note when the WO odometers are NULL, exactly as [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] §4 degrades.
- Time bracketing of the WO is a **warning recorded in `notes`**, never a block.

## Lifecycle

Entries are **immutable with their snapshot**. They are created in the same transaction as the [[Actual Cost]] row and never edited or deleted individually. To correct them, submit the corrected set again — that creates a new snapshot, supersedes the prior one, and preserves both derivations ([[ADR-001 — Close and Replace, Never Mutate]]).

```
POST /api/work_orders/<id>/actual_costs/fuel_entries
  { entries: [ {refilled_at, odometer_km, liters, amount_thb, full_tank, notes?}, ... ], notes? }
  → validate (above)
  → derive km/L and ฿/L
  → supersede prior active ActualCost
  → INSERT ActualCost (method = fuel_entries) + INSERT entries
  → overwrite wo.cost and per-stop costs
```

## Related

- [[Actual Cost]] — the parent snapshot; owns and cascades these rows
- [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] — the deciding ADR, incl. why this is not a [[Fuel Log]]
- [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] — the segment-sum arithmetic this mirrors
- [[Fuel Log]] — the real fuel ledger, deliberately untouched
- [[Integration — Fuel Log × Cost Ledger]] — the vehicle/period-litres rule these rows must never be used for
- [[Cost Event]] · [[Cost Per Km]] — neither is ever affected by these rows
- [[Work Order]]
