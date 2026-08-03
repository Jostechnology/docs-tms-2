# ADR-112 — Direct Trip Orders and the One-Line Trip Presentation Contract

#decision #module/order-mgmt #module/work-order #status/active

## Status

Accepted — 2026-07-13. **Built and merged to saas-dev 2026-07-13/14** (BE + FE; migrations `a112bizseg`, `a113dedicated` pending apply). **Amended 2026-07-14** — see the Amendment section: creation decoupled from WO chaining; `is_dedicated_trip` behavior flag + no-mixing soft-block + VRP exclusion. Amends [[ADR-098 — Multi-Tenant Document Generation — Tenant Templates and Canonical Context Contract|ADR-098]] (canonical context gains an execution/stops block). Generalises [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining|ADR-095]] §3–4 out of the Pricing Console. Passes the [[ADR-087 — TMS Scope and Non-Goals|ADR-087]] filter — this is not a new spine; it is the simplest possible instance of the existing one. Companion: [[ADR-113 — Quote Lifecycle and Rate-Card Binding]] (sales-side loops).

> [!note] Clarification (2026-07-18) — a Direct Trip does **not** bypass Quotation. Its `line` is a normal Order line: with a `quotation_service_id` it prices through the Quotation → PriceRule route; without one it is a spot line. Both produce a PriceRule on the OrderLine and drive revenue identically. FTL is a display/planning distinction on the shared pricing spine, not a separate pricing path — pricing FTL through a Quotation lane is fully supported (the FE form just doesn't surface the picker yet).

## Context

A second business section is being onboarded alongside the existing distribution/milk-run business: **FTL / trailer work**. Its shape:

- A job is an **Order**, not a set of work fragments: big trailer, A → B (sometimes A → B → C, multi-drop). The order *is* the trip.
- Billing is **order-based, one line per trip**: order number, pickup, drop(s), and execution facts (vehicle plate, driver) — not work-based.
- Both sections can run inside the same company, so reporting must separate them.

The core model already handles this as the **degenerate case of the spine**: 1 Order = 1 OrderLine = 1 WorkOrder ([[Model — Order to Work Order Chain]]). Nothing about the chain requires splitting. What was missing:

1. A creation flow that doesn't force the multi-stop planning ceremony (the ADR-095 commit-and-chain mechanics exist but live only inside the Pricing Console).
2. An order-centric operational view ("Trips") — one row per order with execution facts inline.
3. A deterministic rule for reading singular execution facts (vehicle, driver) through to order-level documents, since those facts deliberately live on the WO layer ([[ADR-006 — Revenue Lives on Order, Not Work Order|ADR-006]]).
4. A **one-line presentation contract** for multi-drop trips in invoices and Excel exports.
5. A reporting dimension separating the two business sections.

Considered and **rejected**: modelling the empty return leg (deadhead) as a persisted "yard stop". The legacy system did this and it caused sustained problems; see Decision 6.

## Decision

### 1. No model fork

FTL is served by the existing Order → OrderLine → OrderLocation → WorkOrderStop → WorkOrder chain, constrained by convention to 1:1:1. No new order type entity, no schema changes to the chain, **no cost-model changes of any kind**.

### 2. Direct Trip creation flow (Order module, first-class)

Generalise ADR-095 §3–4 into an Order-module flow: **one screen** that creates the Order and its chained WorkOrder in a single continuous act.

- **Pricing source**: quotation-mode (pick the customer's lane — a Service with N stops + QS flat rate per vehicle type, which fits FTL naturally) or spot-mode inline price per [[ADR-048 — Order Can Stand Alone, Quotation Optional|ADR-048]]. Rate-card pre-fill per [[ADR-113 — Quote Lifecycle and Rate-Card Binding|ADR-113]].
- **Stops**: pickup + N drops from day one (an "add drop" affordance). Never a hardcoded origin/destination pair.
- **Vehicle**: direct vehicle + driver assignment, or a typed slot per [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding|ADR-090]]. Tractor + trailer via [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction|ADR-030]].
- **Result**: Order (pending) + one PLANNED WO with stops for every OrderLocation. Same join the VRP path uses; VRP planning is untouched and remains the milk-run path.
- **Permissions**: `ORDER.create` + `WORK_ORDER.create` — no new right invented.

### 3. Trips view (order-centric operational list)

One row per order: order number, pickup, drop(s), vehicle, driver, price, and a **status roll-up** — the WO's execution state projected onto the order. No new status field; the roll-up is derived on read.

