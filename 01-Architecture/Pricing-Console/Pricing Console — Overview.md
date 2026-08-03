# Pricing Console — Overview

#module/pricing-console #status/active

> Planner-cockpit-shaped sandbox for cost-based pricing decisions. User drops ad-hoc locations (not necessarily registered customers), arranges them across one or more hypothetical trips, and reads back the full cost stack — direct + overhead burden — to inform a quote. Ephemeral by default; one button saves the scenario as a [[Quotation]] draft. The natural home for overhead context at pricing time, without violating [[ADR-013 — Driver as Cost Entity, Not Employee]].

> **Updated by [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] (2026-06-15).** Persistence and output changed: scenarios now save to a dedicated `m_pricing_scenario_draft` entity (not a Quotation), location entry gains name-search (reuses `POST /geocode/forward`), and the console can **commit a scenario directly to a spot-mode Order** ([[ADR-048]]) and optionally chain **Work Orders** ([[ADR-090]]). The "Save as Quotation draft" capability is removed. Rows in the tables below describing Quotation save/round-trip and "saving independently of Quotation" are superseded by ADR-095.

## Why This Exists

LSPs that quote purely on perceived per-trip cost go bankrupt — overhead is real money the office bears regardless of which truck moves. But the system already (correctly) refuses to allocate overhead onto `work_order.cost` per [[ADR-013]], because there is no honest per-trip allocation key for controller salaries or office rent. The two truths together create a gap: pricing users need to *see* overhead at decision time, even though it must not be baked into per-WO source data.

The previous solution shape — surfacing the [[Monthly Operational Cost]] snapshot as a widget on the Quotation page — was a partial answer. It told users "here is your overhead" without giving them a place to actually play with route patterns and read back full cost. The Pricing Console subsumes that widget and provides the full surface: locations in, multi-trip layout, cost stack out, overhead applied honestly at the scenario level, optional save-as-Quotation.

This is also the system's first **stateless tool** module — every previous module has a database identity. The console deliberately does not, until the user clicks "Save."

## Scope

**In scope (V1):**

| Capability | Notes |
|---|---|
| Ad-hoc location entry | Drop on map, or pick from registered customer locations / yards |
| Multi-trip per scenario | A scenario is N trips. Each trip = one vehicle + ordered stops, mirroring [[Planner Console]] |
| Asset abstraction — both modes | Vehicle by type (uses type-average rates) OR specific vehicle (uses that vehicle's actual fixed_cost_share). Same for driver: by pattern OR specific |
| Routing via [[Open Route Service]] | Distance, duration, polyline. Reuses existing `ORSClient` and `directions_proxy`. Auto-sequence deferred to VRP arrival |
| Cost stack per trip | `fixed_cost_share` + `variable_cost` + `driver_cost` + `incidentals_estimate`. Composed from existing Cost Ledger primitives ([[Cost Per Km]], [[Driver Rate]], vehicle [[Cost Rule]]) |
| Scenario totals | Σ trip direct cost + applied overhead share + burdened total |
| Overhead block | Reads [[Operation Cost Snapshot]] endpoint at scenario level; window selector (`closed_month`, `trailing_3mo`). Same multiplier math as [[Report — WO Burdened P&L]], surfaced live |
| Scenario compare | Side-by-side panel comparing N whole scenarios (each with its own trip layout) |
| Save as Quotation draft | Writes a [[Quotation]] row with `status=DRAFT` via [[Order Management — Overview]]. Round-trippable — opening the Quotation reloads the console |
| Bidirectional entry | Path A: blank console → save as quote. Path B: open existing Quotation → console as editor |

**Out of scope (V1):**

| Capability | Why deferred |
|---|---|
| ~~Auto-sequence stops within a trip~~ | **Delivered by [[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]]** — "Auto-route" runs the existing solver (one mixed-fleet call) to split stops across trips by capacity and sequence them. Manual ordering still available |
| Service time per stop | Deferred to VRP arrival. V1 uses ORS `duration_s` only for driver salary share |
| ~~Markup / suggested price~~ | **No longer out of scope — added by [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards]]** (2026-06-05). The console still defaults to cost-only; suggested price is an additive *hint* layer (see Calculator Suite below). Committed revenue still flows only through a [[Price Rule]] |
| ~~Multi-vehicle optimisation (VRP)~~ | **Delivered by [[ADR-096 — Pricing Console VRP Auto-Routing via the Existing Solver]]** — operator sets a vehicle pool (types × counts) + origin; the solver splits + sequences. In-house only; weights drive the capacity split |
| Saving scenarios independently of Quotation | A scenario without a Quotation has no audit identity. If the user wants persistence, they save as a quote (status=DRAFT is fine) |
| Geocoding free-text addresses | Out for V1. Users drop on map or pick from registered locations / yards, same as [[Planner Console]] |
| Dashboards / activity tracking | Console is a tool, not a tracked workflow. No dashboard tile |

