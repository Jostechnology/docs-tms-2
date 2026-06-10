# Vehicle Document

#concept #module/vehicle-maintenance #module/cost-ledger #status/active

> A compliance document held against a [[Vehicle]] — insurance, tax, registration, inspection certificate. Carries an expiry date for the [[Problem]] scanner and an auto-generated [[Cost Rule]] for the cost ledger.

## Definition

A Vehicle Document records one external compliance artefact issued to a specific [[Vehicle]] for a specific period. Each document has both a **regulatory side** (expiry date scanned by [[ADR-041]]) and a **financial side** (cost over the period, materialised as a [[Cost Rule]] per [[ADR-042 — Vehicle Document Auto-Creates CostRule]]).

Sub-contracted [[Vehicle]]s ([[ADR-029]]) cannot have Vehicle Documents on our books — the partner owns those obligations. The service layer enforces `vehicle.ownership ∈ {owned, leased}`.

## Doc Types

Initial enum:

| Code | Description |
|---|---|
| `insurance` | Vehicle insurance policy |
| `tax` | Annual road tax |
| `registration` | Vehicle registration |
| `inspection` | Roadworthiness inspection certificate |

The list is open for extension — adding `permit_hazmat`, `gps_certificate`, etc. is a single enum addition. No schema migration to the document model itself.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `vehicle_document_id` | int | PK |
| `vehicle_id` | int | FK → [[Vehicle]] |
| `doc_type` | enum | One of the codes above |
| `doc_number` | string | External reference number from the issuing authority |
| `issued_date` | date | When the document was issued |
| `expiry_date` | date | When the document expires |
| `file_url` | string? | Optional scanned document attachment (MinIO) |
| `cost_amount` | decimal | Total paid for this document |
| `cost_frequency` | enum | `one_off` \| `yearly` \| `monthly` — shape of the auto-generated [[Cost Rule]] |
| `warning_days` | int | Buffer for the [[Problem]] scanner. Defaults from doc_type config. |
| `cost_rule_id` | int? | FK to the auto-generated [[Cost Rule]]. Set on insert. |
| `status` | enum | `active` \| `replaced` \| `expired` |
| `replaced_by_document_id` | int? | When renewed, points to the new document |
| `notes` | string | |

## Constraints

- One **active** document per `(vehicle_id, doc_type)` at any time. New active doc → close existing one (becomes `replaced`).
- `expiry_date >= issued_date`.
- `cost_amount >= 0`.
- `vehicle.ownership ∈ {owned, leased}` — sub-contract excluded.

## CostRule Linkage (ADR-042)

On insert, the system creates a [[Cost Rule]] using the doc fields:

```
CostRule(
  entity_type         = vehicle,
  entity_id           = vehicle_document.vehicle_id,
  cost_type           = vehicle_document.doc_type,         -- 'insurance', 'tax', etc.
  cost_classification = fixed_time,
  amount              = vehicle_document.cost_amount,
  frequency           = vehicle_document.cost_frequency,
  proration_strategy  = daily_prorate,
  effective_from      = vehicle_document.issued_date,
  effective_until     = vehicle_document.expiry_date,
  metadata            = { source_type: 'vehicle_document', source_id: vehicle_document_id }
)
```

`vehicle_document.cost_rule_id` back-points to this row. Doc-type costs feed [[ADR-023]]'s `fixed_cost_share` term — they are **not** [[Cost Per Km]] bucket members.

## Lifecycle

```
active  ──renew──→  replaced
   │                    
   ├──cancel──→ expired
   │
   └──edit cost/dates──→ (close current rule + create corrected rule, doc stays active)
```

**Renew (replace)** — operator submits a new document for the same `(vehicle, doc_type)`:
1. Existing active doc → `status = replaced`, `replaced_by_document_id = new.id`
2. Existing CostRule → close: `effective_until = new.issued_date - 1`
3. New doc inserted with new CostRule covering the new period
4. Single transaction

**Cancel** — policy voided mid-period:
1. `status = expired`, `expiry_date = today`
2. CostRule closed: `effective_until = today`
3. No new rule

**Edit (correction)** — operator fixes a typo on `cost_amount` or `expiry_date` of an active doc:
1. Close current CostRule at `today`
2. Create corrected CostRule from `today` forward with the new fields
3. Doc row updated in place
4. The doc retains a single `cost_rule_id` pointing to the latest correction; historical rules are queryable but no longer linked from the document

**Edit (metadata only)** — `doc_number`, `file_url`, `notes`: simple update, no CostRule touch.

## Problem Scanner Interaction (ADR-041)

The [[Problem]] scanner reads active documents (`status = active`):

- `today + warning_days >= expiry_date AND today < expiry_date` → `vehicle_doc_expiry` Problem with severity `warning`
- `today >= expiry_date` → severity `expired`

Resolution: when a newer active document of the same `doc_type` exists with `expiry_date > today + warning_days`, the open Problem auto-resolves with `resolution_reason = 'replaced'`.

## Related

- [[Vehicle]] — the asset under document
- [[Cost Rule]] — auto-created counterpart
- [[Problem]] — surfaced via the daily scanner
- [[Vehicle Maintenance — Overview]]
- [[Cost Ledger — Overview]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-014 — Cost Classification]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
- [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]]
- [[ADR-042 — Vehicle Document Auto-Creates CostRule]]
