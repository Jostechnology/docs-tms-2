# ADR-039 — VRP Pickup Split via OrderLocation Children

#decision #module/order-mgmt #module/work-order #status/active

## Status

Accepted

## Context

A single [[Order Line]] may have one pickup with multiple drops — `OL_B` (depot pickup), `OL_D` (drop), `OL_E` (drop). VRP may want to execute `D` and `E` on different [[Work Order]]s (capacity, time windows, vehicle availability, driver shift fit). Each WO that carries one of the drops must also pick at the depot.

Two paths were considered:

1. **Duplicate the pickup `OrderLocation`** — VRP creates a second pickup row so each WO has its own pickup target.
2. **Two simultaneous live `WorkOrderStop`s on the same pickup `OrderLocation`** — multi-WOS-per-OL outside the migration scenario.

Path 2 widens the contract in [[ADR-008 — WorkOrderStop as Movable Join]] (multi-WOS-per-OL is framed as a migration-only artifact) and breaks down on per-WO data:
- `OrderLocation.weight_kg` is single-valued — the system loses per-WO weight.
- `OrderLocation.time_window_*` is single-valued — the system loses per-WO staggering.

Path 1 fits cleanly but introduces a customer-visible structural change unless hidden: the user expects to see "Order Line A has 1 pickup, 2 drops," not "1 pickup-canonical, 2 pickup-children, 2 drops."

The constraint that drives this ADR: order-level UI must show what the customer ordered, while execution-layer rows reflect what VRP ran.

## Decision

**[[Order Location]] supports a two-tier hierarchy via self-referential `parent_order_location_id`. VRP splits a pickup by appending execution-split child rows; the canonical pickup `OrderLocation` remains as the user-facing record.**

### Field

- `parent_order_location_id`: nullable FK to another `OrderLocation`.
  - `NULL` → **canonical** (user-facing, shown in order-level UI).
  - Set → **execution-split child** created by VRP for one specific WO.

### Invariants

1. Children inherit `customer_location_id`, `address`, `lat`, `lng`, `goods_description` from the parent at creation (snapshot — same rule as [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]).
2. Children carry their own `weight_kg`, `time_window_start`, `time_window_end`. Parent's `weight_kg` is derived as `Σ children.weight_kg` when children exist; otherwise persisted as the line item value.
3. **Only leaf rows hold `WorkOrderStop`s.** A canonical row with children has zero direct `WorkOrderStop`s — its execution lives on the children.
4. **Pickups only.** `parent_order_location_id` set is permitted only on `stop_type = pickup`. Drops are not split in v1 (a split drop = partial delivery to one customer location, a different operational reality).
5. Children are append-only after creation per [[ADR-024 — Quotation Amendment After In-Progress]] — same rule as canonical OLs once locked.
6. Allocation: pickups have `allocated_share = 0`, so child creation has no revenue effect ([[Allocation Rule]]).

### Display

| View | Filter |
|---|---|
| Order-level UI (Order, Order Line) | `WHERE parent_order_location_id IS NULL` — show canonical rows only. |
| WO-level UI (Work Order, Work Order Stop) | Show the leaf the `WorkOrderStop` points to — the child. |

The customer sees one pickup with two drops. The dispatcher sees two WOs each picking at the depot.

### Cost Rollup

[[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] extends with a parent branch:

```
OrderLocation.cost (leaf)    = Σ wos.cost WHERE wos.order_location_id = this.id
OrderLocation.cost (parent)  = Σ child.cost WHERE child.parent_order_location_id = this.id

OrderLine.cost   = Σ OrderLocation.cost  WHERE parent_order_location_id IS NULL
                                          AND order_line_id = this.id
Order.cost       = Σ OrderLine.cost
```

Equivalently: `OrderLine.cost = Σ wos.cost` over every `WorkOrderStop` whose leaf `OrderLocation` belongs to the line — each WOS contributes exactly once via its leaf.

### Status

Canonical row's effective `status` is derived from its children when children exist (mirrors [[Order Line]]'s rule):

| Children | Canonical status |
|---|---|
| Any in `planned` or `in_progress` | `in_progress` |
| All terminal AND ≥1 in `done` | `done` |
| All terminal AND none `done` | `failed` |
| All in `cancelled` | `cancelled` |
| All in `migrated` | `migrated` |

Without children, the canonical row's status is its own — same as today.

### Migration Interaction

[[ADR-010 — Work Order Migration on Failure]] still applies at the leaf level. A child OL whose `WorkOrderStop` is migrated gets a second `WorkOrderStop` on the new WO; both contribute to the child's `cost` per the existing rollup. Migration does not produce new children.

### When VRP Splits

```
Pre-split (OrderLine A):
  OL_B (canonical, pickup, weight=1000 kg)
  OL_D (canonical, drop)
  OL_E (canonical, drop)

VRP decides D → WO1, E → WO2:
  OL_B (canonical, pickup, weight = derived 1000)
   ├── OL_B1 (child, parent=OL_B, weight=600, → WO1)
   └── OL_B2 (child, parent=OL_B, weight=400, → WO2)
  OL_D (canonical, drop, → WO1)
  OL_E (canonical, drop, → WO2)

WorkOrderStops:
  WO1 stops: [WOS → OL_B1, WOS → OL_D]
  WO2 stops: [WOS → OL_B2, WOS → OL_E]
```

VRP must set `weight_kg` on each child — the per-WO load portion. This is a VRP responsibility, not an operator one. If VRP cannot determine the split (e.g. one indivisible item), the split is rejected and both drops stay on one WO.

### Why Not Path 2

Allowing two live `WorkOrderStop`s on one canonical pickup `OrderLocation` would:
- Force `weight_kg` and `time_window_*` to be "either total or per-WOS, depending on context" — a contract drift.
- Reuse migration's multi-WOS-per-OL pattern for a non-migration scenario, blurring the audit semantic.
- Save one row at the cost of either ambiguous fields or per-WOS denormalisation that re-creates the same problem.

The child-OL approach pays the cost in row count (cheap) to keep field semantics clean.

## Consequences

- **Good:** [[ADR-008]] invariant holds — `OrderLocation`s never move; children are new rows, not relocations.
- **Good:** [[ADR-023]] roll-up formula gets one new branch (parent → Σ children) and otherwise unchanged.
- **Good:** Order-level UI is unaffected — the canonical-OL filter is one predicate.
- **Good:** Per-WO `weight_kg` and time windows live where they belong (on the row that the WO actually executes).
- **Good:** Cost trace is stable across VRP merge / split / re-split — every `WorkOrderStop` rolls up via exactly one leaf, exactly one canonical, exactly one OrderLine.
- **Tradeoff:** Order Location now has two tiers; queries traversing the tree must handle parent vs leaf. Predicate `parent_order_location_id IS NULL` plus the rollup convention is the only new shape.
- **Tradeoff:** Parent's `weight_kg` becomes derived once children exist — direct edits route through the children.
- **Tradeoff:** Drops are not splittable in v1; if a partial-delivery flow ever lands, this ADR will need a sibling for drops.

## Related

- [[Order Line]]
- [[Order Location]]
- [[Work Order]]
- [[Work Order Stop]]
- [[ADR-008 — WorkOrderStop as Movable Join]]
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-010 — Work Order Migration on Failure]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
