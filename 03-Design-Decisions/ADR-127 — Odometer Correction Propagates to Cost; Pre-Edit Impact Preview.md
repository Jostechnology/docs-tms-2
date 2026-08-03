# ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview

#decision #module/vehicle #module/work-order #module/cost-ledger #status/accepted #scope/saas

## Status

Accepted, not yet built. Amends [[ADR-079 — Odometer Reading Ledger]] §4 and §7 — the parts that made cost recalculation manual and made correction propagation display-only. Consumes [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]]'s sibling cascade and honours [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]'s ownership invariant.

## Context

### What the ledger is actually for

[[ADR-079 — Odometer Reading Ledger]] exists so that a wrong odometer reading can be **reverted, and the money it distorted put back**. The reading is an operator input taken on a phone at the end of a long day; the failure mode is not subtle drift, it is a typo — an extra zero, a transposed digit.

The ledger delivers half of that today. It reverts the *value*. It does not put back the *money*.

`_propagate_correction_to_wo` (`odometer_reading_service.py:160`) says so in its own docstring: "*Display/anchor propagation only — does not re-run tire amortization or other downstream cost.*" That was ADR-079 §4's deliberate stance — "*Recalculation of flagged cost records is manual and operator-triggered, not automatic*" — with the stated reason that "*costs that have already been invoiced must be reviewed before recalculation.*"

That reason does not survive contact with the invoice model. `t_customer_invoice_line` carries `amount` frozen at issue from `Order.billable_revenue`, and links to `order_id`. **Invoices bill revenue. Cost is not on them.** Recomputing `wo.cost` after a correction cannot alter a number a customer has been sent. It alters reported margin — which is a thing to disclose, not a thing to block.

### What a correction moves today, and what it leaves behind

| | Propagates on correction? |
|---|---|
| `wo.odometer_start` / `odometer_end` / `total_distance_actual_km` | **Yes** — §7 |
| `vehicle.current_odometer` cache | **Yes** — recomputed from latest ACTIVE |
| `WorkOrder.tire_mileage_needs_recalculation` | Flag set — but `acknowledge_tire_mileage_recalc` (`work_order_service.py:831`) "*clears the flag WITHOUT mutating tire km*" |
| `wo.cost` | **No** — persisted at close (`wo_cost_service.py:174`) as a function of distance |
| `wo.fixed_cost_share` | **No** — persisted at `:175` |
| every `stop.cost` | **No** — persisted at `:182` |
| [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] same-day siblings | **No** — the cascade runs at close (`:187-189`), never on correction |
| `ActualCost` | **No** — `recompute_for_wo` exists (`actual_cost_service.py:207`); no odometer path calls it |
| `cost_cache.bust_cpk` | **No** — called from cost-event writes only, never from any odometer path |

The last row is the widest blast radius. `total_distance_actual_km` is the CPK denominator ([[Cost Per Km]] §Calculation step 2). A correction silently moves the denominator for **every other WO on that vehicle**, and nothing invalidates the cache.

### The failure, end to end

Driver types `5,120,000` instead of `512,000` at WO close. `odometer_start = 511,800`.

1. `create_reading(WO_COMPLETE, 5120000)` — the monotonicity check (`odometer_reading_service.py:41`) passes, because the bad value is *higher*.
2. `total_distance_actual_km = 4,608,200`.
3. `vehicle.current_odometer = 5,120,000` — cache poisoned.
4. `finalize_wo_cost` writes `wo.cost = cpk × 4,608,200`, splits it across stops, persists both.
5. The ADR-056 cascade fires and re-finalizes every same-day sibling WO on that vehicle against the poisoned shared denominator.
6. The next legitimate reading, `512,300`, is **rejected**. The vehicle is hard-blocked.

Step 6 is the system working: the block is how the error gets *noticed* instead of quietly absorbed. It stays.

Then void + correct to `512,000`:

