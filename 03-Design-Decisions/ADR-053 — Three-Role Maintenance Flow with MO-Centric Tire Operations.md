# ADR-053 — Three-Role Maintenance Flow with MO-Centric Tire Operations

#decision #module/vehicle-maintenance #module/spare-parts #status/active

## Status

Accepted. Maintenance work is split across three operational roles (Operator, Mechanic, Storeroom) with clearly bounded decision authority. All tire operational state changes happen at [[Maintenance Order]] close. Direct tire mutation endpoints are demoted to internal/system-corrections and are not part of the normal flow.

This ADR supersedes the previous flow assumed by [[ADR-037 — Tire as Spare Part with Operational Asset Extension]] regarding *when and where* tire mounts are recorded. The split between inventory chain and operational asset (the core of ADR-037) is unchanged; only the mount/unmount trigger moves from PR pick → MO close.

## Context

The original implementation distributed tire decisions across three points:

- **MO create** — operator picked `tire_action` (replace / rotate / repair / retread)
- **PR creation** — mechanic picked the SKU
- **PR pick** — storeroom picked the specific serial **and** entered `vehicle_id` + `position_index`

This put physical-truck knowledge ("which slot needs the new tire") on the storeroom worker, who never looked at the truck. Operationally wrong: the storeroom is upstream of the mechanic in inventory terms but downstream in decision terms — they can't decide where a tire goes.

It also let the operator (the office user opening the MO) make technical decisions they don't have. The operator is the entry point for "the driver said the tire looks bad" or "sales wants this tractor sold, change tires"; they're not qualified to say "rotate position 4 to 6, retread the spare."

A clean three-role split:

| Role | Scope of decision | Tools |
|---|---|---|
| **Operator** | Open the MO. Free-text symptom. Pick fix_type at coarse level (tire / breakdown / pm / accident). | MO Create form |
| **Mechanic** | Inspect. For each tire item: pick `tire_action`, `target_vehicle_id`, `target_position_index`, `source_tire_id` (where applicable), `new_spare_part_id` (SKU for replace). Create [[Picking Request]]. | MO detail in `inspecting` |
| **Storeroom** | Approve PR. Pick a specific [[Spare Part Detail]] (serial / lot) for each line. | [[Picking Request]] detail |

Storeroom no longer touches `vehicle_id` / `position_index`. Those decisions happened at the mechanic step and are stored on the [[Maintenance Order Item]].

A second misalignment: tire state changes (mount / dismount / rotate / retread queue / retread complete / scrap) had direct REST endpoints (`POST /api/tires/<id>/rotate`, `PATCH /api/tires/<id>/dismount`, etc.) that bypassed [[Maintenance Order]] entirely. Operationally convenient, financially dangerous: a retread done via the direct endpoint never emits a [[Cost Event]], so the retread fee never lands in the ledger unless the operator separately remembers to create an MO. The two-source-of-truth state (operational state in tire endpoints, financial state in MO) drifts and is hard to audit.

The fix: **[[Maintenance Order]] close is the single trigger for tire state changes, regardless of action.**

## Decision

### 1. Three-role split with bounded decisions

Operator, Mechanic, Storeroom roles are **operational** (UX guidance, optionally enforced by permissions later) — not necessarily three separate users in small shops. The decision authority and screens, however, are distinct.

**Operator (MO Create surface)** sets:
- vehicle, garage, mileage, planned_date, notes
- For each MO Item: `fix_type`, `initial_detail` (free text)
- For PM items: the PM checklist selection
- For accident items: accident details
- **Not**: tire_action, position, source tire, target SKU

**Mechanic (MO Detail during `inspecting` status)** sets, on each tire item:
- `tire_action` ∈ {mount, rotate, repair, retread, dismount, scrap}
- `source_tire_id` — required for all actions; the [[Tire]] this item operates on. For `mount`, the mechanic picks a tire from storage (status `new` / `dismounted` / `retreaded`).
- `target_vehicle_id` — required for `mount` and `rotate`. Defaults to MO header's vehicle but may be cross-vehicle.
- `target_position_index` — required for `mount` and `rotate`. 1..40.

