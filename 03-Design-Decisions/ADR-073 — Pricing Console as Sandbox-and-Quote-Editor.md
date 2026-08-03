# ADR-073 — Pricing Console as Sandbox-and-Quote-Editor

#decision #module/pricing-console #status/active

## Status

Active. New module. Defines the architectural shape of [[Pricing Console — Overview|Pricing Console]] — a stateless, planner-cockpit-shaped tool for cost-based pricing decisions that reads overhead at compute time and never writes per-Work-Order cost.

> **Amended by [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] (2026-06-15).** Two V1 decisions below are reversed: (1) "Ephemeral by default… the only persistence path is via Quotation" — scenarios now persist in a dedicated `m_pricing_scenario_draft` table; the Quotation save path is removed. (2) Alternative B's rejection of a scenario table no longer holds, because its rationale ("Quotation already provides save semantics") collapsed once the Quotation save path was removed. The cost-integrity invariants (ADR-013/005/006/019) are untouched. ADR-095 also adds a direct spot-Order commit and optional Work-Order chaining — see that ADR.

## Context

The system has two related-but-unsolved gaps in pricing support.

**Gap 1 — Overhead invisible at pricing time.** [[ADR-013 — Driver as Cost Entity, Not Employee]] correctly forbids allocating overhead onto `work_order.cost`: there is no honest per-trip key for office-staff salary or facility rent. [[Monthly Operational Cost]] routes overhead through `CostRule` + `CostEvent` with `entity_type ∈ {user, facility}`, kept disjoint from per-WO cost per [[ADR-005 — Finance vs Operations Cost Views]]. Both decisions are sound. Together they mean an operator quoting a job has no built-in surface that shows them their overhead position. The current escape valve is [[Report — WO Burdened P&L]] — but that is retrospective (priced WOs only), finance-scoped, and run-via-report; it does not help at the moment of quoting a hypothetical job.

For LSPs that bid purely on perceived per-trip cost, this gap is solvent-killing. A truck that looks 25% margin on direct cost may be 16% on burdened cost; price it at "we make money" and you steadily run out of cash.

**Gap 2 — No place to explore route patterns before commitment.** Customers ask "what would you charge for A→B→C→D?" An operator wants to play with that: try one truck, try two trucks, try a different driver class, see costs change. The current system has no exploratory surface — [[Planner Console]] schedules accepted Orders into real WOs against real fleet availability, not hypotheticals. Quotation creation is a single form with no map and no cost composition. Anything resembling exploration today happens in spreadsheets, outside the system, with no audit trail and no shared cost primitives.

Both gaps point at the same missing module: a stateless tool that lets an operator drop ad-hoc locations, lay out hypothetical trips, see honest cost (direct + overhead), and optionally save the result as a Quotation draft.

