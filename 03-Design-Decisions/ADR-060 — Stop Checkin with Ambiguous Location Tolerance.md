# ADR-060 — Stop Checkin with Ambiguous Location Tolerance

#decision #module/work-order #module/order-mgmt #status/active

## Status

Accepted. Adds a new pre-execution gate (`WorkOrderStopCheckin`) on top of [[ADR-008 — WorkOrderStop as Movable Join]] without changing stop semantics. Tightens [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] by requiring lat/lng on the snapshot chain. Does not affect [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — sub yards remain metadata-only and keep nullable lat/lng.

## Context

Drivers operating in the field need to register their physical presence at a stop before they can record completion artifacts (PoD upload, mileage / odometer entry, status transitions). Without a presence check, the system has no defence against stop-completion fraud or accidental wrong-stop entries.

Two operational realities complicate a naive "GPS within X metres" gate:

1. **Bad geo data on customer master.** From operating the prior system, a non-trivial share of `CustomerLocation` rows have rough or missing lat/lng — customer office staff with low tech literacy, sites Google can't geocode, partner-supplied addresses with no coordinates. A strict radius check against a wrong pin guarantees false negatives on legitimate arrivals.
2. **Operator overrides are not optional.** Real days produce events the model can't anticipate — flat battery on the driver's phone, customer asking the truck to park 800 m away because the gate is blocked, a brand-new site with no usable pin yet. Office staff need a way to clear the gate manually without lying about the GPS reading.

A blanket "skip the check when geo is bad" is not acceptable either — that lets the lazy path become the default and the audit trail rots. The system needs a way to **declare** that a location's geo is rough, and to apply a separate, intentional tolerance to those locations.

## Decision

Three coordinated changes:

### 1. Tighten lat/lng on the checkin-target chain

`CustomerLocation.lat` and `CustomerLocation.lng` become **`NOT NULL`**. `OrderLocation.lat` and `OrderLocation.lng` follow (snapshot per [[ADR-009]]). A location with no coordinates cannot be saved — the operator must either find a pin or mark the location as ambiguous and supply a *rough* one (province / district centroid / nearby landmark).

`SubcontractorLocation` is **out of scope** (per [[ADR-057]] it is planner-map metadata, never a checkin target). `AccidentDetail.lat/lng` remain nullable — accidents are incident logs, not destinations.

### 2. `CustomerLocation.is_ambiguous` flag + system-level tolerance setting

New column `is_ambiguous BOOL NOT NULL DEFAULT FALSE` on `CustomerLocation`. Snapshotted to `OrderLocation.is_ambiguous` at order creation, same pattern as the rest of the snapshot fields.

Tolerance is decided **at system level, not per location**. New `m_system_setting` table (see [[System Setting]]) seeded with three keys:

| key | type | default | semantics |
|---|---|---|---|
| `checkin_radius_m` | int | `200` | Radius for non-ambiguous locations |
| `ambiguous_checkin_mode` | enum(`skip`, `radius`) | `radius` | What to do when arriving at an `is_ambiguous=true` stop |
| `ambiguous_checkin_radius_m` | int | `5000` | Radius applied when mode = `radius` |

A single bool + system mode is deliberately simpler than per-location precision tiers. Per-tier widening would require operators to classify every ambiguous location, which they will not do reliably.

### 3. `WorkOrderStopCheckin` entity (new)

One row per checkin attempt against a `WorkOrderStop`. Multiple attempts allowed — drivers retry on failure. The most recent passing/skipped/overridden row is the one that gates downstream actions.

```
checkin_id           PK
work_order_stop_id   FK → m_work_order_stop (CASCADE)
driver_id            FK → m_driver
checkin_at           DATETIME
lat, lng             NUMERIC(10,7) NULL    -- null on operator-side override w/o GPS
distance_m           NUMERIC(10,2) NULL    -- null when skipped or overridden w/o GPS
radius_used_m        INT NULL              -- snapshot of the effective radius at this attempt
is_ambiguous_loc     BOOL                  -- snapshot of OrderLocation.is_ambiguous
result               ENUM('passed', 'failed', 'skipped', 'overridden')
override_by          VARCHAR(100) NULL     -- username of operator who skipped
override_reason      TEXT NULL
```

Append-only — failed attempts stay in the table as audit trail.

### Decision flow

```
on driver checkin (lat, lng, work_order_stop_id):
    ol = stop.order_location
    if ol.is_ambiguous:
        mode = setting('ambiguous_checkin_mode')
        if mode == 'skip':
            insert checkin(result='skipped', distance_m=null, radius_used_m=null)
            return ok
        radius = setting('ambiguous_checkin_radius_m')
    else:
        radius = setting('checkin_radius_m')

    distance = haversine((lat,lng), (ol.lat, ol.lng))
    if distance <= radius:
        insert checkin(result='passed', distance_m=distance, radius_used_m=radius)
        return ok
    else:
        insert checkin(result='failed', distance_m=distance, radius_used_m=radius)
        return failed_response  -- nothing else mutates; driver can retry
```

### Gate

Endpoints that mutate a `WorkOrderStop` past arrival — PoD evidence upload, odometer / `odometer_end` write, `status` transition to `done` / `failed` — require:

```
exists checkin where
    work_order_stop_id = stop.id
    AND result IN ('passed', 'skipped', 'overridden')
```

Else `400 ValidationError("checkin required")`.

### Override path — `SKIP_CHECKIN.edit` permission

A new permission node `SKIP_CHECKIN.edit` (added to the permission tree per the existing pattern in `app/utils.py`). Holders can call `POST /work_order_stops/{id}/checkin/override` with a reason. This inserts a checkin row with `result='overridden'`, `override_by=g.username`, `override_reason=<reason>`, `lat/lng/distance_m` all null. The gate accepts it like any passing checkin.

This is the operator-side path for: dead phone, GPS not lockable indoors, brand-new site with bad master geo, customer-imposed park-far-from-gate, etc. It is **not** the driver's path — drivers without `SKIP_CHECKIN.edit` cannot self-skip; they retry until they pass or their dispatcher overrides.

### Retry-on-fail

A `failed` result causes no state change beyond inserting the row. The driver gets a response telling them they're `<distance_m>` from the pin and may try again. No exponential backoff, no lockout — getting close to the right spot is the only way through (or an operator override).

## Consequences

- **Good:** Location-fraud and wrong-stop completions are blocked by default for any location with usable geo, without being so brittle that bad master data jams legitimate operations.
- **Good:** The ambiguous flag is a single concept, applied at master-record level, snapshotted to OrderLocation. Operators don't have to relearn a per-location tier system.
- **Good:** Tolerance for ambiguous locations is a tenant-level lever (one row in `m_system_setting`), so a fleet that wants stricter behaviour can set `ambiguous_checkin_mode='skip'` + train drivers to call dispatch, while a fleet that wants looseness can just bump the radius.
- **Good:** Override is gated behind a permission, and the row records *who* and *why*. Audit trail survives.
- **Good:** Append-only checkin table makes "show me every failed attempt for this stop" a trivial query — useful for both fraud review and bad-pin discovery.
- **Tradeoff:** Existing `CustomerLocation` rows with NULL lat/lng must be backfilled or marked `is_ambiguous=true` before the migration can apply `NOT NULL`. The migration ships a two-step pattern: (a) add column + flag rows with rough centroid; (b) flip nullable. Operations team has to do the data hygiene pass.
- **Tradeoff:** Driver experience on a genuinely-failed checkin is "try again" — no auto-skip, no auto-override. Frustrating in the field but the alternative (any auto-loosen) collapses the audit value.
- **Tradeoff:** `ambiguous_checkin_radius_m=5000` (5 km) is broad enough that "I'm somewhere in this district" passes. Fleets that find this too loose tighten via setting; we don't try to find a one-size default that pleases everyone.
- **Tradeoff:** Two settings (`mode` + `radius`) instead of one. Slight operator surface increase, but collapsing them (e.g. `radius=0 means skip`) sacrifices clarity in the audit log — `result='skipped'` and `result='passed'` are different operationally.

## Out of scope

- **Geofence shapes other than circles.** Polygon yards, multi-zone customer sites — not in v1. If a customer site needs a 200 m circle around the gate but the actual unloading zone is 600 m further in, mark the master as ambiguous.
- **Stops that aren't `OrderLocation`-backed** (returns to depot, fuel stops, ad-hoc rest stops). Not yet a thing in the model. Will revisit if/when these become first-class stops.
- **Yard-aware checkin for subcontractor drivers.** Sub drivers operating sub vehicles still hit `WorkOrderStop` like any driver — they checkin against `OrderLocation.lat/lng` like in-house drivers. Sub yards (per [[ADR-057]]) play no role at checkin time.
- **Mobile offline checkin replay.** If the driver's phone has no signal at arrival, the override path is the answer for v1; queued offline checkins with later replay are deferred.

## Related

- [[Work Order Stop Checkin]] — entity concept
- [[System Setting]] — settings store
- [[Customer Location]] — `is_ambiguous`, lat/lng required
- [[Order Location]] — snapshot of the above
- [[Work Order Stop]] — the thing being gated
- [[ADR-008 — WorkOrderStop as Movable Join]]
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]]
- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — explicitly unaffected
