 # Model — Cost System

#model #module/cost-ledger #module/work-order #module/order-mgmt #status/active

> The full picture of how money-out facts become per-trip, per-route, per-month, and per-vehicle cost numbers. Two primitives — [[Cost Rule]] and [[Cost Event]] — feed every cost view in the platform. This doc maps the primitives to the views, with worked scenarios for each path.

Read [[Model — Order to Work Order Chain]] first if you haven't — it explains the Order ↔ Work Order spine that the cost numbers ride back along.

> **Amendments since this doc was first written (current state, 2026-06-29).** The two-primitive ledger and the five views below are unchanged in shape, but three later ADRs refine *how* the variable terms compute. Read the relevant view with these in mind:
> - **[[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]]** — CPK is **computed on read**, not persisted: the `t_cost_per_km` table and the manual `refresh` endpoint are removed (see View 2). The maintenance rate is **credibility-weighted** toward the VehicleType prior (Bühlmann `Z = n/(n+K)`), which **subsumes the ADR-032 cold-start branch**. The **tire** trip cost is now per-mounted-tire amortization ([[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual|ADR-058]]) **plus** a `tire_repair` per-km add-on — the old smoothed `tire` CPK bucket is retired.
> - **[[ADR-097 — Full-to-Full Fuel Interval for ActualCost]]** — the Actual Cost cron (View 4) now picks a **full-tank-to-full-tank** interval and **sums litres/cost across every refill in the segment**, instead of the two-point time bracket. `FuelLog` gains a `full_tank` flag.
>
> Scenarios 5–7 and 11–12 below predate these and illustrate the ledger mechanics, which still hold; only the CPK/ActualCost compute paths moved.

---

## Mind Map

```mermaid
flowchart TD
    subgraph SRC["SOURCE FACTS — the only things actually stored"]
        Rule["Cost Rule<br/>ongoing $/period<br/>close & replace, never mutate"]
        Event["Cost Event<br/>one-time $ at T<br/>append-only (reversals only)"]
    end

    Rule --> FT["fixed_time<br/>vehicle · driver · user/facility"]
    Event --> VU["variable_usage<br/>vehicle"]
    Event --> OO["one_off<br/>vehicle (±work_order_id) · driver · user/facility"]

    subgraph VIEWS["DERIVED VIEWS — compute on read"]
        WOcost["(A) Per-WO cost<br/>fixed_share + variable + driver + events"]
        CPK["(B) Cost Per Km<br/>maintenance + tire_repair buckets (compute-on-read, ADR-099)"]
        MOC["(C) Monthly Operational Cost<br/>user / facility overhead"]
        Actual["(D) Actual Cost (cron)<br/>full-to-full fuel override of wo.cost (ADR-097)"]
        Cash["(E) Cash Flow / Accounting Export<br/>classification-agnostic, by occurred_on / effective_from"]
    end

    FT --> WOcost
    FT --> MOC
    VU --> CPK
    OO --> WOcost
    OO --> MOC
    OO --> Cash
    CPK --> WOcost
    WOcost --> Actual

    subgraph BACK["COST FLOWS BACK TO ORDER — ADR-023"]
        direction TB
        WoS["WorkOrderStop.cost = variable(leg) + (fixed + driver + events)/N"]
        OL2["OrderLocation.cost = Σ WorkOrderStop.cost"]
        OLine["OrderLine.cost = Σ OrderLocation.cost"]
        Ord["Order.cost = Σ OrderLine.cost"]
        WoS --> OL2 --> OLine --> Ord
    end

    WOcost --> WoS
    Ord --> PL["Per-route P&L = OrderLine.revenue − OrderLine.cost<br/>VRP-stable: revenue & cost ride independent paths"]
```

---

## The Two Primitives

The entire cost system stores facts in exactly two tables: [[Cost Rule]] and [[Cost Event]]. Every report, dashboard, per-WO cost, per-route margin, and accounting export is derived from these two by filtering on `entity_type` + `cost_classification` + date range.

### Cost Rule — ongoing obligation

> "From date X to date Y, this entity costs Z per period."

| Field | Meaning |
|---|---|
| `entity_type` | `vehicle` / `driver` / `user` / `facility` (extensible) |
| `entity_id` | the specific entity |
| `cost_type` | descriptive label — `salary`, `depreciation`, `insurance`, `office_rent`, `maintenance_contract` |
| `cost_classification` | enum that drives which view the rule lands in (almost always `fixed_time`) |
| `amount` + `frequency` | `2,500 / monthly`, `547.70 / daily`, `30,000 / yearly` |
| `proration_strategy` | `daily_prorate` (default) or `none` |
| `effective_from` / `effective_until` | inclusive date range; `effective_until = NULL` = open |

**Rules are immutable once created.** To change one, close it (set `effective_until`) and create a new rule from the next day forward — see [[ADR-001 — Close and Replace, Never Mutate]]. At most one open rule per `(entity_type, entity_id, cost_type)` is enforced.

### Cost Event — point-in-time cost

> "On date T, this entity incurred this cost (or this credit)."

| Field | Meaning |
|---|---|
| `entity_type` / `entity_id` | same as Rule |
| `cost_type` | `purchase`, `fuel`, `repair`, `tire_replacement`, `toll`, `bonus`, `disposal_sale`, `subcontract_payout`, ... |
| `cost_classification` | `variable_usage` / `one_off` (most common) — `fixed_time` events are rare |
| `amount` | may be **negative** (refunds, payouts, disposals, reversals — [[ADR-018 — Negative Amounts and Disposal]]) |
| `occurred_on` | when it happened |
| `work_order_id` | optional. When set, this is a per-WO incidental — see [[ADR-015 — Per-WO Cost Events]] |
| `source_type` | `manual` / `mobile_entry` / `fuel_log` / `maintenance` / `repair` / `reversal` / `correction` |
| `source_ref` | back-pointer to the originating record |