## Calculator Suite (ADR-085, shipped 2026-06-05)

A *suggested-price* layer added on top of the cost engine. The suggested price is a display **hint only** — never committed revenue; that still flows through a [[Price Rule]] ([[ADR-006 — Revenue Lives on Order, Not Work Order]]/[[ADR-007 — PriceRule Mirrors CostRule]]). Markup (% of cost) and margin (% of price) are kept distinct.

| Tool | Surface | What it does |
|---|---|---|
| Margin / Break-even calc | In-console panel (`MarginCalcPanel`) | Type price → gross margin + markup; type target → suggested price; break-even = burdened cost. Gated by `canSeeCost()` |
| Margin Simulator | In-console modal (`MarginSimulatorModal`) | Sliders for absolute fuel price + distance ±%, live cost/margin, recommended price band. Uses `compute`'s `fuel_price_override` |
| Rate Card Generator | `/pricing/rate-cards` (`RATE_CARD` perm) | Legacy fuel×distance×margin grid reborn → persisted as a [[Rate Card]] reference artifact |
| Spot Quote | `/pricing/spot-quote` (`PRICING_CONSOLE` perm) | Fast form, no map — synthesises a route-shaped trip, reuses `compute` + `save_as_quotation` |

Two BE additions support these: optional `fuel_price_override` on `/pricing/scenarios/compute`, and a `fuel` line split out of `variable_cost`. See [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards]] for the full design and the [[Rate Card]] concept.

## Screen Sketch

Same cockpit layout as [[Planner Console]] — map dominates, panels float over it.

```
┌──────────────────────────────────────────────────────────────────────┐
│  [Pricing Console]    [Scenario 1 ▼]  [+ Add Scenario]  [Compare ⊞] │
├──────────────────────┬───────────────────────────────────────────────┤
│                      │                                               │
│  Locations           │                                               │
│  ┌───────────────┐   │                                               │
│  │ + Drop on map │   │                                               │
│  │ + Pick saved  │   │                                               │
│  └───────────────┘   │                  MAP                          │
│  • L1 Bangkok yard   │           (Google Maps + ORS polyline)        │
│  • L2 Pickup A       │                                               │
│  • L3 Pickup B       │                                               │
│  • L4 Drop C         │                                               │
│  • L5 Drop D         │                                               │
│                      │                                               │
│  Trips               │                                               │
│  ▼ Trip 1            │                                               │
│    Vehicle: [Type ▼] │                                               │
│    [10-wheeler]      │                                               │
│    Driver: [Patt ▼]  │                                               │
│    [main + 1 helper] │                                               │
│    Stops: L1→L2→L4   │                                               │
│  ▼ Trip 2            │                                               │
│    ...               │                                               │
│  [+ Add Trip]        │                                               │
│                      │                                               │
├──────────────────────┴───────────────────────────────────────────────┤
│  Cost Stack — Scenario 1                              Window: [3mo▼] │
│  ─────────────────────────────────────────────────────────────────── │
│  Trip 1: direct=8,200 (fix 1.2k + var 5.0k + drv 2.0k + inc 0)        │
│  Trip 2: direct=4,500 (fix 0.8k + var 2.7k + drv 1.0k + inc 0)        │
│  ─────────────────────────────────────────────────────────────────── │
│  Direct total:   12,700                                              │
│  Overhead block: 285k/mo · 9.5k/day · 12.0% uplift (trailing 3mo)    │
│  Overhead share: 12,700 × 0.12 = 1,524                                │
│  Burdened cost:  14,224                                              │
│                                                                      │
│  [Save as Quotation Draft]                                           │
└──────────────────────────────────────────────────────────────────────┘
```

