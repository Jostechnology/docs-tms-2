# Order Line

#concept #module/order-mgmt #status/active

> One service instance within an [[Order]]. Owns a PriceRule snapshot, AllocationRule snapshot, quoted distance, stops, revenue, and (derived) cost.

## Definition

Order Line is the bridge between catalog (what customer can order) and execution (what gets done). The typical Order Line represents one [[Service]] running under one vehicle type for an [[Order]] — sourced from a [[Quotation Service]] (quotation-mode). A line may also be authored inline at order time with no Quotation Service or Service reference (spot-mode) per [[ADR-048 — Order Can Stand Alone, Quotation Optional]]. A single Order can have multiple Order Lines — one per selected `(service, vehicle_type)` combination, or per spot-priced lane.

Order Line owns the price snapshot, the stop list (as [[Order Location]]s), and its computed revenue. The parent Order aggregates revenue and cost across all its Order Lines.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `order_line_id` | string | Unique identifier |
| `order_id` | string | Parent [[Order]] |
| `quotation_service_id` | string? | Source [[Quotation Service]] (traceability). Nullable for spot-mode lines. See [[ADR-048 — Order Can Stand Alone, Quotation Optional]]. |
| `service_id` | string? | Source [[Service]] (traceability and per-route reporting). Nullable for spot-mode lines. |
| `vehicle_type_id` | string | Source vehicle type (traceability and WO routing input). Required regardless of mode. |
| `quoted_distance_km` | decimal | Snapshot from QuotationService. Used by `per_km` / `tiered` PriceRule methods. |
| `delivery_date` | date? | Day this OrderLine ships. Combined with each [[Order Location]]'s `open_time`/`close_time` to form arrival windows. Nullable while pending. See [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]]. |
| `revenue` | decimal | Computed from PriceRule snapshot — stored at confirmation |
| `cost` | decimal | **Derived.** `Σ OrderLocation.cost`. Computed on read; cached at WO close. |
| `price_manually_adjusted` | boolean | True if operator modified PriceRule params at order time |
| `status` | enum | Mirrors completion of its OrderLocations — see rule below |

## Price Rule

Quotation-mode: copied from [[Quotation Service]] at order creation. Operator can adjust params (e.g. change flat amount) before confirming the order. Once confirmed, locked.

Spot-mode: authored inline at order creation as a `scope_type='order_line'` [[Price Rule]] — no Quotation Service source. Once confirmed, locked. Same snapshot semantics from there on.

`price_manually_adjusted = true` when params differ from the Quotation Service source. Always `false` for spot-mode lines (no source to compare against — operator authorship is the source).

## Allocation Rule

Quotation-mode: copied from [[Quotation Service]] at order creation. Spot-mode: authored inline. Either way, determines `allocated_share` per drop [[Order Location]] under this line.

## Order Locations

Created by copying [[Service Stop]]s from the source [[Service]]. Operator can:
- Add stops
- Remove stops
- Swap locations (different [[Customer Location]] of the same customer)
- Reorder sequence

All adjustments allowed before VRP runs. After a [[Work Order Stop]] is created for an OrderLocation, that location is **locked**. New OrderLocations may still be **appended** to the OrderLine even after lock; existing locked locations cannot be edited or reordered. See [[ADR-024 — Quotation Amendment After In-Progress]].

### Canonical vs Execution-Split

User-facing views of the OrderLine (and Order) display **canonical** OrderLocations only — those with `parent_order_location_id IS NULL`. When VRP splits a pickup across Work Orders, it appends execution-split children under the canonical pickup ([[ADR-039 — VRP Pickup Split via OrderLocation Children]]). The customer-visible structure of the line — "1 pickup, 2 drops" — does not change; the children live below the canonical pickup and are visible only in WO-level views.

## Status — Mirroring Rule

`OrderLine.status` derives from its OrderLocations:

| Condition (over the line's drop OrderLocations) | OrderLine.status |
|---|---|
| Any in `planned` or `in_progress` (i.e. non-terminal) | `in_progress` |
| All terminal AND ≥1 in `done` | `completed` |
| All terminal AND none in `done` | `failed` |
| All in `cancelled` | `cancelled` |

Pickups are excluded from status mirroring — drops define delivery completion. (Pickups still count for cost.)

## Revenue Contribution

```
OrderLine.revenue = computed from PriceRule (flat / per_km × quoted_distance_km / per_weight / etc.)
Order.revenue     = Σ OrderLine.revenue
```

## Cost (Derived)

```
OrderLine.cost = Σ OrderLocation.cost
              WHERE order_line_id = this.id
                AND parent_order_location_id IS NULL
              -- canonical OLs only; each canonical's cost already
              -- aggregates its execution-split children
```

Per [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] and [[ADR-039 — VRP Pickup Split via OrderLocation Children]]. `OrderLine.margin = revenue − cost` (display).

## Billable Revenue

Order Line does not independently compute billable revenue. The parent [[Order]]'s `effective_invoice_policy` applies across all Order Lines together:

- `all_or_nothing`: bill all OrderLines' revenue only if all drop OrderLocations are done
- `per_stop`: bill `Σ allocated_share` of done drop OrderLocations across all OrderLines

## Traceability Chain

```
Order Line → Quotation Service → Quotation (contract)
          → Service (per-customer route template)
          → Vehicle Type
          → Order Locations → Work Order Stops → Work Order
```

## Related

- [[Order]] — parent
- [[Quotation Service]] — source of PriceRule, AllocationRule, quoted_distance_km
- [[Service]] — route template (per-customer)
- [[Order Location]] — the stops under this line
- [[Price Rule]]
- [[Allocation Rule]]
- [[Work Order Stop]] — execution join
- [[Model — Order to Work Order Chain]]
- [[ADR-021 — QuotationService Keyed by Vehicle Type]]
- [[ADR-022 — PriceRule per_km Uses Quoted Distance, cost_plus Dropped]]
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]
- [[ADR-024 — Quotation Amendment After In-Progress]]
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]]
- [[ADR-048 — Order Can Stand Alone, Quotation Optional]]
