# ADR-141 — Driver Payout Line Taxonomy and Source Contract

#decision #module/billing #module/driver-mgmt #status/active

## Status

Accepted. **Amends [[ADR-050 — Three Billing Documents Share One Payment Ledger|ADR-050]]** — extends the `DriverPayoutLine` taxonomy and formalises how new earning/deduction sources enter the payout without changing the compute-on-read model ([[ADR-002 — Compute on Read, Cache When Needed|ADR-002]]) or the append-only correction model ([[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes|ADR-051]]).

## Context

[[Driver Payout]] is the driver earnings statement: one document per driver per period, built from typed lines that each point at an upstream source record. ADR-050 defined the line taxonomy as `salary_share | per_trip | per_km | adjustment`, with `source_ref_type ∈ {cost_rule, work_order, adjustment}`.

Two things are now wrong or missing:

1. **`per_stop` is unrepresentable.** [[Driver Rate]] has three pay bases — `per_trip`, `per_stop`, `per_km` — and the Work Order cost computation accrues all three into the `driver_cost` term of `work_order.cost`. But the payout taxonomy has no `per_stop` line type, and the payout computation pulls only `per_trip` and `per_km`. A driver on a `per_stop` rate therefore has that pay reflected in `work_order.cost` (and the finance dashboards) but **never itemised on their payout** — they are under-paid at settlement relative to their actual accrued cost. This is a correctness bug, not a design choice.

2. **No stated contract for future earning/deduction sources.** The business wants the payout to read as an itemised ledger of gains and losses, each traceable to why it happened — e.g. a KPI bonus, a fuel-saving incentive, a safe-driving reward. Today the only path for anything beyond salary/trip is a free-text `adjustment` line, which loses the typed link to the source record. There is no documented way to add a new source cleanly, so each addition risks reinventing the pattern or overloading `adjustment`.

A third point must be stated to kill a recurring confusion: **driver pay is never written to the cost ledger (`t_cost_event`).** It is the computed `driver_cost` component of `work_order.cost`. Payout snapshots that computed component at draft time. Earlier prose in [[Driver Rate]] and [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] loosely called this "CostEvents"; that wording was inaccurate and has been corrected.

## Decision

### 1. Add `per_stop` to the line taxonomy

`DriverPayoutLineType` gains `per_stop`. `DriverPayoutSourceRefType` already has `work_order`, which `per_stop` reuses. A `per_stop` line accrues the driver's per-stop rate over the WO's payable stops:

- One line **per Work Order** the driver worked in the period (not one per stop — the WO is the traceable unit, matching `per_trip`/`per_km`).
- `amount = per_stop rate × (count of the WO's payable stops)`, where a payable stop has status ∈ {`DONE`, `FAILED`, `DONE_PARTIAL`} — the same `PAYABLE_STOP_STATUSES` the WO-cost computation uses.
- `work_order_id` set; `source_ref_type = work_order`, `source_ref_id = <wo_id>`.
- `description` states the math, e.g. `"Per-stop WO-1234: ฿80 × 3 stops = 240"`.

This is computed-on-read like every other payout line — no migration of historical payouts; it simply stops dropping `per_stop` pay on new drafts.

#### Limitation — DEFAULT scope only (v1, inherited from `per_trip` / `per_km`)

The payout path resolves **every** trip-rate basis at **DEFAULT scope only**; it does not apply customer- or service-scoped [[Driver Rate]] rows, `per_km` uses the WO-total distance rather than per-stop distance, and it does **not** honour the per-WO `rate_override_amount` on `WorkOrderDriver` (which `work_order.cost` applies by replacing all rate-book accrual with the lump sum). These are pre-existing v1 shortcuts in `driver_payout_service`, **not** introduced here — `per_stop` simply joins its siblings under the same rules. Consequence: a driver whose per_stop (or per_trip / per_km) rate is customer/service-scoped is still under-represented at payout relative to the `driver_cost` term of `work_order.cost`, which *does* resolve scope per stop. Making the payout faithfully mirror `work_order.cost` across all bases (per-stop scope resolution + per-stop distance) is a separate, larger change deferred to its own ADR. Until then, payout and `work_order.cost` reconcile **only for DEFAULT-scoped drivers**.

### 2. Signed amount is the convention for all lines

`amount` is **signed**; a negative amount is a deduction. This was already true for `adjustment`; it is now the stated rule for the whole line taxonomy. There is **no** separate `direction` column and no gross-earned/gross-deducted split on the row — net is `Σ amount`, consistent with the cost ledger's signed convention ([[ADR-018 — Negative Amounts and Disposal|ADR-018]]). A line's `line_type` says *what kind* of earning or deduction it is; its sign says which way it moves the total.

