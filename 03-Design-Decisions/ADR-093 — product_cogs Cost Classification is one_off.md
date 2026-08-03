# ADR-093 — product_cogs Cost Classification is `one_off`

#decision #module/cost-ledger #module/sales #status/active

## Status

Accepted — 2026-06-14. Corrects a classification mismatch introduced by [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] L5. Reconciles the `product_cogs` `CostEvent` against the controlled enum from [[ADR-014 — Cost Classification]]. Narrow, low-risk: changes one emitted value (and a one-time backfill of existing rows). Does **not** touch the deeper Order-attribution gap, which is raised separately (see Open).

## Context

ADR-075 L5 specified the COGS `CostEvent` with `cost_classification = direct_variable`. That value **does not exist** in the system:

- The enum (`app/con_sqlalchemy.py`, `class CostClassification`) has exactly three members: `fixed_time`, `variable_usage`, `one_off` ([[ADR-014]]). `direct_variable` was a documentation-only label, never in code.
- The shipped emitter (`app/services/sourcing_allocation_execution_service.py`, `_emit_product_cogs`) actually sets `cost_classification = VARIABLE_USAGE`.

`variable_usage` is the **wrong** classification for COGS:

- [[ADR-014]] defines `variable_usage` as *"cost that scales with usage (km, hours)"* — fuel, repairs, tires. COGS scales with **order quantity sold**, not with vehicle distance or time. It is a point-in-time purchase tied to a specific order.
- `variable_usage` is the classification that [[Cost Per Km]] smoothing consumes. The per-km query (`cost_event_repository.get_variable_usage_events_in_window`) filters `cost_classification == VARIABLE_USAGE` **and** `cost_type IN BUCKET_COST_TYPES`. Today `product_cogs` escapes per-km smoothing **only** because `'product_cogs'` is not in `BUCKET_COST_TYPES` — its classification already matches. That is a latent trap: anyone who widens a bucket or writes a classification-only variable-usage query silently pulls supplier COGS into vehicle per-km rates.

`one_off` is the correct fit: [[ADR-014]] defines it as *"single point-in-time obligation, not smoothed"* — exactly what a goods purchase against an order is.

## Decision

**Emit `product_cogs` `CostEvent`s with `cost_classification = one_off`. Backfill existing `product_cogs` rows from `variable_usage` to `one_off`.**

This applies to **both** emit paths:
- `sourced` mode (ADR-075): emitted at procurement-pickup stop completion.
- `record_only` mode ([[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]]): emitted from the order line at confirm.

Both must carry the **same** classification so cost/margin reports stay mode-blind.

### Behaviour impact — effectively nil today, fragility removed

| View | Mechanism | Before (`variable_usage`) | After (`one_off`) |
|---|---|---|---|
| [[Cost Per Km]] | filters `classification == variable_usage` AND `cost_type IN buckets` | excluded — **only** because `product_cogs` ∉ buckets | excluded by classification too — **robust** |
| Per-WO `events_cost` | `get_events_cost_for_wo` sums **all** events by `work_order_id`, no classification filter | included (via `work_order_id`) | **unchanged** — still included |
| [[Monthly Operational Cost]] | `one_off` events filtered to overhead entity types (USER/FACILITY) | excluded (`entity_type = SUPPLIER`) | excluded — **unchanged** |

The only real change is making the Cost-Per-Km exclusion structural instead of incidental. No report total moves.

### Backfill

Existing `product_cogs` rows were emitted with `variable_usage`. A one-time data migration sets `cost_classification = one_off WHERE cost_type = 'product_cogs'`.

`cost_classification` is a **routing tag, not a financial amount**. [[ADR-017 — Append-Only CostEvents]] forbids mutating amounts (corrections go through reversal + correction rows because `SUM(amount)` must reconcile). A classification tag carries no amount and no sign — correcting it in place changes no ledger total and needs no reversal pair. The migration is a straight `UPDATE`. (If a stricter reading of append-only is preferred, the alternative is reverse-and-re-emit each row, which nets zero amount but doubles row count for no ledger benefit — rejected as noise.)

## Consequences

- **Good:** `product_cogs` now matches a real enum member; ADR-075's `direct_variable` typo is retired.
- **Good:** COGS can never leak into vehicle Cost-Per-Km rates, even if buckets are later widened. The protection is the classification, not an allowlist omission.
- **Good:** Both ADR-075 and ADR-092 emit identical classification — reports stay mode-blind.
- **Neutral:** No report total changes on existing data after backfill.
- **Tradeoff:** A one-time `UPDATE` migration touches historical rows in place. Justified above (tag, not amount). Documented so it is not mistaken for an append-only violation.

## Open

- **`product_cogs` Order attribution — RESOLVED 2026-06-14 (no `order_id` column).** ADR-075 L5 and ADR-092 originally wrote the margin formula as `WHERE order_id = this AND event_type = product_cogs`. Neither column exists. Decision: **attribute via `source_ref`** (`source_ref` → `OrderProductLine` → Order; one extra hop through `SourcingAllocation` in sourced mode), and **do not add an `order_id` column**. Rationale: a per-COGS `order_id` would make COGS events shape-inconsistent with every other CostEvent (fuel/driver are WO-keyed, Order-attributed by ADR-023 distribution, not by a column). `work_order_id` is explicitly **not** the attribution path — one WO serves drops from multiple Orders, so WO → Order is one-to-many. ADR-075 L5 and ADR-092 updated to document the `source_ref` path; ADR-092's `work_order_id = NULL` is thereby confirmed correct, not provisional.
- **`product_cogs` in per-WO `events_cost` — RESOLVED by [[ADR-094 — product_cogs Is Order Economics, Not WorkOrder Cost]].** Decision: emit `product_cogs` with `work_order_id = NULL` (option a — drop it entirely, matching `record_only`), so COGS never enters `events_cost`. See ADR-094 for the verified current impact (category error today; latent double-count/mis-attribution) and the backfill.

## Related

- [[ADR-014 — Cost Classification]] — the enum being reconciled to
- [[ADR-075 — Product Sourcing, Inventory, COGS, and Invoice Presentation]] — origin of the `direct_variable` label
- [[ADR-092 — Record-Only Product Mode (Order-Level COGS Without Sourcing)]] — second `product_cogs` emit path; same classification
- [[ADR-017 — Append-Only CostEvents]] — why an in-place tag update is not a violation
- [[ADR-016 — Cost Per Km Buckets]] — the smoothing path COGS must stay out of
- [[Cost Event]] · [[Cost Per Km]]