- `vehicle.current_odometer` recomputes from the latest ACTIVE reading — vehicle unblocked. ✓
- `wo.odometer_end = 512,000`, `total_distance_actual_km = 200`. ✓
- `tire_mileage_needs_recalculation = True` → operator acknowledges → flag clears, **nothing recalculates**.
- `wo.cost` still holds the astronomical figure. Siblings still stale. CPK cache still poisoned until TTL.

The screen is fixed. The ledger is fixed. The books are not.

### Why the guard belongs *before* the edit

ADR-079 put the human gate *after* the correction, on a dirty flag. That is the wrong side of the action. By the time the flag is set, the operator has already committed the change and is looking at a checkbox with no information attached to it — which is why `acknowledge` degenerated into "clear the flag and move on."

The operator's real question is asked *before* they touch anything: **"if I change this number, what breaks?"** Answer that, and the correction itself can be automatic, because consent was given with knowledge instead of extracted afterwards from someone who just wants the badge to go away.

## Decision

**A correction propagates all the way to cost, automatically. The human checkpoint moves to a read-only impact preview the operator sees before committing the edit.**

### 1. Correction fires the existing finalize path

`_propagate_correction_to_wo` (ADR-079 §7) keeps its current column writes and gains a cost leg. It does **not** grow its own cost formula — `finalize_wo_cost` already does every part of this correctly:

```
after the §7 column propagation, for each affected WorkOrder:
    finalize_wo_cost(wo)          # wo.cost, fixed_cost_share, per-stop split,
                                  # ADR-056 sibling cascade, ADR-043 ownership invariant
    cost_cache.bust_cpk(vehicle_id)
```

Reusing `finalize_wo_cost` is load-bearing, not convenience. It already honours the [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] invariant that an ACTIVE `ActualCost` row owns `wo.cost` (`wo_cost_service.py:163-172`), so a corrected WO carrying an [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] snapshot syncs from the snapshot rather than being overwritten by the formula. A hand-rolled recompute would have to re-derive that rule and would eventually get it wrong.

### 2. `bust_cpk` gains its missing hooks

`cost_cache.bust_cpk(vehicle_id)` is called from `create_reading`, `void_reading` and `create_correction` — not only the correction path. Any reading write can move a WO distance, and therefore the denominator.

This closes the gap named in the [[Unplanned Topics and Remaining Decisions]] ledger-integrity list. It is cheap now and mandatory the moment `cpk_true` ([[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]]) reads the ledger directly.

### 3. Tire stays acknowledge-only — deliberately

Tire amortization is **not** pulled into the auto path. [[ADR-058 — Per-Mounted-Tire Amortization with Mileage Accrual]] accrues `tire.current_cycle_km` and `tire.lifetime_km` across WOs onto a mounted tire that may since have been rotated, swapped or scrapped. Unwinding it is not a recompute, it is a replay, and it can cross a tire's lifecycle boundary.

`wo.cost` is local to one WO plus a bounded same-day sibling set. Different blast radius, different rule. `tire_mileage_needs_recalculation` and `acknowledge_tire_mileage_recalc` survive unchanged, and the preview in §4 reports the tire flag as an explicit *follow-up*, not as something the correction handled.

### 4. Pre-edit impact preview

```
POST /api/vehicles/<vehicle_id>/odometer_readings/<reading_id>/impact_preview
Body: { "new_reading_km": 512000 }
```

Read-only. Opens no transaction, writes nothing, mutates no cache. Gated by the same permission as the correction itself.

