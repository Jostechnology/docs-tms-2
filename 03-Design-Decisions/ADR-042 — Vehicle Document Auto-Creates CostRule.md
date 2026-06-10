# ADR-042 — Vehicle Document Auto-Creates CostRule

#decision #module/vehicle-maintenance #module/cost-ledger #status/active

## Status

Accepted

## Context

A [[Vehicle Document]] (insurance, tax, registration, inspection certificate) carries two facts the system needs:

1. An **expiry date** for compliance scanning ([[ADR-041]]).
2. A **cost** that applies during the document's validity period (insurance premium, annual tax payment, registration fee).

The cost is not a one-off event — it is a recurring obligation that allocates across the period the document covers. Insurance bought for ฿24,000 on 2026-01-01 covering 12 months allocates ฿65.75/day across that year. This is exactly the shape of a `fixed_time` [[Cost Rule]] per [[ADR-014 — Cost Classification]].

Three placement options were considered:

1. **Cost lives only on `VehicleDocument`** — separate table, separate compute. Duplicates the daily-prorate logic that [[Cost Rule]] already implements; per-WO fixed-cost-share computation in [[ADR-023]] would have to consult two tables.
2. **Operator manually creates CostRule alongside VehicleDocument** — two writes, easy to forget one. Out-of-sync state where doc is renewed but rule isn't closed.
3. **`VehicleDocument` write auto-creates the corresponding CostRule** — single write surface, system enforces the link. Renewal closes the old rule and creates a new one (matches [[ADR-001 — Close and Replace, Never Mutate]]).

## Decision

**Inserting or replacing a [[Vehicle Document]] auto-creates the corresponding [[Cost Rule]] for the vehicle. The two are linked by `cost_rule_id` on the document. Replacement closes the old rule and creates a new one, mirroring the close-and-replace pattern of [[ADR-001]].**

### Schema linkage

```
VehicleDocument
  vehicle_document_id         PK
  vehicle_id                  FK to Vehicle
  doc_type                    enum (insurance | tax | registration | inspection | ...)
  doc_number                  string
  issued_date                 date
  expiry_date                 date
  file_url                    string?
  cost_amount                 decimal — total paid for this document
  cost_frequency              enum (one_off | yearly | monthly) — how cost_amount is shaped
  warning_days                int — Problem scanner buffer (defaults from doc_type config)
  cost_rule_id                int? — FK to the auto-created CostRule
  status                      enum (active | replaced | expired)
  replaced_by_document_id     int?
```

The `cost_rule_id` field is the back-pointer to the CostRule the system created for this document.

### CostRule shape per doc

```
CostRule(
  entity_type         = vehicle,
  entity_id           = vehicle_document.vehicle_id,
  cost_type           = vehicle_document.doc_type,         -- 'insurance', 'tax', etc.
  cost_classification = fixed_time,
  amount              = vehicle_document.cost_amount,
  frequency           = vehicle_document.cost_frequency,   -- yearly | monthly
  proration_strategy  = daily_prorate,
  effective_from      = vehicle_document.issued_date,
  effective_until     = vehicle_document.expiry_date,
  metadata            = { source_type: 'vehicle_document', source_id: vehicle_document_id }
)
```

`cost_type` is the doc_type code itself — `'insurance'`, `'tax'`, `'registration'`, `'inspection'`. This routes the cost into [[Cost Per Km]] computation correctly per [[ADR-016]] (these doc-type costs are NOT bucket members — they are pure fixed_time, contributing only to [[ADR-023]]'s `fixed_cost_share`).

### Lifecycle

**Create**:
1. Operator submits new VehicleDocument
2. System validates (no overlapping active doc of same `(vehicle, doc_type)`)
3. Insert VehicleDocument with `status = active`
4. Create CostRule per shape above
5. Set `vehicle_document.cost_rule_id = new_rule.id`
6. Commit

**Renew (replace)**:
1. Operator submits replacement VehicleDocument (new `doc_number`, new `expiry_date`, etc.)
2. Find existing active doc for same `(vehicle, doc_type)`
3. Close old: `old.status = replaced`, `old.replaced_by_document_id = new.id`. Close the old CostRule by setting `effective_until = new.issued_date - 1`.
4. Insert new VehicleDocument as above (auto-creates new CostRule).
5. Commit.

The two CostRules tile cleanly — old runs `[old.issued, new.issued - 1]`, new runs `[new.issued, new.expiry]`. Per-WO fixed_cost_share lookups use whichever rule is active on the WO date, no special case.

**Edit** (correction, not renewal):
- Cost amount or dates corrected on an active doc → close current rule (`effective_until = today`) and create a corrected rule from `today` forward. Auto-handled by the same close-and-replace primitive.
- Doc number / file_url change → no CostRule touch, just update the document row.

**Delete (cancellation, e.g. policy voided)**:
- `status = expired`, `expiry_date = today`, close CostRule with `effective_until = today`. No new rule.

### Why doc_type as cost_type

Doc-type costs are first-class fixed-time obligations, distinct from depreciation or lease. Putting them under their natural cost_type names (`insurance`, `tax`, ...) makes the [[Cost Per Km]] queries readable and lets the eventual fleet-cost reports break out doc costs cleanly (e.g. "insurance share of fleet ฿/km").

Sub-contracted vehicles per [[ADR-029]] do not have insurance/tax/registration on our books — partner owns them. VehicleDocument is therefore valid only on `ownership ∈ {owned, leased}`. Service layer enforces.

### Out of scope (v1)

- Mid-period proration changes (e.g. insurance refund partway through the year). Surface as a manual `one_off` [[Cost Event]] on the vehicle.
- Multi-currency. Single currency (THB) for now.
- Renewal reminders distinct from the [[Problem]] scanner — the same scanner produces reminders.

## Consequences

- **Good:** One write produces both the compliance record and the cost record. No drift between expiry tracking and cost accounting.
- **Good:** Existing `fixed_cost_share` formula in [[ADR-023]] picks up doc costs without modification. The Cost Ledger does not need to know about Vehicle Documents.
- **Good:** Renewal flow is one operation from the operator's perspective; the close-and-replace happens behind the scenes per [[ADR-001]].
- **Good:** Doc-type `cost_type` keys (`'insurance'`, `'tax'`, ...) make cost queries discoverable and reportable.
- **Tradeoff:** A VehicleDocument cannot be "soft-deleted independently of its cost." Delete the doc → close the rule. Acceptable: in practice cancellation = end of cost period.
- **Tradeoff:** Editing a doc's `cost_amount` mid-period creates two CostRule rows for the same period (one closed today, one from today). Predictable and audit-clean but means historical CostRule queries return more rows than naive expectation.

## Related

- [[Vehicle Document]]
- [[Cost Rule]]
- [[Vehicle]]
- [[ADR-001 — Close and Replace, Never Mutate]]
- [[ADR-014 — Cost Classification]]
- [[ADR-016 — Cost Per Km Buckets]] — bucket-vs-fixed distinction
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — fixed_cost_share consumer
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — sub-contract carve-out
- [[ADR-041 — Generic Problem Entity for Compliance and PM Tracking]] — expiry detection consumer
