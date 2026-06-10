# ADR-059 — Same-Route Pickup Precedence for Drops

#decision #module/work-order #module/order-mgmt #status/active

## Status

Accepted. Sits on top of [[ADR-008 — WorkOrderStop as Movable Join]] and [[ADR-039 — VRP Pickup Split via OrderLocation Children]] — does not change either, just constrains how trips are formed.

## Context

A `Service` may have mixed depots and deliveries — e.g. stops `A B C D` where `A B` are pickups (depots) and `C D` are drops. The operator (or VRP) must never produce a trip that delivers `C` without also visiting `A` and `B` first. "First" means: each required pickup precedes the drop in the trip's stop sequence; their order *among themselves* is unconstrained, and **other unrelated stops may be interleaved** (`B → Z → A → C` is valid as long as both `A` and `B` come before `C`).

A second wrinkle: depots can appear in multiple routes the same day. If two trips each carry one of the line's drops, both trips need their own depot visit. [[ADR-039]] already specifies the data shape for this — VRP creates a child `OrderLocation` per WO, parented to the canonical pickup. Drafts share the canonical; commit forks it.

So the constraint we need is purely about **trip composition + ordering**, not about the data model — ADR-039 already gives us the row shape for the multi-route case.

## Decision

**For every drop `OrderLocation` in a trip, the same trip must contain every canonical pickup of that drop's `OrderLine`, and each such pickup's stop sequence must be strictly less than the drop's stop sequence.**

Formally, for a trip `T` with stops `s_1 … s_n`:

```
for each drop d in T:
    let L = d.order_line_id
    let required = {pickup ∈ canonical OrderLocations of L}
    for each p in required:
        ∃ s_i in T such that s_i.order_location_id == p.id  AND  i < index_of(d)
```

Else: hard fail.

### Where the rule lives

- **Source of truth: the OrderLine.** All canonical pickups of `L` are required by every drop of `L` in any route. The constraint never "splits" pickups by half — if `L` has two depots, every drop of `L` needs both.
- **Canonical pickups only.** Children (per ADR-039) are commit-time artifacts; the rule operates on draft-level rows where every reference is canonical. After commit, each WO's children correspond 1:1 to the canonical pickups visible at draft time, so the property is preserved.

### Ordering tolerance

The constraint is `pickup_seq < drop_seq` per pickup, not "all pickups consecutive" and not "no other stops between." `B → Z → A → C` (Z is unrelated) is valid. This matches operator reality — a truck swings by a depot, makes an unrelated detour, swings by the second depot, then delivers.

### Cross-line interaction

The rule applies per OrderLine in isolation. A trip that delivers `C` (line L1) and `D` (line L2) must contain L1's pickups before C and L2's pickups before D, but L1's pickups don't need to precede L2's drop and vice versa.

### Validation surface

| Surface | Behavior |
|---|---|
| Save draft (BE) | Hard fail. Operator must add the missing pickup or remove the drop. |
| Commit (BE) | Hard fail. Same rule, same message. |
| Planner UI (FE) | Pre-flight before save POST. Surface the failing trip + drop + which pickups are missing or out of order. |
| VRP solver | Future — must respect this as a routing constraint, not just post-validate. |

Hard fail (not warn / not auto-add) per the operator's preference: silently mutating user-built routes by inserting a depot stop ranks worse than asking them to fix it.

## Consequences

- **Good:** Captures a real-world routing invariant (pickup-before-drop) explicitly. Routes that violate it never become WorkOrders.
- **Good:** No schema change — depot/delivery distinction is `stop_type = pickup | drop`, which already exists. The rule is one validator that touches `OrderLocation` rows.
- **Good:** Multi-route depot duplication is already handled by [[ADR-039]] — at draft, two trips share the canonical pickup; at commit, the canonical splits into per-WO children. The validator runs against the canonical view and remains unchanged across commit.
- **Tradeoff:** Adds one DB query per save/commit (fetch canonical pickups for the OrderLines referenced by drops). Negligible at fleet scale.
- **Tradeoff:** Operator who deletes a depot from a trip immediately breaks every drop in that trip belonging to the same line — UX must surface this as one error per affected drop, not a wall of duplicates. The implementation aggregates by trip + line.
- **Tradeoff:** A drop-only OrderLine (rare; an OL with zero canonical pickups) imposes no constraint — the rule degenerates to a no-op for that line. Documented; acceptable.

## Related

- [[ADR-008 — WorkOrderStop as Movable Join]]
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]]
- [[Order Line]]
- [[Order Location]]
- [[Work Order Stop]]
