# ADR-070 — Operation Cost Two-Table Model (Monthly + Amortized)

#decision #module/cost-ledger #status/superseded

## Status

**Superseded** (2026-05-18, same session it was written). After drafting this ADR, the conversation reconsidered: rather than match the FE-vs-design gap by adding dedicated tables, we kept the [[Monthly Operational Cost]] design routing overhead through `CostRule` + `CostEvent` on `entity_type ∈ {user, facility}` — and decided the FE will build a structured "Operation Cost" view over those primitives instead. Reasons:

1. **Per-WO cost protection is automatic** — per-WO calculator already excludes `entity_type ∈ {user, facility}` per [[ADR-013]]; no extra gate needed.
2. **Amortization is built-in** — `effective_from`/`effective_until` + `frequency=monthly` handle amortized purchases without a separate table.
3. **Architectural consistency** — all cost flows through `CostRule` + `CostEvent`. Reports, dashboards, integrations read one primitive.
4. **Office salaries fit naturally** — `entity_type=user`. This ADR left them as an open question.

The ADR is kept for design-history context — it documents the considered alternative and why it was rejected. See [[Monthly Operational Cost]] for the active design.

---

## Original context (pre-supersede)

## Context

Two problems compounded:

**Problem 1 — `m_operation_cost_monthly` had both `_cost` and `_period` on the same row.** The columns `depreciation_building_cost` + `depreciation_building_period` (and `depreciation_util_*` likewise) sat alongside `office_rent_cost`, `water_cost`, etc. The cost+period pair only makes sense for one-time amortizable purchases (buy a building for 1.2M, spread over 12 months). But the row also expected per-month entries for rent and utilities. The FE flow assumed the latter — one row per month — which left the period field either dead metadata or, worse, expecting the user to re-enter the depreciation values every month.

> "They need to type in price and period every month? That seems weird." — surfaced during the May 2026 reports design conversation. This ADR fixes the wart.

**Problem 2 — obsidian's `Monthly Operational Cost` described a different model.** It said overhead is computed from `CostRule` (fixed_time, entity_type=user/facility) + `CostEvent` (one_off, same). The model is sound in theory — entity-typed cost primitives compose neatly with the broader Cost Ledger — but the FE never adopted it. The shipped FE writes only to `m_operation_cost_monthly`. The doc-vs-reality gap produced this ADR.

## Decision

**Overhead is captured in two tables. Per-month line items live in `m_operation_cost_monthly`; one-time amortizable purchases live in `m_operation_cost_amortized`. The `monthly_operational_cost` for a given month is the sum of (line items in that month's row) + (per-month contribution of amortized rows whose window covers that month).**

### Schema

`m_operation_cost_monthly` — depreciation columns removed:

```
operation_cost_monthly_id    PK
operation_cost_date          Date — anchors the month
office_rent_cost             Numeric — per-month
office_supplies_cost         Numeric
water_cost                   Numeric
electricity_cost             Numeric
utility_cost                 Numeric
+ AuditMixin
```

`m_operation_cost_amortized` — new:

```
operation_cost_amortized_id  PK
purchase_date                Date — when the asset was acquired
category                     String — 'building', 'utility_equipment', 'vehicle', 'other'
description                  String — what was bought
total_cost                   Numeric — full purchase amount
amortization_months          Integer — number of months to spread over
notes                        Text
+ AuditMixin
```

### Compute

For report month M (with start `M_start` and end `M_end`):

```
monthly_operational_cost(M) =
    Σ per-month fields of m_operation_cost_monthly rows where
        operation_cost_date BETWEEN M_start AND M_end
  + Σ (total_cost / amortization_months) of m_operation_cost_amortized rows where
        purchase_date <= M_end
        AND (purchase_date + amortization_months months) > M_start
```

The amortization window is inclusive of the start month, exclusive of one past the last — buy on 2026-01-15 with `amortization_months=12` contributes from January 2026 through December 2026, then stops.

### Data Migration

Existing rows in `m_operation_cost_monthly` with non-zero `depreciation_building_cost` or `depreciation_util_cost` are migrated forward in the same alembic upgrade:

```sql
INSERT INTO m_operation_cost_amortized (purchase_date, category, description,
        total_cost, amortization_months, created_date, updated_date,
        created_by, updated_by)
SELECT operation_cost_date, 'building',
       CONCAT('Migrated from m_operation_cost_monthly #', operation_cost_monthly_id, ' (building)'),
       depreciation_building_cost, depreciation_building_period,
       created_date, updated_date, created_by, updated_by
FROM   m_operation_cost_monthly
WHERE  depreciation_building_cost > 0 AND depreciation_building_period > 0;
```

Symmetric for `depreciation_util_*` with `category='utility_equipment'`. Then the four depreciation columns are dropped from `m_operation_cost_monthly`.

### Office Salaries

Office staff salaries are not captured by either of these two tables today. Whether to add a salary line item to `m_operation_cost_monthly` or to keep using `CostRule` (entity_type=user) is open. Flagged in [[Unplanned Topics and Remaining Decisions]]; out of scope here. The `monthly_operational_cost` report can be extended in a future PR to sum a third source if needed.

## Consequences

- **Good:** Buy-once-amortize semantics match reality. The FE no longer needs the "re-enter depreciation every month" pattern.
- **Good:** Amortized purchases become a first-class entity — searchable, editable, scoped to their own list.
- **Good:** Per-month entry simplifies to five line-item fields.
- **Good:** Doc and reality realign — `Monthly Operational Cost` now describes what the FE actually does.
- **Tradeoff:** One new table; one new FE flow ("Add Amortized Purchase").
- **Tradeoff:** Diverges from the original obsidian intent of routing overhead through `CostRule` + `CostEvent` on `entity_type=user/facility`. That design is dropped. [[ADR-013]]'s principle (office staff don't flow to per-WO cost) is preserved; only the storage mechanism changes.
- **Tradeoff:** Data migration must run on environments with populated depreciation rows. Migration is safe (only migrates non-zero rows) but irreversible — the source columns are dropped after the copy.

## Related

- [[Monthly Operational Cost]] — updated to describe this model
- [[Report — Monthly Operational Cost]] — runnable report definition
- [[ADR-069 — Reports Module]] — the report this enables
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — principle preserved; mechanism changes
- [[ADR-005 — Finance vs Operations Cost Views]] — disjoint-views discipline
- [[Unplanned Topics and Remaining Decisions]] — office salaries placement TODO