Scenario Compare opens a separate drawer with the cost stacks of N scenarios in aligned columns.

## Conceptual Model

A **Pricing Scenario** is the unit of work. See [[Pricing Scenario]] for the full concept definition.

```
PricingScenario (ephemeral, FE state until saved)
├── locations[]                  ← ad-hoc {lat, lng, label, optional_ref}
├── trips[]                      ← like planner trips
│   ├── vehicle_ref              ← type OR specific
│   ├── driver_ref               ← pattern OR specific
│   ├── helpers[]
│   ├── stops[]                  ← ordered subset of locations
│   ├── route                    ← {polyline, distance_m, duration_s} from ORS
│   ├── incidentals_estimate     ← user-entered
│   └── cost_stack
│       ├── fixed_cost_share
│       ├── variable_cost
│       ├── driver_cost
│       └── incidentals
├── overhead_window              ← closed_month | trailing_3mo
└── totals
    ├── direct_cost_total        ← Σ trip cost_stacks
    ├── overhead_snapshot        ← from /operations/overhead_snapshot
    ├── applied_overhead_share   ← direct_cost_total × snapshot.burden_uplift
    └── burdened_cost_total
```

Nothing here writes to `t_work_order`, `t_order`, or `t_quotation` unless the user clicks Save.

## Flows

### Flow A — Sandbox, then save

1. User opens Pricing Console (blank scenario).
2. Drops locations on map.
3. Adds Trip 1; picks vehicle type and driver pattern; assigns stops to it.
4. Console calls `POST /pricing/scenarios/route` for each trip (ORS via existing client).
5. Console calls `POST /pricing/scenarios/compute` for cost stack on each trip.
6. Console calls `GET /operations/overhead_snapshot?window=trailing_3mo`, computes scenario totals.
7. User optionally clones the scenario, tries a different trip split.
8. User opens Scenario Compare to see all variants side-by-side.
9. User picks a scenario, clicks Save as Quotation Draft.
10. Save modal asks for customer + final price (user types).
11. `POST /pricing/scenarios/save_as_quotation` writes a `Quotation` row with `status=DRAFT`, stores scenario data as part of the draft.

### Flow B — Quote-first

1. User opens an existing draft Quotation.
2. "Open in Pricing Console" button (or default if quote has scenario data attached).
3. `GET /pricing/scenarios/from_quotation/<id>` returns scenario shape.
4. Console loads it as Scenario 1.
5. User edits trips / costs / scenario layout.
6. Save updates the same Quotation row.

### Flow C — Scenario compare

Independent of save. The compare drawer is always available once ≥ 2 scenarios exist in the session, regardless of whether any is saved.

## Cost Composition

Computed by `pricing_console_service.compute_cost_stack(scenario)` on the backend. Per-trip:

```
fixed_cost_share = vehicle.fixed_cost_per_day × (trip.duration_s / 86400)
                   — when vehicle is "type", use type's average fixed_cost_per_day
                   — when vehicle is specific, read its active CostRule (fixed_time)

variable_cost    = (trip.distance_m / 1000) × cost_per_km(vehicle_ref, fuel_price_anchor)
                   — uses Cost Per Km module ([[Cost Per Km]])
                   — fuel anchor: today's price (V1) or scenario-supplied (V2)

driver_cost      = per_trip_amount(driver_ref)
                 + per_km_amount(driver_ref) × (trip.distance_m / 1000)
                 + driver_salary_share = monthly_salary × (trip.duration_s / month_seconds)
                   — per [[ADR-019]] duration share
                   — V1 ignores service time per stop (deferred)

incidentals      = user-entered estimate (tolls/parking/port fees)
```

Scenario totals:

