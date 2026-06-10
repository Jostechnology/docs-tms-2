---
tags: [concept, module/order-mgmt, status/active]
---

# Allocation Rule

#concept #module/order-mgmt #status/active

> How an [[Order Line]]'s revenue distributes across its drop [[Order Location]]s. Ops-view display only — never used for invoicing directly, but feeds `per_stop` invoice policy.

## Definition

Allocation Rule determines `order_location.allocated_share` — the portion of OrderLine revenue attributed to each drop stop. Used to compute [[Work Order]] `display_revenue`, route profitability, and the `per_stop` invoice policy on partial completion.

Revenue always belongs to the [[Order Line]]. Allocation is the lens that makes per-stop analytics and partial-stop billing possible.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `allocation_rule_id` | string | |
| `quotation_service_id` | string | Set when this is the catalog rule (nullable). |
| `order_line_id` | string | Set when this is the snapshot on an OrderLine (nullable). |
| `method` | enum | See methods below |
| `eligible_stop_types` | array | Default: `['drop']` — pickups always get 0 |

**Constraint:** exactly one of `quotation_service_id` or `order_line_id` is set per row. Catalog rule lives on the [[Quotation Service]]; the snapshot copy lives on the [[Order Line]]. (Replaces the previous `scope_type` enum, which was inconsistent with where rules actually attached.)

## Methods

| Method | Formula | Requirement |
|---|---|---|
| `equal` | `revenue / count(eligible stops)` | None. Default. |
| `by_distance` | `(leg_distance / total_eligible_distance) × revenue` | Solved [[Route]] required |
| `by_weight` | `(stop.weight_kg / Σ weight_kg) × revenue` | `weight_kg` on OrderLocation |

**Default:** `equal`. Upgrade to `by_distance` when Route is solved.

`by_quoted_sub_price` was previously listed here but **removed 2026-05-13** — the FE offered it, but the backend silently fell back to `equal`. Re-introducing it requires a design decision about where per-stop prices live (see [[Unplanned Topics and Remaining Decisions]] § "Future: variable per-stop pricing"). Hold until a real customer use case lands.

## Pickup Exclusion

Pickup stops always receive `allocated_share = 0` regardless of method. Revenue represents value delivered at drop points, not the act of picking up. Pickups still incur **cost** through the cost-back formula ([[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]) — only the revenue side excludes them.

## Compute Timing

`allocated_share` is computed after the [[Price Rule]] gives `OrderLine.revenue`, then stored on each drop [[Order Location]]. Re-computed if OrderLine revenue changes or if drop OrderLocations are added/cancelled (per [[ADR-024 — Quotation Amendment After In-Progress]]).

## Decision (locked 2026-05-13) — Rounding & residual

Currency convention is 2 decimal places (Thai baht). Storage column `OrderLocation.allocated_share` is `Numeric(14, 4)` for column-level headroom, but **allocation math quantizes to 2dp** to match what humans see on invoices.

**Rule:** each share is quantized to 2dp using `ROUND_HALF_UP`. The **last eligible drop in canonical order absorbs the residual** so that `Σ allocated_share = revenue` **exactly** at 2dp.

Applies uniformly across all allocation methods (`equal`, `by_weight`, `by_distance` fallback). `by_quoted_sub_price` is not implemented yet; when it lands it follows the same rule.

**Worked examples:**

```
revenue = 100.00, equal across 3 drops
  drop[0] = 33.33
  drop[1] = 33.33
  drop[2] = 33.34   ← residual cent
  Σ      = 100.00  ✓

revenue = 100.00, by_weight 50/30/20
  drop[A] =  50.00
  drop[B] =  30.00
  drop[C] =  20.00
  Σ      = 100.00  ✓  (no residual)

revenue = 100.00, equal across 7 drops
  drop[0..5] = 14.29 each
  drop[6]    = 14.26   ← residual
  Σ         = 100.00  ✓
```

Considered and rejected:
- *First drop absorbs* — equally valid, but reading allocations in canonical order means the "weird" rounded drop appears at the top; visually surprising.
- *Largest-share drop absorbs* — semantically defensible but adds sort complexity and silently changes which drop carries the residual as weights change.
- *Round half-up at each step, let Σ differ* — invoice math then can't trust `Σ allocated_share == billable_revenue`. The whole point of locking this is to make that equality hold.

## Scope Within an OrderLine

Allocation distributes revenue **within a single OrderLine** to its drop stops. Cross-OrderLine allocation does not exist — each OrderLine is a separate priced commitment. The Order-level invoice computation aggregates `Σ OrderLine.billable_revenue` across lines, where each line independently applies the policy and allocation.

## Related

- [[Quotation Service]] — catalog scope
- [[Order Line]] — snapshot scope; provides revenue to distribute
- [[Order Location]] — stores `allocated_share`
- [[Price Rule]] — provides the revenue
- [[Work Order]] — consumes allocations for `display_revenue`
- [[ADR-006 — Revenue Lives on Order, Not Work Order]]
- [[ADR-011 — Partial Invoice Policy per Customer]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
