# ADR-113 — Quote Lifecycle and Rate-Card Binding

#decision #module/pricing-console #module/order-mgmt #status/blocked

> [!danger] BLOCKED / REVERTED — 2026-07-18. The whole `IssuedQuote` approach (entity, lifecycle, funnel report, `QUOTE` permission module, and the frontend) was built and then **fully reverted the same day** — code reset in both repos and the DB downgraded to `a115woslifecycleentry`, so migrations `a116`–`a119` no longer exist. In review it read as a second, parallel "quotation" system that moved no revenue and duplicated the customer's real `Quotation`. **Superseded by a much smaller decision:** let `QuotationService` reference a `RateCard` (i.e. price a quotation lane from the price table) — that lives in [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards|ADR-085]] §3 territory, not a new entity. A dedicated sales-funnel log (win rate, prospect quotes) is deferred until there's real demand (YAGNI). Everything below is kept for history only.

## Status

Accepted — 2026-07-13. **Backend built in three slices:** §1/§4 (IssuedQuote entity + cost snapshot) and the §5 outcome lifecycle on 2026-07-17 (`m_issued_quote`, migration `a116issuedquote`, `QUOTE` permission module, `/api/pricing/issued_quotes`); **§3 rate-card matching + PriceRule provenance on 2026-07-18** (`rate_card_apply_service.match_rate_card` / `validate_provenance`, numeric fuel-band bounds `min_fuel_price`/`max_fuel_price` on `m_rate_card_tier` via migration `a117ratecardfuelbounds`, `GET /api/pricing/rate_cards/match`, stamp verified server-side in both `order_service._create_spot_line` and `quotation_service.create/replace_price_rule`); **§5 win-and-create handoff on 2026-07-18** (`issued_quote_service.win_with_direct_trip`, `POST /api/pricing/issued_quotes/<id>/win` — no schema change). **Frontend + funnel report on 2026-07-18** (tms-2-web): quote-management page at `/pricing/quotes` (`QUOTE` menu entry) — list + filters, issue form with rate-card one-click apply (`GET /rate_cards/match`), lost/expired one-click + won-by-order-id outcome actions; bespoke `quote_funnel` report (BE report package + `a118quotefunnelreport` seed; FE `QuoteFunnel.tsx` under Reports → การเงิน) showing volume, win rate, rate-card discipline, and quoted-vs-realized margin. Still open: the FE win-and-create (`/win`) call needs CreateOrderPage integration (deferred — the won-by-existing-order path is wired); the console-commit conversion entry (deferred — see §5). Amends [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards|ADR-085]] (the manual rate-card apply becomes a one-click, provenance-stamped pre-fill). Explicitly **preserves** [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining|ADR-095]]'s "a draft is always a draft — no status column" decision. Companion: [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]].

> [!warning] Amended 2026-07-18 — see **Amendment** below. The quote is now **decoupled from the Order**: §5 (won conversion / win-and-create) is withdrawn and the `order_id` link in §1 is removed. §2, §3, §4 stand. Read the amendment as the current design; §5 and the `order_id` row are kept only for history.

## Amendment (2026-07-18) — Quote decoupled from the Order; a single pricing spine

Once §1–§5 were built and used, three problems surfaced that this amendment corrects.

**What went wrong**

1. **A parallel pricing path.** Winning a quote against an Order (`order_id`, `/win`, `win_with_direct_trip`) made the quote look like a second, one-shot Quotation — yet it moved no revenue. An Order's revenue only ever changes through a PriceRule snapshotted onto the OrderLine ([[ADR-006 — Revenue Lives on Order, Not Work Order|ADR-006]]/[[ADR-007 — PriceRule Mirrors CostRule|ADR-007]]); the quote sat *beside* that machinery, so "won" left revenue untouched. Correct by the original design, but it read as broken and duplicated the Quotation concept.
2. **Two "quotations" in the UI.** The existing Quotation (`/quotation/list`) and the new IssuedQuote page both surfaced as "ใบเสนอราคา" — a naming collision that invited exactly this confusion.
3. **A framing error about FTL.** This ADR (and ADR-112 as first read) implied FTL *bypasses* Quotation. It does not. `order_service._create_line_for_order` dispatches per line — a line carrying a `quotation_service_id` prices through the Quotation → PriceRule route, otherwise spot — and `direct_trip_service` passes the line straight through. FTL is a **degenerate case of the same spine** ([[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract|ADR-112]], "no model fork"): a type/display flag (`is_dedicated_trip` + `business_segment`) plus planning rules (VRP merge-pool exclusion, one-click WO), **not** a separate pricing path. It can be priced through a Quotation lane like anything else and already supports multiple drops.

