# Driver Rate

#concept #module/driver-mgmt #module/cost-ledger #status/active

> Compensation rate for a [[Driver]], parameterized by role, pay basis, and scope.

## Definition

A Driver Rate defines how much a Driver is paid for a given context. Rates are stored separately from the Driver record so they can change over time via close-and-replace ([[ADR-001 — Close and Replace, Never Mutate]]) and so the same Driver can earn different amounts depending on which role they fill, which route they run, or which customer they serve.

Monthly base salary is tracked as a sibling concept (see [[Integration — Driver × Cost Ledger]]); Driver Rate covers per-trip and per-km compensation only.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `rate_id` | string | Unique identifier |
| `driver_id` | string | Linked [[Driver]] |
| `role` | enum | `main` / `helper` |
| `pay_basis` | enum | `per_trip` / `per_stop` / `per_km` |
| `scope` | enum | `default` / `service` / `customer` |
| `service_id` | string | Set when `scope=service`, else NULL. References [[Service]] (per-customer named route). |
| `customer_id` | string | Set when `scope=customer`, else NULL |
| `rate` | decimal | Amount in baht |
| `effective_from` | date | Inclusive |
| `effective_until` | date | Inclusive, NULL = open |

## Pay basis & scope matrix (locked 2026-05-13)

| Pay basis | DEFAULT | SERVICE | CUSTOMER | Granularity |
|---|---|---|---|---|
| `per_trip` | ✅ | ❌ blocked | ❌ blocked | Atomic — once per WO |
| `per_stop` | ✅ | ✅ | ✅ | Per stop (DONE / FAILED only) |
| `per_km` | ✅ | ✅ | ✅ | Per stop × `distance_actual_km` |

**Why `per_trip` is DEFAULT-only:** per-trip is one flat amount per WO. A WO can span multiple customers or services (multi-customer "milk run"), so a customer-scoped or service-scoped per-trip rate would be ambiguous — there'd be no single trip-rate to apply. The system enforces this at rate-creation time (`driver_service._validate_pay_basis_scope`).

For variable per-context pay, use `per_stop` (or `per_km`) — each stop carries its own OrderLine context, so scope resolves naturally per stop.

## Resolution Order

For `per_stop` and `per_km`, resolved **per stop** by **most-specific-wins**:

```
1. customer_id matches the stop's OrderLine.order.customer_id  → customer-scope rate
2. else service_id matches the stop's OrderLine.service_id      → service-scope rate
3. else                                                         → default-scope rate
4. else                                                         → no rate, contributes 0
```

For `per_trip`, only the **default-scope rate** is consulted (the constraint above guarantees no other scope can exist for this pay_basis):

```
get_open_rate(driver, role, per_trip, scope=DEFAULT)
```

Resolution is **override**, not stacking. A customer-scope rate of 7 fully replaces a default-scope rate of 5; the result is 7, not 12.

## Per-trip / per-stop / per-km semantics

- **per_trip** — flat amount per WO. Fires **once per driver** if the WO has any stop in `DONE` or `FAILED` status. PLANNED / CANCELLED / MIGRATED stops do not trigger it.
- **per_stop** — flat amount per stop visited. Fires **once per stop** in `DONE` or `FAILED`. Scope resolves per stop.
- **per_km** — `rate × stop.distance_actual_km` per stop in `DONE` or `FAILED`. Scope resolves per stop.

A driver may have any combination of these active concurrently; all matching rates contribute to compensation on the same WO.

## Per-WO override (locked 2026-05-13)

Operators can override a driver's WO pay at assignment time with a **lump-sum amount + reason** stored on `WorkOrderDriver`:

```
WorkOrderDriver
  rate_override_amount  Numeric(14, 4) nullable
  rate_override_reason  Text           nullable
```

**Semantics:** when `rate_override_amount` is set (including `0`), it **replaces all rate-book accrual** (per_trip + per_stop + per_km combined) for that driver on that WO. Salary share is unaffected. `rate_override_reason` is required whenever the amount is set.

**Pay formula:**
```
driver_pay_on_wo =
    salary_share
  + ( rate_override_amount  if rate_override_amount IS NOT NULL
      else  per_trip_accrual + per_stop_accrual + per_km_accrual )
```

**Edit window:** the override can be set / changed / cleared up until the WO reaches a terminal status (`COMPLETED`, `CLOSED_PARTIAL`, `CANCELLED`). After that, corrections happen via a payout adjustment line ([[ADR-051]]).

**Why this exists:** without an override, special one-off deals could only be corrected on the payout draft, meaning `work_order.cost` (its `driver_cost` term) and the finance dashboards that read it showed wrong driver cost for the gap between WO close and payout draft. With bi-weekly to monthly payout cadence, that window matters. With the override in place, `work_order.cost` is correct from the moment the WO closes.

> **Note (ADR-141):** driver pay is **never** written to the cost ledger (`t_cost_event`). It is the computed `driver_cost` component of `work_order.cost`, snapshotted into [[Driver Payout]] lines at payout-draft time. Earlier wording here referred to `t_cost_event`; that was inaccurate — see [[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]].

**Why a single lump sum and not per-basis (per_trip / per_stop / per_km separately):** operators communicate special deals as "this driver gets X for this trip," not as a per-basis breakdown. One field matches the operational reality and avoids three new code paths.

**API:**
- Set at assign time: include `rate_override_amount` + `rate_override_reason` in `POST /api/work_orders/<id>/drivers`.
- Set / update / clear later: `PATCH /api/work_order_drivers/<wod_id>/rate_override` with `{amount, reason}`. `amount=null` clears the override.
- Set at WO creation ([[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] §5): `POST /api/orders/<id>/create_work_orders` (the [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract|ADR-112]] chaining endpoint) accepts `rate_override_amount` + `rate_override_reason` in the body — requires `driver_id` in the same body; reason required whenever the amount is set; amount may be `0`. Threaded onto the created main `WorkOrderDriver`; same semantics as above.

