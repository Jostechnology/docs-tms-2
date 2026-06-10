# Work Order Stop Checkin

#concept #module/work-order #status/active

> Append-only record of a driver's presence verification at a [[Work Order Stop]]. Gates downstream stop-completion actions (PoD upload, mileage entry, status transitions). Per [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]].

## Definition

A WorkOrderStopCheckin is one attempt by a driver (or operator override) to register arrival at a stop. The system compares the attempt's GPS reading against the stop's `OrderLocation` lat/lng and a system-configured radius, then records the outcome.

A stop may accumulate many checkin rows — a driver who fails on first try may retry, and each attempt produces a row. The **most recent terminal-success row** (`passed` / `skipped` / `overridden`) is what gates downstream actions; failed rows are pure audit history.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `checkin_id` | int | PK |
| `work_order_stop_id` | int | FK to [[Work Order Stop]] (cascade on delete). Indexed. |
| `driver_id` | int | FK to [[Driver]]. The driver whose device produced the reading, or who the operator is checking in on behalf of. |
| `checkin_at` | datetime | Server-side timestamp at row insert. |
| `lat` | decimal? | Driver's GPS latitude at attempt. NULL when result is `overridden` and the operator did not supply a reading. |
| `lng` | decimal? | Driver's GPS longitude. Same nullability rule. |
| `distance_m` | decimal? | Haversine distance (metres) from `(lat, lng)` to `OrderLocation.(lat, lng)`. NULL on `skipped` and on `overridden` without GPS. |
| `radius_used_m` | int? | Snapshot of the radius applied at this attempt — either `checkin_radius_m` or `ambiguous_checkin_radius_m` per the system setting at attempt time. NULL on `skipped` and `overridden`. |
| `is_ambiguous_loc` | bool | Snapshot of `OrderLocation.is_ambiguous` at attempt time. Lets the audit trail explain *why* a 5 km radius was used months later, even if the master location's flag has since changed. |
| `result` | enum | `passed` / `failed` / `skipped` / `overridden`. See result semantics below. |
| `override_by` | string? | Username of the operator who issued the override. Set only when `result='overridden'`. |
| `override_reason` | text? | Free-text reason. Required (service-side) when `result='overridden'`. |
| audit fields | | per `BaseModel` (insert-only — no `updated_*`) |

## Result Semantics

| `result` | When | Gate downstream? | GPS captured? |
|---|---|---|---|
| `passed` | Driver attempted, distance ≤ effective radius | Yes | Yes |
| `failed` | Driver attempted, distance > effective radius | No — driver may retry | Yes |
| `skipped` | Stop's `is_ambiguous=true` AND `ambiguous_checkin_mode='skip'`. Driver reaches the checkin endpoint, system records presence without geo verification. | Yes | Yes (for record), but `distance_m`/`radius_used_m` null because no comparison ran |
| `overridden` | Operator with `SKIP_CHECKIN.edit` permission manually creates the row with a reason. | Yes | Optional (operator may pass through driver's last GPS or none) |

`passed`, `skipped`, `overridden` are terminal-success. `failed` is non-terminal — it counts as audit history and another attempt may follow.

## Lifecycle

```
Driver hits POST /work_order_stops/{id}/checkin with {lat, lng}:

  Service reads OrderLocation.is_ambiguous + system settings (cached read,
  per [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] pattern).

  Decides effective radius (or skip-mode short-circuit).

  Inserts a WorkOrderStopCheckin row with the resolved result.

  If passed/skipped: returns 200, driver UI proceeds to PoD/odometer step.
  If failed: returns a 4xx-ish response with distance_m + radius_used_m so
  the driver knows how far off they are. No state change beyond the row.

Operator hits POST /work_order_stops/{id}/checkin/override with {reason}:

  Auth: requires SKIP_CHECKIN.edit on the caller's permission tree.
  Validation: reason non-empty.
  Inserts a WorkOrderStopCheckin row with result='overridden',
  override_by=g.username, override_reason=<reason>.
  Gate is now satisfied.
```

## Gate

The following endpoints check for an existing terminal-success checkin on the target stop, and 400 if none:

- PoD / evidence upload (`WorkOrderStopEvidence` create)
- Odometer write (`WorkOrderStop.odometer_end`)
- Status transitions to `done` or `failed`

The check is a single query on `(work_order_stop_id, result IN ('passed','skipped','overridden'))`.

## Retry Behaviour

A `failed` checkin emits no state change to the stop, the driver, or anything else. The driver app shows the distance gap and the user retries — typically by walking closer to the actual delivery point. The append-only history is intentional: a stop reached on the third attempt with attempts at 800 m / 350 m / 120 m tells a clearer story than a single overwritten row.

There is no rate limit, lockout, or backoff in v1. If checkin spam becomes an operational issue, throttling can be added without changing the data model.

## Cardinality

- One [[Work Order Stop]] → 0..N WorkOrderStopCheckin rows.
- Pre-arrival stops have zero rows.
- A single `passed` row on the first attempt is the happy-path shape.
- A trail of `failed` then a terminal-success row is the realistic shape.

## Related

- [[Work Order Stop]] — the gated entity
- [[Customer Location]] — master geo + `is_ambiguous`
- [[Order Location]] — snapshot of the above; what the haversine actually compares against
- [[Driver]] — checkin attribution
- [[System Setting]] — radius + ambiguous mode keys
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — design decision