**The corrected model — one pricing spine**

```
RateCard (price table: per vehicle_type, ± customer)
   │  one-click apply, provenance-stamped   ← §3, unchanged
   ▼
Quotation → QuotationService (lane) → PriceRule   ← the only thing that prices
   │  snapshot at order creation
   ▼
Order / OrderLine → revenue   ← updates by construction; FTL rides this too
```

Revenue and realized margin live entirely on this spine. There is **no quote → Order path**.

**IssuedQuote becomes an audit / sales-activity snapshot**

The entity is retained but demoted to a pure log — "on date D we offered price P for lane L, to a customer or a prospect; outcome open/won/lost/expired." It computes nothing, links to no Order, and touches no revenue.

- **Drop `order_id`** (column + FK + index) via a new migration (a116 unedited).
- **Remove** `win_with_direct_trip` and `POST /issued_quotes/<id>/win`. `set_status` becomes a plain outcome stamp — `won` no longer takes or needs an order; it records that the deal closed, nothing more. Closed quotes stay immutable.
- **Keep** `status` (win-rate), `cost_snapshot` (§4 — quoted-margin provenance), `rate_card_id` / `scenario_draft_id` (provenance), and the nullable-customer / `contact_name` **prospect** support — the one thing a Quotation (customer NOT NULL) cannot do.
- **§3 is untouched** — the RateCard → PriceRule apply is the healthy price-table binding and stays exactly as built.

**Funnel report (`quote_funnel`)** loses the per-quote realized-margin columns (no `order_id` to join). It keeps quote volume, win rate, quoted value, quoted margin (from `cost_snapshot`), and rate-card discipline. A quoted-vs-realized comparison, if wanted, belongs to a Quotation/Order-level report, not the quote log.

**Frontend** renames the IssuedQuote surface so it reads as a **quote log / sales tracker**, not a second "ใบเสนอราคา"; drops the win-by-order-id action (won is a one-click outcome); trims the realized columns from the funnel page.

**Follow-up (not in this cut):** surface Quotation-lane selection in the Direct-Trip create screen so FTL operators get the Quotation price directly in the UI — the backend already accepts quotation-mode direct-trip lines; only the form doesn't offer it yet.

## Context

Audit of the costing/pricing surface (BE `saas-dev` + FE, 2026-07-13) found the **cost system complete**: CostRule/CostEvent ledger (ADR-070), per-WO ActualCost (ADR-043/097), compute-on-read CPK (ADR-099), scenario drafts and spot-order commit (ADR-095), persisted rate cards (ADR-085) — all live, FE fully wired.

What does not close is the **sales half**. Prices are calculated everywhere and bound nowhere:

1. **Rate cards never touch revenue.** ADR-085 deliberately made apply manual to protect the catalog model — but in practice "manual" means the operator *retypes the number* into a quote or order. No provenance survives.
2. **Outward quotes are unrecorded.** The phone-quote reality: operator runs Spot Quote or the console, tells the customer "12,000 baht", hangs up. Unless a ScenarioDraft is voluntarily saved, the price is gone; even a saved draft has no outcome. The system cannot answer *"how many quotes did we give this month, at what margin, and which did we win?"* — and the deferred price-suggestion engine (ADR-085) will need exactly this history.
3. **Cost-at-quote-time is not snapshotted.** CPK drifts (compute-on-read), so "why did we quote 12,000 six months ago" is unanswerable. RateCard already solved this for itself with `cost_basis_snapshot`; nothing equivalent exists per quote.

## Decision

### 1. `IssuedQuote` — a record minted when a price is given outward

New entity (working name `m_issued_quote`), created by an explicit **"issue quote"** action available from Spot Quote, the Pricing Console, and the rate-card apply. AuditMixin + GroupScopedMixin.

