# Picking Request

#concept #module/spare-parts #module/vehicle-maintenance #status/active

> The mechanic's catalog-level ask for parts to fulfil a [[Maintenance Order]]. Sits between the MO and [[Spare Part Issue]] so inventory decrements only when the storeroom commits.

## Definition

A Picking Request is the mechanic's request for parts. It speaks at the [[Spare Part]] catalog level ("brake pad, model X, two units"). The storeroom approves and picks specific [[Spare Part Detail]] rows (lots / serials), which generates a [[Spare Part Issue]] that performs the inventory decrement. Locked by [[ADR-036 — Picking Request as Stage Before Spare Part Issue]].

Internal-flow MOs only. External-flow MOs have no picking — the external garage uses its own parts.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `picking_request_id` | string | PK |
| `ma_order_id` | string | FK to [[Maintenance Order]] (must be internal-flow) |
| `requested_by_user_id` | string | FK to User (mechanic) |
| `requested_at` | datetime | |
| `approved_by_user_id` | string? | FK to User (storeroom) |
| `approved_at` | datetime? | |
| `picked_at` | datetime? | When the storeroom finished picking |
| `status` | enum | `requested` \| `approved` \| `picked` \| `cancelled` |
| `notes` | string | Free text |
| `group_id` | int | Tenant scope |

```
PickingRequestItem
  ├─ picking_request_item_id, picking_request_id
  ├─ spare_part_id              FK to [[Spare Part]] (catalog level)
  ├─ requested_amount           int
  ├─ picked_amount              int? (filled at pick; may be < requested)
  └─ spare_part_detail_id       FK to [[Spare Part Detail]] (filled at pick — which lot/serial picked)
```

## Lifecycle

```
requested  →  approved  →  picked  ─→ creates SparePartIssue + items
                                       (inventory decrement happens HERE)
              ↘
            cancelled (terminal from any non-picked status)
```

| Status | Trigger |
|---|---|
| `requested` | Mechanic submitted. No inventory effect. |
| `approved` | Storeroom acknowledged the request and assigned a picker. Still no inventory effect. |
| `picked` | Storeroom finished picking and resolved each item to a [[Spare Part Detail]]. Generates [[Spare Part Issue]] with matching `SparePartIssueItem` rows; inventory decrements. |
| `cancelled` | Aborted — no inventory effect. |

## Decrement Boundary

Inventory writes happen only at the `approved → picked` transition, in the generated [[Spare Part Issue]]. Between `requested` and `approved` the inventory is unchanged — the mechanic's ask reserves nothing.

If reservation semantics are added later (soft-lock at `approved`), the boundary stays at `picked` for the actual decrement.

## Catalog vs Detail

| Layer | Speaker | What they see |
|---|---|---|
| `requested_amount`, `spare_part_id` | Mechanic | "Brake pad model X, 2 units." |
| `picked_amount`, `spare_part_detail_id` | Storeroom | "From lot 2024-09, serial #..." |

The mechanic does not browse `SparePartDetail` rows when creating a request. The storeroom resolves catalog → detail at pick time.

## Partial Picks

If `picked_amount < requested_amount`, the request still moves to `picked`. The mechanic learns at hand-off that fewer were available. The MO can either proceed with what was picked or have the mechanic create a follow-up request — but only **before** `fixing` begins ([[ADR-036]] v1 rule).

## Cancellation

Cancellation in `requested` or `approved` has no side effects. Cancellation after `picked` is not a request-level operation — it goes through the [[Spare Part Issue]] return flow (the existing `คืนสินค้า` log action).

## MO Status Coupling

Per [[ADR-035]]:

| MO status | Picking request relationship |
|---|---|
| `inspecting` | Mechanic may create one or more `requested` requests |
| `parts_requested` | At least one open request (`requested` or `approved`) |
| `parts_picked` | All open requests are `picked` or `cancelled` |
| `fixing` and onward | New requests not allowed (v1) |

## Related

- [[Maintenance Order]]
- [[Spare Part]] · [[Spare Part Detail]] · [[Spare Part Issue]]
- [[Spare Parts — Overview]]
- [[Vehicle Maintenance — Overview]]
- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[Integration — Maintenance × Spare Parts]]
