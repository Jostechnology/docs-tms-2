# Report — Subcontractor Performance

#module/reports #status/active

> Side-by-side performance comparison: each sub-contractor vs an "In-house aggregate" baseline (owned + leased vehicles). Cost/km, revenue, margin, and on-time delivery rate per group. Used for sub vetting — "is this sub actually cheaper per km than running our own truck, after factoring in their service quality?"

## Purpose

Sub-contractors get hired for capacity overflow, route economics, or both. Operators want to know:

- "Is Sub X really cheaper than us per km, or does that flip after their on-time penalty?"
- "Which subs are dragging our SLA numbers down?"
- "Should we shift more work to Sub Y, or stop using Sub Z?"

A flat per-sub table doesn't answer this without context. The synthetic **In-house aggregate** row gives the comparison baseline so the user can eyeball "Sub X 8.2 ฿/km vs In-house 11.4 ฿/km, but Sub X 65% on-time vs In-house 92% — judge for yourself."

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `subcontractor_performance` |
| `name` | "Subcontractor Performance" |
| `permission_scope` | `REPORT.subcontractor_performance.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | WO window lower bound (`driving_started_at`) |
| `to` | date | yes | — | WO window upper bound |
| `subcontractor_id` | int | no | — | Restrict per-sub rows to one sub (In-house row still included if baseline is on) |
| `late_threshold_minutes` | int | no | `30` | Stops more than N minutes past `close_time` count as late |
| `include_in_house_baseline` | bool | no | `true` | Prepend the "In-house aggregate" row computed across OWNED + LEASED vehicles |

## Compute

Two-pass approach inside compose:

**Pass 1 — per-vehicle WO aggregates** (one row per vehicle):

```
wo_count       = COUNT(DISTINCT WorkOrder.work_order_id)
distance_km    = Σ WorkOrder.total_distance_actual_km
cost_total     = Σ WorkOrder.cost
revenue_total  = Σ OrderLocation.allocated_share for DONE stops on those WOs
```

Filter: `WorkOrderVehicle.role = TRACTOR`, `removed_at IS NULL`, `WorkOrder.status = COMPLETED`, `driving_started_at` in window.

**Pass 2 — per-vehicle stop-level on-time stats:**

For each completed stop on those WOs where `OrderLine.delivery_date IS NOT NULL` AND `OrderLocation.close_time IS NOT NULL`:

```
planned_close = combine(OrderLine.delivery_date, OrderLocation.close_time)
lateness_min  = (WorkOrderStop.actual_arrival − planned_close) in minutes
on_time       = lateness_min ≤ late_threshold_minutes
```

Anchor on `OrderLine.delivery_date` is consistent with [[Report — On-Time Delivery]].

**Roll-up to groups:**

```
if Vehicle.ownership = SUB_CONTRACTED and Vehicle.subcontractor_id IS NOT NULL:
    group_key = subcontractor_id
    group_name = Subcontractor.name
else if include_in_house_baseline:
    group_key = '__in_house__'
    group_name = "รวมรถในเครือ (In-house)"
```

Per-group metrics:

```
margin              = revenue_total − cost_total
margin_pct          = margin / revenue_total       (null if revenue=0)
cost_per_km         = cost_total / distance_km
revenue_per_km      = revenue_total / distance_km
margin_per_km       = margin / distance_km
on_time_pct         = on_time_drops / counted_drops × 100   (counted ignores stops with no actual_arrival or no planned window)
average_lateness    = Σ lateness_min / counted_drops
```

## Edge Cases

**`include_in_house_baseline = false`.** No In-house row in output. Useful when the audience only cares about sub-vs-sub comparison.

**Sub with WOs but zero counted drops.** All stops lacked actual_arrival or close_time — `on_time_pct` is null, `average_lateness_min` is null. Cost-side metrics still populated; the sub appears with on-time as `—`.

**`subcontractor_id` filter set.** Per-sub rows filter to only that sub. The In-house row is still included (if baseline is on) so the user gets a 2-row comparison.

**Sub-vehicle WO without `subcontractor_id` on Vehicle.** Falls through to In-house bucket — same handling as a OWNED vehicle. That's a data-quality issue but the report doesn't crash.

**Multi-driver / TRAILER rows.** Only TRACTOR vehicles count — same convention as other vehicle-keyed reports.

## Output Schema

| Column | Note |
|---|---|
| `group_key` | `subcontractor_id` (stringified) or `__in_house__` |
| `subcontractor_id` | int or null for In-house row |
| `subcontractor_name` | display name (or "รวมรถในเครือ (In-house)") |
| `is_in_house` | bool — drives the FE highlight on the baseline row |
| `wo_count`, `distance_km` | windowed |
| `cost_total`, `revenue_total`, `margin`, `margin_pct` | windowed |
| `cost_per_km`, `revenue_per_km`, `margin_per_km` | computed |
| `total_drops`, `on_time_drops`, `late_drops` | counted across the group's stops |
| `on_time_pct`, `average_lateness_min` | computed |

**Sort order:** In-house row (if present) is pinned to the top; per-sub rows sorted by `cost_total DESC`.

## Render

**XLSX layout** — single sheet "เปรียบเทียบผลงานผู้รับเหมา" with the In-house row first, formatted with thousand separators / percentages, on-time-% column readable as decimal. Frozen header.

## Related

- [[ADR-069 — Reports Module]]
- [[Report — Subcontractor Summary]] — the AP-side complement (who owes whom, who's behind)
- [[Report — On-Time Delivery]] — shares the per-stop lateness logic
- [[Report — WO P&L]] — per-WO direct margin; this report aggregates the same primitives by sub
- [[ADR-029 — Subcontractor Vehicle Assignment]] — sub vehicle ownership
- [[ADR-019 — Driver Salary Allocation by Duration Share]] — duration definition used elsewhere; here only WO presence counts