**Events are append-only.** Corrections are reversing events with opposite sign (`source_type=reversal`) plus a corrected event (`source_type=correction`) — see [[ADR-017 — Append-Only CostEvents]].

### Decision matrix — Rule or Event?

| Question | Rule | Event |
|---|---|---|
| Does the cost recur on a calendar (daily, monthly, yearly)? | ✓ | |
| Is there a defined start and (optional) end date? | ✓ | |
| Did money move once, on a specific day? | | ✓ |
| Will this cost smooth into a per-km rate (fuel, repair, tire)? | | ✓ (`variable_usage`) |
| Is it a per-trip incidental (toll, parking, port pass)? | | ✓ (`one_off` + `work_order_id`) |
| Office rent for the year, paid monthly? | ✓ | |
| Insurance bought once for 12 months? | ✓ (`fixed_time`, `daily_prorate`) — auto-created from [[Vehicle Document]] per [[ADR-042]] |
| Vehicle purchase 1M baht? | ✓ Rule for daily depreciation **and** ✓ Event for the cash flow ([[ADR-004]]) |
| Engine repair 25,000 baht? | | ✓ (`variable_usage`, feeds maintenance bucket) |
| Salary raise from 30k → 35k? | ✓ Close old rule, ✓ Create new rule ([[ADR-001]]) |
| Refund of an erroneous fuel entry? | | ✓ Negative-amount event, `source_type=reversal` |

---

## Cost Classification — the routing field

Every Rule and Event carries a `cost_classification` enum. **This is the field that decides which view the cost lands in** ([[ADR-014 — Cost Classification]]). `cost_type` is just a free-text label.

| Classification | Behaviour | Goes into | Examples |
|---|---|---|---|
| `fixed_time` | Accrues with calendar time, regardless of usage | Per-WO `fixed_cost_share` (vehicle) **or** Monthly Operational Cost (user/facility) | salary, depreciation, insurance, registration, office rent, maintenance contract |
| `variable_usage` | Scales with km/hours/usage | [[Cost Per Km]] buckets | fuel-log events, repair, tire replacement, parts |
| `one_off` | Single point-in-time obligation, no smoothing | Per-WO `events_cost` (if `work_order_id` set), Monthly Operational Cost (if user/facility), or cash flow only (if `entity_type=vehicle` and no `work_order_id`, e.g. purchase) | toll, parking, port fee, bonus, vehicle purchase, disposal sale |

**Why this enum exists:** Without it, every view would have to hardcode a list of `cost_type` strings (`["repair", "maintenance", "tire_replacement"]`). Adding a new cost type would silently miscategorize. Now the operator picks the classification at write time and the views read it directly.

---

## View 1 — Per-Work-Order Cost (`work_order.cost`)

This is the **operational** cost of a single trip. Used for VRP planning, accept/decline decisions, per-route P&L. Fed back to OrderLine and Order for per-customer route profitability ([[ADR-023]]).

### The four-term formula

```
work_order.cost  =  fixed_cost_share        ← from fixed_time CostRules (vehicle)
                 +  variable_cost           ← fuel + maintenance_cpk + tire_cpk × distance
                 +  driver_cost             ← salary share + per_trip + per_km × distance
                 +  events_cost             ← Σ one_off CostEvents WHERE work_order_id = WO.id
```

Each term is computed from current ledger state at `wo.driving_started_at::date`.

### Term 1 — `fixed_cost_share`

The vehicle's daily fixed obligations (depreciation + insurance + tax + registration + maintenance contract) prorated to the date and shared across whatever WOs the vehicle ran that day.

```
vehicle_daily_fixed(date) = Σ active fixed_time CostRules for vehicle
                            (cost_classification=fixed_time, entity_type=vehicle)
                            each rule's daily share per its frequency

If vehicle ran multiple WOs that day:
    fixed_cost_share(WO) = vehicle_daily_fixed × (WO.distance / total_vehicle_km_that_day)

If only one WO that day:
    fixed_cost_share(WO) = vehicle_daily_fixed
```

The rules that flow here:

- Depreciation rule from the vehicle purchase ([[ADR-004]]). Vehicle bought for 1M with 5-year life → daily rule of ~547.70.
- Insurance rule auto-created from a [[Vehicle Document]] of `doc_type=insurance` ([[ADR-042]]). Premium 24,000 for the year → daily share 65.75.
- Tax / registration / inspection rules — same auto-create path from VehicleDocument.
- Maintenance contract rule (if the vehicle is on a flat monthly servicing contract).

Two caveats on this term, both load-bearing:

- The sibling-share formula above assumes the day's WO set is known. It is not — the share is evaluated at each WO's own close and never revisited, so on multi-trip days the shares do not sum to `vehicle_daily_fixed`. See the 2026-07-24 amendment on [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]]. The distance-share shape shown here is the `dedicated` mode; `working_hours` and `continuous` modes use a duration denominator instead.
- On days the vehicle runs **no** WO, `vehicle_daily_fixed` is charged to nothing — it is in neither `work_order.cost` nor the [[Monthly Operational Cost]] overhead pot. That remainder is measured as a standalone figure per [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]], never allocated back into this term.

### Term 2 — `variable_cost`

Per [[ADR-016 — Cost Per Km Buckets]] and [[ADR-044]], variable cost is the sum across buckets multiplied by actual trip distance.

