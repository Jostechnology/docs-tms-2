# Report — On-Time Delivery

#module/reports #status/active

> On-time delivery rate per customer, route, vehicle, or driver across a period. The service-quality lens — visible to customers, used for SLA reporting, drives the conversation when a customer claims "you're always late."

> **Schema alignment (2026-05-18):** This doc previously referenced `Route.route_code` and `planned_window_start/end` as datetime fields. Reality: `Route` has no human-readable code column — the report groups by `route_id` instead. Planned window is reconstructed at compose time from `OrderLine.delivery_date` (the contractual delivery date) + `OrderLocation.open_time` / `close_time` (TIME columns), anchored on `OrderLine.delivery_date`. No schema changes required; the design now matches what the code does.

## Purpose

Operations, account managers, and customers need:

- "What's our on-time rate this quarter, in aggregate and per customer?"
- "Customer X says we're late — show me the data."
- "Which routes / drivers / vehicles drag the on-time average?"

This is the report-side surface of the stop-checkin compliance metric from [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]]. Dashboards show today's snapshot; this report freezes a period and produces the file you hand to the customer.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `on_time_delivery` |
| `name` | "On-Time Delivery Rate" |
| `permission_scope` | `REPORT.on_time_delivery.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | Drop date lower bound |
| `to` | date | yes | — | Drop date upper bound |
| `group_by` | enum | yes | — | `customer`, `route_code`, `vehicle`, or `driver` |
| `customer_id` | int | no | — | Restrict to one customer |
| `vehicle_type_id` | int | no | — | Restrict to one vehicle type |
| `late_threshold_minutes` | int | no | `30` | A drop arriving more than this many minutes after the planned window end is "late" |
| `include_early_as_late` | bool | no | `false` | If true, drops before the planned window start also count as "off-time" |

## Compute

Per group key, in window:

```
total_drops        = COUNT(WorkOrderStop where type=drop, drop_date ∈ window)
on_time_drops      = COUNT(drops where actual_arrival within
                            [planned_window_start, planned_window_end + late_threshold_minutes])
late_drops         = total - on_time
                     (or: late ∪ early if include_early_as_late)
on_time_pct        = on_time_drops / total_drops
average_lateness   = AVG(actual_arrival − planned_window_end) for late drops only
median_lateness    = MEDIAN(same) for late drops only
```

`actual_arrival` is the stop's checkin timestamp per [[ADR-060]]. `planned_window_start` and `planned_window_end` come from [[OrderLocation]] / [[ServiceStop]] per [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]].

## Edge Cases

**Drop with no checkin recorded** (driver forgot, checkin failed). Excluded from both numerator and denominator — we can't say on-time without a timestamp. Summary flags `"{n} drops missing checkin data — excluded from rate"`. Don't pretend "no data = on time."

**Drop with checkin but no planned window** (data quality issue — order missing service hours). Excluded; flagged separately as `"{n} drops missing planned window."`

**Ambiguous-location checkin** per [[ADR-061 — Ambiguous Location Operator Review]]. The checkin timestamp is still used; ambiguity is about location, not time. No special handling.

**Drop reschedule** (planned window changed after the original). The window at time-of-checkin is used. Historical reports replay the window-at-execution, not the original promise.

**Customer with very few drops** (say, <10 in window). Rate is statistically noisy. The report includes a `confidence` column flagging rows with `total_drops < 20` as low-sample. Don't refuse to compute; just warn the reader.

## Output Schema

Columns depend on `group_by`:

| Column | Type | Description |
|---|---|---|
| `group_key` | varies | `customer_id`, `route_code`, `vehicle_id`, or `driver_id` |
| `group_name` | string | Human-readable name |
| `total_drops` | int | denominator |
| `on_time_drops` | int | numerator |
| `late_drops` | int | computed |
| `on_time_pct` | decimal | computed |
| `average_lateness_min` | decimal | of late drops only |
| `median_lateness_min` | decimal | of late drops only |
| `worst_lateness_min` | decimal | MAX over late drops |
| `excluded_no_checkin` | int | data-quality count |
| `excluded_no_window` | int | data-quality count |
| `confidence` | enum | `high` (≥20 drops), `low` (<20) |

**Run metadata:** threshold used, aggregate fleet-wide on-time rate, total drops, total excluded, count of low-confidence rows.

## Render

**XLSX layout** — single sheet sorted by `on_time_pct` ascending (worst first — that's what triggers the conversation). On-time % conditional-formatted (red <90%, yellow 90-95%, green ≥95%). Excluded counts shown as a small audit column. Summary footer with fleet-wide rate.

For customer-facing distribution, a separate `format=customer_pdf` could be added later with branding — out of scope for v1 per [[ADR-069]].

## Related

- [[ADR-069 — Reports Module]]
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — checkin timestamp source
- [[ADR-061 — Ambiguous Location Operator Review]]
- [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]]
- [[Work Order Stop]]
- [[OrderLocation]]
