# ADR-149 — Driver Deduction Installment Series

#decision #module/billing #module/driver-mgmt #status/active

## Status

Accepted. Extends [[ADR-148 — Head-Authored Driver Pay Adjustments|ADR-148]]: a large **deduction** (a "cut" — e.g. after a driver caused a big loss) can be **split into a series of equal monthly installments** instead of hitting one payout. Each installment is an ordinary `DriverPayAdjustment` dated in its own month, so [[ADR-148]]'s pull-by-date already feeds each into the right period's payout.

## Context

[[ADR-148]] records the Head's manual +/- as dated `DriverPayAdjustment` rows, each pulled into the payout whose period contains its `adjustment_date`. For a small adjustment that is fine. But a large **cut** — recovering a significant loss from a driver — would zero out or overwhelm a single month's pay if taken at once. The Head wants to **spread the cut over several months**, a few thousand baht at a time. This is an installment plan for a deduction.

## Decision

### A series is just linked installment adjustments (no new table)

Splitting reuses the [[ADR-148]] `t_driver_pay_adjustment` table — the series is **N linked rows**, one per month, each a normal adjustment. Three nullable columns group them:

- `series_id` `VARCHAR(36)` — a UUID shared by all installments of one series (`NULL` = a standalone adjustment).
- `installment_no` `INT` — 1…N (for display "งวด 2/3").
- `installment_count` `INT` — N.

Because each installment is a plain dated adjustment, **nothing in the pull/consume/release path changes** — installment *i* is pulled into the payout for its month, consumed on issue, released on cancel, exactly like any adjustment ([[ADR-148]] §3–4).

### Equal split, deductions only (v1)

- **Deductions only** — the series `total_amount` must be **negative** (a cut). Positive adjustments stay single-shot (revisit if a "spread a bonus" need appears). `months ≥ 2`.
- **Equal installments** — `base = round(total / months, 2)`; each of the first N−1 installments is `base`; the **last installment absorbs the rounding remainder** (`total − base·(N−1)`), so the series sums to exactly `total`. All amounts negative.
- **Monthly cadence** — installment *i* is dated `start_date + (i−1) months`, with the day clamped to the target month's length (e.g. Jan 31 → Feb 28). One installment per calendar month ⇒ one per monthly payout period (งวด).
- Reason text is shared; the installment number is carried in `installment_no` (the FE renders "งวด i/N"), not baked into the reason string.

### Managing a series

- **Create** — one call makes all N rows atomically (shared `series_id`), all pending.
- **Cancel remaining** — deletes the series' **pending** (unconsumed) installments; installments already consumed into an issued payout stay (append-only, [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes|ADR-051]]). So a half-collected cut can be stopped going forward without disturbing what was already deducted.
- **Individual installments** — a single pending installment can still be edited or deleted through the [[ADR-148]] per-adjustment routes (it is just an adjustment); doing so can make the series no longer sum to the original total — accepted, the Head is in control. The FE shows the series grouped with a running collected / remaining figure.

### Endpoints (console, `DRIVER_PAY`)

- `POST /api/driver_pay/adjustments/series` (`DRIVER_PAY.create`) — `{driver_id, total_amount (<0), reason, start_date, months (≥2), work_order_id?}` → creates and returns the N installments.
- `DELETE /api/driver_pay/adjustments/series/<series_id>` (`DRIVER_PAY.delete`) — cancel the series' pending installments.
- The existing `GET /api/driver_pay/adjustments` returns `series_id` / `installment_no` / `installment_count` so the console groups them.

## Consequences

- **Good:** reuses [[ADR-148]] end-to-end — no change to the pull/consume/release logic, no new table; a series is grouping metadata on existing rows.
- **Good:** each installment lands in its own month's payout automatically; cancel-remaining stops a cut cleanly while preserving what's already deducted.
- **Tradeoff — monthly only:** installments are spaced by calendar month, which maps one-per-period only when the payout งวด is monthly ([[ADR-145 — Driver Payout Period Setting|ADR-145]]). For a bi-weekly งวد the spacing wouldn't be one-per-period; out of scope for v1.
- **Tradeoff — no balance entity:** there's no stored "remaining balance" object; the remaining is derived from the series' unconsumed installments. Early-payoff / re-amortisation would need a real plan entity — deferred.
- **Out of scope:** splitting positive adjustments; non-equal/custom schedules; interest; re-amortising a partially-collected series; aligning to non-monthly periods.

## Related

- [[ADR-148 — Head-Authored Driver Pay Adjustments]] (the adjustment source this extends) · [[ADR-141 — Driver Payout Line Taxonomy and Source Contract]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] · [[ADR-145 — Driver Payout Period Setting]]
- [[Driver Payout]]