```
fuel_cost          = WO.distance × resolved_lpk × FuelPriceLog.price_at(wo.date)   ← ADR-044
maintenance_cost   = cpk_maintenance(vehicle, wo.date) × WO.distance               ← from variable_usage events
tire_cost          = cpk_tire(vehicle, wo.date)        × WO.distance               ← from variable_usage events

variable_cost = fuel_cost + maintenance_cost + tire_cost
```

Note the asymmetry — fuel does NOT come from a smoothed CPK bucket any more. ADR-044 split fuel into `LPK × price_per_litre × distance` because lumping baht/km hides the fuel-price tick from the consumption tick. Maintenance and tire stay on the CPK approach because their economics doesn't decompose cleanly into "rate × market price". The `FUEL` enum on `t_cost_per_km` survives for analytics but is not consulted at compute.

### Term 3 — `driver_cost`

Sums over every [[Work Order Driver]] row — main + helpers — per [[ADR-012]] and [[Integration — Driver × Cost Ledger]]:

```
For each (driver, role) on this WO:
    salary_rule  = active CostRule for driver on wo.date (cost_type=salary)
    salary_share = (salary_rule.amount / days_in_month(wo.date))
                 × (wo.duration_seconds / standard_working_seconds_per_day)   ← ADR-019

    per_trip = resolve_rate(driver, role, basis=per_trip, scope-resolution-by-stop)
    per_km   = resolve_rate(driver, role, basis=per_km,   scope-resolution-by-stop)

    contribution = salary_share + per_trip + (per_km × WO.distance_actual)

driver_cost = Σ contribution
```

[[Driver Rate]] resolution is most-specific-wins per stop: customer > service > default. A driver with a default `per_trip=500` but a customer-scope `per_trip=750` for that customer earns 750.

### Term 4 — `events_cost`

```
events_cost = Σ CostEvent.amount
              WHERE work_order_id = WO.id
                AND cost_classification = one_off
```

Tolls, parking, port fees, customer-specific extras (forklift hire, document fee). Captured during the trip via the driver mobile app or post-trip by the controller. Negative values allowed — a toll refund attributable to a WO reduces this WO's events_cost. Vehicle history queries (`WHERE entity_id = V1`) still find these events because `entity_type=vehicle, entity_id=V1` is preserved alongside `work_order_id`.

### Sub-contracted Vehicle — different shape

Per [[ADR-029]], if `vehicle.ownership = sub_contracted` the formula collapses:

```
WO.cost  =  events_cost
         (= Σ CostEvent WHERE work_order_id = WO.id)

The dominant event is `subcontract_payout` (cost_classification=one_off,
                                              cost_type=subcontract_payout,
                                              amount = the agreed payout).
Other one_off events (tolls billed back, customer extras) sum on top.
```

