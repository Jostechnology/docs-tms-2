# Driver Payout

#module/billing #status/active

> The payroll flow. Each pay period (typically a calendar month) generates one [[Driver Payout]] document per driver, summing salary share + per-trip / per-stop / per-km earnings + adjustments. Settled by outbound [[Payment]]; corrections via adjustment lines on the next period.

> **[[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]]** amends the line taxonomy: `per_stop` is now a first-class line type (previously accrued into `work_order.cost` but dropped at payout), amounts are signed by convention (negative = deduction), and ADR-141 §3 defines the contract for adding future typed earning/deduction sources (KPI, fuel-saving, …).

## Source contract

Driver Payout pulls from two existing sources:

1. **Salary** — [[Cost Rule]] rows with `cost_type = salary` for the driver, prorated per [[ADR-019 — Driver Salary Allocation by Duration Share]] for the days within period the driver was on the roster (`effective_from..effective_until` window intersected with payout period).

2. **Trip earnings** — [[Driver Rate]] rows for the driver, applied per WO they worked in the period. For each WO with this driver:
   - `per_trip` rate → 1× line for the WO
   - `per_stop` rate → one line per WO: `rate × (count of payable stops)`, payable = status ∈ {`DONE`, `FAILED`, `DONE_PARTIAL`} (ADR-141)
   - `per_km` rate → `wo.total_distance_actual_km × rate` line for the WO

   **Scope is DEFAULT only (v1).** The payout path resolves all three bases from [[Driver Rate]] at DEFAULT scope; it does not yet apply customer/service-scoped rates, and `per_km` uses the WO-total distance. So the payout reconciles with the `driver_cost` term of `work_order.cost` only for DEFAULT-scoped drivers — see [[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]] §1 limitation.

Both are computed-on-read at draft creation. **Correction (ADR-141):** earlier wording here said the payout "does not re-derive — it snapshots the per-WO driver-cost components." In the current implementation the payout **does re-derive** trip pay from [[Driver Rate]] (DEFAULT scope) rather than reading `work_order.cost`, which is why scoped rates can diverge. The immutable snapshot is taken at *issue* (per [[ADR-051]]), not at compute.

## Eligibility

A WO contributes to a driver's payout when:

- The driver is on the WO (as `main` or `helper`) with at least one open period (`removed_at = NULL` OR `removed_at` falls within payout period)
- The WO's `closed_at` falls within the payout period
- The WO is not already on an issued (or open-draft) `DriverPayoutLine`

Salary contribution requires:
- An active `CostRule(driver, type=salary)` overlapping the payout period
- Driver has not been fully removed from roster for the period

The operator picks driver + period (typically a month); the system computes the lines and shows the draft.

## Lifecycle

```
[Pick driver + period]
    ↓ operator
System computes:
    - salary share: CostRule.amount × (days_in_period_on_roster / days_in_period)
    - per-trip lines: one per WO this driver was on, where rate.pay_basis=per_trip
    - per-km lines: one per WO this driver was on, where rate.pay_basis=per_km
    - adjustments from prior periods (manually added)
    ↓ "Create Draft Payout"
DriverPayout (draft)
    ├─ Lines as computed
    ├─ subtotal = total = Σ lines
    ↓ operator may add adjustment lines, edit notes
    ↓ "Issue"
DriverPayout (issued)
    ├─ payout_code generated
    ├─ issued_at = now
    ├─ scheduled_date = when payroll will run (default = month-end + N days)
    ↓ payroll runs
Payment(direction=outbound, document_type=driver_payout, ...)
    ├─ paid_amount catches up → status = paid
```

Statuses: `draft` / `issued` / `partially_paid` / `paid` / `cancelled`. **No credit_noted status** — driver payouts don't use credit notes; corrections happen via adjustment lines on the next payout (per [[ADR-051]]).

## Lines

```
DriverPayoutLine
────────────────
line_id              PK
driver_payout_id     FK
line_type            enum: salary_share | per_trip | per_km | adjustment
amount               decimal (positive or negative; adjustments may be negative)
description          string
source_ref_type      enum: cost_rule | work_order | adjustment
source_ref_id        int (the ID in the corresponding source table)
work_order_id        FK → m_work_order, nullable (set for per_trip / per_km lines)
notes                text
```

`source_ref_type + source_ref_id` is a typed reference — service-layer validation, no FK. (Same pattern as `Payment.document_id` per [[ADR-050]].)

### Salary share computation

Per [[ADR-019]], salary is allocated by duration share, not by month boundary. For a payout covering 2026-04-01..2026-04-30:

```
days_on_roster = count of days in period where:
                   driver had an active CostRule(salary)
                   AND driver.status = active

salary_amount = CostRule.amount × (days_on_roster / days_in_month)

If multiple salary rules apply within the period (e.g. raise mid-month):
  Split into sub-periods, sum each sub-period's prorated amount.
```

