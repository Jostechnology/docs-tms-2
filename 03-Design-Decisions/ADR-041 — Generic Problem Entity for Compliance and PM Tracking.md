# ADR-041 — Generic Problem Entity for Compliance and PM Tracking

#decision #module/vehicle-maintenance #module/driver-mgmt #status/active

## Status

Accepted

## Context

Three independent compliance/maintenance signals need to surface to operators:

1. [[Driver License]] expiry
2. [[Vehicle Document]] expiry (insurance, tax, registration, inspection)
3. Preventive maintenance overdue ([[PM Item Vehicle Type]] interval breached)

Each has a different source entity and a different "when" condition (date threshold for the first two, date OR mileage threshold for PM). All three need the same operator-facing experience: a single notification feed that says "X is in trouble, see the entity, fix it."

Three options were considered:

1. **Per-type problem tables** — `LicenseProblem`, `VehicleDocumentProblem`, `PMProblem`. Strict FKs to source rows, but every new compliance check needs another table, every cross-feed query needs UNION, and the FE needs three list endpoints.
2. **Generic `Problem` table with discriminator + JSON context** — one table, one feed, one list endpoint, one resolution lifecycle. Source FKs are nullable columns or live in the JSON context.
3. **Reuse `CostEvent`-style ledger pattern** — append-only event stream. Wrong shape — Problems have lifecycle (open → resolved → reopen if condition recurs), not just append.

## Decision

**One `Problem` table holds every compliance/maintenance issue. A daily cron scanner recomputes the truth across all sources and writes/updates rows. Problems auto-resolve when the source condition no longer holds. Two severity tiers: `warning` (within buffer) and `expired` (past due). Surface as warning only — no soft-block on assignment.**

### Schema

```
Problem
  problem_id              PK
  problem_type            enum: license_expiry | vehicle_doc_expiry | pm_overdue
  subject_type            enum: driver | vehicle
  subject_id              FK-shaped string (driver_id or vehicle_id)
  source_type             string: license_type code, doc_type code, pm_item code
  source_ref_id           int? — FK to source row (driver_license_id / vehicle_document_id / pm_item_id)
  severity                enum: warning | expired
  due_at                  date? — when the source becomes "expired"
  due_km                  decimal? — when the source becomes "overdue" (PM only)
  current_km              decimal? — vehicle odometer at detection (PM only)
  detected_at             datetime
  last_seen_at            datetime — updated each cron pass while still open
  resolved_at             datetime?
  resolution_reason       string? — `renewed` | `replaced` | `pm_done` | `manual`
  context                 JSON — type-specific extras
  created_date / updated_date
```

Indexes: `(subject_type, subject_id, resolved_at IS NULL)`, `(problem_type, severity)`, `(resolved_at)`.

### Severity tiers

| Source | warning condition | expired condition |
|---|---|---|
| `license_expiry` | `today + license_type.warning_days >= dl.expiry_date AND today < dl.expiry_date` | `today >= dl.expiry_date` |
| `vehicle_doc_expiry` | `today + doc.warning_days >= doc.expiry_date AND today < doc.expiry_date` | `today >= doc.expiry_date` |
| `pm_overdue` | `(remaining_km <= pm_item.warning_km) OR (remaining_months <= pm_item.warning_months)` AND not yet past | past either threshold |

Severity is mutated in-place across cron passes. A `warning` row becomes `expired` when the threshold flips; one row, severity advances.

### Cron architecture

A Flask CLI command `flask scan-problems` runs daily via system cron:

```
flask scan-problems [--source license|vehicle_doc|pm|all] [--dry-run]
```

Each scanner is independent and idempotent. The scanner:

1. Loads the eligible source rows (active driver licenses, active vehicle documents, vehicle/PM-item pairs).
2. Computes the current truth for each (no problem / warning / expired).
3. Compares to existing open `Problem` rows for that subject + source.
4. **Writes**:
   - No existing row + condition holds → insert new Problem (severity per current state).
   - Existing row + condition still holds → update `severity`, `last_seen_at`. No state change otherwise.
   - Existing row + condition no longer holds → set `resolved_at = now`, `resolution_reason` per the source change.

The scanner never deletes. All resolutions are audit-preserved.

### Resolution semantics

Resolution is computed, not user-driven. Cron derives:

| Problem | Auto-resolves when |
|---|---|
| `license_expiry` | Driver has any active license of the same `license_type` with `expiry_date > today + warning_days` |
| `vehicle_doc_expiry` | A newer [[Vehicle Document]] of the same `doc_type` exists with `expiry_date > today + warning_days` |
| `pm_overdue` | A closed [[Maintenance Order Item]] for that `pm_item` exists with `closed_at > problem.detected_at` (interval clock reset per [[Vehicle Maintenance — Overview]] Layer 3) |

A `manual` resolution path exists for one-off cases (operator marks as "won't fix") — sets `resolved_at` and `resolution_reason = 'manual'`. Stays resolved unless the cron re-detects (it will, if the underlying condition still holds).

### No soft-block

Per Q9 of the design discussion, expired licences/documents/PM **do not block** assignment. They surface as warnings only. ADR-026's licence soft-block on driver assignment remains the only blocking check; everything else flows through the Problem feed.

Rationale: operators need flexibility to dispatch when conditions are imperfect (insurance under renewal, PM scheduled but not done). Hard-blocking would force workarounds that erode audit quality. The Problem feed gives visibility without forcing compliance.

### Notification channel — v1

Problems are surfaced through a list endpoint `GET /api/problems?subject_type=&subject_id=&resolved=false`. The frontend polls or shows a counter. No email, no SMS, no push in v1.

When push channels land, they read the same Problem table. New Problem row OR severity escalation `warning → expired` triggers the push. Resolution does not push.

### Out of scope (v1)

- Per-user notification preferences
- Snoozing / dismissing without resolving
- Problem grouping (e.g. "vehicle X has 3 open problems")
- SLA / due-by-acknowledgement tracking
- Push channels (email, SMS, in-app realtime)

## Consequences

- **Good:** Single notification feed across all compliance signals. One table, one list endpoint, one lifecycle.
- **Good:** New compliance checks (e.g. driver health certificate expiry) plug in as a new `problem_type` + a new scanner function. No schema migration.
- **Good:** Resolution is computed — no stale rows, no operator confusion about whether something was "fixed."
- **Good:** Audit-preserved (rows never deleted). Cron passes append `last_seen_at` heartbeats and update severity in place.
- **Tradeoff:** JSON `context` blob means type-specific FK queries are not strictly typed — readers must know the shape per `problem_type`. Mitigated by keeping critical FKs (`subject_id`, `source_ref_id`) as scalar columns.
- **Tradeoff:** Daily cron means up-to-23-hour latency on detection. Acceptable for warning-class signals; not suitable for real-time enforcement.
- **Tradeoff:** No soft-block means a controller can dispatch a vehicle with expired insurance. Matched by the operating philosophy that the operator is the source of truth and the Problem feed is decision support.

## Related

- [[Problem]]
- [[Vehicle Document]]
- [[PM Item]]
- [[PM Item Vehicle Type]]
- [[Driver License]]
- [[License Type]]
- [[Vehicle]]
- [[Driver]]
- [[Maintenance Order Item]]
- [[Vehicle Maintenance — Overview]]
- [[Driver Management — Overview]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-026 — Vehicle Type License Requirement and Driver Filter]] — the only soft-block on compliance
- [[ADR-042 — Vehicle Document Auto-Creates CostRule]]
