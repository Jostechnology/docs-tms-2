# ADR-148 — Head-Authored Driver Pay Adjustments

#decision #module/billing #module/driver-mgmt #status/active

## Status

Accepted. The Transportation Head records manual **+/- adjustments per driver** ("who did what, deserves what") as standalone records; the accountant's [[Driver Payout]] then **pulls them in** as adjustment lines alongside the system-computed lines. This is the first **manual-but-recorded source** under the [[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]] §3 contract. **Supersedes the [[ADR-146 — Driver Payment Console and DRIVER_PAY Role Split|ADR-146]] "console creates a draft payout" model** (both the one-shot and the two-step save/send amendment): the console no longer creates payouts.

## Context

[[ADR-146]] made the Driver-Pay console *create a draft `DriverPayout`* (later a two-step save/send). The owner reframed it: the console should not produce a payout at all. The Head's job is to **record the manual +/- a driver earned or owes** (a bonus, a deduction, "covered for X", a penalty) — a running record per driver. The **accountant** still owns payout creation; when they build a driver's payout for a period, it should automatically include the Head's recorded adjustments for that period, on top of salary / per_trip / per_stop / per_km / fuel_saving.

This is exactly the shape [[ADR-141]] §3 anticipated for a new source: a source table owned by its module, plus a `_compute_x_lines(driver, period)` that the payout reads at draft time. The only twist is the source is *operator-authored* rather than computed — so it carries its own date and a consume marker so it is pulled into exactly one payout.

## Decision

### 1. `t_driver_pay_adjustment` — the Head's record

Group-scoped, `AuditMixin` (so `created_by` is the Head):

- `driver_pay_adjustment_id` PK, `driver_id` FK→`m_driver`.
- `amount` `Numeric` — **signed** (negative = deduction), non-zero.
- `reason` / `description` (text) — why.
- `adjustment_date` `Date` — the date the +/- applies; it is pulled into the payout whose period contains this date.
- `work_order_id` FK→`m_work_order` **nullable** — optional link to the WO it relates to (traceability, not required).
- Consume markers: `consumed_payout_id` FK→`t_driver_payout` **nullable**, `consumed_at` `DateTime` nullable. A null `consumed_payout_id` = still pending (editable).

### 2. Head console — authoring surface (`DRIVER_PAY`)

The console's Payout Review tab becomes a **driver-pay adjustment manager**: list a driver's adjustments (by date range), **create / edit / delete** pending ones. A **read-only payout preview** stays (so the Head sees what the driver would receive this period, their recorded adjustments included) — but the console has **no create/save/send payout**. Editing/deleting is refused once an adjustment is consumed (`consumed_payout_id` set) — it belongs to an issued payout then. All `DRIVER_PAY`-gated.

### 3. Payout pull — `_compute_head_adjustment_lines(driver, period)`

Per [[ADR-141]] §3: add `DriverPayoutSourceRefType.driver_pay_adjustment` (the `line_type` stays `adjustment` — these *are* adjustment lines, just sourced from a record rather than typed free-hand at payout). The function queries `t_driver_pay_adjustment` for the driver where `adjustment_date ∈ [period_from, period_to]` and `consumed_payout_id IS NULL`, and emits one signed `adjustment` line each (`source_ref_type = driver_pay_adjustment`, `source_ref_id = <adjustment_id>`, `work_order_id` carried through, `description` = the reason). Wired into `compute_preview` and `create_draft` so **both** the console preview and the accountant's payout include them.

### 4. Consume on issue, release on cancel

- At `issue_payout`, the adjustments feeding that payout's `driver_pay_adjustment` lines are stamped `consumed_payout_id` / `consumed_at` — so a later payout never pulls them again, and the Head can no longer edit them.
- At `cancel_payout`, those adjustments are **released** (`consumed_* → NULL`) so they return to the pending pool for the corrected payout.
- Consume happens at **issue**, not at draft creation: a draft can be deleted or re-created, and `adjustment_date` lands in exactly one (non-overlapping) period, so the pending adjustment stays available until a payout is actually issued. (Append-only after issue holds — [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes|ADR-051]].)

```mermaid
flowchart LR
  HEAD["Transportation Head (console, DRIVER_PAY)"] -->|record +/-| ADJ[(t_driver_pay_adjustment<br/>signed, dated, pending)]
  ADJ -->|_compute_head_adjustment_lines<br/>date in period AND pending| PULL
  SYS["salary / per_trip / per_stop / per_km / fuel_saving"] --> PULL
  PULL[accountant payout: compute / create_draft] -->|issue| ISS[issued payout]
  ISS -.->|stamp consumed_payout_id| ADJ
  ISS -.->|cancel → release| ADJ
```

### 5. What this changes in ADR-146

The console's `create_draft` / two-step save-send and the `submitted_at` hand-off (the [[ADR-146]] amendment) are **superseded** — the console no longer creates or submits payouts. The six `DRIVER_PAY` console payout routes (`/api/driver_pay/payouts*` — create/list/get/update/submit/delete) and the `console_submit` / `console_update_draft` / `console_delete_draft` service wrappers were **removed**, and the FE Payout Review tab reworked into the adjustment manager + read-only preview. The `submitted_at` / `submitted_by` columns remain (harmless, may be reused); `create_draft` (now accountant-only), `get_open_draft` and the issue/cancel consume-release logic stay, and the accountant's `PAYOUT` draft→issue flow is unchanged except that it now pulls the Head adjustments.

## Consequences

- **Good:** correct ownership — the Head authors adjustments, the accountant owns the payout; the +/- are a durable per-driver record, not a transient payout draft.
- **Good:** slots cleanly into the [[ADR-141]] source contract (one source table + one `_compute` function + one `source_ref_type`); line type stays `adjustment`.
- **Good:** consume-on-issue / release-on-cancel makes each adjustment appear in exactly one payout, with append-only preserved.
- **Tradeoff:** reworks the console tab and retires the just-built two-step draft flow. Accepted — it was the wrong model.
- **Tradeoff:** `adjustment_date` must fall in the payout's period to be pulled; an adjustment dated outside any issued period sits pending until a covering payout is made (surfaced in the console list so it isn't lost).
- **Out of scope:** approval workflow on adjustments; categorising adjustment reasons; the operator-typed free-hand `adjustment` line at payout time (still available on the accountant side, `source_ref_type = adjustment`).

## Related

- [[ADR-141 — Driver Payout Line Taxonomy and Source Contract]] (the source contract this fills — manual source) · [[ADR-146 — Driver Payment Console and DRIVER_PAY Role Split]] (superseded draft-creation model)
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] · [[ADR-050 — Three Billing Documents Share One Payment Ledger]]
- [[Driver Payout]] · [[Driver Rate]]