```
{
  "reading": {
    "reading_id", "current_km", "new_km", "delta_km",
    "source_type", "recorded_at"
  },
  "vehicle": {
    "vehicle_id", "plate",
    "current_odometer_before", "current_odometer_after",
    "blocked_readings_released": int      // readings the bad value would have rejected
  },
  "work_orders": [                         // source WO first, then ADR-056 siblings
    {
      "work_order_id", "wo_code", "date", "status",
      "relation": "source" | "sibling_same_day",
      "distance_before_km", "distance_after_km",
      "cost_before", "cost_after", "cost_delta",
      "actual_cost_status": "none" | "active_manual" | "active_derived",
      "tire_flag_will_be_set": bool,
      "order_id", "order_code",
      "invoice_state": "none" | "draft" | "issued",
      "period_closed": bool
    }
  ],
  "cpk_effect": {
    "vehicle_window_km_before", "vehicle_window_km_after",
    "buckets_affected": ["maintenance", "tire"],
    "other_wos_in_window": int             // WOs whose future cost reads this denominator
  },
  "warnings": [ { "code", "message_th", "message_en" } ]
}
```

`work_orders[]` is computed by running the same affected-set resolution the correction will use — `_propagate_correction_to_wo`'s `source_type`/`source_id` mapping, then `_collect_same_day_siblings`. Preview and commit must never disagree about scope; one function resolves the set, both call it.

**They must not disagree about the numbers either, and that needs its own mechanism.** The obvious approach — shadow-mutate `wo.total_distance_actual_km` and call `compute_wo_cost` — does not work: that path re-fetches through `get_work_order_detail_by_id(...).populate_existing()`, which wipes the uncommitted attribute before it can be read. The tempting fallback is to re-derive just the component that moves. **That is the trap**, and the first implementation fell into it: it predicted `fixed_cost_share` and took everything else from today's total, silently freezing maintenance (`cpk × distance`) and tire amortization at the *old* distance while reporting the *new* distance in the same payload row. On a vehicle with `default_tire_per_km = 3`, a 100 km → 400 km correction previewed a flat ฿300 and then delivered ฿1,200.

So `compute_wo_cost` takes an optional `distance_overrides` map (`{work_order_id: Decimal}`), threaded down to `_compute_fixed_share`, `_compute_variable_cost` and `_resolve_wo_distance`. The preview runs the **real** formula at the hypothetical distance. `None` is today's behaviour, so no existing caller changes.

This is §1's "do not write a new cost formula" rule applied to the read side. A predicted-component shortcut is a second formula wearing a smaller hat, and it drifts the moment any cost component starts or stops scaling with WO-level distance.

Warning codes are registered in both locales per [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)]]. At minimum:

| Code | Condition |
|---|---|
| `ODO_IMPACT_INVOICE_ISSUED` | an affected WO's Order sits on an issued invoice — margin restates, the billed amount does not |
| `ODO_IMPACT_ACTUAL_COST_ACTIVE` | an ACTIVE `ActualCost` owns `wo.cost`; the formula will not overwrite it |
| `ODO_IMPACT_TIRE_FOLLOW_UP` | tire accrual already ran; a separate review is required |
| `ODO_IMPACT_SIBLING_CASCADE` | the correction moves cost on WOs the operator did not name |
| `ODO_IMPACT_PERIOD_CLOSED` | an affected WO predates the reporting period cutoff |

None of these block. They are what the operator is consenting to.

### 5. Nothing blocks; issued invoices warn

There is no hard stop in this flow. A correction fixes a number that is *known wrong*; refusing to propagate it leaves a number that is *known wrong* sitting in the cost ledger, which is strictly worse.

Issued invoices are the case ADR-079 worried about, and they warn rather than block for the reason in §Context: the invoice line's `amount` was frozen at issue from `Order.billable_revenue`. Cost never appears on it. The correction changes **reported margin on a closed period** — real, worth disclosing, not a reason to preserve a wrong cost.

### 6. This is not a rate-change sweep

[[ADR-097 — Full-to-Full Fuel Interval for ActualCost]], [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]] and [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] all forbid auto-recompute, ADR-118 most sharply: "*No 're-run everything on the new method' command. Per-WO, deliberate, one at a time.*"

That doctrine is **not** contradicted here, and the distinction is worth stating so a future reader does not read this ADR as a precedent for sweeping history:

- Those ADRs govern a **rate or method change** — the inputs were right, the formula moved, and restating closed books under a new basis is a business decision.
- This governs a **wrong input on one identified WO**. The formula never moved. The correction is bounded to the affected set, is initiated by an operator on one reading, and is previewed before it runs.

"Per-WO, deliberate, one at a time" is exactly what this is. There is still no fleet sweep and no bulk re-derivation command.

## What this does NOT do

- **No tire recalculation.** §3. The flag and the acknowledge endpoint are unchanged.
- **No change to the monotonicity rule.** The hard block on out-of-range readings is the detection mechanism; ADR-079 §3 stands, including the correction bypass.
- **No change to what a correction propagates structurally.** ADR-079 §7's `source_type` → column mapping is unchanged; this adds a cost leg after it.
- **No new cost formula.** `finalize_wo_cost` is reused whole.
- **No backfill.** WOs whose readings were corrected before this ships keep whatever cost they hold. Re-running them is a manual per-WO correction like any other.
- **No bulk correction endpoint.** One reading at a time, previewed.
- **No effect on `cpk_recovery` vs `cpk_true`.** That split is [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]]; this ADR is basis-agnostic and correct under either.

## Consequences

**Good**

- The ledger finally does the job it was built for: revert the value *and* the money.
- The CPK cache stops serving a denominator that a correction already invalidated.
- The operator gets the information at the moment the decision is made, instead of a consequence-free checkbox afterwards.
- The ADR-056 sibling cascade — currently a silent staleness hole on any post-close distance change — is closed as a side effect of reusing `finalize_wo_cost`.
- `acknowledge_tire_mileage_recalc` stops being the catch-all for "something changed": it narrows to the one thing it actually governs.

**Costs and risks**

- **A correction now moves cost on WOs the operator did not name.** Inherent to ADR-056 DEDICATED mode, not created here — but it becomes *visible* for the first time. `ODO_IMPACT_SIBLING_CASCADE` exists so it is never a surprise.
- **Reported margin on closed periods can move.** Warned, not blocked.
- The preview must resolve exactly the set the commit will touch. Divergence between preview and commit is the sharpest failure mode in this design; one shared resolver is the mitigation.
- `finalize_wo_cost` becomes reachable from a new caller. Its `cascade_siblings=False` recursion guard (`wo_cost_service.py:155-159`) is now load-bearing for a second entry point.
- Correcting a `WO_START` reading moves distance on that WO *and* re-anchors leg 1 of the stop chain ([[ADR-046 — Per-Stop Odometer Chain (drop odometer_start on Work Order Stop)]] Rule 2). Per-stop `distance_actual_km` values are **not** recomputed by this ADR — the preview reports the stop chain as unreconciled where that applies.

## Open questions

1. ~~Should the preview be **mandatory** — a server-issued preview token the correction endpoint requires — or advisory?~~ **Decided 2026-07-29: advisory.** The correction endpoint neither requires nor checks a preview token, so it stays usable from scripts, the CLI and the mobile client. The FE is expected to call the preview and show it; nothing enforces that. The preview's `warnings[]` are recomputed server-side at correction time and written into the correction's audit record regardless of whether the preview was ever requested — so the evidence of what the operator was consenting to exists either way, without coupling the two endpoints.
2. Does `MAINTENANCE_TRIP` / `FUEL_LOG` / `MANUAL` correction need the same treatment? Those readings write no WO column, so §1's affected set is empty and only `bust_cpk` applies — until [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]]'s `cpk_true` reads them, at which point every reading is a cost input. Revisit with ADR-126 Phase 1.
3. Per-stop `distance_actual_km` recomputation after a `WO_START` or mid-chain `WO_STOP` correction is deferred (see Consequences). Worth its own decision — the chain can be re-derived from surviving ACTIVE readings, but out-of-sequence stop completion makes the result ambiguous, which is the same brittleness ADR-046 already flagged as a tradeoff.
4. Should the impact preview surface **who** entered the bad reading? `recorded_by` is on the row. Useful for coaching, and a performance-management surface nobody asked for. Left out of v1.
