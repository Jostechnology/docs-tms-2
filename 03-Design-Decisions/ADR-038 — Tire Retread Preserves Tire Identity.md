# ADR-038 — Tire Retread Preserves Tire Identity

#decision #module/vehicle-maintenance #status/active

## Status

Accepted. A retread does not create a new [[Tire]] row. The same tire row carries `retread_count` and a per-retread cost-baseline reset.

## Context

A tire that has worn down to its tread minimum can be retreaded — the casing is reused, new tread is bonded on. The result is the same physical tire with new tread. Retreaded tires often go on trailer positions; some operators retread twice before scrap.

Two modelling options:

- **(a) Same `Tire` row, retread-aware fields.** `retread_count` increments; cost-per-km baseline resets at each retread (purchase_price → previous accumulated cost + retread cost). Movement history continues uninterrupted.
- **(b) New `Tire` row per retread, parent FK to original.** Each retread starts a fresh row. Cost-per-km computes per-row. Old row goes to `retreaded` terminal status; child row is `mounted` with retread_origin pointer.

Both can produce the same reports. The split decides where the discontinuity lives.

Retread is a **same-object event**, not a same-object replacement. The casing is the asset; the tread is consumable. From an asset-tracking standpoint the right answer is (a) — same physical thing, different state. The serial doesn't change. The cost question (how to compute cost-per-km across a retread) is solvable on the same row.

(b) introduces fragmentation: "show me this tire's full history" requires walking parent links. The total km-of-life of one casing is split across rows. The serial-to-row mapping becomes 1:N, complicating any lookup-by-serial.

## Decision

**A retread is a state event on the same `Tire` row. `retread_count` increments. A `tire_cost_baseline` field tracks the cost basis for the current retread cycle so per-tire CPK can be computed against either the current cycle or the lifetime of the casing.**

### Tire row additions for retread

| Field | Notes |
|---|---|
| `retread_count` | Integer, default 0. +1 per completed retread. |
| `last_retread_at` | Datetime, nullable |
| `last_retread_cost` | Decimal, nullable. Cost of the most recent retread. |

### Lifecycle additions to `Tire.status`

```
mounted → dismounted → retread_queue → retreaded → mounted (back on a vehicle)
                ↓                          ↓
            scrapped                   scrapped (rejected at retread shop)
```

| Status | Trigger |
|---|---|
| `dismounted` | [[Maintenance Order Item]] `fix_type = tire`, `action = replace` (other tire takes its position) or explicit dismount op |
| `retread_queue` | Operator decision after dismount — tire flagged for retread |
| `retreaded` | Retread complete, but not yet remounted. `retread_count += 1`. |
| `mounted` (post-retread) | Remounted to a vehicle position via standard `action = replace` flow |
| `scrapped` | Terminal. Set when no further retread / use is intended, or retread shop rejects the casing. |

### Cost-per-km views

Two layers, both computed on read:

```
per-tire-current-cycle CPK
  = (last_retread_cost OR purchase_price) +
    Σ Maintenance Order Item.resolved_price WHERE
      tire_id = this AND ma_order.closed_at > last_retread_at
  ÷ Σ km mounted since last_retread_at

per-tire-lifetime CPK
  = purchase_price +
    Σ all retread costs +
    Σ all maintenance Order Item resolved_price WHERE tire_id = this
  ÷ Σ km mounted across all positions ever
```

The current-cycle view answers "is this casing's current tread performing well?" The lifetime view answers "did this casing return its purchase cost?" Both useful, neither canonical — both surface in the per-tire dashboard.

### When (b) would have been right

If the operator's reality were "we mostly buy used casings second-hand, retread them, sell them off after one cycle," the casing identity wouldn't matter and per-cycle reporting would dominate. That isn't the operator pattern here. (a) wins.

## Consequences

- **Good:** One tire = one row, lifetime. Lookup by serial is unambiguous.
- **Good:** Movement and depth history stay continuous across retread events.
- **Good:** Both per-cycle and lifetime CPK derive from the same row without fragmentation.
- **Good:** Retread cost is a normal [[Cost Event]] on the vehicle (or unattached if dismounted at retread time), bucket = `tire`. Same as new-tire purchase.
- **Tradeoff:** A scrapped-after-retread tire's row carries the full history; not deleted. Acceptable — tire counts in fleet history are a few hundred per truck per decade, not unbounded.
- **Tradeoff:** Cost-baseline reset at retread is a computed convention, not a schema event. Documented here so reporting reads it consistently.

## Related

- [[Tire]]
- [[Tire Position]]
- [[Maintenance Order Item]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[Vehicle Maintenance — Overview]]
