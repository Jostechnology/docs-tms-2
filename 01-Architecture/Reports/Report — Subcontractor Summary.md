# Report — Subcontractor Summary

#module/reports #status/active

> Per-subcontractor roll-up for a window: how many WOs they ran for us, our operational cost, what we've billed, and what we still owe them (AP) split by aging bucket. The AP-side mirror of [[Report — Revenue by Customer]].

## Purpose

Finance and ops want to answer:

- "Who are our biggest subs by spend right now?"
- "How much do we owe each sub, and how much of that is overdue?"
- "Are we paying any sub very late — risk of them stopping work?"

The data spans two systems: per-WO operational cost (what trips with sub-owned vehicles consumed) and AP billing documents (what we formally agreed to pay and what's been settled). This report ties them together.

## Definition Metadata

| Field | Value |
|---|---|
| `code` | `subcontractor_summary` |
| `name` | "Subcontractor Summary" |
| `permission_scope` | `REPORT.subcontractor_summary.run` |
| `execution_mode` | `sync` |
| `supported_formats` | `['json', 'xlsx']` |
| `definition_version` | `1` |

## Params

| Param | Type | Required | Default | Description |
|---|---|---|---|---|
| `from` | date | yes | — | WO window lower bound (`driving_started_at`) |
| `to` | date | yes | — | WO window upper bound |
| `subcontractor_id` | int | no | — | If set, returns one sub's row + drilldown payload (`work_orders`, `bills` arrays) |
| `sort_by` | enum | no | `operational_cost` | `operational_cost` / `wo_count` / `ap_total` / `subcontractor_name` |
| `sort_desc` | bool | no | `true` | Descending sort by default |

## Compute

**Operational cost (windowed):** Σ `WorkOrder.cost` for WOs where the assigned tractor's `Vehicle.ownership = SUB_CONTRACTED` and the WO is in window. Joins through `WorkOrderVehicle` (role=TRACTOR, not removed) → `Vehicle` → `Subcontractor`. Matches what `wo_p_and_l` would attribute to sub trips.

**Bills issued (windowed):** count + sum of `SubcontractorBill` rows whose `period_from..period_to` intersects the report window AND `issued_at IS NOT NULL` AND `cancelled_at IS NULL`. The window is on the bill's *period*, not its `issued_at` — answers "what billing covers work done in this window."

**AP aging (point-in-time, not windowed):**

```
net_ap_per_bill = bill.total_amount
                − Σ CreditNote (document_type=SUBCONTRACTOR_BILL,
                                 original_document_id = bill.subcontractor_bill_id)
                − Σ Payment (direction=OUTBOUND,
                             document_type=SUBCONTRACTOR_BILL,
                             document_id = bill.subcontractor_bill_id)

bucket(net_ap_per_bill) by (today − bill.due_date):
    ≤ 0 → ap_current
   1-30 → ap_30
  31-60 → ap_60
  61-90 → ap_90
   >90 → ap_90_plus
```

Per [[ADR-051]] aging is "as of now," not the report window. A report on April activity will still surface a bill from January that's gone 90+ days overdue — useful, since that's the bill most likely to need chasing.

**Last payment date:** `MAX(Payment.paid_at)` for OUTBOUND payments against any of the sub's bills. Drives `days_since_last_payment`.

## Edge Cases

**Sub with no WOs in window but open AP from prior periods.** Included because of `outerjoin` between operations and bills. `wo_count = 0`, `operational_cost = 0`, AP buckets populated.

**Sub vehicle without `subcontractor_id` set.** Excluded — operational cost requires `Vehicle.subcontractor_id IS NOT NULL`. Surface this as a data-quality issue separately if needed.

**Bill with no `due_date`.** Net AP rolls into `ap_current` — design assumption: undated bills are "not yet overdue" until a due date is recorded.

**Sub-vehicle WO with `subcontract_actual_plate` set but no Vehicle row.** Out of scope here — this report needs a `Vehicle.subcontractor_id` chain. Such WOs show in the per-WO reports via the plate fallback but won't aggregate into a sub here.

## Output Schema

| Column | Source |
|---|---|
| `subcontractor_id` | `Subcontractor.subcontractor_id` |
| `subcontractor_name` | `Subcontractor.name` |
| `wo_count` | count of distinct WOs in window |
| `distance_km` | Σ `wo.total_distance_actual_km` |
| `operational_cost` | Σ `wo.cost` (windowed) |
| `cost_per_km` | computed |
| `bills_count` | count of bills with period overlapping window |
| `bills_total` | Σ `bill.total_amount` (same filter) |
| `last_payment_date` | MAX OUTBOUND `Payment.paid_at` for this sub's bills (not windowed) |
| `days_since_last_payment` | computed |
| `ap_current`, `ap_30`, `ap_60`, `ap_90`, `ap_90_plus` | bucketed open AP |
| `ap_total` | sum of buckets |

**Drilldown** — when `subcontractor_id` is set, the response also carries:
- `work_orders` — per-WO list for that sub in window (wo_code, driving_started_at, plate, distance, cost)
- `bills` — every issued bill for the sub (not windowed)

The FE detail page renders these as two side-by-side tables.

## Render

**XLSX layout:**
- Sheet 1 — "สรุปผู้รับเหมา" — one row per sub
- Sheet 2 — "สรุป" — run metadata + grand totals
- Extra sheet "WO ในช่วง" — drilldown WO list (only when `subcontractor_id` set)
- Extra sheet "ใบวางบิล" — drilldown bills list (only when `subcontractor_id` set)

## Related

- [[ADR-069 — Reports Module]]
- [[Report — Revenue by Customer]] — the AR-side mirror
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] — AP document semantics
- [[ADR-029 — Subcontractor Vehicle Assignment]] — sub vehicle ownership model
- [[Report — WO P&L]] — per-WO view that includes sub trips with `Sub` badge
