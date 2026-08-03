# ADR-101 — Executive Dashboard: Client-Side Fan-Out Console

#decision #module/cross-cutting #status/proposed

## Status

Proposed (2026-06-18). Amends [[ADR-062 — Per-Module Dashboards with Tiered Cache|ADR-062]] by promoting its deferred "cross-module unified dashboard" from out-of-scope to in-scope, built exactly as ADR-062 prescribed: **client-side fan-out, no back-end cross-module aggregator.** Introduces three per-module dashboard capabilities to fill the gaps the console needs, plus a fleet-wide target setting.

## Context

The operator wants a top-level `/dashboard` (the existing-but-dead sidebar entry, the route an executive lands on) as an **executive at-a-glance console**: "look at this and see how the business is doing, and how each TMS department is doing." Not an operational drill-down — a health read across Commercial, Financial, Fleet & Operations, and Cost-efficiency.

The requested widgets (operator's numbering ignored):

1. Trip/order target — daily / monthly / yearly
2. Financial overview (income + cost) — daily / monthly / yearly
3. Vehicle status
4. Work-order running status
5. Fuel usage rate
6. Average cost per km
7. Profit-loss per customer
8. Vehicle efficiency, monthly

A time window is selectable and **cannot exceed today**.

ADR-062 already governs in-app dashboards and explicitly anticipated this screen: a unified view is built **client-side by fanning out to each module's endpoint**, never as a back-end query that joins every module's tables. Discovery confirmed most widgets already have sources:

| Widget | Existing source | Status |
|---|---|---|
| 3. Vehicle status | `/api/vehicles` grouped + Maintenance `availability_by_type` | built |
| 4. WO running status | `/api/work_order/dashboard` `status_counts` | built |
| 5. Fuel usage rate | `vehicle_fuel_consumption` report + `observed_lpk` | built |
| 7. P&L per customer | `revenue_by_customer` report | built |
| 8. Vehicle efficiency | `vehicle_daily_usage` / `_weight` / `_volume` reports + Maintenance fleet-health | built |

Three gaps remain. Two are module dashboards ADR-062 sketched but never built (Order, Vehicle/Fleet); one is a new lens on Finance:

- **Order target (1)** — no target/quota/goal concept exists anywhere in the model. Net-new.
- **Financial overview (2)** — the existing Finance dashboard is a *billing* view (invoiced revenue vs AP cash to subcontractors/drivers). The operator wants a **cost-ledger accrual** P&L, a different composition.
- **Fleet-average CPK (6)** — only per-vehicle compute-on-read exists ([[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair|ADR-099]]); no fleet roll-up.

## Decision

**The executive `/dashboard` is a client-side fan-out console per [[ADR-062]]. The frontend calls each module's dashboard endpoint and the reports preview API directly, then stitches the result. No back-end endpoint aggregates across modules.** The three gaps are filled as per-module dashboard work, preserving ADR-062's ownership boundary.

### Executive lens

Distinct from operator dashboards in presentation, not data:

- **Top-line KPI band** with **period-over-period deltas** (selected window vs the immediately preceding equal-length window): orders vs target, income, total cost, margin, fleet availability %, on-time %.
- **Per-department grouping** — Commercial (orders/target, P&L by customer), Financial (income vs cost, margin trend), Fleet & Operations (vehicle status, WO status, vehicle efficiency), Cost-efficiency (fuel rate, CPK).
- **Glanceable health** per section (good / watch / bad) derived from the metrics already fetched — no new "health score" entity.

### Time window and grain

- A single window picker, **capped at today** (no future dates). Daily / monthly / yearly presets plus a custom range.
- New endpoints accept `from`, `to`, and a `grain` (`day` | `month` | `year`) that buckets the trend series. Existing endpoints keep their `from`/`to` contract unchanged.
- Deltas compare the window against the preceding window of equal length (e.g. this month vs last month).

### Gap 1 — Order module dashboard + fleet target

ADR-062 scoped an Order dashboard ("order count by status, revenue trend, top customers") that was never built. Build the slice the console needs.

- `GET /api/order/dashboard?from&to&grain` → order count total + by status, count trend by grain, and the active target for the window.
- **Target is a fleet-wide setting, comparison-only, no enforcement.** It is a reference line the actual count is drawn against ("target = 6000, here's where we are").
- **Unit is Orders** (customer Orders), per operator decision — not WorkOrders, despite the Thai label เที่ยว. FE labels the widget accordingly.
- New entity **`m_dashboard_target`**: `(grain ENUM[daily,monthly,yearly], target_value NUMERIC, effective_from DATE)` + `AuditMixin`. Fleet-wide (no entity dimension). One active row per grain; history kept by `effective_from`. The dashboard reads the target whose grain matches the picker and scales it to the window if needed (e.g. yearly target prorated, or shown as the raw period goal — see Consequences).
- `GET /api/dashboard/targets` + `PUT /api/dashboard/targets` (upsert by grain), gated `MAIN_DASHBOARD.edit`.

### Gap 2 — Finance dashboard accrual P&L

Add an accrual P&L section to the Finance dashboard payload (same endpoint family, same tiered cache), distinct from the existing billing/AP-cash view.

Over the window `[from, to]`:

```
income      = Σ order.billable_revenue recognized in window         (per ADR-006)
cost_var    = Σ CostEvent.amount  WHERE cost_classification = variable_usage, occurred in window
cost_oneoff = Σ CostEvent.amount  WHERE cost_classification = one_off,        occurred in window  (all entities)
cost_rules  = Σ over active fixed_time CostRules of
                  (amount normalised to a daily rate) × (days the rule is active within window)
total_cost  = cost_var + cost_oneoff + cost_rules
margin      = income − total_cost
```

- This is the **whole cost ledger accrued/incurred in the window**, by design: variable usage from running work, all one-off spend (accident repair, tolls, purchases, overhead one-offs), and recurring obligations. "Operation cost" (overhead) is captured because user/facility `fixed_time` rules fall in `cost_rules` and their one-offs in `cost_oneoff`. Generalises the `monthly_operational_cost` report's overhead logic to an arbitrary window.
- **CostRule accrual** normalises each rule's `amount` by its `frequency` to a daily rate, then multiplies by the count of in-window days the rule's `[effective_from, effective_until]` covers. Pushed to SQL per ADR-062's aggregation discipline.
- Income recognition uses `order.billable_revenue` ([[ADR-006 — Revenue Lives on Order, Not Work Order|ADR-006]]) on the recognition date (order confirmation/delivery — the same basis the revenue-by-customer report uses), **not** `CustomerInvoice` issuance. Accrual, not billing.
- Trend series by grain for the income-vs-cost chart; cost split returned for a stacked breakdown (`variable / one_off / rules`).
- Cost-gated: `SENSITIVE_COST.view`, consistent with ADR-062.

### Gap 3 — Vehicle/Fleet dashboard fleet CPK

ADR-062 scoped a Vehicle/Fleet dashboard ("fuel cost per km trend, utilisation") never built. Build the CPK slice.

- `GET /api/vehicle/dashboard?from&to&grain` → fleet-average cost per km, distance total, and CPK trend by grain.
- Fleet CPK rolls up the per-vehicle ADR-099 compute-on-read: `fleet_cpk = Σ vehicle period cost ÷ Σ vehicle completed km`, distance-weighted (not a naive mean of per-vehicle CPKs). Reuses the ADR-099 compute path per vehicle; no persisted CPK table (ADR-099 dropped it).
- Cost-gated: `SENSITIVE_COST.view`.

### Permissions

- New module code **`MAIN_DASHBOARD`** (`.view` for the console shell, `.edit` for target upsert), seeded in `seeds/permissions.yml`.
- The console makes no super-grant. The FE fans out to real endpoints, each enforcing its own permission (`WORK_DASHBOARD.view`, `FINANCE_DASHBOARD.view`, `REPORTS_RUN.view`, `SENSITIVE_COST.view`, …). Widgets the caller lacks permission for render empty/hidden. An executive role is granted the union of those view permissions; this ADR does not bypass them.

### Caching

New endpoints follow ADR-062's tiered cache verbatim — Tier 1 overview keys (`dashboard:order:*`, `dashboard:vehicle:*`, finance accrual under `dashboard:finance:*`), 5-minute TTL, day-snapped params, SQL-side aggregation. Target writes bust `dashboard:order:*`. Cost-event/rule writes already bust `dashboard:finance:*` per ADR-062; extend the same bust to `dashboard:vehicle:*` for CPK.

### Out of scope

- **Real-time push** — pull + TTL only, per ADR-062.
- **Per-executive layout personalisation** — frontend concern.
- **Targets beyond fleet-wide** (per-vehicle, per-customer, per-type) — explicitly declined for v1; the model leaves room (`m_dashboard_target` could gain an entity dimension later) but v1 is one fleet number per grain.
- **A telematics-based vehicle-efficiency score** — efficiency widget reuses the existing `vehicle_daily_usage*` reports (time/weight/volume utilisation), not a new metric.

## Consequences

- **Good:** Faithful to ADR-062 — the console is the client-side fan-out it always specified; no cross-module aggregator, no collapsed ownership.
- **Good:** Two of three gaps advance module dashboards ADR-062 already planned (Order, Vehicle/Fleet); only the accrual P&L and the target entity are genuinely new concepts.
- **Good:** The accrual P&L gives the executive a true operating-cost picture the billing view can't, while leaving the billing/AP dashboard untouched for finance ops.
- **Good:** Reuses ADR-099 compute-on-read for CPK; no new persisted cost state.
- **Tradeoff — target scaling.** A yearly target shown against a daily window needs a proration rule (yearly ÷ 365 × window-days) which can mislead across uneven months. v1 keeps it simple: the picker grain selects which target row to show, and the target is displayed as that period's raw goal with progress-to-date; cross-grain proration is avoided rather than approximated. Revisit if executives want a single yearly number auto-decomposed.
- **Tradeoff — fan-out latency.** The console fires ~6 requests on load instead of one. Accepted: each is independently cached (ADR-062 Tier 1), they parallelise, and it preserves the ownership boundary. A future aggregator is possible but would require re-opening ADR-062's core decision.
- **Tradeoff — accrual ≠ cash.** The accrual P&L will not reconcile to the billing dashboard's cash view (timing, AP vs full ledger). Both are correct for their purpose; the console labels its numbers "accrual" to avoid confusion.
- **Tradeoff — permission union.** An executive who lacks one sub-permission sees a partial console rather than an error. Accepted as the least-surprising behaviour.

## Related

- [[ADR-062 — Per-Module Dashboards with Tiered Cache]] — parent; this ADR realises its deferred unified-dashboard note and adds the Order, Vehicle/Fleet, and Finance-accrual coverage
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] — income basis for the accrual P&L
- [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair]] — fleet CPK rolls up this per-vehicle computation
- [[ADR-016 — Cost Per Km Buckets]] — cost classification (fixed_time / variable_usage / one_off) the accrual formula sums over
- [[ADR-069 — Reports Module]] — revenue-by-customer and vehicle-daily-usage reports the console fans out to
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — cache conventions inherited via ADR-062
