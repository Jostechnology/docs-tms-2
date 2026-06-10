# ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards

#decision #module/pricing-console #status/active

## Status

Active. **Amends [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]** — specifically its V1 "Cost-only output. No markup logic. No suggested price" scope line. ADR-073's architecture (stateless console, scenario-as-ephemeral, overhead read at compute time, save-through-Quotation) is unchanged and remains the spine. This ADR adds a *suggested-price* layer on top of the existing cost engine, four new calculator tools, and a persisted **Rate Card** artifact.

> Reworked 2026-06-05 after design review. The first draft claimed Rate Cards "materialise a tiered PriceRule on Quotation attach" — that path collides with [[ADR-020 — Service Is Per-Customer]] (a PriceRule can only hang off a `QuotationService`, which requires a per-customer, per-lane `Service`; the console's `save_as_quotation` deliberately refuses to auto-create those). The Rate Card is now a **reference artifact with a manual apply**, not an auto-materialiser. The two suggested-price layers also conflated *markup* and *margin*; they are now distinct. See [Alternatives](#alternatives-considered).

> **Shipped 2026-06-05** (code; app-level smoke-test still pending). BE: `fuel_price_override` + fuel-line split on compute; `m_rate_card`/`m_rate_card_tier` (migration applied), repo/service/controller, `RATE_CARD` permission seed. FE: in-console `MarginCalcPanel` + `MarginSimulatorModal`; `/pricing/rate-cards` (Rate Card Generator); `/pricing/spot-quote` (Spot Quote, reuses `SaveAsQuotationModal`). This ADR's text reflects the as-built behaviour (cost gating via `SENSITIVE_COST` redaction; Simulator absolute fuel price; midpoint cell costing). Product Margin Calculator remains deferred behind [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]].

## Context

[[ADR-073]] shipped the Pricing Console as a cost-only tool: it tells an operator what a hypothetical trip *costs* (direct + burdened) and makes the human type the selling price into the save modal. That was the right V1 line. V1 is shipped.

Operators now have a second-order need the cost-only console does not serve: **"given this cost, what should I charge?"** The legacy TMS answered this with a bulk reference grid (`calc_quotation_longterm` in `../jos-tms-api/services/quotation.py`) — a `vehicle_type × fuel-price-band × distance-band` table that, for a target profit %, printed a suggested price per cell. Operators relied on it for contract lanes and quick quotes. The new system has no equivalent; the team has been back in spreadsheets.

The handoff vision (`tms-2/PricingHandoff.md`) sketches ten modules. Reconciled against the obsidian model:

- **Quote Comparison** already exists as `ScenarioComparePanel` — extend, don't rebuild.
- **Profitability Dashboard** is the Reports module's job ([[ADR-069 — Reports Module]] / [[ADR-071]]); building it in Pricing would duplicate `wo_burdened_pl` and `revenue_by_customer`. Excluded.
- **Product Margin Calculator** is a FE surface over [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]]'s COGS model, which has no code yet. Sequenced *after* ADR-075 is built.
- **Price Suggestion Engine** (historical/ML) needs 3–6 months of clean trip data. Deferred.
- **Surcharge Builder** conflates trip `incidentals` (a cost) and `PriceRule` (a revenue add-on); the cost-vs-revenue call is unresolved. Parked; not in this ADR.

What remains is a coherent suite of *calculators* sharing one new primitive: a suggested price.

## Decision

**Add a suggested-price layer to the Pricing module and build four calculator tools on top of it. The suggested price is a display/quoting aid only — never written as committed Order revenue. Committed revenue always flows through a [[Price Rule]] ([[ADR-007 — PriceRule Mirrors CostRule]]), preserving [[ADR-006 — Revenue Lives on Order, Not Work Order]] and the [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped|cost_plus drop]]. A Rate Card is a persisted, reusable reference artifact (the legacy grid); it does not auto-create Services, QuotationServices, or PriceRules. Applying a Rate Card to a quote is a manual operator action that copies a value into an existing QuotationService's PriceRule.**

### The suggested-price model — markup vs margin, kept distinct

The first draft used "margin" for two different formulas. They are now separate, explicitly labelled knobs. **Markup** is a percentage *of cost*; **margin** is a percentage *of price*. They are not interchangeable (30% markup on cost 800 = price 1040 = 23% margin).

