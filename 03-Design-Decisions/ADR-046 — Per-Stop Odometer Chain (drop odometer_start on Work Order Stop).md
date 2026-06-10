# ADR-046 — Per-Stop Odometer Chain (drop odometer_start on Work Order Stop)

#decision #module/work-order #status/active

## Status

Accepted

## Context

Until this ADR, [[Work Order Stop]] carried both `odometer_start` (departure-to-this-stop reading) and `odometer_end` (arrival-at-this-stop reading), with `distance_actual_km = end − start` per leg. The driver app was expected to record both numbers at every stop.

Two practical problems:

1. **Redundant entry.** The departure reading from stop N is the arrival reading at stop N−1. Drivers were entering the same odometer value twice — once as `odometer_end` of the previous stop, once as `odometer_start` of the next. Friction and a divergence risk if the two entries disagreed.
2. **No clean source for the first leg.** The first stop has no "previous stop" to take its start from. The schema allowed it as a free input, but conceptually the first leg's start is the trip-start reading already captured on `WorkOrder.odometer_start` (set when the WO transitions to `in_progress`).

## Decision

### Rule 1 — Drop `WorkOrderStop.odometer_start`

The column is removed. Driver app records only `odometer_end` per stop on arrival.

### Rule 2 — `distance_actual_km` is computed from a chain

For each [[Work Order Stop]] when its `odometer_end` is recorded:

```
previous_odo =
    max(odometer_end of stops on this WO with sequence < this.sequence
        and odometer_end IS NOT NULL)
    ?? WorkOrder.odometer_start

distance_actual_km = odometer_end − previous_odo
```

If no prior stop has a recorded `odometer_end`, the previous reading is `WorkOrder.odometer_start` — the trip-start odometer. This is what was already being captured at WO `in_progress` transition; this ADR makes it the canonical anchor for leg 1.

### Rule 3 — Validation

`odometer_end` must be `>=` the resolved `previous_odo`. Drivers cannot record a backward reading.

If neither a prior stop's `odometer_end` nor `WorkOrder.odometer_start` is available when a stop is closed, the request is rejected — operators must set `WO.odometer_start` at trip start (or close prior stops first) before any leg can be recorded. The chain has no implicit zero-anchor.

### Rule 4 — Trip-level mileage unchanged

[[Work Order]]'s `odometer_start` / `odometer_end` / `total_distance_actual_km` are untouched. WO total continues to come from the trip-start and trip-end readings; per-stop legs are now a chain in between.

## Consequences

- **Good:** One odometer entry per stop. Driver UX simpler.
- **Good:** No way for `WoS.N.odometer_end` and `WoS.N+1.odometer_start` to disagree — they're the same number.
- **Good:** First leg now has a defined source (`WO.odometer_start`) instead of a free input.
- **Tradeoff:** Out-of-sequence completion is brittle. If a driver closes stop 2 before stop 1, stop 2's leg distance is computed against `WO.odometer_start` (no prior end exists yet) and will be re-derivable only by re-entering. Sequenced completion is the assumed flow.
- **Tradeoff:** "Detour distance" between stops (refuel, lunch) is folded into the next leg's `distance_actual_km` rather than recorded as a gap. Acceptable — the cost model already attributes all km between stops to the next stop's leg.
- **Tradeoff:** Existing rows lose their `odometer_start` value on migration. Acceptable in v2 — no production WOs depend on it yet.

## Related

- [[Work Order Stop]]
- [[Work Order]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
