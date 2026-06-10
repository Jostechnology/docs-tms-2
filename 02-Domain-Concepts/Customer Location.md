# Customer Location

#concept #module/order-mgmt #status/active

> Master record of a physical location the fleet operates to/from. Mutable source of truth for address and geo data.

## Definition

Customer Location is the reusable master — a customer's warehouse, a supplier depot, a terminal. It is the template; [[Order Location]] is the immutable snapshot copy used in actual orders. Customer Location can be updated freely without affecting order history.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `customer_location_id` | string | Unique identifier |
| `customer_id` | string | Owning customer (nullable if shared facility) |
| `name` | string | Display name |
| `address` | string | Full address |
| `lat` | decimal | **Required.** Per [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — checkin needs a target. If geo is rough, set `is_ambiguous=true` and supply a centroid or nearby-landmark pin. |
| `lng` | decimal | **Required.** Same rule as `lat`. |
| `is_ambiguous` | bool | Default `false`. `true` when the lat/lng is a *rough* pin (district centroid, province centre, nearby landmark) rather than the exact site. Drives the wider tolerance applied at checkin per [[ADR-060]] / `m_system_setting`. Snapshotted to [[Order Location]]. |
| `contact_name` | string | Site contact |
| `contact_phone` | string | |
| `default_open_time` | time? | Default reachable hour (TIME, recurring). Snapshotted to [[Service Stop]] at SS create. See [[ADR-045 — Order Scheduling delivery_date on OrderLine, Hours as TIME on Stops]]. |
| `default_close_time` | time? | Default close hour (TIME, recurring). Snapshotted to [[Service Stop]] at SS create. |
| `notes` | string | Operational notes (gate codes, etc.) |

## Relation to Order Location

Each [[Order Location]] copies fields from Customer Location at order creation time. Updates to this master record affect only future orders, never existing ones.

See [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]].

## Related

- [[Order Location]] — snapshot consumers
- [[Service Stop]] — template stops reference this master
- [[Route]] — route_stops reference Customer Location IDs for display
- [[Work Order Stop Checkin]] — consumes lat/lng + `is_ambiguous` at runtime
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — required-geo + ambiguous flag rationale
