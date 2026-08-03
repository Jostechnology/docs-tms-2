# ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining

#decision #module/pricing-console #module/order-mgmt #module/work-order #status/active

## Status

Active — signed off 2026-06-15. Amends [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] and supersedes the V1 mapping in [[Integration — Pricing Console × Order Management]]. Does **not** touch ADR-013/005/006/019 invariants (cost integrity unchanged) or ADR-020/021 (Service catalog model — explicitly preserved by routing commits through spot-mode, not QuotationService auto-generation).

## Context

The Pricing Console (ADR-073) shipped as a stateless cost-exploration tool whose only persistence path is "Save as Quotation Draft." Operating it surfaced three problems.

**P1 — Location entry is clunky.** Stops are entered as raw lat/lng or by map-click (`LocationListPanel.tsx`), defaulting to Bangkok center. Customers describe destinations by name, not coordinates. The CustomerLocation editor already solves this: a name field + search button calling `POST /geocode/forward` (`AddEditLocationModal.tsx` → `geocodeService.getGeocode`). The console does not reuse it.

**P2 — "Save" produces a dead artifact.** `save_as_quotation` writes the whole scenario as `scenario_json` on a new DRAFT `Quotation` with **zero** `QuotationService` rows ([[Integration — Pricing Console × Order Management]] Option A). Per that same doc, *a DRAFT with no QuotationServices cannot be sent.* So the saved "quotation" is an un-sendable JSON blob that must be hand-rebuilt in the Quotation editor before it does anything. It abuses the customer-facing Quotation entity as a private scratchpad, which is the root smell.

**P3 — No path from a priced route to actual work.** The console can price A→B→C→D in detail — routes, vehicle types, cost stacks, a quoted price — and then strands all of it. There is no way to turn that exploration into an Order, let alone a Work Order, without re-entering everything through separate forms.

The user's intent: make the console easy to use (P1), stop producing dead quotations (P2), and let a priced route flow directly into an Order and optionally into Work Orders (P3).

## Decision

Four changes. (1) and (2) are decoupling/cleanup; (3) and (4) are the new value.

### 1. Location name-search in the console (P1)

Add a name + search affordance to the console's location panel, reusing the existing `POST /geocode/forward` endpoint and the `getGeocode` service. Searching resolves a name to `{lat, lng, formatted_address}` and fills the stop. No backend change — pure FE reuse of an existing contract. Map-click and manual lat/lng remain available.

Resolved stops stay **ad-hoc** by default (no CustomerLocation created). The operator may optionally choose "save to this customer's locations" at commit time (see §3), which mints a real CustomerLocation for reuse — but it is never required to commit.

### 2. Decoupled `ScenarioDraft` entity replaces the Quotation scratchpad (P2)

Introduce a first-class, lightweight persistence home for in-progress scenarios, owned by the operator — **not** the Quotation tree.

```
m_pricing_scenario_draft
  scenario_draft_id   PK
  label               varchar      -- operator's name for the exploration
  customer_id         FK→m_customer  NULL  (console works without a customer until commit)
  scenario_json       JSON         -- full scenario payload (locations, trips, computed_at_save, quoted_price)
  + AuditMixin (created_by / updated_by / created_date / updated_date)
```

- `customer_id` is nullable — ADR-073 §C requires the console to work before a customer is chosen.
- No `status` column; a draft is always a draft. Commitment is a separate act that produces an Order (§3), not a state transition on the draft.
- CRUD: `GET /pricing/scenario_drafts` (list, mine first), `GET /pricing/scenario_drafts/<id>`, `POST`, `PUT /<id>`, `DELETE /<id>`. Guarded by the existing `PRICING_CONSOLE` actions (view/create/edit/delete) from [[ADR-074 — Cost and Pricing Permission Modules]].

This **reverses ADR-073's "no `t_pricing_scenario` table" / "only persistence path is Quotation"** decision. That decision's stated rationale was *"Quotation already provides save semantics, so a parallel persistence path buys nothing."* Removing the Quotation save path (below) collapses that rationale: the scratchpad now needs its own honest home. A dedicated draft table is cheaper and clearer than continuing to overload a customer-facing entity.

The old `save_as_quotation` / `from_quotation` / quotation `PUT`/`DELETE` console endpoints and the `m_quotation.scenario_json` column are removed. Existing console-originated Quotations (any row with non-null `scenario_json`) are backfilled into `m_pricing_scenario_draft` by the migration before the column is dropped.

### 3. Direct spot-Order commit (P3, core)

