# Pricing Scenario

#concept #module/pricing-console #status/active

> The unit of work in [[Pricing Console — Overview|Pricing Console]] — one priced route layout over a set of ad-hoc locations, composed as N trips. Ephemeral: lives in frontend state and never touches the database until the user explicitly saves it as part of a [[Quotation]]. No `t_pricing_scenario` table exists in V1.

## Definition

A Pricing Scenario represents one operator's answer to "if we ran this job with this fleet pattern, what would it cost us?" It is not a contract, not an order, not a Work Order. It is a *what-if* — disposable by design.

A scenario is created blank, edited freely (locations, trips, asset choices), and either discarded or saved. Discard = close the page. Save = serialise the scenario into a Quotation row with `status=DRAFT` (see [[Integration — Pricing Console × Order Management]] for the mapping question — there is a real modelling decision there, captured separately).

## Structure

```
PricingScenario
├── id                    ← FE-only UUID, never persisted as a primary key
├── label                 ← user-typed, free-text ("BKK-Pattaya pattern 2-truck")
├── locations[]
│   └── {
│         id              ← FE-only UUID
│         lat, lng        ← geographic point
│         label           ← free-text or copied from registered ref
│         type            ← 'pickup' | 'drop' | 'yard_origin'
│         ref             ← optional FK { kind: 'customer_location' | 'yard' | 'subcontractor_location', id }
│       }
├── trips[]
│   └── {
│         id              ← FE-only UUID
│         label           ← optional ("Truck A morning leg")
│         vehicle_ref     ← {mode: 'type', vehicle_type_id} OR {mode: 'specific', vehicle_id}
│         driver_ref      ← {mode: 'pattern', main_role, helper_count} OR {mode: 'specific', driver_id, helper_ids[]}
│         stop_ids[]      ← ordered references into scenario.locations[]
│         route           ← {polyline, distance_m, duration_s} from ORS; null until computed
│         incidentals_estimate    ← user-entered: { tolls, parking, port_fees, other }
│         cost_stack      ← {fixed_cost_share, variable_cost, driver_cost, incidentals, direct_total}
│                            null until backend compute returns
│       }
├── overhead_window       ← 'closed_month' | 'trailing_3mo' (default trailing_3mo)
└── totals                ← computed; not persisted; recomputed on every input change
    ├── direct_cost_total           ← Σ trip.cost_stack.direct_total
    ├── overhead_snapshot           ← payload from /operations/overhead_snapshot
    ├── applied_overhead_share      ← direct_cost_total × overhead_snapshot.burden_uplift
    └── burdened_cost_total
```

A session may hold multiple scenarios in parallel (for [[Scenario Compare]]). Each is independent.

## Lifecycle

```
blank → working → [saved as Quotation DRAFT] OR [discarded on close]
```

- **Blank** — page loaded, no locations, no trips.
- **Working** — user has added at least one location. Cost stack may be partial (no trips yet, or trips without routes). Scenario is fully editable.
- **Saved** — operator clicked "Save as Quotation Draft" and the backend wrote a Quotation row. The scenario payload is serialised onto the Quotation (storage shape per [[Integration — Pricing Console × Order Management]]). Round-trippable: opening the same Quotation reloads the scenario.

A saved scenario can still be edited in the console — that's just "open the Quotation → modify → save." Edits update the existing Quotation row. The DRAFT status only changes when the operator explicitly progresses the Quotation (`sent`, `accepted`, etc.) through the standard Quotation workflow, not from inside the console.

A scenario that has been used to generate an `accepted` Quotation cannot be edited in the console — the contract is committed. The console would open it read-only or refuse to open it; the FE chooses.

## Multi-Trip Semantics

A scenario can have one trip ("single truck does all stops") or many ("two trucks split the work"). When multi-trip:

- Each location is referenced by exactly one trip's `stop_ids` — no shared stops across trips (drops can't be split mid-scenario in V1).
- Each trip is routed independently via ORS. Distance/duration/polyline are per-trip.
- Cost stack is per-trip; scenario totals sum them.
- Overhead is applied at scenario level, not per-trip. The reason: there's no honest per-trip overhead allocation key. The display can show "trip share = trip_direct × scenario_uplift" if useful, but that's a render, not a stored field.

Multi-trip optimisation (deciding *which* split is cheapest) is **not** automated in V1. The operator manually decides the split; the scenario compare panel lets them see results side-by-side.

## Relationship to Other Entities

| Entity | Relationship |
|---|---|
| [[Work Order]] | None at runtime. A scenario is not a WO. A Quotation later generates Orders, Orders later generate WOs. The chain is downstream and decoupled. |
| [[Order]] | None directly. Scenario → Quotation (DRAFT) → optionally `sent`/`accepted` → Orders created from that Quotation through standard Quotation→Order flow per [[Integration — Quotation × Order]]. |
| [[Quotation]] | Save target. One scenario serialises into one Quotation row. The Quotation's `QuotationService` lines are *not* auto-generated from the scenario in V1 — see [[Integration — Pricing Console × Order Management]] for why. |
| [[Service]] | None. The scenario's locations are ad-hoc and not promoted to Services. If the operator later wants to formalise this pattern as a reusable Service, that's a separate manual step in Order Management. |
| [[Cost Rule]] / [[Cost Event]] | Read-only inputs. The console reads vehicle/driver CostRules and the Monthly Operational Cost snapshot. Nothing is written. |
| [[Cost Per Km]] | Read-only input. Variable cost source. |
| [[Driver Rate]] | Read-only input. Driver cost source. |

## What This Is Not

- **Not a Work Order template.** WO templates would have to honour planner constraints (real customers, real fleet availability, real time windows). A scenario deliberately ignores those — the whole point is to play.
- **Not a Service.** Services are reusable route templates owned by a customer per [[ADR-020]]. Scenarios are one-off explorations not tied to a customer until save.
- **Not a Quotation by itself.** The Quotation is what gets created at save time. The scenario is the *input* to that save, plus the serialised record for round-trip.
- **Not auditable through standard channels in V1.** Since it's not a database entity until save, an unsaved scenario leaves no trace. That's the design.
- **Not persisted independently of a Quotation.** If the operator wants persistence, they save as a Quotation. No "private drafts" outside the Quotation hierarchy.

## Related

- [[Pricing Console — Overview]]
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]
- [[Integration — Pricing Console × Cost Ledger]]
- [[Integration — Pricing Console × Order Management]]
- [[Integration — Pricing Console × ORS]]
- [[Quotation]]
- [[Work Order]]
- [[Cost Rule]]
- [[Cost Per Km]]
- [[Driver Rate]]
- [[Monthly Operational Cost]]
