# Integration — Maintenance × Spare Parts

#integration #module/vehicle-maintenance #module/spare-parts #status/active

> How an internal-flow [[Maintenance Order]] consumes parts: mechanic ask → storeroom commit → inventory decrement → cost rollup to the consuming [[Maintenance Order Item]].

## Data Flow

[[Vehicle Maintenance — Overview]] is a **consumer** of inventory. [[Spare Parts — Overview]] is the **producer**. The handoff is two-stage by design ([[ADR-036]]) — mechanic asks at the catalog, storeroom commits at the detail.

External-flow MOs do not participate in this integration — the external garage uses its own parts.

## Stage 1 — Mechanic asks (catalog level)

During MO `inspecting`, the mechanic creates one or more [[Picking Request]] rows:

```
PickingRequest (status=requested)
  ├─ ma_order_id            → Maintenance Order
  └─ PickingRequestItem[]
       ├─ spare_part_id     → Spare Part (catalog level)
       └─ requested_amount
```

No inventory effect. No reservations.

When at least one request exists in `requested` or `approved`, the MO moves to `parts_requested`.

## Stage 2 — Storeroom commits (detail level)

Storeroom user transitions `requested → approved`, then resolves each `PickingRequestItem` to specific [[Spare Part Detail]] rows (which lot / which serial). On `approved → picked`:

1. A [[Spare Part Issue]] is created with one `SparePartIssueItem` per non-cancelled `PickingRequestItem`.
2. Each `SparePartIssueItem` carries the resolved `spare_part_detail_id` and the `ma_order_item_id` it satisfies.
3. For each issue item:
   - [[Spare Part Detail]].`amount` decrements by `issue_item.amount`.
   - A [[Spare Part Detail Log]] row is written: `action = เบิกสินค้า`, `ref_type = issue`, `ref_code = issue.issue_code`.
4. For tire details (`Spare Part.is_tire = true`) where the consuming `MaintenanceOrderItem.fix_type = tire AND action = replace`:
   - A [[Tire]] row is created.
   - A [[Tire Position]] is opened.
   - The previous tire's [[Tire Position]] is closed with `dismount_reason = replace`.

Once all open requests for the MO are `picked` (or `cancelled`), the MO moves to `parts_picked`.

## Stage 3 — Cost rollup at MO close

Per [[Maintenance Order Item]]:

```
parts_cost(item) = Σ SparePartIssueItem.amount × price_per_unit
                   WHERE issue_item.ma_order_item_id = item.id

labor_cost(item) = Σ LaborLog.amount  WHERE labor_log.ma_order_item_id = item.id

item.resolved_price = parts_cost(item) + labor_cost(item)
```

`SparePartIssueItem.price_per_unit` is the snapshot from [[Spare Part Detail]] at issue time, not the current catalog price. Catalog price changes after issue do not retroactively change MO cost.

The cost ledger then emits one [[Cost Event]] per item — see [[Integration — Vehicle Maintenance × Cost Ledger]].

## Cancellation Path

If the MO is cancelled before `fixing`:

1. Each `SparePartIssue` is reversed: a return is recorded.
2. Per `SparePartIssueItem`, [[Spare Part Detail]].`amount` is incremented back.
3. A [[Spare Part Detail Log]] row is written: `action = คืนสินค้า`, `ref_type = issue`, `ref_code = issue.issue_code`.
4. For tire issues that already created a Tire row: the operator decides — most commonly the Tire is scrapped (rejected at install) or the create is rolled back (mistake during issue). Operator UX prompts this decision; the system does not auto-decide.

If the MO is cancelled during `fixing` or later, parts are presumed consumed and no return is performed; the MO closes with whatever cost has accrued.

## What Each Module Must Provide

### Maintenance must provide

- `MaintenanceOrder.id` and `MaintenanceOrderItem.id` references on every `PickingRequest` and `PickingRequestItem`.
- A locked-down rule: mechanic-permission Users only, at the right MO statuses (`inspecting`, `parts_requested`).
- `MaintenanceOrderItem.fix_type` and `action` so the issue handler can fork tire creation when applicable.

### Spare Parts must provide

- Atomic decrement at issue create — must not allow `amount < 0`.
- Append-only [[Spare Part Detail Log]] write per delta.
- Reversal capability that re-credits stock and writes a return log entry.
- For tire details: detection that the part is a tire (via `Spare Part.is_tire`) and the hook to fire Tire row creation in the maintenance module.

## Related

- [[Maintenance Order]] · [[Maintenance Order Item]]
- [[Picking Request]]
- [[Spare Part]] · [[Spare Part Detail]] · [[Spare Part Issue]] · [[Spare Part Detail Log]]
- [[Tire]] · [[Tire Position]]
- [[Vehicle Maintenance — Overview]]
- [[Spare Parts — Overview]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