The line's `description` reflects the math: e.g. "Salary 2026-04: 30,000 × 30/30 = 30,000". For a mid-month raise: "Salary 2026-04 (1-15): 30,000 × 15/30 = 15,000" + "Salary 2026-04 (16-30): 35,000 × 15/30 = 17,500".

### Per-trip / per-km lines

Pulled from the WOs the driver worked. For each:

```
DriverPayoutLine(
    line_type    = 'per_trip',
    amount       = rate.amount,
    description  = "Trip rate WO-1234 (2026-04-12 BKK→CNX)",
    source_ref_type = 'work_order',
    source_ref_id   = 1234,
    work_order_id   = 1234,
)
```

```
DriverPayoutLine(
    line_type    = 'per_km',
    amount       = rate.amount × wo.actual_distance_km,
    description  = "Per-km WO-1234: 2.5 ฿/km × 480 km = 1,200",
    work_order_id = 1234,
)
```

### Adjustment lines

Manual entry by the operator. Used for:
- Carry-over correction from prior period ("over/under-paid in 2026-03, correcting here")
- One-off bonus
- Deduction (e.g. damage to vehicle that the driver agreed to cover)

```
DriverPayoutLine(
    line_type   = 'adjustment',
    amount      = ±N,
    description = '...',
    source_ref_type = 'adjustment',  -- no automatic ref
    notes       = 'see incident report XYZ',
)
```

Negative amounts allowed — they reduce the total. Total can in principle go negative (operator owes the company), in which case the operator decides how to handle (typically rolls forward to next month rather than asking the driver for a transfer).

## VAT

None. Driver payout is payroll, not a VAT supply. See [[ADR-052]].

## Payment

Outbound, typically one payment per payout (full amount on payday). Partial payments allowed but rare.

```
Payment(
    direction      = outbound,
    document_type  = driver_payout,
    document_id    = <payout_id>,
    amount         = ...,
    method         = bank_transfer (typical),
    reference_no   = bank slip,
    paid_at        = ...,
)
```

## Period semantics

Standard period is a calendar month, but the schema doesn't force this — `period_from..period_to` is an arbitrary date range. Some operators run mid-month payouts (e.g. 16th-15th cycle); the design supports it.

A driver can have at most one **issued** payout per period. Drafts can overlap (operator may regenerate a draft for the same period multiple times) but issuing one for a period locks it.

## Reports

### Outstanding payouts

```
For each issued, non-paid, non-cancelled DriverPayout:
    balance = total_amount - paid_amount
Group by driver; sum balance.
```

This is the "we owe drivers X total" report finance uses to plan payroll cash.

### Payout history per driver

A drill-down on a driver shows all past payouts (issued or paid) with date, amount, status. Useful for the driver's own earnings record and for HR.

## UX outline

### List
- Filters: driver, status, period, issued range
- Columns: payout_code | driver | period | total | paid | balance | status

### Create draft
- Pick driver (typeahead, only active drivers + recently-removed-with-unpaid-trips)
- Pick period (defaults to current month)
- "Compute Draft" button → backend runs salary share + trip pull → screen shows draft with all lines pre-populated
- Operator reviews, adds adjustments, then "Issue"

### Detail (draft)
- Lines table editable (delete auto-generated lines if disputed; add adjustments)
- Re-compute button if upstream WOs changed
- "Issue" with confirmation

### Detail (issued)
- Read-only lines
- Payments
- "Add Adjustment to Next Period" link — quick way to start a draft for next period with a pre-filled adjustment line referencing this payout

## Endpoints (proposed)

| Method | Path | Purpose |
|---|---|---|
| GET  | `/api/driver_payouts` | List |
| GET  | `/api/driver_payouts/<id>` | Detail |
| POST | `/api/drivers/<id>/payout_preview?from=&to=` | Compute (read-only) what a draft would contain |
| POST | `/api/driver_payouts` | Create draft (commits the lines) |
| PUT  | `/api/driver_payouts/<id>` | Edit draft (lines, period, notes) |
| POST | `/api/driver_payouts/<id>/issue` | Draft → issued |
| POST | `/api/driver_payouts/<id>/cancel` | Cancel (no payments) |
| DELETE | `/api/driver_payouts/<id>` | Delete (draft only) |
| POST | `/api/driver_payouts/<id>/payments` | Record outbound payment |
| GET  | `/api/payout_outstanding?as_of=` | What we owe drivers, total |

## Related

- [[Billing — Overview]]
- [[Driver Payout]] · [[Payment]]
- [[Driver]] · [[Driver Rate]] · [[Driver Salary]]
- [[Work Order]]
- [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[ADR-050]] · [[ADR-051]] · [[ADR-052]]
- [[Integration — Driver Payout × Cost Ledger]] (to be written)
