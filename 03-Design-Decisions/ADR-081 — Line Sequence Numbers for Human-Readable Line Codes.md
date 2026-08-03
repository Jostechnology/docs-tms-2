# ADR-081 — Line Sequence Numbers for Human-Readable Line Codes

#decision #module/order-mgmt #module/maintenance #module/spare-parts #module/billing #status/active

## Status

Accepted. Applies to all line/item entities whose parent document already carries a human-readable code.

## Context

Every line-level entity in the system is identified only by its surrogate PK (e.g. `order_line_id = 12`). In the UI these surface as `#12` with no parent context. This makes communication impossible — an operator cannot say "check line 3 of order ORD-2025-0042", a customer cannot reference a specific invoice line in a dispute, and a mechanic cannot be told which maintenance item to resolve.

The fix is a stored `sequence` integer (1-based, scoped per parent document) on each line table. The human-readable code is then derived at serialisation time as `{parent_code}-{prefix}{sequence}` and never stored as a separate column — storing it would duplicate data that can always be recomputed.

Two entities (`PickingRequestItem`, `SparePartIssueItem`) are excluded because their parent documents (`PickingRequest`, `SparePartIssue`) have no code column yet. They will be addressed when/if their parents gain codes.

`WorkOrderStop` already has a `sequence` column (established in the init migration) and is therefore not changed — only the display code derivation is added.

## Decision

### 1. Sequence column

Add `sequence = db.Column(db.Integer, nullable=False)` to each target line table. The column is:
- Scoped per parent: values restart at 1 for each parent document.
- Assigned at service layer on insert: `SELECT COALESCE(MAX(sequence), 0) + 1 FROM <table> WHERE <parent_fk> = X` within the same transaction.
- Immutable after creation — lines are never reordered.

### 2. Display code derivation

Derived at Marshmallow schema dump via a `fields.Method` field named `line_code`. Never persisted.

Format: `{parent_code}-{prefix}{sequence}`

| Entity | Parent code field | Prefix | Example |
|---|---|---|---|
| `OrderLine` | `order.order_code` | `L` | `ORD-2025-0042-L1` |
| `OrderProductLine` | `order.order_code` | `P` | `ORD-2025-0042-P1` |
| `WorkOrderStop` | `work_order.work_order_code` | `S` | `WO-2025-0042-S1` |
| `MaintenanceOrderItem` | `ma_order.ma_order_code` | `I` | `MO-2025-0001-I1` |
| `SparePartGoodsReceiptItem` | `goods_receipt.receipt_code` | `I` | `GR-2025-0001-I1` |
| `CustomerInvoiceLine` | `customer_invoice.invoice_code` | `L` | `INV-2025-0042-L1` |
| `SubcontractorBillLine` | `subcontractor_bill.bill_code` | `L` | `SBL-2025-0001-L1` |
| `DriverPayoutLine` | `driver_payout.payout_code` | `L` | `PAY-2025-0001-L1` |

*(A `ProductGoodsReceiptLine` / `PGRC-` row lived here; the entity was deleted by [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)|ADR-115]]. The spare-parts `GR-` row above is unaffected.)*

The parent code must be loaded for the derivation to work. Detail schemas (those using `selectinload` on the parent relationship) already load it; list schemas that do not should either add the field as `allow_none=True` or exclude `line_code` from the list schema.

### 3. Service layer assignment

Each service's create function acquires the next sequence value before inserting:

```python
from sqlalchemy import func

def _next_sequence(parent_fk_col, parent_id):
    result = db.session.query(func.coalesce(func.max(parent_fk_col), 0)).scalar()
    return result + 1
```

Called inside the same transaction as the insert. No separate sequence table or DB sequence object needed — the line append rate is low enough that a `MAX + 1` pattern is safe.

### 4. Backfill

Existing rows get sequences assigned via `ROW_NUMBER() OVER (PARTITION BY <parent_fk> ORDER BY <pk> ASC)`. This is deterministic — oldest row (lowest PK) gets sequence 1. Applied in the migration's `upgrade()` after the `ADD COLUMN` statement.

### 5. Excluded entities

| Entity | Reason |
|---|---|
| `PickingRequestItem` | Parent `PickingRequest` has no code column |
| `SparePartIssueItem` | Parent `SparePartIssue` has no code column |

## Consequences

**Positive**
- Every user-facing line entity has a stable, human-speakable reference that embeds its parent context.
- No composite string stored — zero risk of staleness if parent code ever changes (rare but possible).
- Backfill is deterministic and non-destructive.

**Negative / Costs**
- Nine service create functions each gain a `MAX + 1` query. At the line append rates typical of a TMS this is negligible.
- Detail schemas that want to expose `line_code` must eager-load the parent relationship — most already do, but this must be verified per entity.
- `WorkOrderStop.line_code` derivation requires loading `work_order.work_order_code`, which is not currently loaded in all WOS detail paths — must be added.
