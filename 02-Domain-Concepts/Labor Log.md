# Labor Log

#concept #module/vehicle-maintenance #status/active

> Per-mechanic, per-item labor entry on an internal-flow [[Maintenance Order]]. Sums into the consuming [[Maintenance Order Item]]'s `resolved_price`.

## Definition

A Labor Log row records that a mechanic spent time on a specific [[Maintenance Order Item]] at a specific labor rate. Multiple entries can attach to one item (multi-day work; multiple mechanics on one job). External-flow MOs do not produce Labor Log entries — their labor is rolled into the garage's invoice and lands in `MaintenanceOrderItem.resolved_price` directly.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `labor_log_id` | string | PK |
| `ma_order_item_id` | string | FK to [[Maintenance Order Item]] |
| `mechanic_user_id` | string | FK to User (must have mechanic permission) |
| `hours` | decimal | Labor hours (e.g., 1.5) |
| `labor_rate` | decimal | Manually entered per resolve in v1; per-tenant / per-mechanic rate table is v2 |
| `logged_at` | datetime | |
| `notes` | string | Free text |
| `group_id` | int | Tenant scope |

`amount = hours × labor_rate` — derived, computed on read.

## Used By

- [[Maintenance Order Item]].`resolved_price` — internal-flow item rolls up `Σ issued parts cost + Σ labor entries' amounts`.
- Reports: per-mechanic productivity, per-vehicle labor cost, in-house vs external cost split.

## Constraints

- Only on items whose parent MO has `garage.is_in_house = true`.
- A labor log row cannot exist on a `cancelled` item.
- Editable up through item `resolved`; locked once the parent MO is `closed`.

## v1 Rate Sourcing

The `labor_rate` is typed in by the user at log time — no rate table consulted, no per-mechanic rate. This intentionally defers the rate-resolution problem until usage patterns are clear.

When v2 lands, the resolution path will likely be: per-mechanic rate (if set) → per-garage rate → per-tenant default. v2 will close-and-replace ([[ADR-001]]) on rate changes, mirroring [[Driver Rate]].

## Held for v2 #v2

| Field | Why deferred |
|---|---|
| Rate resolution from a table | Manual entry is acceptable until labor rates stabilise. |
| Per-mechanic clock-in/out | Today the mechanic types hours after the fact. Live clock requires mobile/UI work. |
| Skill / certification gate | When mechanic role data is rich enough. |

## Related

- [[Maintenance Order]] · [[Maintenance Order Item]]
- [[Vehicle Maintenance — Overview]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[ADR-001 — Close and Replace, Never Mutate]]
