# Driver Payout

#concept #module/billing #status/active

> A payroll document — what we owe a [[Driver]] for one pay period (typically a calendar month). Sums salary share + per-trip / per-km earnings + adjustments. Settled by outbound [[Payment]]; corrected via adjustment lines on the next period (no credit notes — see [[ADR-051]]).

## Definition

A Driver Payout represents one payroll obligation to one driver for a specific period. Lines are computed from existing salary [[Cost Rule]]s + [[Driver Rate]] × [[Work Order]]s the driver worked. Snapshotted at draft, locked at issue.

Driver Payout is **not a VAT supply** — wages are not a VAT-applicable transaction. Subtotal == total_amount.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `driver_payout_id` | int | PK |
| `payout_code` | string | Doc number (e.g. PAY-2026-04-DRV001) |
| `driver_id` | int | FK to [[Driver]] |
| `period_from` / `period_to` | date | Pay period |
| `subtotal` | decimal | Σ line.amount |
| `total_amount` | decimal | Same as subtotal — no VAT |
| `issued_at` | datetime? | NULL while draft |
| `scheduled_date` | date? | When payroll runs (default = end of period + N days) |
| `cancelled_at` | datetime? | |
| `notes` | text | |
| audit fields | | |

```
DriverPayoutLine
  ├─ line_id, driver_payout_id
  ├─ line_type        enum: salary_share | per_trip | per_km | adjustment
  ├─ amount           decimal (positive or negative)
  ├─ description      string
  ├─ source_ref_type  enum: cost_rule | work_order | adjustment (typed reference)
  ├─ source_ref_id    int (interpretation depends on source_ref_type)
  ├─ work_order_id    FK to [[Work Order]] — set for per_trip / per_km lines
  └─ notes            text
```

Negative amounts permitted (deductions, prior-period clawback). Total can in principle go negative, in which case the operator typically rolls it forward to the next period rather than asking the driver to transfer money back.

## Status

Computed-on-read:

| Status | Condition |
|---|---|
| `draft` | `issued_at IS NULL` |
| `issued` | issued, `paid_amount = 0` |
| `partially_paid` | `0 < paid_amount < total_amount` |
| `paid` | `paid_amount >= total_amount` |
| `cancelled` | `cancelled_at IS NOT NULL` |

No `credit_noted` — driver payouts don't use credit notes (see [[ADR-051]]).

## Lifecycle

See [[Driver Payout]] (architecture doc) — the doc by the same name in `01-Architecture/Billing/` covers the flow.

## Related

- [[Driver]] · [[Driver Rate]] · [[Driver Salary]] · [[Cost Rule]] · [[Work Order]] · [[Payment]]
- [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[ADR-050]] · [[ADR-051]] · [[ADR-052]]
