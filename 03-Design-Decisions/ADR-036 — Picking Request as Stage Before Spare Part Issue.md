# ADR-036 — Picking Request as Stage Before Spare Part Issue

#decision #module/spare-parts #module/vehicle-maintenance #status/active

## Status

Accepted. Splits the legacy "issue parts to a maintenance order" step into two stages: `PickingRequest` (mechanic asks the storeroom) and `SparePartIssue` (storeroom hands parts over and inventory decrements). Existing [[Spare Part Issue]] structure is preserved; a new [[Picking Request]] entity sits in front of it.

## Context

The legacy schema collapses a request and an issue into one step. The mechanic creates a `SparePartIssue` directly, with `SparePartIssueItem` rows for the parts wanted. Inventory decrements the moment the issue is created.

Two real-world stages disappear in this model:

1. **The mechanic's request is not yet inventory truth.** A mechanic on inspection writes "I think I need brake pads, an air filter, and two oil seals." The storeroom may not have all of them, may have them in a different lot, may pick fewer than requested, may flag one as on-order. Decrementing inventory at the moment of the mechanic's ask is wrong — it pretends the storeroom has agreed.
2. **The storeroom decides which lot/serial to issue.** The mechanic asks at the catalog level ("brake pad"); the storeroom picks at the [[Spare Part Detail]] level (which lot, which serial). Mixing the two means the mechanic must know inventory state to fill out a request, which is backwards.

Two options:

- **One step: keep `SparePartIssue` as the entry point, let the mechanic specify spare_part_detail directly.** Forces mechanic to read inventory. Discourages requests for parts the storeroom may have in a different form than the mechanic expects.
- **Two steps: `PickingRequest` (catalog level, by mechanic) → `SparePartIssue` (detail level, by storeroom).** Each side speaks at the right granularity. Inventory decrements only when the storeroom commits.

The two-step model also enables: (a) approval by a storeroom user before parts move, (b) partial picks (storeroom picked 1 of 2 requested), (c) audit trail of "mechanic asked for X, storeroom picked Y."

## Decision

**A `PickingRequest` entity sits between [[Maintenance Order]] and [[Spare Part Issue]]. The mechanic creates a request at the catalog level. The storeroom approves and picks; that triggers a `SparePartIssue` which performs the inventory decrement.**

### Picking Request

| Field | Notes |
|---|---|
| `picking_request_id` | PK |
| `ma_order_id` | FK to [[Maintenance Order]] (internal flow only) |
| `requested_by_user_id` | Mechanic who created the request |
| `requested_at` | Timestamp |
| `approved_by_user_id`, `approved_at` | Storeroom user who approved + when |
| `picked_at` | When storeroom finished picking |
| `status` | enum: `requested` \| `approved` \| `picked` \| `cancelled` |
| `notes` | Free text |

```
PickingRequestItem
  ├─ picking_request_item_id, picking_request_id
  ├─ spare_part_id              (catalog level — mechanic asked for this)
  ├─ requested_amount
  ├─ picked_amount              (filled at pick time; may be < requested)
  └─ spare_part_detail_id       (which lot/serial actually picked; filled at pick time)
```

### Lifecycle

```
requested  →  approved  →  picked  ─→ creates SparePartIssue + SparePartIssueItem rows
              ↑                         (inventory decrements here)
              storeroom approves
              and assigns picker

cancelled — terminal from any non-picked status
```

`approved` is the trigger for the storeroom to act. `picked` is the trigger for inventory to move. The two states are kept distinct so a partially-picked request can sit between them while the storeroom finishes.

### Decrement boundary

Inventory writes (decrement, log) happen only at the `approved → picked` transition, when the `SparePartIssue` is created. Between `requested` and `approved` the inventory is unchanged — the mechanic's ask reserves nothing.

If reservation semantics are needed later (pessimistic stock locking) it slots in here as a soft-reserve at `approved` without changing the boundary.

### Catalog vs detail

| Layer | Speaker | Granularity |
|---|---|---|
| `PickingRequestItem.spare_part_id` | Mechanic | Catalog: "brake pad model X" |
| `PickingRequestItem.spare_part_detail_id` (filled at pick) | Storeroom | Specific: "brake pad model X, lot 2024-09, serial #..." |
| `SparePartIssueItem.spare_part_detail_id` | (copied from above) | Specific |

The mechanic does not see `SparePartDetail` rows when creating a request. The storeroom resolves catalog → detail at pick time.

### What stays the same

- [[Spare Part Issue]] table and its `ma_order_id` link are unchanged.
- `SparePartDetailLog` continues to record the inventory delta with `ref_type = issue`. A new `ref_type = picking_request_pick` is **not** added — the issue is the canonical inventory event.
- Cancellation of a picked issue still goes through the existing return flow (`คืนสินค้า` log entry).

### MO state machine integration

Per [[ADR-035 — Internal vs External Maintenance Flow Split]]:

| MO status | Picking request state |
|---|---|
| `inspecting` | Mechanic may create one or more `requested` picking requests |
| `parts_requested` | At least one picking request is `requested` or `approved`; none yet `picked` |
| `parts_picked` | All open picking requests are `picked` or `cancelled` |
| `fixing` and onward | New picking requests not allowed (in v1) |

A second wave of parts mid-fix is **not** supported in v1 — the mechanic completes inspection, requests everything, then fixes. Re-opening a request mid-fix is a v2 feature.

## Consequences

- **Good:** Inventory truth is decoupled from mechanic ask. Decrement only at storeroom commit.
- **Good:** Approval gate enables policy ("requests over X baht need supervisor sign-off") later without schema change.
- **Good:** Catalog-vs-detail split lets each role speak at the right level.
- **Good:** Partial picks have a place to be recorded.
- **Tradeoff:** One extra entity to maintain. Worth the operational signal.
- **Tradeoff:** "All parts at once" rule (no mid-fix re-request) is operator discipline. Audit reports can flag MOs with many picking requests as candidates for v2 work.

## Related

- [[Picking Request]]
- [[Spare Part Issue]]
- [[Spare Part]] · [[Spare Part Detail]]
- [[Maintenance Order]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[Integration — Maintenance × Spare Parts]]