1:1 holds **by convention**, not schema. When one order legitimately spans >1 WO (breakdown migration, [[ADR-010 — Work Order Migration on Failure|ADR-010]]), internal views show **all** WOs — the completing WO as current, migrated-from WOs as history. Internal surfaces never hide the true execution record.

### 4. `business_segment` on Order

Nullable tag on Order, tenant-defined values (not a fixed enum). Set by the creation flow (Direct Trip flow defaults it to the FTL segment; existing flows leave it null or set the distribution segment). Threaded into margin/revenue reports as a filter dimension so each section's P&L reads clean. This is the only schema addition in this ADR.

### 5. Execution read-through and the one-line presentation contract

The doc-gen canonical context ([[ADR-098 — Multi-Tenant Document Generation — Tenant Templates and Canonical Context Contract|ADR-098]]) and Excel exports gain a defined **trip flattening contract** per order:

**Data shape** (computed on read, never persisted):

```
execution:
  vehicle, driver, trailer, started_at, ended_at   # singular facts — from the completing WO
  work_orders: [...]                               # full list, migrated-from included
pickups: [ {name, arrived_at, departed_at, ...} ]  # ordered by execution sequence
drops:   [ {name, arrived_at, departed_at, ...} ]
```

- **Completing-WO rule (singular facts).** Vehicle/driver/dates render from the WO whose stop completed the order's **final delivery**. Deterministic and reproducible — re-rendering an append-only billing document ([[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes|ADR-051]]) must yield the same values. Rationale: it matches what the customer physically saw at their gate. Vehicle/driver are **never copied onto Order** — read-through only, preserving ADR-006 and the trace.
- **Per-stop facts** (name, arrival, …) come from each OrderLocation's own WorkOrderStop ([[ADR-100 — Stop Lifecycle Timestamps and Detention Cost|ADR-100]] stamps) — always unambiguous, even across migration, because each OL has exactly one active stop.
- **Renderer A — fixed-column documents (invoice).** Columns stay fixed (Pickup, Drop). Multi-value cells collapse by joining the list in-cell (newline, " / " — a template choice, not system logic). Mustache list sections; a 1-drop order renders a 1-item list, so single-drop templates need no special case.
- **Renderer B — wide Excel exports.** Dynamic columns `Drop_1_name, Drop_1_arrival, … Drop_N_*`. **N = max drop count across the export batch**, computed per batch, never configured. Shorter rows pad blank. The per-drop column group is a **defined, ordered field list** (name, arrival to start; extensible), emitted by a shared group-repeating writer utility. Exports remain bespoke per report ([[ADR-071 — Report Frontend Rendering Pattern|ADR-071]]); only the padding/repeating writer is shared.

### 6. Deadhead: job closes at the last stop — no yard stops

**Rejected**: a persisted non-revenue "return to yard" WorkOrderStop. It would require nulling `WorkOrderStop.order_location_id` (stays **NOT NULL**), pollute every stop consumer (cost-back stop count, one-active-WO-per-OL guard, migration, driver app, detention metrics) with a stop-kind filter, and still not deliver deadhead cost to the Order — a stop with no OrderLocation has no cost-back path. The legacy system's yard-stop model is the cautionary precedent.

Instead, deadhead is **accepted as already absorbed** by the existing cost system:

1. **CPK rates carry it.** Per-vehicle CPK ([[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair|ADR-099]]) = actual spend ÷ actual km, and ~~the odometer ledger ([[ADR-079 — Odometer Reading Ledger|ADR-079]]) counts every km, empty or loaded. A vehicle running more empty km has a higher rate~~ *(imprecise — see the amendment below. The denominator is `Σ WorkOrder.total_distance_actual_km`, not the ledger, and it counts **billable** km. The rate absorbs empty running by **division**, not by counting it.)*; every loaded leg billed at that rate carries its share of the empty running. Standard-costing convention, deliberately chosen.
2. **Fuel truth is actuals.** [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost|ADR-043]]/[[ADR-097 — Full-to-Full Fuel Interval for ActualCost|ADR-097]] capture real litres; worst case, attribution between adjacent WOs is coarse. Money is never lost, only leg-level precision.
3. **Escape hatch if precision is ever demanded**: a report-side round-trip lane-profitability read model (lane revenue vs lane km including returns), per the [[ADR-106 — Per-Vehicle Overhead Allocation via km-Share|ADR-106]] precedent. Never persisted, never stops.

Deadhead appears consciously only in **pricing** (rate cards quote the lane knowing the return is empty) — sales discipline, not a system feature.

