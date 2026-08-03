# ADR-123 — Configurable Burden Method (Declared Overhead Rate)

#decision #module/cost-ledger #module/reports #module/pricing-console #status/proposed

## Status

Proposed — 2026-07-24 (PO-driven: some customers do not think of overhead as `pot / direct` — they declare it, e.g. "vehicle type X carries 15% of direct cost" or "10 baht per trip / per km"). The computed multiplier stays the default; declared rates are an opt-in per-tenant / per-vehicle-type override.

**Amends the burden-source in [[ADR-069 — Reports Module]], [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]], and [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]].** Does **not** amend [[ADR-005 — Finance vs Operations Cost Views]] — burden stays report-side, never persisted to `work_order.cost`.

## Context

The burden multiplier has exactly one source today. [[Report — WO Burdened P&L]] and `operation_cost_snapshot_service.compute_snapshot` both compute:

```
burden_uplift = monthly_operational_cost(window) / direct_cost_total(window)
```

— a single, fleet-wide ratio derived from the overhead pot. It is transparent and auditable, and for a tenant that runs its overhead through the Cost Ledger it is the right number.

But not every customer models overhead that way. Some carry a **declared** operating-cost rate as a matter of policy — a figure their finance function sets, not one the system should derive:

- *"Operation cost for vehicle type X is 15% of direct cost."*
- *"Operation cost for vehicle type X is 10 baht per trip."* (or per km)