**Layer 1 — the hint (markup OR margin, operator's choice).** A pure display computation over the cost the console already returns:

```
# markup basis
suggested_price = burdened_cost_total × (1 + markup_pct / 100)
# margin basis
suggested_price = burdened_cost_total / (1 − margin_pct / 100)
```

This is advisory; it never persists as Order revenue. Because it is a quoting aid and not committed Order pricing, it does **not** reintroduce `cost_plus` (which [[ADR-022]] dropped specifically to keep committed Order revenue knowable at confirmation). Every UI that shows a Layer-1 number labels which basis (`markup_pct` or `margin_pct`) produced it.

**Layer 2 — the commitment (PriceRule).** The operator trials a candidate [[Price Rule]] (`flat | per_km | per_weight | per_stop | tiered`, all present in `PriceRuleMethod`) against the route and reads back the resulting price and its **gross margin**:

```
candidate_price  = evaluate(PriceRule, route)              # per ADR-007 method formulas
gross_margin_pct = (candidate_price − burdened_cost_total) / candidate_price × 100
```

The PriceRule is the thing that gets saved. Layer 1 *suggests*; Layer 2 *commits*. Tools that target a margin and then build a PriceRule use the margin→price formula above so the two layers reconcile.

### Backend contract changes (prerequisite for the tools)

The current `/pricing/scenarios/compute` cannot drive the Simulator as-is. Two additive changes, both backward-compatible:

1. **`fuel_price_override` (optional, THB/litre)** on the compute path and `trip_cost_service.estimate_trip_cost`. When present, the fuel term is `lpk × fuel_price_override × km` instead of `lpk × price_per_litre(date) × km` ([[ADR-044]]). Absent → today's behaviour. This is what powers the fuel-sensitivity sweep.
2. **Split the `variable_cost` line.** Today `_compute_trip_cost_stack` lumps `fuel + maintenance + tire` into one `variable_cost` (`pricing_console_service.py`). The cost stack must return `fuel` as its own field (alongside `maintenance_tire`) so the FE can render fuel sensitivity and so a Rate Card can audit its cost basis. `variable_cost` is retained as the sum for back-compat.

### Tools in scope

All four are bespoke FE per [[feedback]] discipline, reading the existing/extended `/pricing/scenarios/compute`.

1. **Margin / Break-even Calculator.** Thinnest layer: type a price → see gross margin; type a target markup *or* margin → see the Layer-1 suggested price; read the break-even price (`burdened_cost_total`, margin = 0). Pure FE arithmetic over the compute response.

2. **Margin Simulator.** Controls for selling price, **fuel price** (absolute THB/litre), and **distance ±%**; live margin readout, break-even line, recommended price band (min / target / max).
   - Fuel control → re-calls compute with `fuel_price_override = <typed THB/litre>`. *(Implemented as an absolute price input, not the ±% originally sketched: the base fuel price is resolved server-side and is cost-sensitive, so the FE cannot derive `base × (1±x%)` without exposing it. Absolute input reaches the same sensitivity goal.)*
   - Distance slider → scales `distance_m` **and** `duration_s` together (duration ∝ distance at the route's implied average speed). This is an estimate — fixed-cost and driver-salary shares are duration-based, so distance cannot move alone honestly. Labelled as an approximation; exact figures require a real re-route.

3. **Rate Card Generator.** The legacy grid, reborn. Inputs: vehicle type, fuel-band config (start / end / step → buckets, mirroring legacy `m_oil_price_config`), distance-band config (start / step / max), and a target `markup_pct` or `margin_pct`. Each cell calls compute at the distance **band midpoint** with the fuel band's midpoint as `fuel_price_override` (duration estimated as `distance / 50 km/h`), then applies the Layer-1 formula to the burdened cost. Output: a `fuel_band × distance_band` grid of suggested prices, **persisted as a Rate Card**. *(Midpoint costing and the 50 km/h assumption are defaults, configurable later.)*

4. **Spot Quote Generator.** Form-based, no map. Inputs: approximate distance (or origin/destination), vehicle type, cargo weight, date. It **synthesises a route-shaped trip** — `{ distance_m, duration_s: distance_km / assumed_avg_speed × 3600 }`, no polyline — and feeds it through the *existing* compute / `save_as_quotation` path (which read only `distance_m` and `duration_s`, never the polyline). Output: estimated cost, Layer-1 hint, Layer-2 PriceRule price + margin, save-as-Quotation-draft.

### Rate Card — the persisted reference artifact

A **Rate Card** is a reusable, versioned, time-ranged grid of suggested prices for one vehicle type, optionally bound to a customer. It is a *reference document*, not a pricing rule. It never auto-creates a Service, QuotationService, or PriceRule.

**`m_rate_card`**
```
rate_card_id          PK
label                 varchar
customer_id           FK m_customer  NULL  (NULL = generic template; set = customer ref)  ondelete SET NULL
vehicle_type_id       FK m_vehicle_type      ondelete RESTRICT
status                enum(draft | active | archived)
valid_from            date NULL
valid_to              date NULL
basis                 enum(markup | margin)
target_pct            decimal          (the markup% or margin% the grid was generated at)
cost_basis_snapshot   JSON             (ALL rate inputs at generation: fixed_cost_per_day,
                                        maintenance_cpk, tire_cpk, lpk, fuel_price_per_litre,
                                        driver rates, plus the fuel/distance band configs)
generated_at          datetime
version               int              (close-and-replace, mirrors PriceRule mutation discipline)
group_id              int              (multi-tenant)
+ AuditMixin
```

**`m_rate_card_tier`** — one row per grid cell
```
rate_card_tier_id     PK
rate_card_id          FK m_rate_card    ondelete CASCADE
min_km                decimal
max_km                decimal
fuel_band_label       varchar NULL      (which fuel bucket this cell belongs to)
cost_basis            decimal           (burdened cost at generation — redacted unless SENSITIVE_COST.view)
suggested_price       decimal           (Layer-1 result for this cell)
```

**Staleness.** A card snapshots its full `cost_basis_snapshot`, not just fuel. On open, the FE compares each snapshot input against the currently-resolved rate primitive; any drift (fuel, maintenance CPK, tire CPK, fixed cost, driver rate) flags the card stale with the specific changed input named. Fuel-only staleness was the first draft's bug.

**Applying a card to a quote (manual).** There is no auto-attach. The operator, working in a Quotation that already has a `QuotationService` for the lane and vehicle type (created the normal way, preserving [[ADR-020]]), can "copy from rate card": the chosen tier's `suggested_price` (or the whole tier set, as a `tiered` PriceRule's `params.tiers`) is written into that QuotationService's PriceRule `params`. This is operator-initiated, targets an existing QuotationService, and never fabricates a Service. It matches `save_as_quotation`'s existing "does NOT auto-create QuotationServices" discipline.

### Permissions

Two distinct mechanisms — *page/action* gating (decorators) and *field* gating (redaction):

- **Page/action gating** reuses [[ADR-074 — Cost and Pricing Permission Modules]]:
  - Console + quote-draft actions → **`PRICING_CONSOLE.view / create / edit / delete`** (under the `PRICING` main module). `PRICING` itself is a sidebar grouping, used in no permission call. The Spot Quote saves through this (`PRICING_CONSOLE.create`).
  - **Rate Card CRUD is a new sub-module `RATE_CARD`** (under `PRICING` main) with `view / create / edit / delete`. *Not* folded into `PRICING_CONSOLE.create` (which ADR-074 defines as "create Quotation drafts"). Added to `seeds/permissions.yml`.
- **Field-level cost/price gating** is *not* `OPERATION_COST.view` (that gates the cost-snapshot endpoint, a different surface). Money fields use the existing **`SENSITIVE_COST` / `SENSITIVE_PRICE` redaction registry** in `app/utils.py` (`redact_sensitive`): `cost_basis` / `cost_basis_snapshot` → `SENSITIVE_COST.view`; `suggested_price` → `SENSITIVE_PRICE.view`. So a user with `RATE_CARD.view` + `SENSITIVE_PRICE.view` but not `SENSITIVE_COST.view` sees suggested prices with cost nulled out. The in-console Margin calc/Simulator are gated by `canSeeCost()` (= `SENSITIVE_COST.view`) since their math reveals cost.

## Alternatives Considered

### A. Keep cost-only; suggested price stays in spreadsheets
The ADR-073 status quo. **Rejected** — the legacy grid was load-bearing; spreadsheets lose the audit trail and shared cost primitives.

### B. Suggested price = markup only (no PriceRule layer)
Every tool just does `cost × (1+markup)`. **Rejected** — no clean bridge from "suggested" to "committed"; a saved quote would carry a flat number with no rule, breaking per_km/tiered revenue reproduction ([[ADR-006]]/[[ADR-007]]). Markup is kept as the hint; PriceRule as the commit.

### C. Rate Card auto-materialises a PriceRule on Quotation attach *(first-draft decision, reversed)*
The original ADR-085 said attaching a card snapshots a `tiered` PriceRule onto a QuotationService. **Rejected on review** — a `PriceRule` requires a `QuotationService` (`con_sqlalchemy.py:993`), which requires a per-customer, per-lane `Service` (NOT NULL FK, ADR-020). A Rate Card is customer- and lane-agnostic; there is no Service to attach to, and `save_as_quotation` refuses to auto-create one *by design*. Auto-materialisation would either fail or force a per-lane Service per card, killing the "one grid, many lanes" value. Replaced by the manual copy-to-existing-QuotationService path.

### D. Rate Card as throwaway reference (legacy behaviour, no persistence)
Generate, view, print, discard. **Rejected** (operator decision, 2026-06-05) — contract lanes reuse the same card for months; the negotiated artifact and its cost-basis snapshot are worth keeping. Persisted-as-reference chosen — first-class row, but a *document*, not a rule.

### E. Rate Card as a new PriceRule subtype instead of its own table
Model the grid as a fat PriceRule. **Rejected** — PriceRule is a per-QuotationService snapshot keyed by `(quotation, service, vehicle_type)` ([[ADR-021]]); no home for a customer-agnostic, multi-fuel-band reusable grid. Rate Card is the reusable *source*; the operator copies from it into a PriceRule.

### F. Build Surcharge / Seasonal-Zone / Customer-Tier pricing now
**Deferred** — surcharges need the unresolved cost-vs-revenue call; seasonal/zone and customer-tier are PriceRule-modifier layers worth their own ADR. None blocks the calculator suite.

## Consequences

- **Good:** Restores the legacy fuel-grid capability inside the system, with audit trail and a snapshotted cost basis instead of spreadsheets.
- **Good:** ADR-006/007/020/022 fully preserved — committed revenue flows only through PriceRule; the Rate Card never fabricates Services or rules; the suggested price is advisory.
- **Good:** Markup vs margin are now distinct, so the Layer-1 hint and Layer-2 read-back reconcile instead of contradicting.
- **Good:** `SENSITIVE_COST`/`SENSITIVE_PRICE` field redaction lets sales staff use the suggested-price tools and see prices without seeing raw cost.
- **Tradeoff:** Two new BE behaviours are required before the Simulator/Generator work — `fuel_price_override` and the split `fuel` line. Additive and back-compat, but real work and must land first.
- **Tradeoff:** Rate Card adds two tables and a CRUD surface ADR-073 avoided. Justified: it is a deliberate reusable artifact, not exploratory scenario state; scenarios remain ephemeral.
- **Tradeoff:** Applying a card to a quote is manual (operator must have a QuotationService first). This is friction, but it is the *correct* friction — it preserves the per-customer Service model. A future ADR could add a "promote card → Service + QuotationService" shortcut if demand warrants.
- **Tradeoff:** The distance slider is an approximation (duration scaled, not re-routed); exact numbers need a real route. Documented in-UI.
- **Tradeoff:** Product Margin Calc — arguably the highest-value tool — is blocked on ADR-075 and not delivered here.

## Migration

Net-new tables `m_rate_card` and `m_rate_card_tier`. No existing data touched. No schema change to `m_quotation`, `m_quotation_service`, or `m_price_rule` — applying a card writes into existing PriceRule `params`. New `RATE_CARD` permission sub-module in `seeds/permissions.yml`. Compute-contract additions (`fuel_price_override`, split `fuel`) are additive. First persisted surface in the Pricing module; scenarios remain ephemeral per ADR-073.

## Related

- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] — **amended** (cost-only scope line)
- [[ADR-007 — PriceRule Mirrors CostRule]] — suggested-price Layer 2 + the copy-to-PriceRule apply
- [[ADR-020 — Service Is Per-Customer]] — why Rate Card cannot auto-attach; manual apply preserves it
- [[ADR-021 — QuotationService Keyed by Vehicle Type]] — PriceRule attachment keying
- [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped]] — why the markup hint is not cost_plus
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — preserved; committed revenue stays PriceRule-driven
- [[ADR-005 — Finance vs Operations Cost Views]] — preserved; cost gating via SENSITIVE_COST field redaction
- [[ADR-044]] — fuel as `lpk × price_per_litre`; basis for `fuel_price_override`
- [[ADR-074 — Cost and Pricing Permission Modules]] — PRICING_CONSOLE / OPERATION_COST reuse; RATE_CARD added
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — blocks the deferred Product Margin Calculator
- [[ADR-069 — Reports Module]] — why Profitability Dashboard stays out of Pricing
- [[Price Rule]] — domain concept extended by the suggested-price layers
- [[Pricing Console — Overview]] — module surface to update with the new tools
- `tms-2/PricingHandoff.md` — FE vision doc reconciled by this ADR
- legacy `../jos-tms-api/services/quotation.py::calc_quotation_longterm` — the grid being reborn
