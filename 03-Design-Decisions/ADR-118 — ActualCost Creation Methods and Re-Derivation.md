# ADR-118 — ActualCost Creation Methods and Re-Derivation

#decision #module/work-order #module/cost-ledger #status/active

## Status

Accepted — 2026-07-22 (owner-approved, four binding decisions taken before drafting).

**Amends [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]** — its §Versioning sentence *"existing active ActualCost rows block regeneration"* now applies to **the cron path only**; a user-initiated request may explicitly replace the active row. Its §Manual override paragraph is generalised: what ADR-043 described as one escape hatch becomes one of **three named creation methods** carried on a new discriminator column.

**Amends [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]]** — its §6 sentence *"Manual-variant rows leave all four NULL as today"* is refined: the new `fuel_entries` method populates `interval_liters` / `interval_amount_thb` (they are real measured sums) while leaving `fuel_interval_from_log_id` / `fuel_interval_to_log_id` NULL (no [[Fuel Log]] participates).

Neither ADR is voided. The [[Actual Cost]] entity, the brim-to-brim rate semantics, the `wo.cost` + per-stop overwrite, the active/superseded versioning, the one-active-row invariant, sub-contract exclusion ([[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]) and the cron's idempotency all stand exactly as written.

This ADR also specifies, for the first time anywhere in the vault, the **per-Work-Order cost detail view** (§6).

## Context

[[Actual Cost]] today has two ways in and one way to be blocked:

1. **Cron / recompute** — the ADR-097 full-to-full [[Fuel Log]] bracket derivation. Precise when the fuel ledger is clean; unavailable the moment a full-tank refill with an odometer reading is missing on either side.
2. **Manual** — `POST /work_orders/<id>/actual_costs/manual`, where the operator types a `fuel_efficiency_kmpl` and an `avg_price_per_liter` outright.

Three problems surfaced in operation.

**(a) The middle ground is missing.** The common real case is not "I have perfect fuel logs" nor "I know my truck does 3.5 km/L". It is: *"I have the refill slips for this trip in my hand, but they were never entered into the fuel ledger — cash card, subcontracted driver, a receipt that arrived a week late."* Today the operator has to do the brim-to-brim arithmetic on a calculator and paste one number into the manual endpoint. The arithmetic is exactly what the system already knows how to do, and the inputs (the actual refills) are exactly the audit trail that the manual method throws away. What survives on the snapshot is `3.42 km/L` with no way to ever ask *"where did 3.42 come from?"*.

**(b) `generated_by` is overloaded.** It currently carries **both** who triggered a snapshot and how the fuel figure was computed — `cron` implies interval-derived, `manual:<user>` implies operator-supplied, and ADR-043's third reserved value `override:<user>` implies interval-derived-but-triggered-by-a-human. Reading a row's method means string-parsing a free-text audit field. A third method makes that untenable.

**(c) Re-derivation is impossible for the people who need it.** `_evaluate_and_generate` guards on "an active ActualCost already exists" (`COST_RECOMPUTE_ALREADY_EXISTS`) — a guard that exists to make the nightly cron idempotent, but that also blocks the operator who entered a manual estimate on Monday and wants to replace it with the real fuel-log derivation on Friday. Only `generate_manual` can currently supersede, which is an accident of implementation rather than a decision. The result is that operators are pushed toward the *least* accurate method because it is the only one that can overwrite.

The three fixes are one decision, because they share a shape: **name the methods, let any of them be chosen deliberately, and keep the machine (cron) conservative while letting the human be explicit.**

## Decision

### 1. Three creation methods behind one discriminator

New NOT NULL enum column **`ActualCost.method`**, stored by name (house convention), with exactly three values:

| `method` | Fuel figure comes from | Trigger | ADR |
|---|---|---|---|
| `fuel_interval` | Full-to-full [[Fuel Log]] bracket `F1 → F2`, litres summed over `(F1, F2]` | cron **or** user recompute | [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] |
| `manual_kmpl` | Operator types `fuel_efficiency_kmpl` + `avg_price_per_liter` | user only | [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] §Manual override |
| `fuel_entries` | Operator enters the refill transactions; the system derives the rate (§3) | user only | **new — this ADR** |

**`method` and `generated_by` answer different questions and both are kept:**

- **`method` = how the fuel figure was computed.** A closed enum. Machine-readable. This is what reports, badges and validation branch on.
- **`generated_by` = who or what triggered this snapshot.** Free text, ADR-043's existing vocabulary: `cron` · `manual:<username>` · `override:<username>`. ADR-043 reserved `override:<username>` and nothing ever wrote it; it now has its meaning nailed down — **a human-triggered recompute**, as opposed to `cron` (the scheduler) and `manual:<username>` (a human supplying figures directly).

The two are related but not derivable from each other:

| | `generated_by = cron` | `generated_by = override:<user>` | `generated_by = manual:<user>` |
|---|---|---|---|
| `method = fuel_interval` | nightly scan | user pressed "คำนวณใหม่" | — (impossible) |
| `method = manual_kmpl` | — (impossible) | — (impossible) | user typed km/L |
| `method = fuel_entries` | — (impossible) | — (impossible) | user entered refills |

### 2. Column population per method

Which snapshot columns are required, derived, or NULL:

| Column | `fuel_interval` | `manual_kmpl` | `fuel_entries` |
|---|---|---|---|
| `fuel_efficiency_kmpl` | derived (§ADR-097 §3) | **operator input, required** | derived (§3) |
| `avg_price_per_liter` | derived | **operator input, required** | derived (§3) |
| `estimated_liters` | derived | derived | derived |
| `fuel_cost` | derived | derived | derived |
| `interval_liters` | Σ litres over `(F1, F2]` | **NULL** | **Σ litres over `(first, last]` entries** |
| `interval_amount_thb` | Σ baht over `(F1, F2]` | **NULL** | **Σ baht over `(first, last]` entries** |
| `fuel_interval_from_log_id` | F1 FuelLog id | NULL | **NULL** — no FuelLog involved |
| `fuel_interval_to_log_id` | F2 FuelLog id | NULL | **NULL** — no FuelLog involved |
| child `ActualCostFuelEntry` rows | none | none | **≥ 2, required** |
| `fixed_cost_share` · `tire_cost` · `maintenance_cost` · `driver_cost` · `events_cost` · `total` | recomputed at generation time — **identical for all three methods** |

Non-fuel components never vary by method. Only the fuel line has three ways in.

### 3. New child entity — `ActualCostFuelEntry`

`fuel_entries` needs somewhere to keep the refills the operator typed. That place is a **new child table owned by the snapshot**, `t_actual_cost_fuel_entry`.

| Field | Type | Notes |
|---|---|---|
| `actual_cost_fuel_entry_id` | integer PK | |
| `actual_cost_id` | integer FK → `t_actual_cost` | **`ondelete='CASCADE'`** — an entry is meaningless without its snapshot |
| `refilled_at` | datetime | NOT NULL |
| `odometer_km` | decimal | NOT NULL for the first and last entry; nullable for intermediate entries (mirrors ADR-097 §3, where intermediates need no odometer) |
| `liters` | decimal | NOT NULL, `> 0` |
| `amount_thb` | decimal | NOT NULL, `>= 0` |
| `full_tank` | boolean | NOT NULL, default `true`. First and last **must** be `true` |
| `notes` | string(255)? | Free text — station, slip number, "จ่ายสด" |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin`, same as its parent |

> **These rows are NOT [[Fuel Log]]s.**
> They never insert a [[Cost Event]]. They never enter the vehicle fuel pool. They never feed a [[Cost Per Km]] bucket. They never appear in `vehicle_fuel_consumption`, `carbon_footprint`, or any other fuel report. They are **not** an alternative fuel ledger and must never be summed at vehicle or fleet scope.
> Their only job is to **show the arithmetic behind one [[Actual Cost]] snapshot** — the operator's worked example, stored so the number stays explainable.

#### Why a separate entity instead of reusing `FuelLog`

The tempting shortcut — "just insert FuelLogs and let the existing `fuel_interval` method pick them up" — was rejected for three reasons:

1. **Double-counted [[Cost Event]]s.** Every FuelLog fires a `fuel` CostEvent against the vehicle ([[Integration — Fuel Log × Cost Ledger]]). The refills an operator types here are very often duplicates of receipts a driver *already* logged, or reconstructions from memory. Writing them as FuelLogs would inflate the vehicle's fuel spend and corrupt its [[Cost Per Km]] — silently, and in the one bucket where CPK is most load-bearing.
2. **These are estimates in an ledger of measured facts.** [[Integration — Fuel Log × Cost Ledger]] draws a hard line: a vehicle-window litre sum is a *measured purchase*, and must be sourced from fuel logs. Admitting reconstructed rows into that pool breaks the guarantee that makes the line worth drawing.
3. **Scope of truth.** A FuelLog is a permanent vehicle fact, edited through its own reversal discipline ([[ADR-017 — Append-Only CostEvents]]). A fuel entry is a **snapshot input**, immutable with its snapshot and superseded with it. Same shape, different lifetime, different owner.

The cost of the separation — two tables that look alike — is accepted. Nothing in the fuel ledger changes, and nothing about the fuel ledger has to be trusted for `fuel_entries` to work. That independence is the point: `fuel_entries` is exactly the method for when the fuel ledger has a hole in it.

### 4. The `fuel_entries` derivation

Deliberately **mirrors ADR-097 §3 segment-sum semantics**, so the two derived methods agree numerically on the same physical refills.

```
entries      = submitted entries, sorted ascending by refilled_at
first        = entries[0]                     -- must be full_tank, odometer_km set
last         = entries[-1]                    -- must be full_tank, odometer_km set
segment      = entries[1:]                    -- the (first, last] half-open segment, includes last

interval_liters     = Σ segment.liters
interval_amount_thb = Σ segment.amount_thb

fuel_efficiency_kmpl = (last.odometer_km − first.odometer_km) / interval_liters
avg_price_per_liter  = interval_amount_thb / interval_liters

estimated_liters = wo.total_distance_actual_km / fuel_efficiency_kmpl
fuel_cost        = estimated_liters × avg_price_per_liter
```

> **The distance in the rate is the entry-interval odometer span `last.odo − first.odo`, NEVER the WO's own distance.** This is ADR-097 §3's load-bearing rule restated verbatim for this method. Litres are accumulated over the whole `first → last` span, so the distance must cover that *same* span for the ratio to be a true km/L. The WO's own distance appears **only** in the `estimated_liters` allocation step. Getting this backwards makes efficiency collapse and fuel cost explode — the classic error the rule exists to prevent.

The first entry contributes **only its odometer reading** (it is the interval's opening anchor); its litres and baht are the fuel burned *before* this interval and are excluded from the sums. This is the same reason ADR-097's segment is `(F1, F2]` and not `[F1, F2]`.

#### Worked example (analogous to ADR-097's)

A 4-entry submission for a long-haul WO whose own actual distance is **480 km**:

| # | `refilled_at` | `odometer_km` | `liters` | `amount_thb` | `full_tank` |
|---|---|---|---|---|---|
| 1 | 2026-07-01 06:00 | 210,000 | 150 | 4,800 | ✅ true |
| 2 | 2026-07-01 15:30 | 210,320 | 40 | 1,300 | ❌ false |
| 3 | 2026-07-02 09:10 | *(blank)* | 35 | 1,120 | ❌ false |
| 4 | 2026-07-02 18:45 | 210,720 | 45 | 1,485 | ✅ true |

```
segment              = entries 2, 3, 4
interval_liters      = 40 + 35 + 45      = 120 L
interval_amount_thb  = 1,300 + 1,120 + 1,485 = 3,905 ฿

odo span             = 210,720 − 210,000 = 720 km
fuel_efficiency_kmpl = 720 / 120         = 6.00 km/L
avg_price_per_liter  = 3,905 / 120       = 32.54 ฿/L

estimated_liters     = 480 / 6.00        = 80.0 L
fuel_cost            = 80.0 × 32.54      = 2,603.33 ฿
```

Note what does **not** happen: entry 1's 150 L and 4,800 ฿ are excluded (opening anchor only); entry 3's missing odometer is harmless (intermediate); and the rate is `720 / 120`, not `480 / 120` — using the WO's 480 km would have produced a fictitious 4.0 km/L and overstated fuel by 50%.

#### Legitimacy guards — reject, do not skip

The cron *skips* a WO when data is not ready, because it will look again tomorrow. `fuel_entries` is an **interactive user action** with a human waiting on the response, so every failure is a `ValidationError` naming the problem — never a silent no-op.

| # | Rule | Message code |
|---|---|---|
| 1 | At least **2** entries | `ACTUAL_COST_ENTRIES_TOO_FEW` |
| 2 | First and last entry both `full_tank = true` | `ACTUAL_COST_ENTRIES_BOUNDARY_NOT_FULL` |
| 3 | First and last entry both have `odometer_km` set | `ACTUAL_COST_ENTRIES_BOUNDARY_NO_ODOMETER` |
| 4 | `refilled_at` **strictly increasing** across all entries | `ACTUAL_COST_ENTRIES_TIME_NOT_INCREASING` |
| 5 | `odometer_km` **strictly increasing** across the entries that carry one | `ACTUAL_COST_ENTRIES_ODOMETER_NOT_INCREASING` |
| 6 | Every `liters > 0`; every `amount_thb >= 0` | `ACTUAL_COST_ENTRIES_INVALID_AMOUNTS` |
| 7 | `interval_liters > 0` and `last.odo − first.odo > 0` | `ACTUAL_COST_ENTRIES_INVALID_INTERVAL` |
| 8 | Resulting `fuel_efficiency_kmpl > 0` and `avg_price_per_liter > 0` | `ACTUAL_COST_ENTRIES_INVALID_RATE` |
| 9 | `wo.total_distance_actual_km > 0` | `COST_RECOMPUTE_FUEL_SKIP` (existing) |
| 10 | **Odometer containment:** `wo.odometer_start >= first.odometer_km` AND `wo.odometer_end <= last.odometer_km` | `ACTUAL_COST_ENTRIES_WO_ODOMETER_OUTSIDE` |

The standard WO guards run first and unchanged: status ∈ {COMPLETED, CLOSED_PARTIAL} (`COST_RECOMPUTE_STATUS_NOT_ELIGIBLE`), an active tractor exists (`COST_RECOMPUTE_NO_TRACTOR`), tractor ownership ∈ {OWNED, LEASED} (`COST_RECOMPUTE_SUBCONTRACTED`).

**Rule 10 degrades exactly as ADR-097 §4 does.** When `wo.odometer_start` or `wo.odometer_end` is NULL (legacy WO, capture missed), the containment check is **skipped** and a warning line is appended to the snapshot's `notes` — availability must not regress versus the manual method.

**Time bracketing is a warning, not a block.** If the WO's `driving_started_at` / `work_ended_at` fall outside `[first.refilled_at, last.refilled_at]`, the snapshot is still created and a note is recorded (`ACTUAL_COST_ENTRIES_TIME_NOT_BRACKETING` rendered into `notes`). Rationale: the odometer containment check (rule 10) is the one that actually protects the arithmetic, and refill timestamps written from paper slips are routinely approximate. Hard-blocking on a mistyped clock time would push operators straight back to `manual_kmpl`, which has no guards at all — a strictly worse outcome.

The reason `wo.odometer_start`/`odometer_end` still needs checking here even though the interval is operator-supplied is the same as ADR-097's: an entry span that does not contain the WO's own odometer span means the operator is costing this WO from *someone else's* trip.

### 5. Re-derivation and method switching

**The cron stays guarded. The human may replace.**

| Path | On an existing ACTIVE row |
|---|---|
| `flask scan-actual-costs` (cron) | **Blocked** — `COST_RECOMPUTE_ALREADY_EXISTS`, WO skipped. Unchanged from ADR-043. |
| `POST …/recompute` **without** `replace` | Blocked — same code, returned as `409`. Unchanged. |
| `POST …/recompute` with `{"replace": true}` | **Replaces** |
| `POST …/manual` | **Replaces by default** |
| `POST …/fuel_entries` | **Replaces by default** |

The asymmetry is deliberate. The nightly scan must never quietly overwrite an operator's considered input — that is the whole reason the ALREADY_EXISTS guard exists, and it keeps the cron idempotent. `manual` and `fuel_entries` carry operator-typed payloads: submitting them *is* the explicit act, so demanding a second flag would be ceremony. `recompute` sits in between — it takes no payload, so an accidental double-click should not silently re-snapshot; it requires `replace: true`.

Replacement is the existing supersede transaction (`_persist_actual_cost`), unchanged:

```
prior = active ActualCost for wo            -- if any
prior.status = SUPERSEDED
prior.superseded_by_id = new.actual_cost_id
INSERT new ActualCost (status = ACTIVE, method = <chosen>)
wo.cost = new.total
recompute + persist per-stop wos.cost       -- fuel ∝ leg distance; fixed/driver/events even-split
```

**Per-method legitimacy checks still run on a replace.** `replace: true` waives *only* the ALREADY_EXISTS guard. If the requested method cannot legitimately derive a figure (no full-tank bracket, invalid entries), the request fails, nothing is superseded, and `wo.cost` does not regress — the ADR-043 §Recompute promise is preserved.

**Switching methods is expected and allowed.** `manual_kmpl` on Monday because receipts were missing; `fuel_interval` on Friday once the driver's logs land; `fuel_entries` next month when a late slip surfaces. Each switch is a new row; the chain of `superseded_by_id` preserves the whole sequence, and every superseded row keeps its own `method`, `generated_by`, `generated_at`, and (for `fuel_entries`) its own immutable child rows. The history answers "what did we think this trip cost, when, computed how, by whom" for every version.

**Reaffirmed invariant (ADR-043):** exactly **one** ACTIVE `ActualCost` row per `work_order_id` at any time. Everything else is history.

### 6. API surface

All routes are gated by the existing `WORK_ORDER_COST` permission module (**not** `ACTUAL_COST`), consistent with the current controller. Money fields are subject to `SENSITIVE_COST` redaction — callers without `SENSITIVE_COST.view` receive the schema with cost fields stripped.

#### 6.1 `POST /api/work_orders/<work_order_id>/actual_costs/fuel_entries` — new

Permission: `WORK_ORDER_COST.create`. Sets `method = fuel_entries`, `generated_by = manual:<username>`. **Replaces by default.**

```json
{
  "entries": [
    {"refilled_at": "2026-07-01T06:00:00", "odometer_km": 210000, "liters": 150, "amount_thb": 4800, "full_tank": true,  "notes": "ปตท. บางนา"},
    {"refilled_at": "2026-07-01T15:30:00", "odometer_km": 210320, "liters": 40,  "amount_thb": 1300, "full_tank": false},
    {"refilled_at": "2026-07-02T09:10:00", "odometer_km": null,   "liters": 35,  "amount_thb": 1120, "full_tank": false},
    {"refilled_at": "2026-07-02T18:45:00", "odometer_km": 210720, "liters": 45,  "amount_thb": 1485, "full_tank": true}
  ],
  "notes": "รวบรวมจากใบเสร็จของคนขับ"
}
```

Response `201` — the created `ActualCost` with its `fuel_entries` nested. Errors per §4's table, all `400` `ValidationError`, except the standard WO guards which keep their existing status codes.

#### 6.2 `POST /api/work_orders/<work_order_id>/actual_costs/recompute` — gains `replace`

Permission: `WORK_ORDER_COST.create`. Body becomes optional: `{"replace": true}` (default `false`). Sets `method = fuel_interval`, `generated_by = override:<username>`. Without `replace`, behaviour is byte-for-byte what it is today, including the `409` on `COST_RECOMPUTE_ALREADY_EXISTS`.

#### 6.3 `POST /api/work_orders/<work_order_id>/actual_costs/manual` — unchanged shape

Permission: `WORK_ORDER_COST.create`. Request body unchanged (`fuel_efficiency_kmpl`, `avg_price_per_liter`, `notes?`). Now additionally sets `method = manual_kmpl`. Already replaces by default today; that behaviour is now decided rather than incidental.

#### 6.4 `GET /api/work_orders/eligible_for_actual_cost` — new

Permission: `WORK_ORDER_COST.view`. Paginated list of **closed WOs with no ACTIVE ActualCost** — the picker that lets the UI offer "สร้างต้นทุนจริงให้ใบงานที่ยังไม่มี". Params: `page`, `per_page`, `search` (WO code), `vehicle_id?`, `date_from?`, `date_to?`.

The filter is **exactly** what `actual_cost_repository.find_eligible_wos_for_scan(vehicle_id, on_date)` already implements — status ∈ {COMPLETED, CLOSED_PARTIAL}, TRACTOR-role vehicle with `removed_at IS NULL`, ownership ∈ {OWNED, LEASED}, LEFT JOIN ActualCost ACTIVE IS NULL. That query is **generalised** (date range instead of single date, pagination, search) and reused; the cron continues to call it with its existing narrower arguments. Two implementations of this predicate must not exist.

Note what this endpoint does **not** filter on: the presence of bracket fuel logs. A WO with no usable fuel data is precisely the one an operator most needs to find, so they can reach for `manual_kmpl` or `fuel_entries`.

#### 6.5 `GET /api/actual_costs/<actual_cost_id>` — now nests its fuel entries

Permission: `WORK_ORDER_COST.view` (+ `SENSITIVE_COST.view` for money fields). The response gains `fuel_entries: []` — populated for `fuel_entries` rows, empty array otherwise — so the detail page (§7) can render the derivation without a second call. Existing list endpoints stay flat (no nesting) but all gain the `method` field.

### 7. The per-Work-Order cost detail view

No design doc has ever covered this screen; it is decided here.

**Today the eye button on the ActualCost list navigates to `/work_order/detail/<id>` — the operational WorkOrder page.** That is wrong: the user clicked a *cost* row and landed on a *logistics* page, where the cost breakdown is buried inside a modal (`CostModal`) with no charts and no provenance.

#### Route

```
/actual_cost/detail/:actual_cost_id
```

Keyed on the **ActualCost**, not the WorkOrder, so a superseded version is directly linkable and the page can render history versions at the same URL shape. The eye button on the ActualCost list navigates here. The WorkOrder page keeps its existing cost modal for quick lookup and gains a link out to this page.

#### Composition

Per [[ADR-071 — Report Frontend Rendering Pattern]] conventions (bespoke component, hand-rolled table, recharts, shared atoms from `ReportPickers`), the page composes three existing endpoints client-side:

| Call | Supplies |
|---|---|
| `GET /api/actual_costs/<id>` | the six cost components, `total`, fuel rate figures, `method`, `generated_by`, `generated_at`, `status`, `notes`, nested `fuel_entries` |
| `GET /api/work_orders/<wo_id>/cost` | `per_stop[]` — the persisted per-location cost breakdown |
| `GET /api/work_orders/<wo_id>` (detail) | operational context: route + stops, driver(s), vehicle, distance, `driving_started_at` / `work_ended_at`, odometers |

Plus `GET /api/work_orders/<wo_id>/actual_costs` on demand for the version-history drawer.

#### What it must show

1. **Header** — WO code, customer, date, vehicle plate, driver(s), status badge (`active` / `superseded`), and the **method badge**: `คำนวณจากช่วงเติมน้ำมัน` (`fuel_interval`) · `กรอกอัตราสิ้นเปลืองเอง` (`manual_kmpl`) · `กรอกรายการเติมน้ำมัน` (`fuel_entries`), plus `generated_by` + `generated_at` rendered as "โดย `<user>` เมื่อ `<datetime>`".
2. **Provenance panel** — the derivation, shown not asserted. This is the reason the page exists. Branch on `method`:
   - `fuel_interval` → the F1 / F2 fuel logs (date, odometer, litres, ฿), `interval_liters`, `interval_amount_thb`, the resulting km/L and ฿/L.
   - `fuel_entries` → the full entry table exactly as submitted, with the opening anchor visually distinguished from the `(first, last]` segment that was summed, then the same derived figures.
   - `manual_kmpl` → the two operator-supplied numbers and the `notes` explaining them, stated plainly as operator input with no derivation behind it.
3. **Cost breakdown visualisation** — donut or stacked bar over the six components (`fuel_cost`, `fixed_cost_share`, `tire_cost`, `maintenance_cost`, `driver_cost`, `events_cost`) summing to `total`, with the value + share-of-total table beside it. Follow `WoPL.tsx` / `VehiclePL.tsx` for chart idiom and tooltip style.
4. **Per-location (per-stop) cost** — `per_stop[]` rendered as a table and a bar chart, one row per stop, showing leg distance alongside cost so the distance-proportional fuel split is visible. Make explicit which components were split ∝ distance (fuel, tire, maintenance) and which were even-split `/N` (fixed, driver, events).
5. **Operational context** — the stop sequence with arrival/departure times, total distance, and trip timings, so cost per stop can be read against what actually happened there.
6. **Version history** — a drawer listing every snapshot for this WO (method, generated_by, generated_at, total, status), each navigable to its own `/actual_cost/detail/:id`. The delta between consecutive totals is the audit answer to "why did this WO's cost change".
7. **Actions** — "คำนวณใหม่" (recompute with `replace`), "กรอกต้นทุนเอง" (manual), "กรอกรายการเติมน้ำมัน" (fuel entries), each gated on `WORK_ORDER_COST.create`.

All money respects `SENSITIVE_COST` — use `<MoneyDisplay kind="cost">` and `canRenderMoney('cost')` to drop whole columns/charts rather than render blanks. UI language is Thai throughout.

### 8. Migration and backfill

Two schema changes, one data backfill.

**(a) `t_actual_cost.method`** — new enum column, **NOT NULL**. Backfill by parsing `generated_by`:

```
generated_by = 'cron'          → 'fuel_interval'
generated_by LIKE 'override:%' → 'fuel_interval'
generated_by LIKE 'manual:%'   → 'manual_kmpl'
anything else / NULL           → 'fuel_interval'   (matches ADR-043's original single path)
```

No existing row can backfill to `fuel_entries` — the method did not exist.

**(b) `t_actual_cost_fuel_entry`** — new table per §3, FK to `t_actual_cost` with `ondelete='CASCADE'`, index on `actual_cost_id`, `GroupScopedMixin` + `AuditMixin` columns.

> **Enum-width warning.** SQLAlchemy enums in this codebase are stored **by NAME**, and enum columns have caused production drift before — a value present in Python but absent from the MySQL `ENUM(...)` definition throws a 500 on read (the `WorkOrderStopStatus.UNPLANNED` incident). The migration **must** define the column as `ENUM('fuel_interval','manual_kmpl','fuel_entries')` — all three values from day one, even though the backfill writes only two. Run `flask audit-enum-columns` after applying.

New message codes from §4 must be registered in **both locales** in `app/messages/` per [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]]. They keep the `ACTUAL_COST_ENTRIES_` prefix — deliberately *not* `COST_RECOMPUTE_`, because the FE branches on that prefix to offer the manual fallback, and these failures are already inside the manual fallback.

## Rejected alternatives

1. **Write the operator's refills as real `FuelLog` rows and let `fuel_interval` pick them up.** Zero new tables, one code path. Rejected: every FuelLog fires a `fuel` [[Cost Event]] against the vehicle, so reconstructed or duplicate slips would inflate vehicle spend and corrupt [[Cost Per Km]] silently — in the bucket where CPK matters most. It also admits estimates into a ledger whose value is that it holds measured purchases ([[Integration — Fuel Log × Cost Ledger]]).
2. **Same idea, but with a `synthetic = true` flag on `FuelLog` to suppress the CostEvent.** Cheaper than a new table. Rejected: every existing fuel query, report and CPK denominator across the codebase would need a `WHERE NOT synthetic` clause, and the one that gets forgotten is a silent wrong number. A separate table cannot be forgotten — it simply isn't in those queries.
3. **Derive `method` from `generated_by` instead of adding a column.** No migration. Rejected: string-parsing a free-text audit field to answer a closed-set question, and it cannot distinguish `manual_kmpl` from `fuel_entries` (both are `manual:<user>`) without further encoding. Also makes every report and badge parse strings.
4. **Store the entries as a JSON blob on `ActualCost`.** No table, no migration for the child. Rejected: unqueryable, unvalidatable at the DB level, no audit columns, and it repeats the `scenario_json` mistake [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining|ADR-095]] explicitly reversed.
5. **Let the cron replace too, so the "most accurate available" number always wins.** Tempting and wrong: the cron cannot know that an operator's `manual_kmpl` figure came from a phone call with the driver and is *more* trustworthy than a bracket built from a mistyped odometer. Machine-derived does not mean better. The human decides; the machine fills gaps.
6. **Require `replace: true` on `manual` and `fuel_entries` as well, for symmetry.** Rejected: those endpoints carry an operator-typed payload — submitting one is already an unambiguous, deliberate act. A confirmation flag on top is ceremony that trains people to always send `true`.
7. **Allow editing entries on an existing snapshot.** Rejected: it would silently change a number `wo.cost` was derived from, breaking the immutable-snapshot contract of [[ADR-001 — Close and Replace, Never Mutate]]. Re-submit instead — that supersedes, which is the same operation with an audit trail.
8. **Put the cost detail on the existing WorkOrder detail page as another tab.** Rejected: it cannot address a *superseded* version (the WO page is keyed on the WO, and only one ActualCost is active), and version history is a first-class need here.

## Consequences

- **Good:** The realistic middle case — "I have the slips but they were never logged" — gets a first-class path that produces the *same* brim-to-brim arithmetic as the fuel-log method, with the inputs preserved.
- **Good:** `manual_kmpl` stops being the default choice-of-last-resort merely because it was the only path that could overwrite.
- **Good:** "How was this number computed" becomes a column lookup, not string-parsing an audit field. Reports, badges and validation all branch on a closed enum.
- **Good:** The cron stays idempotent and non-destructive; operator input can no longer be overwritten by a scheduler.
- **Good:** The cost detail page finally gives the ActualCost list somewhere meaningful to drill into, with the derivation, the per-stop split, and the version history in one place.
- **Good:** The fuel ledger is untouched — no new writes, no new flags, no new exclusion clauses in any existing fuel query.
- **Tradeoff:** Two tables that look alike (`t_fuel_log`, `t_actual_cost_fuel_entry`) invite future confusion. Mitigated by the entity doc ([[Actual Cost Fuel Entry]]), the prominent NOT-A-FUELLOG statement, and the fact that the two are never joined.
- **Tradeoff:** `fuel_entries` inputs are unverifiable — the operator can type anything. The guards (§4) catch arithmetic nonsense, not dishonesty. Same operator-discipline dependency ADR-097 already accepts for `full_tank`, but now at least the claimed inputs are recorded rather than collapsed into a single km/L.
- **Tradeoff:** `Σ WO.fuel_cost` drifts further from litres actually purchased when `fuel_entries` and `fuel_interval` rows coexist over overlapping periods (entries may duplicate logged refills). Accepted for the same reason ADR-097 §5 accepts it — ActualCost targets a faithful per-WO P&L number, not fleet-level litre conservation. The [[Integration — Fuel Log × Cost Ledger]] rule still holds: vehicle/period litres come from [[Fuel Log]] and only from [[Fuel Log]].
- **Tradeoff:** One migration with an enum column — the drift class that has bitten this codebase before. Mitigated by specifying all three values up front and running the enum audit.

## Out of scope

Each of these is a future separate decision; none is partially implemented here.

- **Editing or deleting individual fuel entries after their snapshot exists.** Entries are immutable with their snapshot. To change them, submit again — that creates a new snapshot and supersedes the old, preserving both.
- **Auto-recompute when a bracketing [[Fuel Log]] is later edited or deleted.** ADR-097 already declined this; unchanged. Operators recompute explicitly.
- **Bulk re-derivation across a fleet or date range.** No "re-run everything on the new method" command. Per-WO, deliberate, one at a time — consistent with ADR-097's stance that a bulk re-scan is an operational choice, not a design one.
- **Reconciling `fuel_entries` against existing [[Fuel Log]]s** (duplicate detection, "these look like refills you already logged"). Plausible future UX; no mechanism here.
- **Promoting fuel entries into real FuelLogs** ("import these into the fuel ledger"). Explicitly not built — see rejected alternative 1.
- **Currencies other than THB.** As ADR-043.
- **Sub-contracted work orders.** Still excluded per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — all three methods refuse them.
- **Trailer fuel and multi-tractor WOs.** As ADR-043 / [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]].

## Related

- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — amended (§Versioning regeneration block now cron-only; §Manual override generalised into three methods)
- [[ADR-097 — Full-to-Full Fuel Interval for ActualCost]] — amended (§6 NULL-column rule refined for `fuel_entries`); its segment-sum semantics are mirrored by §4
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract exclusion, all methods
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — per-stop split unchanged
- [[ADR-079 — Odometer Reading Ledger]] — source of the WO odometers used by containment guard rule 10
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]] — new message codes must be registered EN + TH
- [[ADR-071 — Report Frontend Rendering Pattern]] — FE conventions the cost detail page follows
- [[ADR-001 — Close and Replace, Never Mutate]] — why entries are immutable with their snapshot
- [[Actual Cost]] · [[Actual Cost Fuel Entry]] — new concept · [[Fuel Log]] · [[Cost Event]] · [[Cost Per Km]] · [[Work Order]] · [[Work Order Stop]]
- [[Integration — Fuel Log × Cost Ledger]] — the ledger this ADR deliberately does not touch

## Amendment — 2026-07-22 ([[ADR-120 — Create-Time Manual ActualCost for Dedicated Trips]])

The three-method enum opens to a fourth value, `manual_components`: all six components operator-typed as flat THB at **WO-creation time** (dedicated instant-WO flow only). For that method — and only that method — the §2 rule "non-fuel components are recomputed at generation time" and the §4 COMPLETED/CLOSED_PARTIAL status guard do not apply, and the three fuel-derivation columns (`fuel_efficiency_kmpl`, `avg_price_per_liter`, `estimated_liters`) are NULL (columns relaxed to nullable by migration `a124acmanual`). Every other invariant here — one active row, lock + supersede, sub-contract exclusion, cron idempotency, the eligible-WO picker predicate — applies to `manual_components` rows unchanged.