| Field | Notes |
|---|---|
| `issued_quote_id` | PK |
| `customer_id` | FK, **nullable** — prospects without a Customer row quote by free-text `contact_name` |
| `contact_name` | free text, for prospect quotes |
| `lane_summary` | denormalised human-readable origin → drop(s) text |
| `vehicle_type_id` | FK, NOT NULL |
| `quoted_price` | the number given to the customer |
| `cost_snapshot` | JSON — burdened cost stack at issue time (see §4) |
| `source` | enum `rate_card \| console \| spot_quote \| manual` |
| `rate_card_id` / `scenario_draft_id` | nullable FKs — provenance, SET NULL on delete |
| `status` | `open → won \| lost \| expired` |
| ~~`order_id`~~ | ~~nullable FK — set when won~~ — **removed by the 2026-07-18 amendment; the quote no longer links to an Order** |
| `valid_until` | nullable date |
| `notes` | free text |

The quote is a **record of a commercial act**, not a pricing engine: it never computes anything and its `quoted_price` never flows into revenue by itself — committed revenue still always travels through a PriceRule ([[ADR-006 — Revenue Lives on Order, Not Work Order|ADR-006]], [[ADR-007 — PriceRule Mirrors CostRule|ADR-007]]).

Permissions: new `QUOTE` module code (view/create/edit) following the [[ADR-074 — Cost and Pricing Permission Modules|ADR-074]] pattern; issuing from the console additionally requires the existing `PRICING_CONSOLE` view.

### 2. ScenarioDraft stays statusless

ADR-095's invariant holds: drafts have no lifecycle. A draft is a scratchpad; **issuing is a separate act that produces an IssuedQuote**, exactly as committing is a separate act that produces an Order. A quote may reference the draft it came from; the draft never learns about the quote.

### 3. Rate-card one-click apply with provenance

The Direct Trip creation form ([[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract|ADR-112]]) and the quotation editor **pre-fill their price from the matching rate-card tier** (vehicle type + distance band + current fuel band). The operator can always override. On accept, `rate_card_id` is stamped into the resulting PriceRule params (and onto the IssuedQuote when one is issued).

ADR-085's principle is intact: rate cards still never auto-create Services, QuotationServices, or PriceRules — apply remains a deliberate operator act. This ADR only removes the retyping and adds provenance. New derived metric for free: **quoted-vs-rate-card discipline** (how far operators deviate from the card, per operator/lane).

**Implementation decisions (2026-07-18), beyond the ADR text:**

- **Matching is a lookup, never a recomputation.** `match_rate_card(vehicle_type_id, distance_km, customer_id?, fuel_price_per_litre?)` picks the persisted tier cell — the price returned is `tier.suggested_price` verbatim, even if an operator hand-edited it after generation. Cells are half-open on both axes `[min_km, max_km)` × `[min_fuel_price, max_fuel_price)`, matching how the generator built them. A missing card / missing fuel price / out-of-grid lane returns `{matched: false, reason}` rather than raising — having no card for a lane is ordinary, and the caller just skips the pre-fill.
- **Fuel bands became numeric columns.** `RateCardTier` carried the band only as the display string `fuel_band_label` ("30-32"); matching by today's fuel price would have meant parsing a label to make a pricing decision. Added `min_fuel_price`/`max_fuel_price` (migration `a117ratecardfuelbounds` backfills existing labels once); rows whose bounds are NULL never match (the band is unknown, and guessing it would misprice a real job).
- **The provenance stamp is server-verified, not trusted.** The stamp (`rate_card_id`, `rate_card_tier_id`, `rate_card_suggested_price`) rides inside `PriceRule.params`, which both creation paths pass through verbatim — so it arrives client-supplied. Before persisting, `validate_provenance` confirms the card exists, the tier belongs to that card, and the card prices the line's actual vehicle type; otherwise the quoted-vs-card discipline metric would rest on a claim. A stamp is never required — most prices are not card-derived, and params without one pass untouched.

### 4. Cost snapshot at issue time

`cost_snapshot` copies the burdened cost stack the operator saw when quoting (same pattern as `RateCard.cost_basis_snapshot`). This does **not** weaken [[ADR-002 — Compute on Read, Cache When Needed|ADR-002]]: costs of record remain derived on read; the snapshot is *provenance* — the same philosophy as PriceRule snapshots on OrderLine. Margin-at-quote-time becomes auditable forever, independent of CPK drift.

### 5. Won conversion and the closed funnel  — ⚠️ WITHDRAWN by the 2026-07-18 amendment

