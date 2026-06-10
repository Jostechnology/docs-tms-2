# ADR-035 — Internal vs External Maintenance Flow Split

#decision #module/vehicle-maintenance #module/spare-parts #status/active

## Status

Accepted. Establishes two distinct lifecycles for [[Maintenance Order]] driven by `Garage.is_in_house`. Internal flow runs through the spare parts inventory chain; external flow is invoice-shaped.

## Context

The legacy `MaintenanceOrder.status` is a single string field with no formal lifecycle. In practice the operator used different status values depending on whether the garage was in-house or external — but the schema didn't enforce or even document the split.

External-garage work has no inventory side. The garage uses its own parts and quotes a price. The operator's job is: send the truck, wait, type in the resolved price and notes when it comes back, close.

Internal-garage work is the opposite. The mechanic inspects, requests parts from the storeroom, picks them, fixes the truck, logs labor, then closes. Five distinct hands-on stages, each with a different status. Conflating this with the external flow drops half the operational signal.

Two options:

- **Single unified lifecycle.** Force external work through inspect → parts_requested → fixing → finished states by treating the external garage as a black box that does all stages instantaneously. Awkward and inaccurate — the internal stages don't apply.
- **Two lifecycles, branched on garage type.** External flow has a short status set; internal flow has a longer set including the picking sub-flow.

The second is the honest model. Garage type is known at MO create (the operator picks the garage), and the lifecycle branch follows.

## Decision

**`MaintenanceOrder.status` enum is a union of two lifecycles. Which subset is valid for a given MO is determined by `garage.is_in_house`.**

### External flow

```
draft → awaiting_resolution → resolved → closed
                                ↑
                       (per-item: detail + price entered)
```

| Status | Meaning |
|---|---|
| `draft` | Operator created MO, selecting items and target garage. Not yet sent. |
| `awaiting_resolution` | Truck dispatched to garage. Waiting on the garage to do the work. |
| `resolved` | Truck back; per-item `resolution_detail` and `resolved_price` filled. Pending close. |
| `closed` | Cost posted to ledger. Vehicle status returns to `active`. |

No inventory writes on the operator side — the external garage uses its own parts. Cost is invoice-shaped: operator types in `resolved_price` per item.

### Internal flow

```
draft → inspecting → parts_requested → parts_picked → fixing → finished → closed
            ↑              ↓                  ↓             ↓
       mechanic       PickingRequest    SparePartIssue   labor logged
       assigned       created           created from
                                        approved request
```

| Status | Meaning |
|---|---|
| `draft` | Operator created MO. Mechanic not yet assigned. |
| `inspecting` | Mechanic walking the truck, filling per-item diagnosis. |
| `parts_requested` | At least one [[Picking Request]] in `requested` state attached to this MO. |
| `parts_picked` | All open picking requests are `picked` (storeroom has handed parts over). [[Spare Part Issue]] rows created from each. |
| `fixing` | Mechanic doing the work. [[Labor Log]] entries accumulate. |
| `finished` | Per-item `resolution_detail` filled; per-item cost finalised (parts pulled + labor). |
| `closed` | Cost posted to ledger. Vehicle status returns to `active`. |

### Branch rule

```
is_internal = garage.is_in_house

Valid statuses for this MO:
  is_internal = false → {draft, awaiting_resolution, resolved, closed, cancelled}
  is_internal = true  → {draft, inspecting, parts_requested, parts_picked,
                          fixing, finished, closed, cancelled}
```

`cancelled` is valid in both flows from any non-terminal status.

### What's the same across both flows

- Header + item shape from [[ADR-034]]. Both flows fill `MaintenanceOrderItem.resolution_detail` and `resolved_price`.
- Cost ledger emission at close — one [[Cost Event]] per item. The cost amount comes from `resolved_price` regardless of flow.
- Vehicle status moves `active → in_maintenance` at MO start (`awaiting_resolution` external / `inspecting` internal) and `→ active` at MO close.

### What differs

| Aspect | External | Internal |
|---|---|---|
| Inventory writes | None | Picking + issue chain |
| Labor tracking | None (rolled into garage invoice) | [[Labor Log]] per mechanic per item |
| `resolved_price` source | Operator types from invoice | Computed: Σ issued parts cost + Σ labor |
| Cancellation impact | Cheap; no cleanup | Issued parts must be returned (existing `คืนสินค้า` log action) |

### Mid-flow cancellation

Cancelling an internal MO after parts have been issued triggers a return: the [[Spare Part Issue]] is reversed (creates a return [[Spare Part Detail Log]] entry, decrements `before/after_amount` correctly). Returns are part-by-part; partial cancellation is allowed at the picking stage but not after labor begins (`fixing` onward) — at that point the parts are likely consumed/installed and cancellation closes as `closed` with whatever was done.

## Consequences

- **Good:** Each flow's status set documents its real workflow. The operator UI can render a stepper that matches reality.
- **Good:** External flow stays light — no fake intermediate states.
- **Good:** Internal flow's parts/labor stages are visible and queryable (e.g., "MOs stuck in `parts_requested` more than 3 days").
- **Good:** Cancellation rules differ honestly between flows.
- **Tradeoff:** Status is a union; clients must know the branch when filtering. Mitigated by exposing `is_internal_garage` on the MO API.
- **Tradeoff:** A garage that flips from external to in-house mid-operation (rare, e.g., setting up a new in-house bay) needs new MOs going forward — existing MOs keep their original lifecycle. Acceptable.

## Related

- [[Maintenance Order]]
- [[Garage]]
- [[Picking Request]]
- [[Spare Part Issue]]
- [[Labor Log]]
- [[Vehicle Maintenance — Overview]]
- [[Spare Parts — Overview]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]]
- [[Integration — Maintenance × Spare Parts]]
- [[Integration — Vehicle Maintenance × Cost Ledger]]