**Audit:** `created_by` / `updated_by` on `WorkOrderDriver` (AuditMixin) plus the explicit reason field give the paper trail.

## WO-status semantics (locked 2026-05-13)

What happens to per-trip / per-stop / per-km on edge-case WO closures:

| Scenario | per_trip | per_stop | per_km |
|---|---|---|---|
| Cancelled before driving (all stops `PLANNED → CANCELLED`) | 0 | 0 | 0 |
| Cancelled mid-trip (some `DONE` / `FAILED`, rest `CANCELLED`) | full rate once | sum over `DONE`/`FAILED` stops | sum over `DONE`/`FAILED` stops × distance |
| `CLOSED_PARTIAL` (some `DONE`/`FAILED`, rest `MIGRATED`) | full rate once | sum over `DONE`/`FAILED` stops | sum over `DONE`/`FAILED` stops × distance |
| Migrated WO (new WO from `CLOSED_PARTIAL`) | full rate once **when this WO closes** | sum over its own `DONE`/`FAILED` stops | sum over its own `DONE`/`FAILED` stops × distance |
| `COMPLETED`, all stops `FAILED` | full rate once (driver did the trip) | sum over all (`FAILED` counts) | sum over all × distance |

Key principles:

1. **Driver paid for work attempted, not work succeeded.** `DONE` and `FAILED` both count — the driver drove out, regardless of whether the delivery completed.
2. **No double-counting on migration.** When an in-progress WO splits, the closed WO pays its `per_trip` once over its own touched stops; the migrated WO pays its own `per_trip` once over its own touched stops when it closes. Two trips, two payments.
3. **`MIGRATED` stops don't pay anything on the source WO** — they belong to the new WO now.

## Role Differentiation

Helper rates and main rates are stored as separate rows. A driver who works as `main` on WO-A and `helper` on WO-B gets:

- WO-A: `main` rates resolved
- WO-B: `helper` rates resolved

Monthly salary is **not** role-differentiated — see [[Integration — Driver × Cost Ledger]].

## Close and Replace

Rate changes follow [[ADR-001 — Close and Replace, Never Mutate]]:

```
Existing rate: per_trip / main / default = 500, effective_from=2025-01-01, effective_until=NULL

Raise to 600 effective 2026-05-01:
  1. UPDATE existing SET effective_until=2026-04-30
  2. INSERT new SET rate=600, effective_from=2026-05-01, effective_until=NULL
```

Past Work Orders continue to resolve to the historical rate by date.

## Examples

```
DriverRate(driver=DRV-001, role=main,   basis=per_trip, scope=default,                              rate=500)
DriverRate(driver=DRV-001, role=helper, basis=per_trip, scope=default,                              rate=200)
DriverRate(driver=DRV-001, role=main,   basis=per_km,   scope=default,                              rate=2.5)
DriverRate(driver=DRV-001, role=main,   basis=per_stop, scope=default,                              rate=80)
DriverRate(driver=DRV-001, role=main,   basis=per_stop, scope=customer, customer_id=CUS-009,        rate=120)
DriverRate(driver=DRV-001, role=main,   basis=per_km,   scope=service,  service_id=SVC-A-bkk-cnx,   rate=3.0)
```

For a WO with DRV-001 as main, 3 stops all `DONE`:
- 2 stops for `Customer CUS-009` (140 km, 90 km) on Service `SVC-A-bkk-cnx`
- 1 stop for some other customer (50 km) on a different service

Resolved pay:
- **per_trip**: ฿500 — fired once, DEFAULT scope (CUS-009 / SVC-A scopes don't apply to per_trip).
- **per_stop**: ฿120 + ฿120 + ฿80 = **฿320** — CUS-009 stops use customer-scope ฿120; the other stop falls to default ฿80.
- **per_km**: (140 + 90) × ฿3.0 + 50 × ฿2.5 = **฿815** — SVC-A stops use service-scope ฿3.0; other stop falls to default ฿2.5.

Total trip pay = ฿500 + ฿320 + ฿815 = **฿1,635** (plus salary share).

## Operator UI

CRUD for all three scopes lives on the **driver detail page** (`/employee/employee_detail/:driver_id`), under the "อัตราคนขับ" (Driver Rates) section:

- **Add rate** — operator picks role + pay_basis + scope. Scope=CUSTOMER reveals a customer search dropdown; scope=SERVICE reveals a service search dropdown. Both use paginated search (per_page=10, debounced 300ms).
- **Replace rate** — opens the same modal pre-filled; role/pay_basis/scope/customer/service are read-only (replace only changes amount + effective dates per [[ADR-001]]). Requires `close_on` date for the old rate.
- **Close rate** — inline date-prompt; sets `effective_until` without creating a new rate.
- **Filter** — toggle to show only currently-active rates.

Server-side validation rejects duplicate open rates for the same `(driver, role, pay_basis, scope, service_id, customer_id)` tuple — operator must close the existing rate before creating a different-amount one.

## Related

- [[Driver]]
- [[Service]] — service-scope rates attach here ([[ADR-020]] makes Services per-customer)
- [[Work Order Driver]] — supplies role per WO
- [[Work Order]] — supplies WO context
- [[Work Order Stop]] — per-stop resolution unit
- [[Order Line]] — supplies service_id and (transitively) customer_id
- [[Integration — Driver × Cost Ledger]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-020 — Service Is Per-Customer]]
- [[ADR-025 — DriverRate route_id Renamed to service_id]]