```
direct_cost_total      = Σ trip.cost_stack.direct
overhead_snapshot      = /operations/overhead_snapshot?window=<chosen>
applied_overhead_share = direct_cost_total × overhead_snapshot.burden_uplift
burdened_cost_total    = direct_cost_total + applied_overhead_share
```

Full formula and edge-case treatment lives in [[Integration — Pricing Console × Cost Ledger]].

## Routing Composition

Per trip:

1. Translate `stops[]` into ORS-shaped coordinates `[[lng, lat], ...]`. **ORS wants lng-lat, not lat-lng** — handled by the existing client (`app/transport/ors_client.py`).
2. Call `POST /pricing/scenarios/route` → backend invokes `ORSClient.directions(coords, profile='driving-hgv' for trucks)`.
3. Receive `{polyline, distance_m, duration_s}`.
4. FE decodes polyline with `window.google.maps.geometry.encoding.decodePath(encoded)` — same as [[Planner Console]] PlannerMap.
5. Map renders polyline. Distance/duration feed cost stack.

ORS errors degrade gracefully:

- **ORS unreachable** — backend raises `OuterServicesError`; FE shows banner "Routing unavailable — please retry"; trip cost stack shows direct=null with a "Distance unknown" indicator. Save is disabled until all trips have a successful route.
- **No route exists** between coords (e.g., island with no ferry profile) — same handling, with the error message routed through.

Caching policy and self-hosted vs public instance discussion in [[Integration — Pricing Console × ORS]].

## Overhead Block

Calls `GET /operations/overhead_snapshot?window=<window>`. The endpoint returns:

```json
{
  "window_label": "trailing_3mo (2026-02, 2026-03, 2026-04)",
  "window_from": "2026-02-01",
  "window_to": "2026-04-30",
  "monthly_operational_cost_total": 285000,
  "monthly_average": 95000,
  "daily_average": 3166.67,
  "direct_cost_total_in_window": 2375000,
  "burden_uplift": 0.12,
  "burden_uplift_pct": "12.0%"
}
```

Same numerator/denominator as [[Report — WO Burdened P&L]] — single source of truth, no math duplication. The endpoint is also embedded as a standalone widget elsewhere — see "Other Surfaces" below.

Windows supported: `closed_month` (default for board-pack reading), `trailing_3mo` (default in the console, smooths lumpy months). `same_period` is **not** supported here — only the WO Burdened P&L report uses it.

Edge cases mirror the report:

- **Direct cost in window = 0** → `ValidationError` from the endpoint. Console shows "No burden multiplier available — fleet has zero direct cost in selected window. Pick a different window."
- **Overhead in window = 0** → `burden_uplift = 0`, scenario shows direct = burdened with a flag.

## Quotation Handoff

[[Quotation]] already has `status` enum `draft → sent → accepted/rejected/expired`. Console saves at `DRAFT`.

**Save (forward):**

```
POST /pricing/scenarios/save_as_quotation
{
  scenario: { ...full scenario shape... },
  customer_id: 42,
  quoted_price: 18000,
  notes: "optional"
}
→ { quotation_id: 1234 }
```

Writes a Quotation row + serialised scenario stored on the row (column TBD in [[Integration — Pricing Console × Order Management]] — likely a `scenario_json` JSON column or a side table; the integration doc settles this).

**Open (reverse):**

```
GET /pricing/scenarios/from_quotation/1234
→ { scenario: { ... } }
```

If the Quotation was not console-originated (e.g., entered manually before this module existed), the endpoint returns a "best-effort reconstructed" scenario from Quotation line items, with a flag.

## Other Surfaces (Overhead Snapshot Reuse)

The `/operations/overhead_snapshot` endpoint is dual-purpose. Inside the console, it feeds the overhead block. Outside the console, it powers small read-only widgets at other surfaces where pricing context helps:

| Surface | Widget | Purpose |
|---|---|---|
| [[Monthly Operational Cost]] FE page | Top panel: month total, per-day, current uplift % | Existing page becomes the source-of-truth view; widget makes it pricing-ready |
| [[Quotation]] detail page | Small card: "Current overhead uplift: 12.0%" | Reminder at quote review time |
| [[Order Management — Overview]] order detail page | Same card | For users who price at order creation |
| Future dashboard | Tile: monthly burn + uplift trend | Operational pulse |

