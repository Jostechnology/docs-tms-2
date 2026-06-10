# Integration — Vehicle Maintenance × Cost Ledger

#integration #module/vehicle-maintenance #module/cost-ledger #status/active

> How [[Maintenance Order]] closure produces cost data: one [[Cost Event]] per [[Maintenance Order Item]], bucketed by fix type, with per-WO attribution for accident and per-trip tire incidents.

## Data Flow

[[Vehicle Maintenance — Overview]] is a **producer** of cost data. [[Cost Ledger — Overview]] is the **consumer**. Emission happens at MO close; one event per item, never one per MO. This preserves bucket attribution (a multi-fix MO splits its cost across `maintenance` and `tire` buckets correctly).

### Maintenance Contracts → Cost Rules

When a vehicle has a scheduled maintenance contract (e.g., 5,000/month for regular servicing):

- Creates a [[Cost Rule]] with `cost_type = maintenance_contract`, `cost_classification = fixed_time`, `frequency = monthly`, `proration_strategy = daily_prorate`.
- Renegotiation: close old rule, create new one ([[ADR-001 — Close and Replace, Never Mutate]]).

A fixed-time maintenance contract contributes to the vehicle's `fixed_cost_share` per WO, **not** to [[Cost Per Km]]. Per-km maintenance economics come from `variable_usage` events emitted by closed MOs (below).

### Maintenance Order Items → Cost Events

On MO close (per [[ADR-035]] both flows close the same way), one [[Cost Event]] is emitted per [[Maintenance Order Item]]. The `cost_classification`, `cost_type`, bucket assignment, and WO link depend on `fix_type`:

| `fix_type` | extra context | classification | cost_type | bucket | `work_order_id` |
|---|---|---|---|---|---|
| `pm` (ad-hoc) | — | `variable_usage` | `pm` | `maintenance` | null |
| `pm` (under contract) | covered by [[Cost Rule]] | — | — | — | — (no event) |
| `breakdown` | — | `variable_usage` | `repair` | `maintenance` | null |
| `accident` | `accident_detail.work_order_id` null | `one_off` | `accident` | excluded from CPK | null |
| `accident` | `accident_detail.work_order_id` set | `one_off` | `accident` | excluded from CPK | set → counts as per-WO `events_cost` per [[ADR-015]] |
| `tire` (replace) | not WO-tied | `variable_usage` | `tire_replacement` | `tire` | null |
| `tire` (rotate) | usually no event (no money moved) | — | — | — | — |
| `tire` (repair) | — | `variable_usage` | `tire_repair` | `tire` | null |
| `tire` (retread) | — | `variable_usage` | `tire_retread` | `tire` | null |
| `tire` (per-trip blowout) | item's MO opened against a specific WO | `one_off` | `tire_replacement` | excluded | set |

Each emitted event has:

- `entity_type = vehicle`, `entity_id = ma_order.vehicle_id`
- `amount = item.resolved_price`
- `event_date = ma_order.closed_at::date`
- `source_ma_order_item_id = item.id` (audit back-pointer)

### Accident Recovery → Negative Cost Event

When insurance pays out for an accident, the recovery is recorded per [[ADR-018 — Negative Amounts and Disposal]]:

- Same `cost_type = accident`
- Negative `amount`
- Same `work_order_id` (or null) as the original accident event
- Net cost in the ledger = gross repair − recovery

### Tire Cost Per Km — Two Views

Per [[ADR-037]], two CPK views coexist:

| View | Computation | Purpose |
|---|---|---|
| Vehicle CPK `tire` bucket | Sum tire-bucket events for vehicle ÷ km in lookback ([[ADR-016]]) | Per-WO `variable_cost` term |
| Per-tire CPK | Per [[Tire]] row, current cycle and lifetime | Brand/model performance, replacement decisions |

The vehicle CPK bucket reads all tire `variable_usage` events for the vehicle regardless of which physical tire was involved. Per-tire CPK reads events filtered by `source_ma_order_item.tire_id` and divides by km mounted (from [[Tire Position]]).

## What the Maintenance Module Must Provide

1. Every closed [[Maintenance Order Item]] creates a cost record (event or rule attribution) — no "invisible" costs.
2. Each event must include `vehicle_id` so the vehicle pool gets correct attribution.
3. `Maintenance Order.mileage` is captured at MO open and is the canonical odometer reading for cost-per-km calculation.
4. Items with `fix_type = accident` must populate `accident_detail.work_order_id` correctly when the accident occurred mid-trip — drives WO attribution.
5. Items with `fix_type = tire` must populate `tire_id` (where applicable) so per-tire CPK can reconstruct the cost stream.
6. Items in `cancelled` status emit no cost event.

## Worked Example

Vehicle V12, MO with three items:

| Item | fix_type | resolution_detail | resolved_price |
|---|---|---|---|
| 1 | `pm` | Oil change + filter | 2,500 |
| 2 | `breakdown` | Replace ABS sensor | 4,800 |
| 3 | `tire` (replace) | Replace front-left tire | 8,200 |

On MO close, three Cost Events emitted:

| Event | classification | cost_type | bucket | amount | work_order_id |
|---|---|---|---|---|---|
| 1 | `variable_usage` | `pm` | `maintenance` | 2,500 | null |
| 2 | `variable_usage` | `repair` | `maintenance` | 4,800 | null |
| 3 | `variable_usage` | `tire_replacement` | `tire` | 8,200 | null |

The `maintenance` bucket sees 7,300; the `tire` bucket sees 8,200. A naive "total maintenance" rollup would have lumped all 15,500 together — the per-item split prevents that.

## Related

- [[Maintenance Order]] · [[Maintenance Order Item]]
- [[Accident Detail]]
- [[Tire]]
- [[Vehicle Maintenance — Overview]]
- [[Cost Ledger — Overview]]
- [[Cost Rule]]
- [[Cost Event]]
- [[Cost Per Km]]
- [[Integration — Order × Cost Ledger]]
- [[Integration — Maintenance × Spare Parts]]
- [[ADR-014 — Cost Classification]]
- [[ADR-015 — Per-WO Cost Events]]
- [[ADR-016 — Cost Per Km Buckets]]
- [[ADR-018 — Negative Amounts and Disposal]]
- [[ADR-034 — Maintenance Order Multi-Fix-Type via Item Child Table]]
- [[ADR-035 — Internal vs External Maintenance Flow Split]]
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]]
- [[ADR-038 — Tire Retread Preserves Tire Identity]]