The "replace this tire" UX action emits **two MO Items** (a `dismount` of the old + a `mount` of the new). The FE shoulders this convenience; backend has no `replace` enum value.

These fields are **mutable while MO is `inspecting`** and locked once the MO advances past `inspecting`.

The mechanic creates a [[Picking Request]] **only when the MO needs consumables**:
- `mount` of a `new`-status tire: no PR needed — the tire already exists from goods receipt, no inventory consumption at mount time. (The tire's SparePartDetail status flips to ISSUED at MO close, not via PR.)
- `repair`: PR may carry consumables (patches, valve stems) tied to the MO Item, no position info.
- `rotate` / `retread` / `dismount` / `scrap`: no PR.

**Storeroom (PR Detail)** sets:
- Approve the PR
- For each line, pick a [[Spare Part Detail]] (serial / lot) and confirm `picked_amount`

That's it. Storeroom never sees `vehicle_id` or `position_index` — those were decided upstream by the mechanic and live on the MO Item.

### 2. MO close drives all tire state changes

Tire operational state (rows in [[Tire]] and [[Tire Position]]) changes only as a side effect of [[Maintenance Order]] close. The transitions per `tire_action`:

| Action | At MO close, for each non-cancelled tire item |
|---|---|
| `replace` | Open the consumed [[Spare Part Detail]] (already issued at PR pick). Create new [[Tire]] (snapshot brand/model/serial/price). Open new [[Tire Position]] at `target_vehicle_id`+`target_position_index`. If a tire was previously open at that slot, close that prior position and set the prior tire's status → `dismounted` (operator decides retread/scrap separately as a follow-up MO). Cost: emit `tire_replacement` [[Cost Event]] (existing). |
| `rotate` | Close `source_tire`'s open [[Tire Position]]. Validate `(target_vehicle_id, target_position_index)` is unoccupied. Open new position. Tire row stays `mounted`. No cost event. |
| `repair` | No position change. Source tire stays at its current position. Cost: emit `tire_repair`. |
| `retread` | Close `source_tire`'s open [[Tire Position]] if still mounted. `Tire.status = retreaded`, `retread_count++`, `last_retread_at = mo.closed_at`. Cost: emit `tire_retread`. (Operator may have a separate prior MO for the dismount that physically sent the tire to the shop; this MO records the retread completion + fee.) |

A new `tire_action = dismount` and `tire_action = scrap` are added so dismount/scrap also have an MO trail (the prior direct endpoints become internal). Both close the tire's open [[Tire Position]] and flip status to `dismounted` / `scrapped` respectively. No cost emission.

### Tire lifecycle is cyclic, not linear

The previous design (ADR-037) implicitly treated tire lifecycle as linear: born at first mount, dismount/retread/scrap forward only. The operator reality is cyclic — a tire can sit in storage indefinitely and be remounted on any vehicle later, with or without a retread in between.

Two changes:

**1. `Tire` row born at goods receipt, not at first mount.** Goods-receipt-confirm for a tire-category item creates both `SparePartDetail` (inventory accounting) **and** `Tire` (operational asset, status `new`, no position). Every physical tire has a `Tire` row from the moment of acquisition. Lifecycle starts at receipt, ends at scrap (or never — `dismounted` is a stable state).

**2. `mount` action replaces `replace`.** `MATireAction` enum becomes:

```
{ mount, rotate, repair, retread, dismount, scrap }
```

A `mount` MO Item takes any non-mounted, non-scrapped `Tire` (status `new` / `dismounted` / `retreaded`) and puts it on a vehicle position. Same field set as before:

| `tire_action` | Required fields |
|---|---|
| `mount` | `source_tire_id`, `target_vehicle_id`, `target_position_index` |
| `rotate` | `source_tire_id`, `target_vehicle_id`, `target_position_index` |
| `repair`, `retread`, `dismount`, `scrap` | `source_tire_id` |

There is no separate "first install vs re-install" code path. The `Tire` row already exists (born at goods receipt); `mount` puts it on a truck regardless of whether it was `new`, `dismounted`, or `retreaded`.

**Replace as UX convenience, not a backend action.** The operator-facing concept "replace this tire" is a UX shortcut that emits **two MO Items**:

```
MO Item 1:  tire_action = dismount, source_tire_id = <old tire>
MO Item 2:  tire_action = mount,    source_tire_id = <new tire from storage>,
                                    target_vehicle_id, target_position_index
```

The FE generates this pair behind a single "Replace tire" UX action. Backend has no `replace` enum value. Cost-wise, the `mount` of a `new`-status tire emits the `tire_replacement` `CostEvent` that `replace` previously emitted; cost classification is on the `mount` action, gated by source tire's status (`new` → `tire_replacement` bucket; `dismounted`/`retreaded` → no cost event for the mount itself).

### Status transitions

| Status | Meaning | Reachable from | Reaches |
|---|---|---|---|
| `new` | Received, never mounted | (born at GR) | `mounted` (via `mount`), `scrapped` |
| `mounted` | On a vehicle at an open position | `new`, `dismounted`, `retreaded` (via `mount`); `mounted` (via `rotate`) | `mounted` (rotate), `dismounted` |
| `dismounted` | Off all vehicles, in storage | `mounted` (via `dismount`); `retread_queue` (rejected) | `mounted`, `retread_queue`, `scrapped` |
| `retread_queue` | At retread shop | `dismounted` (via `retread` action — see retread flow) | `retreaded`, `scrapped` |
| `retreaded` | Returned from shop with new tread, in storage | `retread_queue` | `mounted`, `scrapped` |
| `scrapped` | Terminal | any | — |

Both `dismounted` and `retreaded` are stable — no forced next action. A tire can sit in storage indefinitely.

### 3. Direct tire endpoints become internal-only

- `POST /api/tires/<id>/rotate`
- `PATCH /api/tires/<id>/dismount`
- `PATCH /api/tires/<id>/retread/queue`
- `PATCH /api/tires/<id>/retread/complete`
- `PATCH /api/tires/<id>/scrap`

…are removed from the standard FE flows. They remain as internal endpoints for cron / system corrections / data fixes, behind a stricter permission scope. All routine operations go through MO Items.

`POST /api/tires/<id>/depth_readings` is **kept public** — depth readings are an observation, not a state change, and don't fit the MO ceremony.

### 4. PR pick body simplified

```
POST /api/picking_requests/<id>/pick
{
  "picks": [
    { "picking_request_item_id": ..., "spare_part_detail_id": ..., "picked_amount": ... }
  ],
  "notes": "..."
}
```

No `vehicle_id`, no `position_index`. Backend resolves these from the linked `ma_order_item_id` when needed (at MO close, not at pick).

### 5. PR pick no longer creates the Tire row

The Tire row creation moves from the pick step to the MO-close step. At pick:
- `SparePartDetail` is consumed (status → ISSUED, amount decrement) — same as today
- `SparePartIssueItem` is created with `ma_order_item_id` linking to the MO Item — same as today
- **No Tire row is created here.** That happens at MO close.

This decouples inventory consumption (which can happen any time during the MO lifecycle) from operational mounting (which is final at close). It also lets the mechanic correct mistakes: if the wrong serial was picked, a credit-style return + re-pick can happen before close without creating a phantom Tire row.

### 6. Schema additions on `MaintenanceOrderItem`

```
+ target_vehicle_id      int      nullable, FK m_vehicle
+ target_position_index  int      nullable, range 1..40
+ source_tire_id         int      nullable, FK t_tire
```

`new_spare_part_id` is **not** added — `mount` references a Tire (which exists from goods receipt onward), not a SparePart. Three nullable columns; required-ness depends on `tire_action`:

| `tire_action` | required | n/a |
|---|---|---|
| `mount` | `source_tire_id`, `target_vehicle_id`, `target_position_index` | — |
| `rotate` | `source_tire_id`, `target_vehicle_id`, `target_position_index` | — |
| `repair`, `retread`, `dismount`, `scrap` | `source_tire_id` | `target_*` |

Validation enforced by the service layer (consistent with [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]).

### 6a. Tire row creation moves to goods receipt

Goods-receipt confirm logic (in `confirm_goods_receipt`) extends:
- For non-tire serial parts: create `SparePartDetail` rows as today
- For tire-category SKUs: create `SparePartDetail` **AND** create `Tire(status='new', source_spare_part_detail_id=<detail.id>, serial_number=<detail.serial>, snapshot brand/model/...)` per serial

`Tire` row exists from this moment until scrap (or forever). `mount` action does not create Tire rows — it only opens TirePositions.

Backwards-compat: tires already issued in the legacy flow have `Tire` rows born at PR pick. New rule applies to GR confirms going forward; old data unchanged.

**Second birth path (amended by [[ADR-110 — Vehicle-Supplied Tires Carry Zero Cost Basis]]):** tires that arrive *mounted on a vehicle* (OEM on a new truck, or the fitted set on an onboarded used truck) are born via a non-purchasing `vehicle_supplied` path — no GR, no `SparePartDetail`, no CostEvent — with a zero (or remaining-value) cost basis. Goods receipt is no longer the *only* tire-birth trigger.

### 7. Migration / coexistence

The backend changes ship in waves. During the transition window:

- The old direct tire endpoints continue to work (no removal in same release as the schema change). They emit the same state changes they always did. Cost still has the same gap (mostly retread).
- New MO Items can be created with the new fields. MO close routes tire state changes through the new path.
- Old tire-replace MOs created before the schema change continue to work via their PR-pick-time creation path. Detection: `MaintenanceOrderItem.target_vehicle_id IS NULL` → use legacy path.

After FE migrates fully, deprecate the direct endpoints (still permission-gated but no longer surfaced).

## Consequences

- **Good:** Single source of truth for tire state (MO close). Cost ledger and operational state stay aligned by construction.
- **Good:** Each role has a screen that fits its decision authority. Operator UI gets simpler. Storeroom UI loses irrelevant fields.
- **Good:** Mechanic decisions are inspectable on the MO Item — auditable, mutable while inspecting, locked once committed via PR pick.
- **Good:** "Replace 4 tires at once" still maps cleanly to 4 MO Items (one per tire / position / serial), one per CostEvent.
- **Good:** Cross-vehicle tire moves work via `rotate` with `target_vehicle_id` ≠ MO header's vehicle. (MO header tracks the *workshop visit's primary vehicle*; the MO Item carries its own target.)
- **Tradeoff:** Schema change on `MaintenanceOrderItem`. Migration is additive (nullable columns), so safe.
- **Tradeoff:** PR pick code path changes (Tire creation moves out). The legacy detection (`target_vehicle_id IS NULL`) lets old data still close correctly during the transition.
- **Tradeoff:** Tire state changes are *batched at MO close* rather than immediate. A tire that's physically off the truck for a week may still show `mounted` in the system until the MO closes. Mitigation: encourage MOs to close promptly; for purely physical state changes (dismount-and-store, no work), a same-day MO with `dismount` action closes within hours.
- **Tradeoff:** Direct tire endpoints stay as a back-door. Acceptable for v1; remove from public surface later.

## Related

- [[Vehicle Maintenance — Overview]] (to be updated to reflect this flow)
- [[Spare Parts — Overview]] (Layer 4 picking section to be updated)
- [[Maintenance Order]] · [[Maintenance Order Item]] · [[Picking Request]] · [[Spare Part Issue]]
- [[Tire]] · [[Tire Position]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]] (item table — extended here)
- [[ADR-035 — Internal vs External Maintenance Flow Split]] (internal flow — refined here)
- [[ADR-036 — Picking Request as Stage Before Spare Part Issue]] (PR shape — pick body simplified here)
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]] (mount trigger moves; layered model unchanged)
- [[ADR-038 — Tire Retread Preserves Tire Identity]] (retread row identity unchanged)