These widgets are bespoke read-only displays of the same payload; no shared abstraction beyond the endpoint. Per [[feedback]]: reports/data displays are bespoke, not generic.

## Permissions

New permission modules separate from `REPORT.*`:

| Module | Actions | Holder |
|---|---|---|
| `COST` | `view` | Anyone who reads overhead context (planner, sales, finance) |
| `PRICING` | `view`, `create`, `edit`, `delete` | Sales / pricing role |

Console requires `OPERATION_COST.view` (for overhead block + cost rates) AND `PRICING_CONSOLE.view` (to open the page). Save requires `PRICING_CONSOLE.create`. See [[ADR-074 — Cost and Pricing Permission Modules]] for the full mapping; codes registered in [[seeds/permissions.yml]].

`REPORT.*` permissions stay separate — finance can run the WO Burdened P&L report without needing pricing rights, and a sales user can use the console without finance reporting access.

## What This Module Does Not Do

- **Does not write to `work_order.cost` or `quotation.cost`** at compute time. The only write is the explicit "Save as Quotation Draft."
- **Does not persist scenarios independently** of Quotations. No `t_pricing_scenario` table in V1.
- **Does not propose prices.** Console outputs cost; user decides price.
- **Does not allocate overhead per-trip in a back-distributable way.** Overhead lives at the scenario level only. The per-trip share is for display; it is computed proportional to direct cost (same as [[Report — WO Burdened P&L]]).
- **Does not feed Finance / accounting export.** Per [[ADR-005 — Finance vs Operations Cost Views]], the per-WO and overhead views stay disjoint in finance. The console reads both for display; it does not produce a combined record.
- **Does not auto-sequence stops within a trip in V1.** Defer to VRP integration.
- **Does not replace [[Planner Console]].** Planner schedules real WOs from accepted Orders. Pricing Console plays with hypothetical patterns to set a price. Different stages; the planner downstream of an accepted quote.

## V1 Sequencing

1. **Phase 0 — Docs (current).** This Overview, the Pricing Scenario concept, ADR-073, ADR-074, three integration docs.
2. **Phase 1 — BE foundations.** `overhead_snapshot` endpoint + service. ORS-backed `route` endpoint. `compute` endpoint with per-trip cost stack.
3. **Phase 2 — FE scaffold.** New `src/app/modules/Pricing/` module. Console page + map + location list + trip editor + cost stack. No compare, no save yet.
4. **Phase 3 — Quotation handoff.** `save_as_quotation` + `from_quotation` endpoints. Save modal on FE. Round-trip working.
5. **Phase 4 — Scenario compare.** FE-only feature on top of existing compute endpoint.
6. **Phase 5 — Permission rollout.** Implement `COST` + `PRICING` permission modules per ADR-074. Update role seeds. Coordinate with [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]] for subscription rollout.

## Related

- [[Pricing Scenario]] — the ephemeral object's concept doc
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] — locks the V1 decisions
- [[ADR-074 — Cost and Pricing Permission Modules]] — permission split
- [[Integration — Pricing Console × Cost Ledger]] — cost composition formulas, read-only contract
- [[Integration — Pricing Console × Order Management]] — Quotation handoff (bidirectional)
- [[Integration — Pricing Console × ORS]] — routing endpoint details, caching, error handling
- [[Operation Cost Snapshot]] — the shared endpoint
- [[Monthly Operational Cost]] — overhead data source (numerator)
- [[Quotation]] — destination entity for "Save as Draft"
- [[Planner Console]] — visual/structural sibling; different lifecycle stage
- [[Report — WO Burdened P&L]] — same burden multiplier, retrospective surface
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — preserved; console reads overhead, never writes per-WO
- [[ADR-005 — Finance vs Operations Cost Views]] — disjoint-views discipline preserved
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — revenue allocation happens later, in Order Mgmt
- [[ADR-019 — Driver Salary Allocation by Duration Share]] — duration-share formula used in driver_cost
- [[Cost Per Km]] — variable cost driver
- [[Cost Rule]] / [[Cost Event]] — overhead primitives the snapshot reads
