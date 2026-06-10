# Order Location

#concept #module/order-mgmt #status/active

> A single stop (pickup or drop) within an [[Order Line]]. Snapshot of where the vehicle goes. Locked once a [[Work Order Stop]] points to it.

## Definition

Order Location is the atomic unit of route execution on the Order side. Copied from a [[Service Stop]] at order time, then adjustable by the operator before VRP creates a [[Work Order Stop]] for it. Once a Work Order Stop exists, it is locked.

Captures customer intent as a snapshot — address and geo copied from [[Customer Location]] master at order time. Changes to the master do not affect existing Order Locations.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `order_location_id` | string | Unique identifier |
| `order_line_id` | string | Parent [[Order Line]] |
| `order_id` | string | Denormalised from OrderLine — for convenient querying |
| `parent_order_location_id` | string? | Self-FK. `NULL` for canonical rows (user-facing). Set on VRP-created execution-split children of a pickup. See [[ADR-039 — VRP Pickup Split via OrderLocation Children]]. |
| `customer_location_id` | string | Source master location (FK — reference only, fields are snapshot) |
| `stop_type` | enum | `pickup` or `drop` |
| `sequence` | integer | Intended order within this OrderLine's stops |
| `address` | string | Snapshot of address at order time |
| `lat` | decimal | **Required.** Snapshot from [[Customer Location]]. Used as the checkin target per [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]]. |
| `lng` | decimal | **Required.** Snapshot. Same rule as `lat`. |
| `is_ambiguous` | bool | Snapshot of [[Customer Location]] `is_ambiguous` at order time. Drives the wider checkin tolerance per [[ADR-060]]. |
| `open_time` | time? | When this stop opens. TIME (recurring); the day is set by `OrderLine.delivery_date`. Snapshot from [[Service Stop]] at order time, editable. |
| `close_time` | time? | When this stop closes. TIME (recurring); the day is set by `OrderLine.delivery_date`. Snapshot from [[Service Stop]] at order time, editable. |
| `appointment_at` | datetime? | **Optional hard appointment / SLA**, distinct from the `open_time` / `close_time` *operational hours*. Set when a contract commits to a tighter delivery moment than the door is open (door open 08:00–20:00 but promised by 10:00). Nullable — most stops leave it null and rely on the open/close window. Adopted per [[ADR-087 — TMS Scope and Non-Goals]] (point 1), amending [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]] Rule 3. **VRP / consumer use is TBD.** |
| `goods_description` | string | What is being moved at this stop |
| `weight_kg` | decimal | Demand at this stop. Used by weight-based [[Allocation Rule]] and by VRP for vehicle capacity filtering. |
| `volume_m3` | decimal? | Cargo volume at this stop. Used by VRP for vehicle volume-capacity filtering. Nullable when not measured. |
| `status` | enum | See status flow below |
| `allocated_share` | decimal | Revenue share from [[Allocation Rule]] — always 0 for pickups |
| `cost` | decimal | **Derived.** `Σ wos.cost WHERE wos.order_location_id = this.id`. Computed on read; cached at WO close. |

## Canonical vs Execution-Split (Pickup Splits)

When VRP needs to execute drops on the same OrderLine across multiple Work Orders, the shared pickup is split into **execution-split children** that hang off the canonical pickup row. The canonical row stays in user-facing views; children carry the per-WO load portion and time window.

| Tier | `parent_order_location_id` | Carries `WorkOrderStop`? | Visible in Order UI? |
|---|---|---|---|
| Canonical | `NULL` | Only when no children exist | Yes |
| Execution-split child | Set (FK to canonical) | Yes — one per child | No (filtered) |

Rules ([[ADR-039]]):

- Splits are pickup-only in v1. Drops are not split.
- Children inherit `customer_location_id`, `address`, `lat`, `lng`, `is_ambiguous`, `goods_description` as a snapshot from the parent.
- Children carry their own `weight_kg`, `volume_m3`, `open_time`, `close_time`. Parent's `weight_kg` and `volume_m3` are derived as `Σ children.weight_kg` and `Σ children.volume_m3` when children exist.
- A canonical row with children has zero direct `WorkOrderStop`s. All execution rolls through the children.
- Children are append-only (same lock rule as canonical OLs once a `WorkOrderStop` exists).

Order-level UI filters `WHERE parent_order_location_id IS NULL`. WO-level UI shows the leaf (the child) that the `WorkOrderStop` points to.

## Snapshot vs Master

`customer_location_id` references master for lookup. All address/geo fields are copied at order creation. Master updates do not affect existing Order Locations.

See [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]].

## Adjustability Window

| Phase | Can adjust? |
|---|---|
| Order created, not yet confirmed | Yes — add/remove/swap/reorder freely |
| Order confirmed, no WO Stop yet | Yes — until WO Stop created |
| WO Stop created (any status) | **Locked** — fields, sequence, location reference all immutable |
| `status=done` | Permanent record |

The OrderLine itself remains append-only on locked lines per [[ADR-024 — Quotation Amendment After In-Progress]] — new OrderLocations may be added even when existing ones are locked.

## Revenue Allocation

Only `drop` stops receive revenue allocation. Pickup stops always have `allocated_share = 0`.

`allocated_share` computed by parent [[Order Line]]'s [[Allocation Rule]], stored on each drop OrderLocation. Revenue is split across drop stops of the same OrderLine only — never cross-line.

## Cost (Derived)

```
OrderLocation.cost (leaf)    = Σ wos.cost WHERE wos.order_location_id = this.id
OrderLocation.cost (parent)  = Σ child.cost WHERE child.parent_order_location_id = this.id
```

Leaf rows are canonical OLs with no children, plus all execution-split children. Parent rows (canonical OLs with children) sum from children. Per [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] and [[ADR-039 — VRP Pickup Split via OrderLocation Children]].

Multiple `WorkOrderStop`s per leaf occur after migration ([[ADR-010 — Work Order Migration on Failure]]) when an old `migrated` stop and a new `done` stop both point at the same leaf. Both contribute.

Pickups have non-zero cost (they consume road) even though they have zero revenue allocation.

## Status Flow

```
planned  →  done       (driver completes stop)
planned  →  failed     (driver could not complete)
planned  →  cancelled  (customer/ops cancels)
planned  →  migrated   (transferred to new WorkOrder via Migrate)
```

Status mirrors up to OrderLine and Order per the rules in [[Order Line]] and [[Order]].

For a canonical pickup with execution-split children, the canonical's effective status is derived from its children (per [[ADR-039]]):

| Children | Canonical status |
|---|---|
| Any in `planned` or `in_progress` | `in_progress` |
| All terminal AND ≥1 `done` | `done` |
| All terminal AND none `done` | `failed` |
| All `cancelled` | `cancelled` |
| All `migrated` | `migrated` |

## Related

- [[Order Line]] — parent
- [[Order]] — grandparent (denormalised via `order_id`)
- [[Service Stop]] — template this was copied from
- [[Customer Location]] — master source
- [[Work Order Stop]] — join to WorkOrder
- [[Allocation Rule]] — determines `allocated_share`
- [[Model — Order to Work Order Chain]]
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-010 — Work Order Migration on Failure]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]]
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — required-geo + ambiguous flag rationale
- [[Work Order Stop Checkin]] — consumes the snapshot lat/lng at runtime