> **Amendment — 2026-07-29, [[ADR-125 — Two-View Trip Cost in the Pricing Console (LSP Round-Trip vs Customer Lane)]].** Escape hatch §6.3 is now **exercised** — as a Pricing Console read model rather than a report, but on its stated terms: never persisted, never stops. The console computes a second cost view over `yard → stops → yard`; the yard legs are trip attributes and are dropped at the commit boundary.
>
> The rejection in this §6 is **reaffirmed and tightened**. ADR-125 §7 additionally removes a pre-existing violation: the console's `type: 'yard_origin'` scenario location was being mapped to `stop_type='pickup'` at commit, promoting a yard into a customer-facing `OrderLocation` — exactly the persisted yard stop rejected above.
>
> §6.1's **conclusion holds; its stated reason is imprecise.** CPK's denominator is `Σ WorkOrder.total_distance_actual_km` = `odometer_end − odometer_start`. But `odometer_end` is a **free operator input at WO close** (`work_order_service.py:508`, floored only by the ledger's monotonicity check; the FE does not prefill it) — nothing pins it to the last customer stop. So the denominator does not count "every km, empty or loaded"; it counts **billable** km, and how much empty running sits inside it varies per trip with where the driver decided the trip ended. That discretion is deliberate, and it is the same principle as this §6: a trip ends where the driver's context says it ended, not where the schema says.
>
> The absorption is therefore real but works by **division**: all spend, including empty running, divided by the kilometres actually billed. Read the sentence as "*the rate absorbs empty running because the spend it causes is divided by the billable kilometres*."
>
> Consequence for anyone extending the km base: multiplying this recovery rate by a deadhead-inclusive distance recovers part of the empty running twice, by an amount nothing currently measures. [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] (`#status/accepted`) names this rate `cpk_recovery`, **leaves it unchanged**, and publishes a second read-only ledger-based `cpk_true` for deadhead-inclusive views. An earlier draft that proposed *replacing* the denominator was rejected — it would have broken the absorption identity `cpk_recovery × Σ WO_km = total spend` and stranded the cost of non-WO running.

### 7. Backhaul = separate Order

A sold return leg is its own Order (or another line on the same order), each with its own WO. The model natively supports one WO carrying stops from multiple orders (VRP merges do it daily), but the FTL flow does not assume or encourage it; the Trips view renders such a WO honestly (multiple revenue rows, one execution row) if it ever occurs.

## Amendment — 2026-07-14: decoupled creation, dedicated-trip flag, no-mixing gates

Operating review of the as-built §2 flow changed three things:

### A. Order creation no longer auto-creates the WorkOrder (revises §2)

The one-act commit-and-chain proved to conflate the commercial act (Order)
with the ops act (WorkOrder) — the auto-created WO was usually a typed slot
the dispatcher had to revisit anyway, and the FE toggle dragged constraints
into the create form (single-line-only, no product lines, compensation
delete). Now:

- Order creation carries an **order-type selection** (ปกติ / งานเที่ยว เหมาคัน)
  at step 1–2 of the normal create flow. Choosing งานเที่ยว sets
  `is_dedicated_trip=true` + `business_segment` (default `ftl`). Nothing else
  about order creation differs — quotation lanes, locations, goods all normal.
- WorkOrders are created through the normal flow. For dedicated orders the
  Trips list offers one-click **"สร้างใบสั่งงาน"** →
  `POST /api/orders/<id>/create_work_orders` (one PLANNED WO per line — the
  ADR-095 chaining exposed under `WORK_ORDER.create` authority).
- `POST /api/orders/direct_trip` (one-act) is **retained for API/automation**
  but the FE no longer calls it.

> [!note] Extension (2026-07-20) — an **opt-in inline WorkOrder** is allowed back, without reviving auto-chaining. `POST /api/orders/<id>/create_work_orders` now accepts an optional body `{vehicle_id, driver_id, trailer_vehicle_ids}`; when supplied it binds a real tractor/driver to each WO created (otherwise the WO is a typed slot, unchanged). Surfaced first on the **product-order form** (`CreateProductOrderForm`, the `/order/create` สินค้า mode): a `ประเภทงาน` toggle marks the goods order `is_dedicated_trip`, and a `สร้างใบสั่งงานทันที` switch (gated by `WORK_ORDER.create`) creates the WO right after the order, with **optional** vehicle/driver pickers (WorkOrders accept an empty tractor slot). This respects §A's concern — the WO is created only on a deliberate opt-in and, when chosen, carries a real assignment rather than a throwaway empty slot — so it is an amendment of the FE default, not a return to auto-chaining.

> [!note] Extension (2026-07-20, [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]] §5) — the `create_work_orders` body additionally accepts `rate_override_amount` + `rate_override_reason`, applied to the **main** `WorkOrderDriver` of each created WO. Requires `driver_id` in the same body; reason required whenever the amount is set; amount may be `0`. Same semantics as the existing per-WO override ([[Driver Rate]]): replaces all rate-book accrual, salary share unaffected.