No CPK. No driver salary share (external driver, `WorkOrderDriver.driver_id IS NULL`). No fixed share (no rules attached to the partner's truck on our books). The whole cost is the payout plus per-trip incidentals.

### Per-stop split — `WorkOrderStop.cost`

Per [[ADR-023]], to flow cost back to OrderLine each stop on the WO gets a share:

```
N = count(WorkOrderStops in this WO)

wos.variable_cost  = (fuel + maintenance_cpk + tire_cpk) × wos.distance_actual_km
wos.fixed_share    = WO.fixed_cost_share / N
wos.driver_share   = WO.driver_cost      / N
wos.events_share   = WO.events_cost      / N

wos.cost = wos.variable_cost + wos.fixed_share + wos.driver_share + wos.events_share
```

Variable cost is per leg distance (matches physical fuel/wear consumption). The other three split evenly across stop count — defensible simplification, refinement to "by stop time" deferred to v2.

---

## View 2 — Cost Per Km (`cost_per_km`)

Smoothed per-km rate per `(vehicle, bucket)`, used as a stable input for `variable_cost` on each WO. **Computed on read** from `variable_usage` Cost Events and odometer history, cached 5 minutes per [[ADR-054]]. **Not stored as a fact** — per [[ADR-099]] the old persisted `t_cost_per_km` table and the manual `POST .../cost_per_km/refresh` endpoint are removed; invalidation moved to CostEvent-emit time. The cache key is anchored on the `as_of` date (`cpk:bucket:{vehicle_id}:{bucket}:{as_of}`) because a computed rate is a function of its window — planning anchors at *today*, WO close at *`wo.date`*.

### Buckets

| Bucket | Sources (`cost_type`s) | Default lookback | Notes |
|---|---|---|---|
| `fuel` | — | — | **Retired from compute.** Fuel cost is LPK × FuelPriceLog × distance per [[ADR-044]]; the analytics-only fuel figure is no longer a CPK bucket. |
| `maintenance` | `pm`, `repair`, `parts`, `maintenance` | 6 months | Credibility-weighted toward the VehicleType prior (see Calculation). |
| `tire_repair` | `tire_repair` only | 12 months | **Add-on per [[ADR-099]].** `tire_replacement` / `tire_retread` are **excluded** — their capital cost is already carried by per-mounted-tire amortization ([[ADR-058]]). Not credibility-shrunk. |

The old smoothed `tire` bucket (which absorbed all tire events) is retired. Trip-level tire cost is now **amortization ([[ADR-058]]) + `tire_repair` add-on ([[ADR-099]])** — see Tire cost below. Different windows reflect different volatility — maintenance 6-month, tire repairs 12-month because they are spiky but sparse ([[ADR-016]], [[ADR-037]]).

### Calculation

```
raw_cpk(vehicle, bucket, as_of) =
    Σ CostEvent.amount
       WHERE entity_type = vehicle AND entity_id = vehicle_id
         AND cost_classification = variable_usage
         AND cost_type ∈ bucket's types
         AND occurred_on ∈ [as_of - lookback, as_of]
    /
    Σ Work Order distance for this vehicle in same window     (km_in_window)
```

**Maintenance is credibility-weighted toward the type prior** ([[ADR-099]] §1a, Bühlmann form) — a near-zero raw rate almost always means *too few events to trust*, not *free to maintain*:

```
maintenance_cpk = Z · raw_cpk + (1 − Z) · vehicle_type.default_maintenance_per_km
Z = n / (n + K)      n = maintenance-event count in window
                     K = operator-configured prior strength (tenant setting; default 4)
km_in_window = 0  ⇒  Z = 0  (pure type default; raw rate only evaluated when km > 0)
```

`tire_repair_cpk` is **not** shrunk — there is no `default_tire_repair_per_km` prior, and a genuinely repair-free vehicle correctly contributes 0 (amortization already carries the tire's capital cost).

### Tire cost = amortization + repair add-on (ADR-099)

```
tire_cost(vehicle, on_date, distance) =
      Σ mounted tires: (current_cycle_cost ÷ current_cycle_max_mileage) × distance   ← ADR-058 amortization
    + tire_repair_cpk(vehicle, on_date) × distance                                   ← ADR-099 add-on
```

Amortization **floors to `default_tire_per_km`** when a mounted tire computes a near-0 cpk (degenerate cycle record), so a bad tire record can't silently zero out tire cost.

### Cold-start

There is **no separate cold-start branch** any more — [[ADR-099]] credibility weighting subsumes it: `n = 0` (no events) gives `Z = 0` → pure `vehicle_type.default_maintenance_per_km`, the same number the old [[ADR-032]] cold-start produced; few events → prior-dominated; many events → the computed rate is trusted. (For fuel, ADR-044 dropped `default_fuel_per_km` in favour of `default_fuel_lpk` + `default_fuel_type_id` resolved against `FuelPriceLog`.)

### What is NOT in CPK

| Cost | Where it lives |
|---|---|
| Depreciation, insurance, tax, registration | `fixed_time` rules → per-WO `fixed_cost_share` |
| Vehicle purchase (cash) | `one_off` Cost Event, cash flow only |
| Tolls, parking, port fees | `one_off` events with `work_order_id` → per-WO `events_cost` ([[ADR-015]]) |
| Driver salary, per-trip, per-km | [[Driver Salary]] Cost Rule + [[Driver Rate]] |
| Office overhead | `fixed_time` rules with `entity_type=user` or `facility` → Monthly Operational Cost |
| Sub-contract payout | `one_off` event tagged with `work_order_id` → per-WO `events_cost`, branched per [[ADR-029]] |

---

## View 3 — Monthly Operational Cost (overhead)

The complement of per-WO cost. Costs of running the business that are NOT allocated to specific Work Orders — office salaries, rent, utilities, fleet-wide subscriptions. See [[Monthly Operational Cost]].

```
monthly_operational_cost(month) =
    Σ active CostRule (entity_type ∈ {user, facility}, cost_classification=fixed_time)
        prorated to days in month
  + Σ CostEvent (entity_type ∈ {user, facility}, cost_classification=one_off)
        WHERE occurred_on ∈ month
```

Notice the filter is **both** `entity_type` AND `cost_classification`. This avoids accidentally including per-WO incidentals (which have `entity_type=vehicle`) or vehicle purchase events (which have `cost_classification=one_off` but `entity_type=vehicle`).

The two views (per-WO + Monthly Operational) are deliberately disjoint. Vehicle purchase / disposal cash flows live in **neither** — those are pure cash-flow events surfaced only in the accounting export ([[ADR-005]]).

---

## View 4 — Actual Cost (fuel-derived per-WO override)

Per [[ADR-043]] as amended by [[ADR-097]], when [[Fuel Log]] data brackets a closed WO cleanly, a daily cron generates an [[Actual Cost]] row that **overwrites** `wo.cost`. The bracket is now **full-tank-to-full-tank**, and litres/cost are **summed across every refill in the interval** — not read off the single boundary refill:

```
F1 = latest  full_tank=true FuelLog with odometer, refilled_at ≤ wo.driving_started_at
F2 = earliest full_tank=true FuelLog with odometer, refilled_at ≥ wo.work_ended_at
     (a WO with no full-tank refill on a side is skipped this pass — re-evaluated next pass)

interval = (F1, F2]                       all active FuelLogs after F1 up to & including F2
                                          (intermediates need not be full-tank or carry odometer)
litres_consumed     = Σ liters over interval
interval_cost       = Σ amount_thb over interval
avg_price_per_liter = interval_cost / litres_consumed
fuel_efficiency_kmpl = (F2.odometer − F1.odometer) / litres_consumed
estimated_liters    = WO.distance / fuel_efficiency_kmpl
actual_fuel_cost    = estimated_liters × avg_price_per_liter

wo.cost ← actual_fuel_cost
        + cpk_maintenance × wo.distance     (ADR-099 credibility-weighted)
        + tire_cost                         (ADR-058 amortization + ADR-099 repair add-on)
        + fixed_cost_share
        + driver_cost
        + events_cost
```

Only the WO whose odometer span falls **entirely inside** the interval is costed. Tire and maintenance still come from the (now compute-on-read) rates; only fuel is replaced. Sub-contract WOs are excluded. ActualCost rows are versioned (`active` / `superseded`); re-running the cron creates a new row and supersedes the old. Manual override available when bracket FuelLogs don't exist (cash refills, lost receipts).

---

## View 5 — Cash Flow / Accounting Export

Classification-agnostic dump for finance reconciliation. Sums all entries by `occurred_on` (events) or `effective_from` (rules) regardless of classification. Includes the things the operational and overhead views deliberately exclude — vehicle purchase, disposal sale, write-offs.

This is the only view where the 1M vehicle purchase actually shows up as a 1M event. Every other view sees only the daily depreciation rule that the purchase auto-created.

---

## Scenarios — From Real Event to Cost Numbers

Each scenario walks from the human-level event through the ledger writes to the views the cost shows up in.

### Scenario 1 — Buy a vehicle (1,000,000, 5-year life)

Per [[ADR-004]]:

```
1. CostEvent (cash-flow record):
     entity_type=vehicle, entity_id=V1
     cost_type=purchase, classification=one_off
     amount=1,000,000, occurred_on=2026-05-05

2. CostRule (depreciation, the operational cost):
     entity_type=vehicle, entity_id=V1
     cost_type=depreciation, classification=fixed_time
     amount=547.70, frequency=daily, proration_strategy=none
     effective_from=2026-05-05, effective_until=2031-05-04
```

Where it shows up:

| View | What it sees |
|---|---|
| Cash flow / accounting | 1,000,000 on 2026-05-05 |
| Per-WO `fixed_cost_share` | 547.70/day (split across that day's WOs) — every day from 2026-05-05 onward |
| Cost Per Km | Nothing (purchase is `one_off`, not `variable_usage`) |
| Monthly Operational Cost | Nothing (entity_type=vehicle, not user/facility) |

After 5 years the depreciation rule expires naturally. Vehicle's `fixed_cost_share` drops (other rules — insurance, tax — may still run).

### Scenario 2 — Buy insurance (Vehicle Document, 24,000 / 12 months)

Per [[ADR-042]], creating a [[Vehicle Document]] auto-creates the Cost Rule:

```
VehicleDocument:
  vehicle_id=V1, doc_type=insurance, doc_number=...
  issued_date=2026-04-01, expiry_date=2027-03-31
  cost_amount=24,000, cost_frequency=yearly

→ auto-created CostRule:
  entity_type=vehicle, entity_id=V1
  cost_type=insurance, classification=fixed_time
  amount=24,000, frequency=yearly, proration_strategy=daily_prorate
  effective_from=2026-04-01, effective_until=2027-03-31
```

Daily share for any WO date in that window: `24,000 / 365 ≈ 65.75/day`.

Renewal closes the old rule on the new doc's `issued_date - 1` and inserts a new rule. The two rules tile cleanly — per-WO lookups always find exactly one active rule on any given date.

### Scenario 3 — Driver gets a raise (30,000 → 35,000 effective 2027-04-01)

Per [[ADR-001]] and [[Integration — Driver × Cost Ledger]]:

```
1. UPDATE existing CostRule SET effective_until=2027-03-31
     (entity_type=driver, entity_id=DRV-002, cost_type=salary, amount=30,000)

2. INSERT new CostRule:
     entity_type=driver, entity_id=DRV-002
     cost_type=salary, classification=fixed_time
     amount=35,000, frequency=monthly, proration_strategy=daily_prorate
     effective_from=2027-04-01
```

Past WOs in March still resolve to 30,000 by date. April WOs see 35,000. The at-most-one-open-rule constraint prevents a careless second-rule insertion that would silently double-charge.

### Scenario 4 — Driver runs an 8-hour WO with helper

`DRV-002` (main) salary 30,000/mo, `DRV-007` (helper) salary 22,000/mo, on a WO with duration `wo.work_ended_at - wo.driving_started_at = 28,800 seconds` (8h). Date 2026-05-15 (May has 31 days). Distance 220 km.

```
DRV-002 (main):
  salary_share = (30,000 / 31) × (28,800 / 28,800)        = 967.74
  per_trip default main = 500
  per_km   default main = 2.5  →  2.5 × 220               = 550.00
  per_trip customer-scope match? assume yes, customer=CUS-009 rate=750 (overrides 500)
  contribution = 967.74 + 750 + 550 = 2,267.74

DRV-007 (helper):
  salary_share = (22,000 / 31) × 1.0                      = 709.68
  per_trip default helper = 200
  per_km default helper = 1.5 × 220                       = 330.00
  contribution = 709.68 + 200 + 330 = 1,239.68

WO.driver_cost = 2,267.74 + 1,239.68 = 3,507.42
```

If this driver runs another 4-hour WO same day, that WO's `salary_share` for DRV-002 is `967.74 × (14,400 / 28,800) = 483.87`. Total daily salary allocated across both WOs: 967.74 + 483.87 = 1,451.61. The `daily_share` value 967.74 was derived from monthly/days, not from "1.0-day share fixed", so this is overtime (>1.0 daily share) — falls out naturally per [[ADR-019]].

### Scenario 5 — Fuel refill (driver mobile app)

Driver fills 60 litres for 1,800 baht at 2026-05-12 17:30. Vehicle V1, odometer 122,450 km.

```
1. INSERT FuelLog:
     vehicle_id=V1, driver_id=DRV-002, refilled_at=2026-05-12 17:30
     liters=60, amount_thb=1,800, odometer_km=122,450

2. INSERT CostEvent (auto, per Integration — Fuel Log × Cost Ledger):
     entity_type=vehicle, entity_id=V1
     cost_type=fuel, classification=variable_usage
     amount=1,800, occurred_on=2026-05-12
     source_type=fuel_log, source_ref=fuel_log_id
```

Where it shows up:

| View | What it sees |
|---|---|
| Cost Per Km — `fuel` bucket | The event contributes to the analytics-only fuel CPK figure; **NOT consulted at WO compute** per [[ADR-044]]. |
| Per-WO compute (live path) | Fuel cost computed from `LPK × FuelPriceLog.price_at(wo.date) × wo.distance` — independent of this fuel event. |
| Actual Cost cron | Iff this FuelLog is one of two refills bracketing a completed WO with odometer captured, this fuel data drives the actual fuel cost computation that overwrites `wo.cost` per [[ADR-043]]. |
| Cash flow | 1,800 on 2026-05-12 |

Note the asymmetry — a fuel-log event is a `variable_usage` Cost Event in the ledger, but the live per-WO formula doesn't use it directly; the LPK × price path is what feeds `variable_cost`. Fuel events still get persisted because (a) Actual Cost cron uses them, (b) cash flow needs them, (c) the analytics fuel CPK lives off them.

### Scenario 6 — Maintenance Order closes with multi-fix items

[[Vehicle]] V12, a [[Maintenance Order]] closes 2026-04-22 with three [[Maintenance Order Item]]s:

| Item | fix_type | resolution | resolved_price |
|---|---|---|---|
| 1 | `pm` | oil + filter | 2,500 |
| 2 | `breakdown` | ABS sensor | 4,800 |
| 3 | `tire` (replace) | front-left tyre | 8,200 |

Per [[Integration — Vehicle Maintenance × Cost Ledger]], one event per item:

```
CostEvent: vehicle=V12, cost_type=pm,                classification=variable_usage, amount=2,500, bucket=maintenance
CostEvent: vehicle=V12, cost_type=repair,            classification=variable_usage, amount=4,800, bucket=maintenance
CostEvent: vehicle=V12, cost_type=tire_replacement,  classification=variable_usage, amount=8,200, bucket=tire
```

Maintenance bucket sees +7,300; tire bucket sees +8,200 — independent CPK signals. A naive "total maintenance" rollup would have lumped 15,500 under one number and obscured the breakdown.

If item 4 had been `fix_type=accident` mid-trip on WO-77, the event would have looked different:

```
CostEvent: vehicle=V12, cost_type=accident, classification=one_off, amount=...,
           work_order_id=WO-77, bucket=excluded-from-CPK
```

The `one_off` classification keeps the accident cost out of the long-term smoothed rates. The `work_order_id` makes it a per-WO incidental that shows up on WO-77's `events_cost`. If the insurance later pays out, a second event with the same `cost_type` and a **negative** `amount` records the recovery — net cost in any sum is gross repair − recovery ([[ADR-018]]).

### Scenario 7 — Toll on the road (per-WO incidental)

Driver pays a 50 baht toll mid-trip on WO-101, vehicle V3. App captures it:

```
INSERT CostEvent:
  entity_type=vehicle, entity_id=V3
  cost_type=toll, classification=one_off
  amount=50, occurred_on=2026-05-15
  work_order_id=WO-101
  source_type=mobile_entry
```

Where it shows up:

| View | What it sees |
|---|---|
| WO-101 `events_cost` | +50 |
| Vehicle V3 history | +50 (entity_id=V3 still preserved) |
| Cost Per Km | Nothing (`one_off`, not `variable_usage`) |
| Monthly Operational Cost | Nothing (`entity_type=vehicle`, not user/facility) |

A later refund of the toll (operator records 50 baht came back): same shape, `amount=-50`. WO-101's `events_cost` net = 0.

### Scenario 8 — Hire an office controller (35,000 / month)

Per [[Integration — User × Cost Ledger]]:

```
INSERT CostRule:
  entity_type=user, entity_id=USR-101
  cost_type=salary, classification=fixed_time
  amount=35,000, frequency=monthly, proration_strategy=daily_prorate
  effective_from=2026-03-01
```

Where it shows up:

| View | What it sees |
|---|---|
| Per-WO cost | **Nothing** — entity_type=user is excluded from every WO cost term |
| Monthly Operational Cost | Office salary line, prorated by days_in_month |
| Cash flow | Daily share by date |

Office staff (controller, planner, accountant, owner) are deliberately not allocated to per-WO cost ([[ADR-013]]). Their work spans planning and customer relations — there's no honest allocation key to a specific trip. Real cost, but a business-level cost.

### Scenario 9 — Sub-contracted Work Order

WO-205 assigned to a sub-contracted Vehicle (`Subcontractor SC-1, vehicle_type=22-wheel`). VRP planner used [[Subcontractor Rate]] to estimate `~25,000` for VRP. After the trip closes, partner invoices 24,500.

Controller records:

```
INSERT CostEvent:
  entity_type=vehicle, entity_id=<sub-contracted Vehicle row for SC-1, 22-wheel>
  cost_type=subcontract_payout, classification=one_off
  amount=24,500, occurred_on=<wo.work_ended_at::date>
  work_order_id=WO-205
```

Per [[ADR-029]]:

```
WO-205.cost  =  events_cost
             =  subcontract_payout (24,500)
              + any other one_off events tagged with work_order_id=WO-205 (tolls, etc.)
```

No `fixed_cost_share` (no rules attached to partner truck on our books), no `variable_cost` (no CPK consulted), no `driver_cost` (`WorkOrderDriver.driver_id IS NULL`, salary share skipped).

### Scenario 10 — VRP merges 6 OrderLines into 2 WOs, then re-plans next morning

`Customer A` ran 6 OrderLines covering `Service Bkk→Cnx`. VRP merged 3 into WO-300 (vehicle V1) and 3 into WO-301 (vehicle V2). Next morning, one OrderLine on WO-301 fails delivery; per [[ADR-010]] it migrates to WO-310.

The cost back-flow ([[ADR-023]]):

```
For each OrderLocation in those 6 OrderLines:
    Find WoSes pointing at this OrderLocation (≥1; >1 if migrated)
    OrderLocation.cost = Σ wos.cost across all WoSes

OrderLine.cost = Σ OrderLocation.cost (its OLs)
```

The migrated OrderLocation has two WoSes: one on WO-301 (status `migrated`, partial leg cost) and one on WO-310 (status `done`, completing-leg cost). The sum is the true cost incurred to complete that drop.

Customer A's monthly per-route P&L on `Bkk→Cnx`:

```
Σ OrderLine.revenue WHERE service_id=SVC-Bkk-Cnx AND order.customer=A AND order.completed_at ∈ month
Σ OrderLine.cost    same filter
margin = revenue − cost
```

Both numbers are well-defined regardless of how VRP shuffled the trips — the cost ride back through WoS → OrderLocation → OrderLine, and revenue lives statically on Order/OrderLine. VRP-stable per [[ADR-006]].

### Scenario 11 — Vehicle disposed for 200,000 (book value 400,000 remaining)

Per [[ADR-018]]:

```
1. Close depreciation rule:
     UPDATE CostRule SET effective_until=2026-09-30
       WHERE entity_id=V1 AND cost_type=depreciation

2. Record sale (negative = money in):
     INSERT CostEvent:
       entity_type=vehicle, entity_id=V1
       cost_type=disposal_sale, classification=one_off
       amount=-200,000, occurred_on=2026-09-30

3. Optional explicit write-off (operator's accounting choice):
     INSERT CostEvent:
       entity_type=vehicle, entity_id=V1
       cost_type=write_off, classification=one_off
       amount=400,000, occurred_on=2026-09-30
       note="Unrecovered book value at disposal"
```

`SUM(amount)` over V1's lifetime: original purchase 1,000,000 + accumulated depreciation rules' contribution to expense + (optional) write_off 400,000 + disposal_sale (-200,000). Net economic loss reconciles. Without the optional write_off, depreciation simply stops and the loss is implicit in the absence of further accruals.

### Scenario 12 — Erroneous fuel entry corrected

Original fuel log was 2,000 baht; correct value is 1,800. Per [[ADR-017]]:

```
1. INSERT CostEvent (reverse the original):
     entity_type=vehicle, entity_id=V1
     cost_type=fuel, classification=variable_usage
     amount=-2,000, occurred_on=<same as original>
     source_type=reversal, source_ref=<original event id>

2. INSERT CostEvent (corrected value):
     entity_type=vehicle, entity_id=V1
     cost_type=fuel, classification=variable_usage
     amount=1,800, occurred_on=<same as original>
     source_type=correction, source_ref=<original event id>

3. UPDATE FuelLog SET status=deleted (or amend the original FuelLog row in place; the source-of-truth ledger reconciles via the three CostEvent rows regardless)
```

Three CostEvent rows: +2,000, -2,000, +1,800. `SUM` reconciles to 1,800. Analytics fuel CPK (if anyone's reading it) recomputes correctly because the bucket sums net amount. Same for cash flow.

---

## What feeds CPK (and what doesn't)

CPK is the most-misunderstood view because the bucket logic depends entirely on `cost_classification`. The rules:

| Goes into CPK? | Why |
|---|---|
| ✓ `variable_usage` Cost Events on a vehicle | The whole point of CPK — smooth lumpy spend into a per-km rate |
| ✗ `fixed_time` Cost Rules | Already handled as `fixed_cost_share` per WO; smoothing them into CPK would double-count |
| ✗ `one_off` Cost Events with `work_order_id` set | Per-WO incidentals are charged to that WO via `events_cost`, never smoothed |
| ✗ `one_off` Cost Events without `work_order_id` (purchase, disposal, write-off) | Cash-flow only, not operational; would catastrophically distort the rate (1M purchase ÷ 28k km = 35.71 baht/km spike) |
| ✗ Driver salary, per-trip, per-km | Driver-attributed, not vehicle-attributed; lives in `driver_cost` |
| ✗ Office salary, rent | Wrong `entity_type` (`user` / `facility`), excluded by filter |
| ✗ Sub-contract `subcontract_payout` event | `one_off` + `work_order_id` set; goes to `events_cost` |
| ✗ Fuel events | Persisted as `variable_usage`, but the live WO compute path uses LPK × FuelPriceLog instead per [[ADR-044]]. The fuel CPK still computes for analytics. |

```
cpk(vehicle, bucket, as_of) =
    Σ CostEvent.amount
       WHERE entity_type='vehicle'
         AND entity_id=vehicle_id
         AND cost_classification='variable_usage'
         AND cost_type IN bucket's cost_types
         AND occurred_on BETWEEN (as_of - lookback) AND as_of
    /
    Σ WorkOrder.distance_actual_km
       WHERE vehicle_id=vehicle_id
         AND date BETWEEN (as_of - lookback) AND as_of

  fall back to vehicle.vehicle_type.default_<bucket>_per_km when numerator empty (ADR-032)
```

---

## Where else the primitives are used (beside per-WO calc)

The two primitives are the single source of truth for **every** managerial cost view in the platform. Per-WO cost is the most prominent consumer but not the only one.

| Consumer | Reads | Purpose |
|---|---|---|
| Per-WO cost ([[ADR-023]]) | Rules + Events + CPK derivation | Operational trip cost; route P&L |
| Cost-back to OrderLine ([[ADR-023]]) | Per-WO cost re-aggregated through WoS join | Per-route, per-customer profitability — VRP-stable |
| [[Cost Per Km]] | `variable_usage` events on vehicles + km from WOs | Smoothed per-km rate for VRP and quotation comparison |
| [[Monthly Operational Cost]] | `fixed_time` rules + `one_off` events on `entity_type ∈ {user, facility}` | Overhead reporting (office salaries, rent, utilities) |
| [[Actual Cost]] cron ([[ADR-043]]) | FuelLog brackets + ledger primitives at snapshot moment | Per-WO override that replaces fuel CPK with measured fuel; overwrites `wo.cost` |
| Cash flow / accounting export ([[ADR-005]]) | All Rules + all Events by `occurred_on` / `effective_from`, classification-agnostic | Reconciliation with the external accounting books — includes purchase/disposal that operational views exclude |
| Vehicle TCO dashboard | All Rules + all Events for a vehicle | "What did this truck cost us, lifetime?" — depreciation accruals + maintenance + fuel + tire + disposal recovery |
| Driver compensation endpoint (mobile) | Driver salary rule + DriverRate + closed WOs | Live "what have I earned this month" view per [[Integration — Driver × Cost Ledger]] |
| Per-tire CPK ([[ADR-037]]) | Tire-bucket events filtered by `source_ma_order_item.tire_id` ÷ km mounted | Tire brand/model performance, replacement decisions |
| Vehicle utilization dashboard | Driver salary rules + WO duration_seconds | "Idle hours" — daily share that wasn't allocated to any WO |
| Quotation pricing-vs-cost comparison | CPK + driver rates + fixed share at planning time | Pre-trip estimate of margin for accept/decline |
| `Problem` scanner ([[ADR-041]]) | VehicleDocument expiry dates | Compliance reminders — uses the `effective_until` on auto-created CostRules |

The single-ledger design means a new view is built by writing a new query against the same two tables; no new schema, no migration of existing facts.

---

## Quick Reference

### Primitives Cheat Sheet

```
Rule  ⇨  ongoing  $/period   ⇨  fixed_time         ⇨ vehicle/driver fixed (per-WO) | user/facility (overhead)
Event ⇨  one-shot $          ⇨  variable_usage     ⇨ vehicle (CPK) — fuel, maint, tire
                             ⇨  one_off + WO_id    ⇨ per-WO events_cost — toll, parking, subcontract_payout
                             ⇨  one_off, no WO_id  ⇨ cash-flow only — purchase, disposal, write-off, bonus
```

### Field Routing Cheat Sheet

```
classification    entity_type      work_order_id    →  Lands in
─────────────     ───────────      ─────────────       ──────────────────────────
fixed_time        vehicle          —                   per-WO fixed_cost_share
fixed_time        driver           —                   per-WO driver_cost (salary share)
fixed_time        user, facility   —                   Monthly Operational Cost
variable_usage    vehicle          —                   Cost Per Km (bucket)
one_off           vehicle          set                 per-WO events_cost
one_off           vehicle          null                Cash flow only (purchase, disposal)
one_off           driver           set                 per-WO events_cost (rare — bonus tied to a WO)
one_off           user, facility   —                   Monthly Operational Cost
```

### Compute Order at WO close

1. Resolve driver salary rule(s) on `wo.date` and compute duration share.
2. Resolve [[Driver Rate]] per stop (most-specific scope) and sum per_trip + per_km × distance per driver, per role.
3. Compute `cpk_maintenance(vehicle, wo.date)` and `cpk_tire(vehicle, wo.date)` via lookback window or Vehicle Type default.
4. Compute fuel cost = `LPK × FuelPriceLog.price_at(wo.date) × wo.distance` ([[ADR-044]]).
5. Sum vehicle's `fixed_time` rules active on `wo.date`, prorate to daily, share by distance ratio if vehicle ran multiple WOs that day.
6. Sum `one_off` Cost Events `WHERE work_order_id = WO.id`.
7. `WO.cost = fixed_cost_share + variable_cost + driver_cost + events_cost`.
8. Persist `WO.cost` and per-stop `wos.cost` for OrderLine roll-up.
9. (Daily, async) Actual Cost cron checks for FuelLog-bracketed WOs and may overwrite `wo.cost` per [[ADR-043]].

---

## Related

- [[Model — Order to Work Order Chain]] — the data spine the cost back-flow rides
- [[Cost Ledger — Overview]]
- [[Cost Rule]] · [[Cost Event]] · [[Cost Per Km]] · [[Actual Cost]]
- [[Monthly Operational Cost]]
- [[Driver Salary]] · [[Driver Rate]]
- [[Integration — Order × Cost Ledger]]
- [[Integration — Driver × Cost Ledger]]
- [[Integration — Fuel Log × Cost Ledger]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
- [[Integration — User × Cost Ledger]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-002 — Compute on Read, Cache When Needed]]
- [[ADR-003 — Month-by-Month Proration]]
- [[ADR-004 — Vehicle Purchase Depreciation Spread]]
- [[ADR-005 — Finance vs Operations Cost Views]]
- [[ADR-013 — Driver as Cost Entity, Not Employee]]
- [[ADR-014 — Cost Classification]]
- [[ADR-015 — Per-WO Cost Events]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-017 — Append-Only CostEvents]]
- [[ADR-018 — Negative Amounts and Disposal]]
- [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]]
- [[ADR-042 — Vehicle Document Auto-Creates CostRule]]
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]]
