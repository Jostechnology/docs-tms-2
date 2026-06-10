# Problem

#concept #module/vehicle-maintenance #module/driver-mgmt #status/active

> Generic compliance / maintenance issue surfaced to operators. One row per (subject, source) condition. Auto-resolved by the daily scanner when the condition no longer holds.

## Definition

A Problem is a single open issue against a [[Vehicle]] or [[Driver]] that requires operator attention. Problems are produced by a daily cron scanner, not by user action. They auto-resolve when the underlying condition no longer holds.

This is the unified surface for three independent compliance signals:

- [[Driver License]] expiry
- [[Vehicle Document]] expiry (insurance, tax, registration, inspection)
- Preventive maintenance overdue ([[PM Item Vehicle Type]] interval breached)

See [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]] for the full design.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `problem_id` | int | PK |
| `problem_type` | enum | `license_expiry` \| `vehicle_doc_expiry` \| `pm_overdue` |
| `subject_type` | enum | `driver` \| `vehicle` |
| `subject_id` | string | The driver_id or vehicle_id this concerns |
| `source_type` | string | Type code from the source row (license_type code, doc_type code, pm_item code) |
| `source_ref_id` | int? | FK-shaped link to the source row (`driver_license_id` / `vehicle_document_id` / `pm_item_id`) |
| `severity` | enum | `warning` \| `expired` |
| `due_at` | date? | When the source becomes / became "expired" |
| `due_km` | decimal? | Mileage threshold (PM only) |
| `current_km` | decimal? | Vehicle odometer at most-recent detection (PM only) |
| `detected_at` | datetime | First time the scanner saw this condition |
| `last_seen_at` | datetime | Most recent scanner heartbeat while still open |
| `resolved_at` | datetime? | Set when the scanner stops seeing the condition |
| `resolution_reason` | string? | `renewed` \| `replaced` \| `pm_done` \| `manual` |
| `context` | JSON | Type-specific extras the scanner wants to remember |

Indexes: `(subject_type, subject_id, resolved_at IS NULL)`, `(problem_type, severity)`, `(resolved_at)`.

## Severity Tiers

Two tiers per [[ADR-041]]:

| Tier | Meaning |
|---|---|
| `warning` | Within the buffer window — soon to expire / soon to be due |
| `expired` | Past the threshold |

A row's severity is mutated in place across cron passes — one Problem becomes `expired` from `warning` when the date crosses. Severity downgrade does not happen (you don't go from `expired` back to `warning`); resolution clears the row when the underlying condition is fixed.

## Per-Type Detection Rules

| `problem_type` | warning condition | expired condition | source row |
|---|---|---|---|
| `license_expiry` | `today + license_type.warning_days >= dl.expiry_date AND today < dl.expiry_date` | `today >= dl.expiry_date` | [[Driver License]] |
| `vehicle_doc_expiry` | `today + doc.warning_days >= doc.expiry_date AND today < doc.expiry_date` | `today >= doc.expiry_date` | [[Vehicle Document]] |
| `pm_overdue` | `(remaining_km <= pm_item.warning_km) OR (remaining_months <= pm_item.warning_months)` AND not yet past due | past either threshold | [[PM Item]] × [[Vehicle]] |

Sub-contracted [[Vehicle]]s ([[ADR-029]]) are excluded from `vehicle_doc_expiry` and `pm_overdue` scans — partner owns those concerns.

## Lifecycle

```
detected (warning)  ←─┐
       ↓              │ scanner heartbeat (last_seen_at++)
detected (expired)  ─┤
       ↓              │
   resolved          ─┘   (auto: condition no longer holds, OR manual: operator chose "won't fix")
```

The scanner never deletes. Resolved rows stay for audit; if the condition recurs (e.g. licence expires again because renewal lapsed), a new row is inserted — the old one stays resolved.

## Resolution

Resolution is computed by the scanner:

| `problem_type` | Auto-resolves when |
|---|---|
| `license_expiry` | Driver has any active [[Driver License]] of the same `license_type` with `expiry_date > today + warning_days` |
| `vehicle_doc_expiry` | A newer [[Vehicle Document]] of the same `doc_type` exists with `expiry_date > today + warning_days` |
| `pm_overdue` | A closed [[Maintenance Order Item]] for that `pm_item` exists with `closed_at > problem.detected_at` |

`resolution_reason` records which path: `renewed` for licences, `replaced` for documents, `pm_done` for maintenance, or `manual` if an operator marked it.

## Manual Resolution

A `manual` resolution path exists for operator override. Sets `resolved_at` and `resolution_reason = 'manual'`. The scanner respects the resolved state on the next pass — but only briefly. If the underlying condition still holds, the next scan will reopen as a new row. Use manual resolution sparingly, e.g. to silence a problem during the operational hour you are about to fix it.

## No Soft-Block

Problems are **information only**. They do not block driver assignment, vehicle assignment, or WO creation. Per [[ADR-041]], operators retain dispatch authority. The single existing soft-block on compliance — driver licence on `main` driver assignment ([[ADR-026]]) — predates this entity and operates independently.

## Notification Channel — v1

Surfaced through `GET /api/problems?subject_type=&subject_id=&resolved=false`. FE polls or shows a counter. No push channels in v1; when added (email / SMS / in-app), they read this same table.

## Related

- [[Driver License]]
- [[License Type]]
- [[Vehicle Document]]
- [[PM Item]]
- [[PM Item Vehicle Type]]
- [[Maintenance Order Item]]
- [[Vehicle]]
- [[Driver]]
- [[Vehicle Maintenance — Overview]]
- [[Driver Management — Overview]]
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]]
- [[ADR-042 — Vehicle Document Auto-Creates CostRule]]