Add a commit action: **"Create Order from scenario."** It produces a standalone spot-mode Order per [[ADR-048 — Order Can Stand Alone, Quotation Optional]] — **no Quotation, no Service, no QuotationService**. This is what keeps [[ADR-020]]/[[ADR-021]] intact: spot-mode is the documented no-catalog path, so committing through it sidesteps the catalog-clutter objection that killed "auto-generate QuotationServices" (Option B in the integration doc).

Mapping — **one trip → one spot `OrderLine`**, preserving multi-vehicle fidelity:

| Scenario element | Order element |
|---|---|
| chosen customer (commit modal) | `Order.customer_id` |
| trip | one spot `OrderLine` |
| trip `vehicle_ref` | `vehicle_type_id` (mode=type → direct; mode=specific → resolve the vehicle's type) |
| per-trip price (commit modal) | inline `PriceRule` `method='flat'`, `params={amount: <per-trip>}`, `scope=order_line` |
| trip stops | `OrderLocation` rows on that line |
| scenario `quoted_price` | Σ per-trip prices (modal pre-fills a split — even, or proportional to each trip's burdened cost — operator can edit) |

**Central modelling decision — ad-hoc OrderLocations.** Today `_create_spot_line` hard-requires `customer_location_id` (no `.get`, KeyErrors otherwise) and snapshots `address/lat/lng` *from* the CustomerLocation. Console stops are ad-hoc coordinates with no CustomerLocation. Resolution:

> **Allow spot OrderLines to carry coordinate-only stops.** `m_order_location.customer_location_id` is **already nullable** (made so by ADR-075 L4 for procurement pickups), and `address/lat/lng` are NOT-NULL snapshot fields. We add `OrderLocationPurpose.AD_HOC` (both `customer_location_id` and `supplier_site_id` NULL; lat/lng/address carried directly from the scenario) and extend `_create_spot_line` to accept either a `customer_location_id` (existing behavior, snapshots from master) **or** a raw `{lat, lng, address}` (new ad-hoc behavior).

Rationale: this is the honest spot-mode shape. Forcing every console stop to become a CustomerLocation reintroduces exactly the master-data-clutter objection that ADR-020 raises for Services. The OrderLocation snapshot fields already carry everything operations needs; a null source pointer loses nothing. Operators who *want* reuse opt in via the §1 "save to customer locations" affordance, which sets `customer_location_id` and uses the existing snapshot path.

Permission: committing crosses into Order-module authority — require `ORDER.create` **in addition to** `PRICING_CONSOLE` view. The console does not invent its own order-creation right.

`product_mode` defaults to `sourced` with no product lines (ADR-092); console scenarios price transport, not goods. Goods-bearing scenarios are out of scope for this ADR.

### 4. Optional Work-Order chaining (P3, follow-through)

After an Order is created, offer **"also create Work Orders for this route."** Optional, same continuous flow. Mapping — **one trip's OrderLine → one Work Order**:

- `create_work_order` (date from the scenario / today; status PLANNED).
- For the trip's vehicle: a **typed `WorkOrderVehicle` slot** per [[ADR-090]] — `vehicle_id=NULL`, `vehicle_type_id` set. A real vehicle is required to *start* the WO, never to plan it. No driver required at plan time.
- `add_stop` for each `OrderLocation` on that line (the one-active-WO-per-OL guard holds — these OLs are freshly created and unassigned).

No bulk "WO-with-all-stops-from-order" helper exists today (confirmed); the commit service loops explicitly. This step is gated by `WORK_ORDER.create`.

This is the same OrderLocation → WorkOrderStop join the VRP path uses ([[Integration — Order × Work Order]]); we are creating it manually for a single known route instead of via the solver. VRP-driven planning is unchanged and remains the path for multi-order optimisation (deferred, per the original request).

## API summary

```
# Scenario drafts (replace the four save_as_quotation/from_quotation endpoints)
GET    /pricing/scenario_drafts                 PRICING_CONSOLE.view    -> list
GET    /pricing/scenario_drafts/<id>            PRICING_CONSOLE.view    -> one
POST   /pricing/scenario_drafts                 PRICING_CONSOLE.create  -> 201
PUT    /pricing/scenario_drafts/<id>            PRICING_CONSOLE.edit    -> 200
DELETE /pricing/scenario_drafts/<id>            PRICING_CONSOLE.delete  -> 204

# Commit
POST   /pricing/scenarios/commit_to_order       PRICING_CONSOLE.view + ORDER.create
  body: { scenario, customer_id, trip_prices: [{trip_id, amount}], save_locations_to_customer?: bool }
  -> 201 { order_id, order_code, order_location_ids: [...] }

POST   /pricing/orders/<order_id>/create_work_orders   PRICING_CONSOLE.view + WORK_ORDER.create
  body: { }   # derives trips/stops from the order's lines
  -> 201 { work_order_ids: [...] }
```

Backend recomputes cost server-side at commit (never trusts FE-cached numbers — same discipline as the old save flow). Validation: scenario complete (all trips routed, vehicle types resolvable), customer exists, `Σ trip_prices == quoted_price` (or warn-and-allow — operator's call, surfaced in modal).

## What this amends / supersedes

- **ADR-073 §"V1 scope":** "Ephemeral by default… The only persistence path is via Quotation" and Alternative B's rejection of a scenario table — **reversed.** Scenarios now persist in `m_pricing_scenario_draft`; the Quotation save path is removed.
- **Integration — Pricing Console × Order Management:** Option A (scenario_json on Quotation) — **replaced** by the ScenarioDraft entity. "Does not create Orders" — **reversed** (spot-mode commit added). The Option B rejection still stands (we do **not** auto-generate QuotationServices; we use spot-mode instead).
- Unchanged and explicitly preserved: ADR-013/005/006/019 (cost/revenue integrity), ADR-020/021 (Service catalog), ADR-048 (spot-mode is the chosen commit channel), ADR-090 (typed tractor slot is the chosen WO-vehicle shape).

## Alternatives considered

- **Keep Quotation save, just write QuotationService rows so the draft is sendable.** Rejected — collides with ADR-020/021 (catalog clutter from one-off patterns), the exact reason Option B was rejected originally.
- **Commit to a Quotation, then Quotation→Order downstream.** Rejected — the user explicitly wants a direct route-to-Order path; the Quotation hop adds a manual promotion step that serves no one for a one-off priced job. Quotations remain the right tool for negotiated, reusable customer catalogs — a different use case.
- **Auto-create CustomerLocations for every console stop at commit.** Rejected as the default — clutters customer master with throwaway coordinates. Offered as an opt-in instead (§1/§3).
- **One OrderLine for the whole scenario.** Rejected — loses per-trip vehicle-type and pricing fidelity; same data-loss objection as Option B's single-vehicle-type collapse.

## Consequences

- **Good:** The console stops producing dead quotations; saved work lives in a purpose-built draft; a priced route reaches an Order (and optionally WOs) in one flow. P1–P3 all closed.
- **Good:** Quotation entity is freed of the `scenario_json` overload and returns to meaning only "customer-bound service catalog."
- **Good:** Spot-mode reuse means no new Order-creation semantics — we feed the existing `create_order` path.
- **Tradeoff:** `_create_spot_line` grows a second location shape (customer_location_id OR ad-hoc). Contained by the new `AD_HOC` purpose and a single branch; the XOR validation (customer_location_id / supplier_site_id / ad-hoc) must be explicit at the service layer.
- **Tradeoff:** Commit requires `ORDER.create` / `WORK_ORDER.create`. Operators with pricing-only permissions can explore and save drafts but not commit — intended.
- **Tradeoff:** Migration drops a column with live data (console-saved quotations). Backfill into drafts first; if no console quotations exist yet, the backfill is a no-op and the drop is trivial.
- **Limitation:** Goods/product lines on committed orders are out of scope (transport-only). VRP-driven WO planning remains the multi-order path; this ADR only does single-route manual WO creation.

## Migration

1. `CREATE TABLE m_pricing_scenario_draft` (per §2).
2. Add `OrderLocationPurpose.AD_HOC` to the enum.
3. Backfill: every `m_quotation` with non-null `scenario_json` → one `m_pricing_scenario_draft` row (carry `customer_id`, `label` from scenario, `scenario_json`, audit fields). If the Quotation has no QuotationServices and exists only as a console artifact, optionally soft-delete it (operator review) — or leave it; it is harmless once the column is gone.
4. Drop `m_quotation.scenario_json` (confirmed by user 2026-06-15 — no deprecated-retention period; backfill then drop in the same migration).
5. Remove console controller routes `save_as_quotation`, `from_quotation`, quotation `PUT`/`DELETE`; remove their service methods.

## Related

- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] — amended
- [[Integration — Pricing Console × Order Management]] — superseded mapping
- [[Pricing Console — Overview]] — surface to update
- [[ADR-048 — Order Can Stand Alone, Quotation Optional]] — spot-mode commit channel
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] — typed WO-vehicle shape
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — made customer_location_id nullable (L4); enables ad-hoc OrderLocations
- [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] — product_mode default
- [[ADR-020 — Service Is Per-Customer]] / [[ADR-021 — QuotationService Keyed by Vehicle Type]] — preserved; why we commit via spot-mode not QuotationService
- [[Integration — Order × Work Order]] — the OrderLocation→WorkOrderStop join reused manually here
- [[ADR-074 — Cost and Pricing Permission Modules]] — PRICING_CONSOLE actions; commit also needs ORDER.create / WORK_ORDER.create
