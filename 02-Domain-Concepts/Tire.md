# Tire

#concept #module/spare-parts #module/vehicle-maintenance #status/active

> One physical tire, tracked from goods receipt through mount/dismount cycles, retreads, and scrap. Born at goods receipt for tire-category items (per [[ADR-053]]); persists for life of casing. Locked by [[ADR-037]] (inventory-asset split) and [[ADR-053]] (cyclic lifecycle, MO-centric state).

## Definition

A Tire row is the operational identity of one physical tire. Born at goods receipt confirm for tire-category SKUs — every physical tire has a Tire row from the moment of acquisition (status `new`). Persists across mount/dismount/retread cycles until scrapped. A tire can sit in storage (status `dismounted` or `retreaded`) indefinitely between mounts.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `tire_id` | string | PK |
| `source_spare_part_detail_id` | string | FK to the originating [[Spare Part Detail]] (back-pointer to inventory origin) |
| `serial_number` | string | Copied from `SparePartDetail.serial_number` |
| `tire_brand`, `tire_model`, `tire_size`, `load_index`, `load_range` | string | Snapshot from [[Spare Part]] catalog at issue |
| `manufactured_date` | date? | Snapshot |
| `purchase_date` | date | Snapshot from `SparePartGoodsReceipt` |
| `purchase_price` | decimal | Snapshot from `SparePartDetail.price_per_unit` |
| `max_mileage` | int? | Manufacturer expected life (km) |
| `status` | enum | `new` \| `mounted` \| `dismounted` \| `retread_queue` \| `retreaded` \| `scrapped` |
| `current_position_id` | string? | FK to current open [[Tire Position]]; null when not `mounted` |
| `retread_count` | int | Default 0; +1 per retread completion ([[ADR-038]]) |
| `last_retread_at` | datetime? | |
| `last_retread_cost` | decimal? | Cost of the most recent retread |
| `scrapped_at` | datetime? | Set when `status = scrapped` |
| `notes` | string | |
| `group_id` | int | Tenant scope |

## Lifecycle (cyclic — per [[ADR-053]])

```
                ┌─── mounted ◀──────┐
                │   (rotate stays   │
                │    mounted)       │
                ▼                   │ mount
         dismounted ────────────────┤
        ↑    │   ↑                  │
        │    │   │                  │
   retreaded │  retread_queue ──────┘ (after shop returns)
        ▲    │
        └────┘ (retread complete)
                │
                ▼ (any non-mounted)
            scrapped (terminal)

   new ─── mount ──→ mounted   (first install of fresh tire from goods receipt)
```

| Status | Meaning | Reachable from | Reaches |
|---|---|---|---|
| `new` | Received, never mounted. Sits in storage. | (born at goods receipt) | `mounted`, `scrapped` |
| `mounted` | On a vehicle at an open position. `current_position_id` set. | `new`, `dismounted`, `retreaded` (via `mount`); `mounted` itself (via `rotate`) | `mounted` (rotate), `dismounted` |
| `dismounted` | Off all vehicles. In storage. **Stable** — can sit indefinitely. | `mounted` (via `dismount`); `retread_queue` (rejected) | `mounted`, `retread_queue`, `scrapped` |
| `retread_queue` | At retread shop. | `dismounted` (via `retread` action) | `retreaded`, `scrapped` |
| `retreaded` | Returned with new tread. In storage. **Stable**. | `retread_queue` | `mounted`, `scrapped` |
| `scrapped` | Terminal. | any non-mounted | — |

`new`, `dismounted`, and `retreaded` are storage states. None forces a next action — a tire can rot in the garage forever.

All transitions are driven by [[Maintenance Order]] close ([[ADR-053]]). Direct `/api/tires/<id>/...` endpoints are internal-only.

## Movement History

[[Tire Position]] rows track each mount span. One open span at a time per Tire while `mounted`; closed at dismount or rotation. Append-only — the history of where this casing has been is never overwritten.

## Depth History

[[Tire Depth Reading]] rows capture tread depth over time, indexed by `(tire_id, recorded_at)`. Supports decay-curve plotting and pre-replacement decisions.

## Per-Tire Cost Per Km

Computed on read per [[ADR-002]]. Two views (both surface in the per-tire dashboard):

```
Current cycle:
  cost = (last_retread_cost OR purchase_price) +
         Σ MaintenanceOrderItem.resolved_price
         WHERE tire_id = this AND ma_order.closed_at > last_retread_at
  km   = Σ km mounted since last_retread_at (from TirePosition × vehicle odometer)
  cpk  = cost / km

Lifetime:
  cost = purchase_price +
         Σ all retread costs +
         Σ all maintenance Order Item resolved_price WHERE tire_id = this
  km   = Σ km mounted across all positions ever
  cpk  = cost / km
```

The vehicle-level `tire` CPK bucket per [[ADR-016]] is a different number — fleet-smoothed, used for per-WO `variable_cost`. Per-tire CPK is for brand/model performance comparison.

## Vehicle Scope

Per [[ADR-029]], sub-contracted Vehicle slots have no maintenance — Tire rows attach only to Vehicles with `ownership ∈ {owned, leased}`.

## Tire Catalog Snapshot

Brand, model, size, load index/range are **copied** from the [[Spare Part]] at Tire creation. Renaming the catalog entry later does not rewrite the historical Tire row — the snapshot preserves what was true at issue time.

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| `tire_image` references | Photo of casing condition at retread inspection |
| `recap_inspection_grade` | Retread shop's grading of the casing |
| Warranty claim link | When tire warranty disputes become a workflow |
| Casing-pair tracking (dual-mount) | When per-axle pairing needs first-class modelling |

## Related

- [[Tire Position]]
- [[Tire Depth Reading]]
- [[Spare Part]] · [[Spare Part Detail]]
- [[Maintenance Order Item]]
- [[Vehicle]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-002 — Compute on Read, Cache When Needed]]