> The whole of §5 (quote → Order handoff, `order_id`, `win_with_direct_trip`, the `/win` endpoint, and the "closed funnel" diagram) is superseded. The quote no longer creates or links an Order; `won` is a plain outcome stamp. Realized margin lives on the Quotation/Order spine, not on the quote. The text below is retained for history only.

"Mark won" on an open quote hands off to order creation — the Direct Trip flow (ADR-112) or the console commit — pre-filled from the quote, then sets `status=won` + `order_id`. `lost` and `expired` are manual (expiry may be cron-assisted via `valid_until` later; not required for v1).

This closes the FTL sales funnel end-to-end, every arrow recorded:

```
rate card → quote issued → won → Direct Trip Order → WO → actual cost → realized margin
```

Report-side (bespoke per [[ADR-071 — Report Frontend Rendering Pattern|ADR-071]]): win rate per lane/customer/operator, quoted margin vs realized margin, quote volume, rate-card discipline.

**Implementation decisions (2026-07-18), beyond the ADR text:**

- **Two win paths, not one.** `set_status(quote, 'won', order_id)` links an order that *already exists*; `win_with_direct_trip(quote, order_spec)` (`POST /issued_quotes/<id>/win`) *creates* the order from the quote and then closes it won — the primary §5 act. The endpoint carries `ORDER_LIST.create` + `WORK_ORDER.create` on top of `QUOTE.edit`, since it materializes an Order+WO.
- **A quote can't build the order alone — the operator supplies the stops.** A quote holds free-text `lane_summary`, not structured stops, so `win_with_direct_trip` takes the ADR-112 Direct Trip line payload (locations, allocation, work-order block) from the operator and fills the rest from the quote: `customer_id`, `line.vehicle_type_id`, and — when the operator gives no pricing — a flat price of `quoted_price` carrying the quote's rate-card `rate_card_id` provenance forward onto the order's PriceRule (only while the line still prices the quote's vehicle type).
- **Pre-fill, not lock, on price.** The operator may override the quoted price at win-time (a negotiated close-at). The IssuedQuote keeps its own frozen `quoted_price`, so quoted margin (quote) and realized margin (order revenue vs actual cost) stay independently readable — they are different numbers by design.
- **Prospect quotes demand a customer at win.** A quote with no `customer_id` (prospect, quoted by `contact_name`) requires the operator to name a customer in `order_spec` at win-time — an Order cannot exist without one.
- **All-or-nothing, order-first.** `create_direct_trip` is atomic on its own (order + WO, compensating delete if the WO leg fails) and commits before the quote is closed. The quote is closed won only against an order that already exists, so a failed WO leg leaves the quote open with no order — never a won quote pointing at nothing. If the close itself failed after the order committed, the order stands and the operator re-links via the `set_status` path.
- **Console-commit conversion deferred.** §5 names the Pricing Console commit as a second conversion target; only the Direct Trip handoff is built. Wiring won-status into `commit_scenario_to_order` waits until operators actually win quotes from the console.

### 6. Non-goals

- **No persistence of live calculators.** The console's computed cost stack, MarginSimulator perturbations, and the Product Margin page remain honest scratchpads (ADR-002). Product-quote logging waits for real demand.
- **No quote document generation mandate.** A printable quote can ride [[ADR-098 — Multi-Tenant Document Generation — Tenant Templates and Canonical Context Contract|ADR-098]] later; not in scope.
- **No CRM.** Follow-ups, reminders, pipelines stay out; `status` + `notes` is the ceiling.

## Consequences

- Every price given outward becomes a durable, outcome-tracked fact with its cost basis attached — the raw material for the ADR-085 price-suggestion engine and for basic sales management, which today runs on memory and spreadsheets.
- Rate cards graduate from reference documents to the default starting point of every FTL price, without violating the no-auto-materialization principle.
- ADR-095's clean draft semantics survive; the lifecycle lives on a new entity purpose-built for it.

## Related

- [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards]] — amended (§3); price-suggestion engine consumer (§1)
- [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] — preserved (§2)
- [[ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract]] — the won-conversion target
- [[ADR-002 — Compute on Read, Cache When Needed]] · [[ADR-006 — Revenue Lives on Order, Not Work Order]] · [[ADR-007 — PriceRule Mirrors CostRule]]
- [[ADR-074 — Cost and Pricing Permission Modules]] — permission pattern
- [[ADR-071 — Report Frontend Rendering Pattern]] — funnel reports are bespoke