A previous design iteration considered surfacing overhead as a standalone widget on the Quotation page. That answers Gap 1 partially but not Gap 2 — it tells you the overhead number without letting you play. This ADR supersedes that idea by folding the widget into the larger console; the same endpoint still powers small widgets at other surfaces (see [[Pricing Console — Overview]]#Other Surfaces).

## Decision

**Build a new module — Pricing Console — as a stateless exploratory tool. It reads cost primitives and overhead snapshot at compute time, composes per-trip cost stacks for hypothetical routes, sums to a scenario total, and applies overhead at the scenario level. Nothing writes to source data except the explicit "Save as Quotation Draft" action, which writes through to the existing [[Quotation]] entity.**

### V1 scope (locked 2026-05-22)

- **Ephemeral by default.** Scenarios live in frontend state. No `t_pricing_scenario` table. The only persistence path is via Quotation.
- **Multi-trip per scenario.** A scenario is N trips; each trip has its own vehicle, driver, and ordered stops. Mirrors [[Planner Console]]'s trip-cockpit shape.
- **Both asset abstractions.** Vehicle by type (uses type-average rates) OR specific vehicle (uses that vehicle's active CostRule). Same for driver: by pattern OR specific.
- **Cost-only output.** No markup logic. No suggested price. The console displays cost; the operator types their own price in the save modal.
- **Scenario compare.** Side-by-side panel comparing N whole scenarios in one session. Cost lines aligned; deltas highlighted.
- **Bidirectional Quotation entry.** Save creates a Quotation draft; open loads a Quotation draft back into the console for editing. Round-trippable.
- **ORS for routing.** Reuses existing `ORSClient` at `app/transport/ors_client.py` and the existing `planning_service.directions_proxy` shape. Polyline encoded by ORS, decoded FE-side with the Google Maps SDK exactly as [[Planner Console]] does.
- **No auto-sequence within a trip in V1.** The operator orders stops manually. Auto-sequence deferred to VRP integration.
- **No service time per stop in V1.** Trip duration = ORS `duration_s`. Driver salary share uses that duration directly. Service time deferred to VRP integration.
- **New permission modules `COST` and `PRICING`** — see [[ADR-074 — Cost and Pricing Permission Modules]].
- **Bespoke FE per [[feedback]] discipline** — no shared abstractions; cost stack and scenario compare are purpose-built components.

### Preserved invariants

- **[[ADR-013]]** — per-WO cost is `entity_type ∈ {vehicle, driver}` only. Console reads overhead; never writes to `work_order.cost` or any per-WO surface.
- **[[ADR-005]]** — finance vs operations cost views stay disjoint. The console displays overhead alongside direct cost for *pricing decisions* — a use case neither finance reporting nor operations dashboards serve. The Finance / accounting export remains unchanged.
- **[[ADR-006]]** — revenue lives on Order, not WO. Console deals in cost only; revenue allocation happens later in [[Integration — Quotation × Order]] when the Quotation is accepted and Orders are created.
- **[[ADR-019]]** — driver salary allocation by duration share. Console uses the same formula at compute time: `salary × trip.duration_s / month_seconds`.

## Alternatives Considered

### A. Standalone overhead widget on Quotation page

Render the [[Monthly Operational Cost]] totals as a small card on the Quotation detail page. No exploration surface. **Rejected** — solves Gap 1 partially, doesn't solve Gap 2. The widget itself survives this ADR as a side-effect, powered by the same `/operations/overhead_snapshot` endpoint the console uses internally.

### B. Persistent `t_pricing_scenario` table

Make scenarios first-class DB entities with their own lifecycle, searchable, editable, owned by a user. **Rejected** — adds storage and a query surface for what is fundamentally exploratory work. The Quotation entity already provides "save when you want to commit" semantics through `status=DRAFT`. Adding a parallel persistence path duplicates that mechanism without buying anything.

A weaker form of this alternative would be a side-table linked to Quotation for the serialised scenario payload (instead of a JSON column on Quotation). That's a storage-shape question, not an architectural one — settled in [[Integration — Pricing Console × Order Management]].

### C. Extend Quotation page into a console

Turn the Quotation editor itself into the exploratory surface. **Rejected** — Quotation in this system is a customer-bound service catalog (per [[ADR-020]], [[ADR-021]]), not a quote letter. Forcing exploration into the Quotation editor requires a customer selection up front, which is exactly the wrong moment to demand it. The console must work without a customer until save.

### D. Build into Planner Console

Reuse the planner cockpit's map + trip editor and let operators "plan in pricing mode." **Rejected** — different lifecycle stage. Planner schedules real accepted Orders into real WOs with real fleet availability; mixing it with exploratory work risks accidental commits and confuses the planner's permission model (operations team, not sales). The visual similarity is intentional — both are trip cockpits — but they are different modules.

### E. Per-trip overhead allocation

Apply overhead uplift to each trip independently (`trip.direct × scenario.uplift`) and surface that as the per-trip "burdened cost." **Partially rejected** — the *display* may show per-trip share for operator readability, but the allocation has no honest meaning at the trip level (overhead is fleet-wide). The number stored on save (if any) is the scenario-level burdened total, not the trip-level share. The trip-share render is decorative.

### F. Auto-sequence and VRP in V1

Use ORS optimisation or a VRP solver to pick stop order and split stops across trips. **Rejected for V1** — VRP integration is a separate workstream. Forcing it into V1 either blocks ship date or produces a half-baked optimisation that operators have to second-guess. V1 = manual ordering, V2 onwards = VRP swap-in behind the same compute interface.

## Consequences

- **Good:** Closes Gaps 1 and 2 with a single coherent module. Operators get exploration *and* honest overhead context at the same surface, at the same time.
- **Good:** Zero impact on per-WO cost integrity. ADR-013 holds. Per-WO dashboards, reports, and exports are unchanged. The "honest allocation" line is preserved.
- **Good:** No new database surface in V1. Quotation already owns "save when ready"; we reuse it. Lower migration cost, fewer moving parts.
- **Good:** The shared overhead snapshot endpoint becomes a reusable primitive — small read-only widgets on other pages cost nothing extra.
- **Good:** FE structure mirrors [[Planner Console]]. Engineers building it have a working visual + interaction reference.
- **Tradeoff:** Scenarios that are not saved leave no trace. An operator who plays for an hour, closes the page, and tries to recover their work has nothing. Mitigation: the page should warn before unload if there are unsaved scenarios.
- **Tradeoff:** The scenario→Quotation mapping has a real design call — see [[Integration — Pricing Console × Order Management]]. V1 picks the simplest path (scenario payload as JSON side-store on Quotation, no auto-generated QuotationServices); the heavier "auto-generate QuotationServices" path is rejected for now because it collides with [[ADR-020]]'s "Service is per-customer, reusable" semantics.
- **Tradeoff:** Without service time per stop, trip duration in V1 is driving-only, which under-estimates the driver salary share for jobs with significant loading/unloading. Documented as a V1 limitation; users can compensate via the incidentals field if needed.
- **Tradeoff:** Without auto-sequence, the operator may pick suboptimal stop orders. This is acceptable for V1 because the scenario compare panel makes "try a different order" cheap.

## Migration

None — net new module. No existing data is touched.

## Related

- [[Pricing Console — Overview]] — module surface
- [[Pricing Scenario]] — the ephemeral object's concept doc
- [[ADR-074 — Cost and Pricing Permission Modules]] — permission split
- [[Integration — Pricing Console × Cost Ledger]] — cost composition formulas
- [[Integration — Pricing Console × Order Management]] — Quotation handoff (with the scenario→catalog mapping question)
- [[Integration — Pricing Console × ORS]] — routing endpoint details
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — preserved
- [[ADR-005 — Finance vs Operations Cost Views]] — preserved
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — preserved
- [[ADR-019 — Driver Salary Allocation by Duration Share]] — preserved; used in driver_cost compute
- [[ADR-020 — Service Is Per-Customer]] — informs why scenarios do not auto-generate QuotationServices
- [[ADR-021 — QuotationService Keyed by Vehicle Type]] — informs the scenario→catalog mapping question
- [[ADR-069 — Reports Module]] — report-side allocation principle (this module is a tool, not a report)
- [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]] — coordinate permission module rollout
- [[Monthly Operational Cost]] — overhead data source
- [[Report — WO Burdened P&L]] — retrospective counterpart; same burden multiplier formula