### 3. Source contract for new earning/deduction sources

The payout stays **compute-on-read**: every non-manual line is born at draft time by reading its source table for the period. To add a new source `X` (a KPI bonus, a fuel-saving incentive, etc.), a future ADR adds exactly four things and nothing else:

1. a `DriverPayoutLineType` value `x` (e.g. `kpi_bonus`),
2. a `DriverPayoutSourceRefType` value naming the source table (e.g. `kpi_result`),
3. the source table itself — owned by its own module, the system of record for *why* the line exists,
4. a `_compute_x_lines(driver, period)` in `driver_payout_service` that queries that table for the period and emits signed `DriverPayoutLine`s with the typed `source_ref_type` / `source_ref_id` and a `description` stating the math.

```mermaid
flowchart LR
  subgraph sources [Source tables - one per module]
    CR[Cost Rule salary]
    WO[Work Order + Driver Rate]
    FUT["future: KPI / fuel-saving / ..."]
  end
  CR -->|_compute_salary_lines| DRAFT
  WO -->|_compute_trip_lines<br/>per_trip / per_stop / per_km| DRAFT
  FUT -.->|_compute_x_lines| DRAFT
  MAN["operator adjustment"] -->|manual line| DRAFT
  DRAFT[DriverPayout draft<br/>signed lines, typed source_ref] -->|Issue, snapshot| ISS[DriverPayout issued - immutable]
```

**Constraints this contract keeps:**

- **No speculative enum values.** `kpi_bonus`, `fuel_saving`, `safe_driving` and the like are **not** added now. They enter one at a time, each with its own ADR, when the source module that feeds them is designed. This ADR defines the *shape* of that future work, not the work.
- **Manual stays `adjustment`.** Anything an operator enters by hand with no system source record remains an `adjustment` line (bonus, agreed deduction, prior-period carry-over), exactly as [[ADR-051]] already specifies. A source becomes a *typed* line only when a source table makes it reproducible.
- **Corrections are append-only.** A wrong line is never mutated after issue; it is corrected by an `adjustment` line in the next period ([[ADR-051]]). Driver Payout uses no credit notes.
- **Not the cost ledger.** These lines are "what we owe this driver," a distinct ledger from `t_cost_event` ("net cost to operate a vehicle/WO"). A driver deduction is not a vehicle cost; reusing `CostEvent` would overload it. The two never share rows.

## Consequences

- **Good:** DEFAULT-scoped `per_stop` drivers are paid at settlement instead of silently receiving $0 of per-stop pay; payout and `work_order.cost` reconcile for DEFAULT-scoped drivers across all three bases. (Scoped-rate parity remains open — see §1 limitation.)
- **Good:** The payout is a typed, traceable earnings statement — each non-manual line links to the source record that justifies it, not a free-text note.
- **Good:** Adding a future earning/deduction source is a bounded, four-step recipe that cannot drift into a second pattern.
- **Good:** The `t_cost_event`-vs-`driver_cost` confusion is resolved in one authoritative place.
- **Tradeoff:** Adding `per_stop` to the stored `DriverPayoutLineType` enum requires one Alembic migration (ALTER the enum). One-time.
- **Tradeoff:** Compute-on-read means a new source is invisible on the payout until its `_compute_x_lines` exists — the enum value alone does nothing. Intentional: the source table is the system of record, the payout only reflects it.
- **Out of scope (deferred):** accident→driver deduction (driver-fault attribution is a `#v2` HR-policy item per [[Accident Detail]]); automated KPI / safe-driving sources (greenfield, each its own future ADR). This ADR neither builds nor pre-enumerates them. **The fuel-saving source is now built as the first consumer of this contract — see [[ADR-143 — Fuel-Saving Driver Incentive|ADR-143]].**

## Related

- [[Driver Payout]] · [[Driver Rate]] · [[Driver Salary]]
- [[ADR-050 — Three Billing Documents Share One Payment Ledger]] (amended by this ADR)
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]]
- [[ADR-018 — Negative Amounts and Disposal]] (signed-amount convention reused)
- [[ADR-081 — Line Sequence Numbers for Human-Readable Line Codes]]
- [[ADR-025 — DriverRate route_id Renamed to service_id]] · [[ADR-019 — Driver Salary Allocation by Duration Share]]
- [[ADR-002 — Compute on Read, Cache When Needed]]
- [[Integration — Driver Payout × Cost Ledger]] (to be written — this ADR is its spine)
