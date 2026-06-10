# ADR-082 — Weight/Volume Units, Capacity Resolution, and VRP Solver Scaling

#decision #module/vrp #module/work-order #module/fleet #status/active

## Status

Accepted. Applies to every code path that reads, sums, displays, or sends a weight, cargo volume, or vehicle capacity — most critically the VRP planner (`/api/planning/vehicles`, `/api/vrp/plan`) and any future cost/load logic.

## Context

Units for weight and cargo volume were never pinned in a single decision. They lived only as column-name suffixes (`weight_kg`, `max_payload_kg`, `max_volume_m3`) and as an inline resolution snippet in [[Vehicle Type]]. Three things went wrong as a result:

1. **A scaling factor surfaced in a log with no documentation behind it.** A planner saw an [[Order Location]] reported with `~1,500,000` "units" of weight and could not tell whether it was a bug. It was not — the external solver (OR-Tools) requires integer demands and capacities, so `solver_payload.py` multiplies every weight/volume by 1000 before the call. That factor existed only in code.

2. **Two code paths resolved vehicle capacity differently.** [[Vehicle Type]] documents the rule `effective_payload_kg = vehicle.max_payload_kg ?? vehicle_type.max_payload_kg`, and the VRP preprocess step (`preprocess.py`) implements exactly that. But the planner sidebar endpoint (`/api/planning/vehicles`) read the **vehicle column only**. Any unmodified vehicle (whose capacity is inherited from its type, i.e. the vehicle column is NULL — the normal case) showed `null` capacity to the planner, even though the solver would route it fine using the type default. The display and the solver disagreed.

3. **Vehicle types with zero available vehicles vanished from the planner.** The endpoint returned a flat list of vehicle *instances*. A type with no vehicles, or none available on the requested date, produced no rows — so its capacity never reached the FE, and the planner could not add an "unspecified slot" of that type.

This ADR pins the units, makes the resolution rule binding everywhere (not just in VRP), documents the solver scale, and fixes the planner contract.

## Decision

### 1. Canonical units

| Quantity | Unit | Column type | Carried on |
|---|---|---|---|
| Weight / payload demand | kilograms (kg) | `Numeric(12, 3)` | `OrderLocation.weight_kg`, `Vehicle.max_payload_kg`, `VehicleType.max_payload_kg` |
| Cargo volume | cubic metres (m³) | `Numeric(10, 4)` | `OrderLocation.volume_m3`, `Vehicle.max_volume_m3`, `VehicleType.max_volume_m3` |

The unit is part of the column name (`_kg`, `_m3`) and is **never** abbreviated away. No quantity is ever stored unit-ambiguous. Inputs at order entry are in kg and m³; there is no tonne or gram representation anywhere in the schema. A value that looks too large (e.g. a 1.5-tonne single stop) is a data-entry question, not a unit-conversion one.

### 2. Capacity resolution rule — binding everywhere

Vehicle capacity is resolved identically in **every** read path:

```
effective_payload_kg = vehicle.max_payload_kg ?? vehicle_type.max_payload_kg ?? 0
effective_volume_m3  = vehicle.max_volume_m3  ?? vehicle_type.max_volume_m3  ?? 0
```

The per-vehicle column is an **override** for modified trucks (extended bed, rebuild); NULL means "inherit the class default from [[Vehicle Type]]". This rule already lived in [[Vehicle Type]] but was treated as VRP-only. It is hereby **system-wide**: the planner sidebar endpoint, any capacity badge, any load-vs-capacity check, and the solver payload all apply the same fallback. A read path that uses only `vehicle.max_payload_kg` is a bug.

### 3. Solver scaling — ×1000 integer encoding

The external solver compares integer demand against integer capacity only. `solver_payload.py` therefore scales both sides by a single constant before the call and never scales back (output is keyed by location/vehicle IDs, not raw weights):

```python
_CAPACITY_SCALE = 1000          # preserves the 3 decimals of Numeric(12,3)

def _scale_to_int(val):
    return 0 if val is None else int(round(float(val) * _CAPACITY_SCALE))
```

- Applied symmetrically to **demands** (per-location weight/volume) and **vehicle capacities** — the ratio the solver optimises against is unchanged.
- A location reported as `1,500,000` in solver-facing logs = **1500 kg**. Divide log values by 1000 to read them back in kg.
- API responses and the staged plan always return the **unscaled** DB value (`float(ol.weight_kg)`). The scaled integer never leaves the solver boundary.
- Pickup encoding per [[ADR-039]] is unaffected: pickups are sent `weight=0, volume=0`; the scale applies to the drop weights only.

### 4. Zero-capacity is a silent footgun

When both `vehicle` and `vehicle_type` capacities are NULL, the resolution falls to `0`, and `_scale_to_int(None)` also yields `0`. A zero-capacity vehicle can carry nothing, so the solver silently drops every order from it. This is correct given missing data, but must not be silent: the preprocess step **should log a warning** when a slot resolves to `0` capacity, naming the vehicle/type, so a misconfigured [[Vehicle Type]] surfaces instead of producing a mysteriously empty plan.

### 5. Planner vehicle endpoint contract

`GET /api/planning/vehicles?available_on=<date>` returns an object, not a flat list:

```jsonc
{ "data": {
    "vehicles": [
      { "vehicle_id", "plate_number", "ownership", "status",
        "vehicle_type": { "vehicle_type_id", "name" },
        "capacity": { "weight_kg", "volume_m3" },   // §2-resolved, NOT the raw vehicle column
        "is_available", "unavailable_reason" }
    ],
    "vehicle_types": [
      { "vehicle_type_id", "name", "code",
        "capacity": { "weight_kg", "volume_m3" },   // the class default
        "total_count", "available_count" }           // tallied for the requested date
    ]
}, "success": true }
```

- `vehicles[].capacity` is the §2-resolved effective capacity, so the sidebar agrees with the solver.
- `vehicle_types` lists **all** active types regardless of availability, so the planner always sees a type's capacity and can add unspecified slots even when zero vehicles of that type are free that day. `available_count`/`total_count` give the date-scoped availability at a glance.
- The unspecified-slot capacity shown in the VRP wizard is taken from `vehicle_types[].capacity` (the class default) — which is exactly what the solver uses for an unspecified slot — not from a client-side average of instance capacities (which collapsed to nothing when a type had no available vehicles).

## Consequences

**Positive**
- One documented source of truth for units; the 1.5M log value is no longer mysterious.
- Planner sidebar and solver can never disagree on a vehicle's capacity — same resolution rule.
- Empty/busy vehicle types still surface their capacity, so the planner can pool them as unspecified slots.

**Negative / Costs**
- `GET /api/planning/vehicles` is a **breaking contract change**: `data` went from an array to `{ vehicles, vehicle_types }`. Backend and frontend must deploy together.
- The §4 warning adds a log line per zero-capacity slot; acceptable.

## Related

- [[Vehicle Type]] — origin of the `?? ` resolution rule (now system-wide)
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]] — pickup weight=0 encoding
- [[ADR-064 — Mass-Aware Per-Leg Fuel CPK]] — the other major consumer of stop weight
- [[VRP — Overview]] — solver bucketing and two-pass in-house bias