For these customers the computed pot is either not maintained (they don't record office/facility CostRules) or is deliberately overridden by a management figure. Forcing the computed multiplier on them produces a burden they don't recognise and can't reconcile against their own books.

This is a **method selection**, and the codebase already has the pattern twice: [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] (a per-VehicleType enum selecting how fixed cost is attributed) and [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] (a `method` enum selecting how a cost is derived). Burden gets the same treatment.

## Decision

**Burden is resolved through a configurable method, per tenant with optional per-vehicle-type override, defaulting to the existing computed multiplier. Declared rates are policy inputs stored in a dedicated Cost Ledger config entity, gated under `OPERATION_COST`. Nothing here is ever persisted to `work_order.cost` — this only changes where the report-side multiplier comes from.**

### Methods

```
computed          overhead_share(wo) = wo.cost × burden_uplift(window)   ← default, unchanged
percent_of_direct overhead_share(wo) = wo.cost × rate
flat_per_trip     overhead_share(wo) = rate
flat_per_km       overhead_share(wo) = rate × wo.total_distance_actual_km
```

`rate` is a stored `Numeric`. For `percent_of_direct` it is a fraction (0.15 = 15%); for the flat methods it is baht. `flat_per_km` reads the same odometer distance [[ADR-106]] and `compute_direct_cost` use — WOs with NULL/0 actual distance take a 0 burden and are noted, never silently dropped.

`burdened_cost(wo) = wo.cost + overhead_share(wo)` in every method — the downstream formula is unchanged; only the `overhead_share` term is re-sourced.

### The config entity

New table `t_operation_cost_burden_rule` (tenant-scoped via `GroupScopedMixin`, `AuditMixin`):

| Column | Type | Notes |
|---|---|---|
| `operation_cost_burden_rule_id` | PK | |
| `scope` | enum `tenant` \| `vehicle_type` | `tenant` is the default row; `vehicle_type` is an override |
| `vehicle_type_id` | FK → VehicleType, nullable | NULL when `scope=tenant`; required when `scope=vehicle_type`. `ondelete=CASCADE` — an override is meaningless without its type |
| `method` | enum `computed` \| `percent_of_direct` \| `flat_per_trip` \| `flat_per_km` | |
| `rate` | Numeric(14,4), nullable | NULL/ignored when `method=computed` |
| `effective_from` | Date | |
| `effective_until` | Date, nullable | Open-ended when NULL. Dated changes, not destructive edits — mirrors [[Cost Rule]] |

Invariants: at most one active `tenant` row per window; at most one active `vehicle_type` row per `(vehicle_type_id, window)`. Overlapping effective windows for the same scope target are rejected on write (a burden must resolve to exactly one rate on any date).

**Not `TenantSetting`.** System settings are key-value scalars; this is structured, dated, per-type policy data with its own method enum — it earns a table, the same way [[Monthly Operational Cost]] rejected a flat settings row for CostRule/CostEvent.

### Resolution

`burden_config_service.resolve_burden(vehicle_type_id, on_date | window)`:

```
1. active vehicle_type rule for this vehicle_type_id on the date?  → use it
2. else active tenant default rule on the date?                    → use it
3. else                                                            → computed (today's behaviour)
```

A tenant that configures nothing resolves to `computed` for every type — **existing behaviour, no migration effect, no visible change.** The resolver returns a small descriptor `{method, rate, source: 'vehicle_type'|'tenant'|'computed', window?}` so every consumer can label *which* method produced a row's burden. Cached per `(group, vehicle_type)` with the snapshot's 5-min TTL ([[ADR-054]]), busted on any burden-rule write.

### The structural change — burden becomes per-type

Today `compute_snapshot` returns **one** `burden_uplift` for the whole fleet. Under this ADR the resolver is keyed by vehicle type, so:

- `operation_cost_snapshot_service` gains a per-type resolution path. The single `burden_uplift` field remains for the `computed` default and for callers with no vehicle-type context, but the canonical entry point becomes per-type.
- Every report/consumer already carries `vehicle_type` on each row (they join it for display), so each row resolves its own method. No new joins are needed — only a call to `resolve_burden` per distinct type, memoised per run.
- Reports that print a single fleet uplift in the footer instead print the **method per type** when any declared rate is active, and fall back to the single uplift line when every type is `computed`.

### Permission and placement

`OPERATION_COST` — the only cost module that already carries `create/edit/delete` (via `operation_cost_monthly_controller`) and the module that owns the overhead→burden story. `COST_OVERVIEW` (view-only ledger explorer) and `VEHICLE_COST` (view-only CPK) are the wrong domain and lack write perms.

- New `burden_config_service` beside `operation_cost_snapshot_service`.
- New controller: `GET/POST/PUT/DELETE /api/operation_cost/burden_rules`, gated `OPERATION_COST.view` / `.edit`.
- Raw rates are sensitive decimals — same `SENSITIVE_COST` gate the snapshot/burden endpoints already carry.

## Consequences

- **Good:** Customers who declare overhead get a burden they recognise, without the system inventing a pot they don't maintain.
- **Good:** `computed` default means zero change for every existing tenant and no data migration beyond creating the (empty) table.
- **Good:** Reuses the established method-selector pattern (ADR-056, ADR-118) and an existing permission module — no new permission surface.
- **Good:** Declared rates are dated, so a rate change is auditable history, not a silent overwrite; the serialised burden descriptor on each report row makes the source explicit.
- **Tradeoff:** Burden stops being a single fleet number. Reports, the operation-cost snapshot, `overhead_allocation_service`, and the pricing console all move to per-type resolution. This is the bulk of the work and the main review surface.
- **Tradeoff — interaction with [[ADR-122]].** When a tenant runs a declared method, the overhead pot and the idle gap no longer feed the burden. They remain **informational** on the Operation Cost page (fleet fixed incurred / absorbed / idle still compute and display), but a reader must understand the burden on the P&L no longer derives from them. Stated on both surfaces; not a contradiction, since ADR-005 already holds the two views disjoint.
- **Tradeoff — interaction with [[ADR-106]].** A declared per-type rate and ADR-106's km-share per-type burden are two *different* per-type numbers. ADR-106 stays a labelled secondary lens (a *derived* distribution of the pot); the declared rate is a *policy* input and, when set, is the one that drives `burdened_cost`. The Operation Cost page must not present them as the same column.
- **Tradeoff:** `percent_of_direct` inherits `wo.cost`, so it still rides on the [[ADR-056]] fixed-share correctness fix — a wrong `wo.cost` makes a percentage burden wrong too. `flat_per_trip` / `flat_per_km` are immune to that (they don't read `wo.cost`).
- **Tradeoff:** Operators gain a config surface to get wrong (e.g. entering 15 instead of 0.15). Mitigate with a percent-vs-fraction input convention on the FE and a validation range on write.

## Alternatives Rejected

**Columns on VehicleType (pure ADR-056 mirror).** `burden_method` / `burden_rate` directly on `m_vehicle_type`. Lighter — rides the cached VehicleType dict, no new table — but has no natural home for a **tenant-wide default**: expressing "the whole company is 15%" would require stamping every vehicle type. The tenant-default row is the common case in the PO's framing, so the dedicated entity wins.

**A `rate_card`-style method (ADR-085 Alt-E redux).** Rejected there for pricing and rejected here for the same reason: burden is a multiplier policy, not a per-lane card. Overloading rate cards would conflate two concepts.

**System settings (`TenantSetting`).** Key-value scalars can't carry per-type rows, a method enum, and effective windows without encoding structure into strings. Same rejection [[Monthly Operational Cost]] already made for the overhead pot.

**A new `BURDEN_CONFIG` permission module.** Adds a permission-tree entry every role has to be granted, for a small surface that belongs to the operation-cost domain anyway. Only worth it if a customer needs burden-config access separated from operation-cost viewing — no such requirement today.

## Amendment — 2026-07-25 — `full_fixed_recovery` computed method (opt-in, deliberately allocates idle)

#status/proposed

### Context

The four methods above are either the office-overhead-pot ratio (`computed`) or a hand-set number (`percent_of_direct` / `flat_*`). A tenant with a large fleet fixed cost and low utilisation — e.g. a newly-added 900k/yr depreciation running ~95% idle (see [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]]) — wants each trip's burdened cost to help recover the **full** vehicle fixed cost, not just the office pot, and wants it **computed** per vehicle type rather than hand-calibrated. This adds that as a fifth, opt-in method.

### The method

`full_fixed_recovery` — a **computed** method (like `computed`, it carries no stored `rate`; the rate is derived per vehicle type per window at report/pricing time).

**It allocates the IDLE fixed cost, not the full — this is the load-bearing correctness point.** `work_order.cost` already contains the *absorbed* `fixed_cost_share` (ADR-023). Adding the *full* fixed cost as burden would double-count the absorbed slice. So the burden allocates only the gap:

```
For a vehicle type T over window W:
  incurred_T = Σ T's OWNED/LEASED vehicle FIXED_TIME CostRules, prorated over W   (per-type compute_fleet_fixed_cost)
  absorbed_T = Σ WorkOrder.fixed_cost_share over T's COMPLETED WOs in W            (per-type compute_fleet_fixed_absorbed)
  idle_T     = max(incurred_T − absorbed_T, 0)   ← clamped: a type over-absorbed
                                                    in the window has nothing to
                                                    recover; never a negative
                                                    (credit) burden.
  direct_T   = Σ wo.cost over T's COMPLETED WOs in W
  rate_T     = idle_T / direct_T            (null when direct_T = 0 — undefined, not 0)

  overhead_share(wo) = wo.cost × rate_T
```

Conservation: `Σ over T's trips of overhead_share = rate_T × Σ wo.cost = idle_T`. So the burden distributes exactly the idle across the type's trips, weighted by direct cost. Per trip: `burdened = wo.cost + overhead_share`, and fleet-wide the recovered fixed = absorbed (in `wo.cost`) + idle (in burden) = **full fixed, counted once.**

Attribution of a WO to a type: the tractor's `vehicle_type_id` (same resolution `resolve_burden` already uses; a WO with no own-fleet type falls through to the tenant rule / `computed`).

### Why this is a deliberate contradiction of ADR-122 — and why that's allowed here

[[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]]'s core decision is *idle is a signal, never allocated onto trips* — because full-absorption over actual activity creates a **death spiral**: a slow month → fewer trips → higher `idle_T` → higher `rate_T` → higher quoted prices → fewer trips still. This method **re-introduces exactly that**, on purpose, for a tenant who opts in.

That is squarely within ADR-123's premise (the tenant declares their burden philosophy), but it overrides an active decision in another ADR, so it is gated:

1. **Opt-in only.** Never a default. A tenant reaches it by explicitly choosing `full_fixed_recovery` on a burden rule.
2. **Unmistakably labelled** everywhere it renders (report footer, method badge, pricing) as full-fixed-cost recovery whose rate rises when utilisation falls — so no operator mistakes its volatility for a bug.
3. **The manual declared rate stays the recommended path.** `percent_of_direct` recovers full fixed cost too, but the operator holds the dial, so it does not auto-inflate when idle spikes. `full_fixed_recovery` trades that stability for hands-off self-adjustment; document the trade at the point of configuration.

ADR-122's default stance is unchanged for every tenant that does not opt in. This amendment records that a tenant *may* elect to allocate their idle gap onto trips, eyes open.

### Rejected sub-alternatives

- **Allocate the full fixed cost (not idle).** Double-counts the absorbed `fixed_cost_share` already in `wo.cost`. Wrong by construction.
- **Store a snapshot `rate` at configure time** (compute once, freeze). Defeats the "self-adjusting" intent and goes stale; if the tenant wants a frozen number they should use `percent_of_direct`. `full_fixed_recovery` is computed-live or it is pointless.
- **Allocate across all of the type's vehicles rather than the trips that ran.** There is nothing to allocate onto but trips (burden is per-WO); vehicle-level distribution is the ADR-106 lens, a different question.

### Implementation surface (this amendment)

- `BurdenMethod` enum gains `FULL_FIXED_RECOVERY = 'full_fixed_recovery'` (migration alters the enum on `t_operation_cost_burden_rule.method`). `rate` stays NULL for it (validation: rate forbidden, like `computed`).
- `operation_cost_snapshot_service`: per-type `compute_fleet_fixed_cost` / `compute_fleet_fixed_absorbed` (add a `vehicle_type_id` filter) + a `compute_full_fixed_recovery_rate(vehicle_type_id, window)` helper returning `idle_T / direct_T`.
- `burden_config_service.resolve_burden`: returns the method with `rate=None`; consumers detect `full_fixed_recovery` and call the rate helper (memoised per (type, window) per run, like the other per-type resolution).
- Consumers (`wo_burdened_pl`, `overhead_allocation_service.compute_burden_for_wo`, `pricing_console_service`): when method is `full_fixed_recovery`, `overhead_share = wo.cost × rate_T`; label it; handle `direct_T = 0` (rate null → 0 share + note).
- Docs: [[Report — WO Burdened P&L]] and [[Integration — Pricing Console × Cost Ledger]] gain the fifth method; [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] gets a back-reference noting the opt-in override.

## Implementation Surface (planning, no code yet)

New:
- `con_sqlalchemy` — `OperationCostBurdenRule` model + `BurdenMethod` / `BurdenScope` enums; migration for `t_operation_cost_burden_rule` (the **only** schema change — the rules table).
- `ma_sqlalchemy` — schema for the rule.
- `burden_config_service` — `resolve_burden(vehicle_type_id, on_date|window)`, CRUD, overlap-window validation, cache + bust.
- `operation_cost_burden_rule_repository` — lightweight + detail per CLAUDE.md.
- `operation_cost_burden_rule_controller` — `GET/POST/PUT/DELETE /api/operation_cost/burden_rules`, gated `OPERATION_COST.view` / `.edit` + `SENSITIVE_COST`.

Changed — burden resolution moves from one fleet number to per-type:
- `operation_cost_snapshot_service` — `compute_snapshot` keeps the `computed` `burden_uplift`, but the canonical burden path becomes `resolve_burden`-aware; expose the resolved descriptor.
- `overhead_allocation_service.compute_burden_for_wo` (per-WO burden endpoint) — resolve the WO's vehicle-type method instead of always dividing the pot. `_burden_by_vehicle` (ADR-106 km-share) is unchanged in math but the page must not conflate its derived % with a declared rate.
- `wo_burdened_pl/compose.py` — per-row `resolve_burden`; new `burden_method` / `burden_source` columns; footer/summary "method by type" (see [[Report — WO Burdened P&L]]).
- `pricing_console_service` — per-trip `resolve_burden` on the trip's vehicle type; declared methods bypass the window-zero-direct guard (see [[Integration — Pricing Console × Cost Ledger]]).

Unchanged / not affected:
- `wo_p_and_l`, `vehicle_pl`, `vehicle_type_pl` — direct P&L, no burden applied; the reconciliation guard from [[ADR-122]] is the only thing they gained. Adding a burdened column to any of them later would consume `resolve_burden` the same way.
- `finance_accrual_service`, `cost_overview_service`, `monthly_operational_cost` report — no burden multiplier; untouched.
- `work_order.cost` and every write path — untouched. Declared burden is report/pricing-side only.

## Related

- [[ADR-005 — Finance vs Operations Cost Views]] — unchanged; burden stays report-side and unpersisted
- [[ADR-069 — Reports Module]] — the burden multiplier whose source this ADR makes pluggable
- [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share]] — the *derived* per-type lens; distinct from this *declared* per-type rate
- [[ADR-122 — Fleet Fixed Cost Absorption and the Idle Gap]] — the overhead/idle measures that become informational under a declared method
- [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] — the per-VehicleType method-selector precedent; `percent_of_direct` depends on its fixed-share fix
- [[ADR-118 — ActualCost Creation Methods and Re-Derivation]] — the `method` enum precedent
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — caching for the resolver
- [[Report — WO Burdened P&L]] · [[Monthly Operational Cost]] · [[Integration — Pricing Console × Cost Ledger]] — the three surfaces that consume the resolver
- [[Cost Rule]] · [[Vehicle Type]] · [[Work Order]]
