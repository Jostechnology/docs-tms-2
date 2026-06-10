# Subcontractor Bill

#concept #module/billing #status/active

> An AP document — what we owe a [[Subcontractor]] for sub-driven [[Work Order]]s in a period. May mirror the sub's own invoice (captured via `counterparty_reference`) or be operator-generated. Locked by [[ADR-050]], [[ADR-051]], [[ADR-052]].

## Definition

A Subcontractor Bill represents one payable obligation to one sub for a specific period. It snapshots the cost (per [[Subcontractor Rate]]) of each included WO and freezes that amount at issue. Settled by outbound [[Payment]]; corrected via [[Credit Note]].

Only WOs whose active tractor has `Vehicle.ownership = sub_contracted` feed AP. In-house WOs feed [[Driver Payout]] and the operational cost ledger, not AP.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `subcontractor_bill_id` | int | PK |
| `bill_code` | string | Our doc number (e.g. AP-2026-0001) |
| `subcontractor_id` | int | FK to [[Subcontractor]] |
| `period_from` / `period_to` | date | Trip window covered |
| `subtotal` / `vat_rate` / `vat_amount` / `total_amount` | decimal | Locked at issue |
| `issued_at` / `due_date` / `cancelled_at` | datetime? | |
| `counterparty_reference` | string? | The sub's own invoice number, if they issued one to us |
| `counterparty_doc_url` | string? | Optional link to their invoice PDF |
| `notes` | text | |
| audit fields | | |

```
SubcontractorBillLine
  ├─ line_id, subcontractor_bill_id
  ├─ work_order_id       FK to [[Work Order]] — nullable for adjustment lines
  ├─ work_order_code     string (denormalised, frozen)
  ├─ description         string
  └─ amount              decimal — snapshot of WorkOrder.cost (or adjustment value)
```

Adjustment lines (`work_order_id = NULL`) cover non-trip charges like fuel surcharges or damage deductions agreed with the sub.

## Status

Computed-on-read, same as [[Customer Invoice]] (see [[ADR-050]]).

## Lifecycle

See [[AP — Subcontractor Payable]] for full flow.

## Related

- [[AP — Subcontractor Payable]]
- [[Subcontractor]] · [[Subcontractor Rate]] · [[Work Order]] · [[Payment]] · [[Credit Note]]
- [[ADR-050]] · [[ADR-051]] · [[ADR-052]]
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]]
