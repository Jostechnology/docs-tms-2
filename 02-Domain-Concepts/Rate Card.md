---
tags: [concept, module/pricing-console, status/active]
---

# Rate Card

#concept #module/pricing-console #status/active

> A persisted, reusable reference grid of suggested prices for one vehicle type — the legacy fuel×distance×margin table, reborn. A **document, not a pricing rule**: it never auto-creates a Service, QuotationService, or [[Price Rule]]. Introduced by [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards]].

## Definition

A Rate Card answers "for vehicle type T, at fuel price band F and distance band D, what should I charge to hit my target markup/margin?" — across a whole grid at once. It is the first deliberately-persisted artifact in the Pricing module (scenarios remain ephemeral per [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]).

Each cell's price is a Layer-1 **hint** (display-only, never committed revenue). Committed revenue still flows only through a [[Price Rule]] ([[ADR-006 — Revenue Lives on Order, Not Work Order]]).

## Structure

- **`m_rate_card`** — `label`, `customer_id` (NULL = generic template; SET NULL on customer delete), `vehicle_type_id`, `status` (draft/active/archived), `valid_from`/`valid_to`, `basis` (markup | margin), `target_pct`, `cost_basis_snapshot` (full rate inputs at generation), `generated_at`, `version`.
- **`m_rate_card_tier`** — one row per grid cell: `min_km`/`max_km`, `fuel_band_label`, `cost_basis` (burdened cost, redacted unless `SENSITIVE_COST.view`), `suggested_price`.

## How a cell is priced

```
direct      = trip_cost(vehicle_of_type, distance=band_midpoint,
                        duration=distance/50kmh, fuel_price_override=fuel_band_midpoint)
burdened    = direct × (1 + overhead.burden_uplift)
suggested   = markup:  burdened × (1 + target_pct/100)
              margin:  burdened / (1 − target_pct/100)
```

Markup (% of cost) and margin (% of price) are distinct — `basis` records which the card was built on. Midpoint costing and the 50 km/h duration assumption are defaults, configurable later.

## Staleness

`cost_basis_snapshot` captures *all* rate inputs at generation (fixed cost, maintenance/tire CPK, LPK, fuel price, driver rates, band configs) plus a `reference_cell`. A card is flagged stale by recomputing the reference cell and comparing — any drift (not just fuel) surfaces. Mutation discipline mirrors [[Price Rule]]: to reprice, generate a new card (close-and-replace), don't edit tiers.

## Applying a card to a quote (manual)

There is **no auto-attach**. A Rate Card cannot become a PriceRule automatically, because a PriceRule must hang off a `QuotationService`, which requires a per-customer, per-lane [[Service]] ([[ADR-020 — Service Is Per-Customer]]) — and `save_as_quotation` deliberately refuses to fabricate those. Instead the operator, working in a Quotation that already has a QuotationService for the lane, copies a tier's price into that rule's `params`. Operator-initiated, targets an existing rule, never invents a Service.

## Permissions

- CRUD gated by the `RATE_CARD` sub-module (`view/create/edit/delete`) under the `PRICING` main module ([[ADR-074 — Cost and Pricing Permission Modules]]).
- Field redaction: `suggested_price` → `SENSITIVE_PRICE.view`; `cost_basis`/`cost_basis_snapshot` → `SENSITIVE_COST.view` (via the `redact_sensitive` registry). A sales user with price-but-not-cost visibility sees suggested prices with cost nulled.

## Related

- [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards]] — the decision
- [[Pricing Console — Overview]] — module surface (Calculator Suite section)
- [[Price Rule]] — the commit primitive a card is copied into
- [[ADR-007 — PriceRule Mirrors CostRule]] / [[ADR-020 — Service Is Per-Customer]] — why apply is manual
- [[Cost Per Km]] / [[Driver Rate]] / [[Cost Rule]] — cost-basis inputs
- legacy `../jos-tms-api/services/quotation.py::calc_quotation_longterm` — the grid being reborn
