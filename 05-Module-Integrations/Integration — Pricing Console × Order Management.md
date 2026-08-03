# Integration — Pricing Console × Order Management

#integration #module/pricing-console #module/order-mgmt #status/active

> **Superseded mapping — see [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] (2026-06-15).** Option A below (scenario payload stored as `scenario_json` on a DRAFT Quotation) is **replaced**: in-progress scenarios now persist in a dedicated `m_pricing_scenario_draft` entity, and committing a scenario creates a **spot-mode Order directly** ([[ADR-048]]), optionally chaining Work Orders ([[ADR-090]]). The line "Does not create Orders" is reversed. Option B's rejection still stands — commits go through spot-mode, **not** auto-generated QuotationServices, so [[ADR-020]]/[[ADR-021]] remain intact. The Option-A description is kept below for history; do not implement it.

> How a saved [[Pricing Scenario]] becomes (and reloads from) a [[Quotation]]. This integration has a real modelling decision flagged at the top — the scenario's shape and Quotation's structure do not line up trivially, and V1 picks the simplest honest mapping.

## The Mapping Question

A [[Quotation]] in this system is **not** a single quote letter. Per [[ADR-020]] and [[ADR-021]], it is a customer-bound service catalog: long-lived (`valid_from`/`valid_to`), containing one or more `QuotationService` lines, each keyed by `(service, vehicle_type)` and bound to a `PriceRule`. Customers do not get a new Quotation per inquiry; they get one Quotation (per validity window) listing all available service+vehicle_type combinations at agreed prices.

A Pricing Scenario, by contrast, is a one-off pricing exercise over ad-hoc locations with one or more hypothetical trips. The locations are not Services (Services are reusable templates per [[ADR-020]]). The trips do not necessarily correspond to QuotationService rows. The output is a *cost-aware quote* for one specific job pattern, not a catalog entry.

So "save as Quotation draft" does not have an obvious mapping. Three honest options exist:

### Option A — Empty Quotation + scenario payload as side-store (recommended, V1)

Save creates a new [[Quotation]] row with `status=DRAFT`, bound to the chosen customer, and stores the full scenario payload as serialised JSON either (a) in a new `scenario_json` column on `t_quotation` or (b) in a new side table `t_quotation_pricing_scenario` keyed 1:1 to Quotation.

- The Quotation has **no** `QuotationService` rows generated automatically. The operator promotes the priced pattern into formal QuotationService entries later, manually, through the standard Quotation editor — when (and if) the pattern becomes a reusable catalog entry.
- The scenario JSON preserves everything needed for round-trip (`from_quotation` reload), audit ("what cost did we see when we set this price?"), and future "compare quote-cost-vs-actual-cost" analysis.
- The quote's `quoted_price` is what the operator typed in the save modal. It is not derived from any QuotationService.

