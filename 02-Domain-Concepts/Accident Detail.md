# Accident Detail

#concept #module/vehicle-maintenance #status/active

> Captures the operational facts of an accident that triggered a [[Maintenance Order Item]] with `fix_type = accident`. One row per accident event.

## Definition

When a [[Maintenance Order Item]] has `fix_type = accident`, an Accident Detail row holds the data the operator needs to track but that doesn't fit on the item itself: who was driving, which trip (if any), where, when, third-party involvement, and the police report reference. Locked by the type-specific extension model in [[ADR-034]].

A single MO can have multiple accident items if multiple incidents happened to the same vehicle (rare but possible — e.g. minor scratch + later same-day backup damage), each with its own Accident Detail row.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `accident_detail_id` | string | PK |
| `driver_id` | string? | FK to [[Driver]]. Nullable for self-driving / yard-incident cases. |
| `work_order_id` | string? | FK to [[Work Order]] if the accident happened mid-trip. Drives cost attribution. |
| `accident_date` | date | When the accident happened (may differ from MO open date) |
| `accident_time` | time? | If known |
| `location` | string | Free text or address. Coordinates field optional. |
| `latitude`, `longitude` | decimal? | If captured (mobile or police report) |
| `third_party_involved` | bool | True if another vehicle / property / person was involved |
| `third_party_detail` | string? | Free text — counterparty name, vehicle, contact |
| `police_report_no` | string? | If filed |
| `insurance_claim_no` | string? | If a claim is opened |
| `severity` | enum? | `minor` \| `major` \| `total_loss` (informational) |
| `notes` | string | |
| `group_id` | int | Tenant scope |

## Cost Attribution

The presence of `work_order_id` decides where the accident cost lands ([[ADR-015]]):

| `work_order_id` | Cost Event shape |
|---|---|
| Set | `classification = one_off`, `work_order_id` populated → counts as per-WO `events_cost` on that WO |
| Null | `classification = one_off`, vehicle-level → excluded from CPK ([[ADR-016]]) |

Either way the accident cost is excluded from the CPK `maintenance` bucket. Smoothed-rate billing should not include rare catastrophic events.

## Insurance Recovery

If insurance pays out, the recovery is recorded as a **negative** [[Cost Event]] per [[ADR-018]]: same `cost_type = accident`, opposite sign. Net cost in the ledger is the gross repair minus the recovery.

The insurance claim cycle (claim opened → adjuster review → settlement → payout) is not modelled in v1. Only the open claim number and the eventual recovery event are tracked.

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| Photo evidence | Same shape as [[Stop Evidence]]; add when needed. |
| Insurance claim lifecycle | Multi-stage workflow; defer until disputes are real. |
| Counterparty as a typed entity | Today's free text is enough. |
| Driver responsibility / fault flag | Affects per-driver reporting; sensitive; defer with HR policy. |

## Related

- [[Maintenance Order Item]]
- [[Driver]]
- [[Work Order]]
- [[Cost Event]]
- [[ADR-014 — Cost Classification]]
- [[ADR-015 — Per-WO Cost Events]]
- [[ADR-018 — Negative Amounts and Disposal]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