### B. `is_dedicated_trip` — behavior flag, distinct from taxonomy (extends §4)

Gating execution behavior needs a machine-readable discriminator; code must
not branch on the tenant-defined `business_segment` string. An enum
(`FTL|NORMAL`) was considered and rejected — it bakes one tenant's taxonomy
into a multi-tenant schema. Instead:

| Column | Kind | Drives |
|---|---|---|
| `is_dedicated_trip` (bool, default false, migration `a113dedicated`) | behavior | no-mixing gate, VRP exclusion |
| `business_segment` (varchar tag, §4) | taxonomy | display badges, report filters |

One UI selection sets both.

### C. No-mixing soft-block + VRP exclusion

A dedicated order owns its truck — its stops must not share a WO with any
other order's stops (in either direction). Cost rationale: the stop-count
split would share trip fixed cost between customers who each bought the whole
vehicle. Enforcement, per the house soft-block pattern
([[ADR-028 — Driver and Vehicle Overlap Soft-Block|ADR-028]],
[[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate|ADR-084]]):

- `add_stop` / `create_planned_work_order` raise `DEDICATED_TRIP_MIX` when
  mixing would occur; passing `dedicated_mix_override_reason` overrides, and
  the reason is stamped into `WorkOrder.notes` (audited). Hard block rejected —
  the "combine these two half-loads" exception is inevitable.
- **VRP**: dedicated orders are removed from the merge pool up front
  (`resolve_order_locations` returns `skipped_dedicated_order_ids`; planner
  warning surfaces them). An all-dedicated selection refuses with guidance.
  Planner pool items carry `is_dedicated_trip` for display.
- Same-order multi-stop WOs are unaffected — the gate counts distinct orders.

Backhaul convention (§7) is unchanged: a sold return leg is its own Order and
its own WO; the override exists for the exceptions reality supplies.

## Consequences

- FTL becomes sellable with near-zero model risk: the build surface is one creation flow, one list view, one nullable column, one read-model contract, and one export utility.
- The completing-WO rule makes per-trip invoices deterministic across re-renders and breakdown migrations.
- Every consumer of "order execution facts" (Trips view, doc-gen, exports) reads the same flattening contract — one definition, two renderers.
- Milk-run flows, VRP, cost-back, and all cost invariants are untouched.

## Related

- [[Model — Order to Work Order Chain]] — the spine; FTL is its degenerate case
- [[ADR-048 — Order Can Stand Alone, Quotation Optional]] — spot-mode pricing path
- [[ADR-095 — Pricing Console Scenario Drafts, Direct Spot-Order Commit, and Optional Work-Order Chaining]] — commit-and-chain mechanics generalised here
- [[ADR-090 — Unspecified-Vehicle Work Orders — Typed Tractor Slot and Deferred Vehicle Binding]] · [[ADR-030 — Tractor and Trailer as WorkOrderVehicle Junction]]
- [[ADR-010 — Work Order Migration on Failure]] — the only sanctioned >1-WO case
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — why execution facts are read-through, never copied
- [[ADR-098 — Multi-Tenant Document Generation — Tenant Templates and Canonical Context Contract]] — amended (execution/stops block)
- [[ADR-113 — Quote Lifecycle and Rate-Card Binding]] — sales funnel feeding this flow

## Amendment — 2026-07-22 ([[ADR-120 — Create-Time Manual ActualCost for Dedicated Trips]])

§Consequences' "no cost-model changes of any kind" is revised. The instant-WO extension (2026-07-20) gains an optional `actual_cost` block on `POST /orders/<id>/create_work_orders` and on the direct-trip `work_order` block: operator-typed flat-THB components persisted as an immediate ACTIVE [[Actual Cost]] (`method=manual_components`) in the same transaction as the PLANNED WO. Requires a bound OWNED/LEASED tractor and an order yielding exactly one WO. Everything else in this ADR — milk-run flows, VRP, cost-back — remains untouched.