**Why recommended:** Preserves [[ADR-020]] (Services are reusable per-customer route templates, not auto-created from one-off scenarios). Preserves [[ADR-021]] (QuotationService keyed by `service+vehicle_type`, which our ad-hoc-location scenario doesn't naturally produce). Keeps the data model invariant; the new content (scenario payload) is opaque to existing Quotation logic. Simplest migration.

**Storage shape choice between (a) `scenario_json` column on `t_quotation` and (b) side table:** V1 picks **(a)** — a nullable JSON column. Reasons: only console-originated Quotations have this column populated; queries on the payload are not expected in V1; a side table adds a join with no payoff. Migration is a single `ALTER TABLE` adding a nullable JSON column. If V2 needs queryable scenario data, promote to a side table without changing the read API.

### Option B — Quotation + auto-generated single QuotationService

Save creates a Quotation and a single QuotationService line representing the priced pattern. **Rejected for V1.**

- Would require materialising the scenario's location pattern as a `Service` entity. Services per [[ADR-020]] are *reusable* per-customer route templates, defined deliberately by the operator. Auto-creating a Service from a one-off scenario clutters the catalog with throwaway entries.
- Would require choosing a single `vehicle_type` for the QuotationService — but a scenario can have multiple trips with different vehicle types. Either we'd produce N QuotationServices (catalog explosion) or we'd lose multi-vehicle fidelity (data loss).
- Would force the PriceRule on the QuotationService to capture a one-off quoted price, semantically muddling "price agreed by contract" with "price quoted for this job."

### Option C — New top-level entity `t_pricing_quote` separate from Quotation

Save creates a new entity entirely, not in the Quotation tree. Conversion to a real Quotation happens as a separate operator action later. **Rejected for V1.**

- Forks the "thing you give a customer" concept into two entities (Quotation vs PricingQuote). Operators have to learn the distinction.
- Forks reports, dashboards, billing handoff. Each downstream consumer must learn both.
- Existing FE Quotation pages would not list pricing-console outputs without changes.
- The user's instinct was "save as Quotation draft" — Option C diverges from that.

## V1 Decision

**Option A.** Pending operator/user sign-off on the storage shape choice (JSON column vs side table — V1 picks JSON column for simplicity).

```
ScenarioSave → Quotation row (status=DRAFT)
                ├── customer_id (from save modal)
                ├── valid_from / valid_to (sensible defaults; operator can edit later)
                ├── notes (from save modal)
                ├── scenario_json (full serialised scenario)
                ├── (no QuotationService rows yet)
                └── quoted_price (new column? or notes? — see below)
```

`quoted_price` storage: V1 stores it inside `scenario_json` as `scenario.quoted_price`. No new top-level column on `t_quotation`. The Quotation entity itself remains pricing-agnostic at the Quotation level (pricing lives on QuotationService per [[Quotation]]'s domain doc), so adding a Quotation-level price would conflict with the catalog model. The console UI displays the quoted price from the scenario payload.

When the operator later promotes the pricing exercise into formal QuotationService entries, they manually create those entries through the standard Quotation editor. The scenario payload remains as audit history.

## Save Flow

```
POST /pricing/scenarios/save_as_quotation
Body:
{
  scenario: PricingScenario,
  customer_id: int,
  quoted_price: number,
  valid_from?: date,    // default: today
  valid_to?: date,      // default: today + 30 days
  notes?: string,
}
→ 201
{
  quotation_id: int,
  scenario_id_in_quotation: "uuid",   // FE scenario UUID, preserved for round-trip
}
```

Backend logic:

1. Service-layer validates `customer_id` exists and the caller has `PRICING_CONSOLE.create`.
2. Service-layer validates scenario completeness (all trips have routes, all trips have vehicle+driver refs).
3. Service-layer recomputes cost stacks server-side before persisting (do not trust the FE's cached numbers — the snapshot may have moved).
4. Service-layer stores `quoted_price` and recomputed totals inside `scenario_json` as `scenario.computed_at_save = {...}`.
5. `Quotation` row inserted with `status=DRAFT`, `scenario_json` populated.
6. Returns the Quotation ID + the preserved scenario UUID.

Failure modes:

- `ValidationError (400)` — scenario incomplete (missing routes, missing refs, etc.).
- `NotFoundError (404)` — `customer_id` not found.
- `AuthorizationError (403)` — caller lacks `PRICING_CONSOLE.create`.

## Open Flow

```
GET /pricing/scenarios/from_quotation/<quotation_id>
→ 200
{
  scenario: PricingScenario,        // reconstructed from quotation.scenario_json
  quotation_meta: {
    quotation_id: int,
    customer_id: int,
    status: "draft",
    quoted_price: number,
    saved_at: datetime,
  },
}
```

Backend logic:

1. Service-layer validates caller has `PRICING_CONSOLE.view`.
2. Loads `Quotation` row, checks `status='draft'` (V1: only draft quotations are editable in the console; sent/accepted/rejected/expired open read-only).
3. Deserialises `scenario_json` into the scenario shape.
4. If `scenario_json` is null (the Quotation was not console-originated — e.g., entered manually before the console existed), returns:

```
{
  scenario: null,
  reason: "quotation_not_console_originated",
  reconstruction_hint: { ...best-effort from quotation_services... },
  quotation_meta: { ... },
}
```

FE handles the null case with a banner: "This quotation was not created in the Pricing Console — open it in the standard Quotation editor instead."

Failure modes:

- `NotFoundError (404)` — quotation_id not found.
- `AuthorizationError (403)` — caller lacks `PRICING_CONSOLE.view`.

## Update Flow (Edit existing draft)

```
PUT /pricing/scenarios/quotation/<quotation_id>
Body: { scenario, quoted_price, notes? }
→ 200 { quotation_id, scenario_id_in_quotation }
```

Same validation as save. Requires `PRICING_CONSOLE.edit`. Only `status=draft` quotations are editable through this endpoint; others reject with `ValidationError: "Only draft quotations are editable."`

## Delete Flow

```
DELETE /pricing/scenarios/quotation/<quotation_id>
→ 204
```

Soft-delete or hard-delete per the Quotation module's existing pattern. Requires `PRICING_CONSOLE.delete`. Same draft-only restriction.

## Status Transitions

The console only ever creates / edits / deletes `status=DRAFT` quotations. Progression to `sent` / `accepted` / `rejected` / `expired` happens through the standard Quotation workflow outside the console. This keeps lifecycle responsibilities clean:

- **Console** = compose the pricing exercise, write it to a DRAFT quote.
- **Quotation editor** = mature the draft into a sent quote (add formal QuotationServices, send to customer, track acceptance).

A DRAFT quote without QuotationServices cannot be `sent` — the Quotation editor enforces that. So a console-saved draft must be promoted (manual QuotationService creation) before going out the door.

## Serialised Scenario Shape

Stored in `quotation.scenario_json`:

```json
{
  "version": 1,
  "label": "BKK-Pattaya 2-truck",
  "locations": [...],
  "trips": [
    {
      "id": "...",
      "vehicle_ref": {...},
      "driver_ref": {...},
      "stop_ids": [...],
      "route": {"polyline": "...", "distance_m": ..., "duration_s": ...},
      "incidentals_estimate": {...},
      "cost_stack_at_save": {...}
    },
    ...
  ],
  "overhead_window": "trailing_3mo",
  "computed_at_save": {
    "direct_cost_total": ...,
    "overhead_snapshot": {...},
    "applied_overhead_share": ...,
    "burdened_cost_total": ...,
    "snapshot_timestamp": "ISO-8601"
  },
  "quoted_price": ...,
  "saved_at": "ISO-8601"
}
```

`computed_at_save` preserves the cost numbers at save time even if rates/overhead later change — important for audit ("what did we see when we set this price?").

`version` lets future schema evolutions migrate gracefully.

## What Is Preserved Through Round-Trip

| Field | Preserved exactly | Notes |
|---|---|---|
| Locations | Yes | Coordinates, labels, refs all stored |
| Trip layout | Yes | Including stop order per trip |
| Vehicle/driver refs | Yes | Type vs specific mode preserved |
| Routes | Yes | Polylines and distances stored |
| Incidentals | Yes | |
| Cost stacks | Yes — values at save time | Recomputing on open will show *current* rates, which may differ; FE shows both ("saved 8,200 / current 8,350") |
| Overhead snapshot | Yes — at save time | Same caveat as cost stacks |
| Quoted price | Yes | Operator can edit on re-open |

The intent: opening a draft three days after saving shows the operator both what they originally quoted on, and what the same scenario would cost today.

## What Is Not Preserved

- **No QuotationServices auto-generated.** The Quotation's QuotationService list is whatever the operator manually adds through the standard Quotation editor.
- **No bookkeeping of pre-save scenario history.** A scenario edited five times between blank and save has no version history — only the final save's payload exists.

## What This Integration Does Not Do

- **Does not auto-create Services.** Per [[ADR-020]], Services are deliberately defined; the console doesn't mint them.
- **Does not auto-create QuotationServices.** Per [[ADR-021]], those are keyed by `(service, vehicle_type)` and require a `PriceRule`; the console doesn't manufacture those.
- **Does not progress Quotation status.** Only saves at `DRAFT`. Promotion to `sent` is the operator's separate action via the Quotation editor.
- **Does not create Orders.** Order creation happens through [[Integration — Quotation × Order]] once the Quotation is `accepted` — far downstream.
- **Does not modify accepted/sent/expired quotations.** Console operates on drafts only.

## Open Questions

1. **Storage shape (JSON column vs side table).** V1 picks JSON column. Confirm with the user; trivial to swap if they prefer a side table.
2. **Service promotion path.** When an operator wants to turn a console-saved pattern into a reusable Service + QuotationService catalog entry, is there a UI shortcut from the saved Quotation back into the Service editor with the scenario pre-filled? V1 says no (manual via standard editor). V2 could add a "Promote to Service" button.
3. **Should a sent/accepted Quotation be openable in the console read-only?** V1 says no (only drafts open). V2 could add read-only view for audit ("show me the cost picture we quoted on").

## Related

- [[Pricing Console — Overview]]
- [[Pricing Scenario]]
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]
- [[ADR-074 — Cost and Pricing Permission Modules]]
- [[Integration — Pricing Console × Cost Ledger]]
- [[Integration — Pricing Console × ORS]]
- [[Quotation]]
- [[Quotation Service]]
- [[Integration — Quotation × Order]] — downstream
- [[ADR-020 — Service Is Per-Customer]] — informs Option B rejection
- [[ADR-021 — QuotationService Keyed by Vehicle Type]] — informs Option B rejection
- [[ADR-024 — Quotation Amendment After In-Progress]] — separate flow; console doesn't trigger it
- [[ADR-040 — Single Active QuotationService per Customer Lane]] — informs why auto-generation is risky
- [[ADR-048 — Order Can Stand Alone, Quotation Optional]] — orthogonal; console always saves to Quotation
