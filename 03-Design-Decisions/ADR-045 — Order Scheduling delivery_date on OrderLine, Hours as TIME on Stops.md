# ADR-045 — Order Scheduling: delivery_date on OrderLine, Hours as TIME on Stops

#decision #module/order-mgmt #status/active

## Status

Accepted

## Context

Until this ADR, the Order layer was unscheduled at the schema level. [[Order Location]] carried `time_window_start` / `time_window_end` as DATETIME — a per-order specific arrival window. There was no concept of:

- Recurring operational hours of a stop (warehouse open 08:00–17:00 every day).
- A scheduled delivery day separate from the time-of-day window.

Operationally, drivers and dispatchers reasoned about both — but they were jammed into the same DATETIME window or buried in `notes`. Two practical issues:

1. Operators had to retype the same operational hours every order, every stop. The hours rarely change — only the date does.
2. There was no clean place to record "this order ships on the 8th."

VRP (the future routing engine) is currently time-only and not date-aware. Whichever shape we land on must keep that limitation visible rather than silently break VRP.

## Decision

### Rule 1 — Operational hours live as `TIME` on a **three-tier cascade**

| Tier | Fields | Snapshot source |
|---|---|---|
| [[Customer Location]] (master) | `default_open_time`, `default_close_time` | Operator types once per location |
| [[Service Stop]] (template) | `open_time`, `close_time` | Snapshot from CustomerLocation at SS create; editable |
| [[Order Location]] (per-order snapshot) | `open_time`, `close_time` | Snapshot from ServiceStop at order time; editable |

All three are TIME (recurring, no calendar date). Each tier overrides the one above. Each tier is independent after creation — later edits at a higher tier do not propagate to existing rows below. Per [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] (extended here to cover the CL → SS edge).

### Rule 2 — `delivery_date` lives on **OrderLine**, not Order

A single Order may contain multiple OrderLines covering different services and vehicle types. Real-world bookings include cases where one Order spans multiple ship dates (e.g. "Mon: BKK→CNX 10-wheel, Tue: BKK→LPG 4-wheel").

OrderLine carries:
- `delivery_date` (DATE, nullable)

Order itself has no `delivery_date` field. If consumers want "the order's delivery day," they must reduce over OrderLines (e.g. `min(line.delivery_date)`).

### Rule 3 — `OrderLocation.time_window_start` / `time_window_end` are dropped

The DATETIME window is replaced by `delivery_date` (date) + `open_time` / `close_time` (time). For tight-appointment cases ("be there 14:00–14:30"), narrow the `open_time` / `close_time` pair on that specific OrderLocation.

If a future requirement needs a real pinpoint datetime distinct from operational hours, add `appointment_at` (DATETIME, nullable) as a separate field. Out of scope here.

> **Amendment 2026-06-08 — `appointment_at` adopted.** Per [[ADR-087 — TMS Scope and Non-Goals]] (point 1), `appointment_at` (DATETIME, nullable) is added to [[Order Location]] to separate a hard appointment / SLA from operational hours. This resolves the conflation noted above (a contract promising a moment tighter than the door hours could not be expressed without misleading VRP). Field only — how VRP and other consumers use it is TBD.

### Rule 4 — VRP date-awareness is a known gap

VRP currently runs without date semantics. It will see `open_time` / `close_time` and treat them as a same-day window. `delivery_date` is metadata for humans + future VRP iterations. Cross-day routing, multi-day VRP, and date-dependent pricing are deferred — to be re-opened when business signal warrants.

## Consequences

- **Good:** Operators stop retyping hours. ServiceStop hours snapshot in once and ride along.
- **Good:** Multi-day Orders supported naturally; one Order with several scheduled days.
- **Good:** Schema is honest about time-of-day vs. day; no more DATETIME ambiguity.
- **Tradeoff:** Single TIME pair per stop. Saturday short hours, lunch breaks, holiday schedules not modeled. Acceptable for v1; revisit with usage data.
- **Tradeoff:** No multi-window support per location per day. If a stop has two windows ("morning 08:00–11:00 OR afternoon 14:00–17:00"), operator picks one and notes the rest. Not graceful.
- **Tradeoff:** `Order.delivery_date` must be derived; reports that want a single Order-level date pay a small reduction cost.
- **Tradeoff:** Existing `OrderLocation.time_window_*` data is lost on migration unless explicitly preserved. Acceptable in v2 since the rebuild has no production data on this table yet.
- **VRP debt:** Routing engine remains time-only. Dispatch UX must enforce single-day OrderLines until VRP grows date support, or accept that multi-day OrderLines run as multiple VRP passes.

## Related

- [[Order Line]]
- [[Order Location]]
- [[Service Stop]]
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]]
