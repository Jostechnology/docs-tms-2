# ADR-103 — Returnable Containers and Post-Plan Load Visualization

#decision #module/work-order #module/order-mgmt #status/active

## Status

Active (2026-06-19). Lands on the `iso` branch first. **Amends** [[ADR-087 — TMS Scope and Non-Goals|ADR-087]] row 2b (3D load arrangement) — see Decision. Builds on the standalone **Truck Packing Service** (`../bin-picking/`), which already answers "can these boxes fit, and where" via `POST /api/v1/pack`.

Not iso-compliance-only: the Container + connector are general transport features. The `saas` branch is expected to **extend** this with Packaging (customer-supplied boxes, serials, contents) — explicitly out of scope here.

## Scope Diagram

What this ADR owns (blue), and where it hands off to [[ADR-104 — Package Scanning, Load Manifest, and Geofence Departure Alert|ADR-104]] (green) for the deferred Packaging half. Full phase map lives in ADR-104.

```mermaid
flowchart LR
    subgraph A103["ADR-103 · this ADR · iso + saas"]
        C1["Container = master RTI<br/>m_container + custody/movements"]
        C2["RTI manifest at OrderLocation<br/>m_order_location_container"]
        C3["Post-plan Load-fit 3D viewer<br/>+ bin-picking connector"]
        C2 --> C3
    end

    subgraph OUT["Deferred to ADR-104 · saas"]
        P1["Package = order snapshot"]
        P2["Scan + manifest + start-gate"]
        P3["Geofence departure alert"]
    end

    C3 -. "packs package dims when present" .- P1
    P1 -. "extends" .-> P2

    class C1,C2,C3 a103
    class P1,P2,P3 a104
    classDef a103 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a;
    classDef a104 fill:#dcfce7,stroke:#22c55e,color:#14532d;
```

## Context

Two operator needs, one boundary problem.

1. **Returnable transport items (RTIs).** The firm owns reusable carriers — labelled **baskets, pallets, crates, cages** — that go out loaded on a trip and come back empty later. Today nobody tracks *which customer site is holding our RTIs* or whether they were returned; it lives in operators' heads. This is a returnable-asset custody problem, not a contents/inventory problem.

2. **"Will it actually fit?"** After the planner runs VRP and gets routes, they want to confirm a route's load physically fits the assigned vehicle, and *see* the arrangement. The VRP solver reasons about weight and volume scalars ([[ADR-082 — Weight Volume Units, Capacity Resolution, and VRP Solver Scaling|ADR-082]]) but never about 3D geometry.

[[ADR-087 — TMS Scope and Non-Goals|ADR-087]] row **2b** marked 3D load arrangement **OUT**: true bin-packing is NP-hard and infeasible inside the VRP solve loop, and the second scope filter ("does it require knowing what's *inside* the boxes?") routes contents-aware packing to the WMS. So the boundary question must be answered before building.

**How this stays TMS-side of the line.** We pack **RTIs as opaque units** — a basket/pallet has an outer `w·h·d` and a weight; we never inspect or model what is inside it. An RTI is geometrically a box, semantically a pallet. No SKUs, no contents, no inventory custody of goods. The bin-pack runs **once, on demand, after the plan**, as a display tool — never in the solve loop. Both of ADR-087's objections (in-loop cost, contents-awareness) are therefore avoided.

## Decision

### 1. Amend ADR-087 row 2b

3D load arrangement is permitted **only** in this narrow form:

- **Out-of-loop.** Never called during VRP solve. Invoked manually, per finished route.
- **Display-only.** Output is a visualization + fit/utilization readout. It does **not** re-order stops, change vehicle assignment, or feed back into the plan.
- **Opaque units.** Inputs are RTIs (and, in a vehicle, the vehicle), each an outer-dimension box. Contents are never modelled. The instant a future feature needs to know what is *inside* an RTI, it has crossed into WMS (Packaging — deferred to saas).

This supersedes the "heuristic flag only" wording of 2b. Packaging, parcel carriers, and contents-aware packing remain OUT.

### 2. Container entity (`m_container`) — the RTI

A master of company-owned returnable carriers.

| Field | Type | Note |
|---|---|---|
| `container_id` | PK | |
| `code` | str, unique | e.g. `BSK-0042` |
| `label` | str | human name |
| `container_type` | enum | `basket \| pallet \| crate \| cage` |
| `width_cm` / `height_cm` / `depth_cm` | Numeric | outer dims, feed the packer |
| `tare_weight_kg` | Numeric | empty weight |
| `declared_gross_kg` | Numeric, nullable | typical loaded weight used for packing (opaque — we do **not** derive it from contents) |
| `status` | enum | `in_yard \| with_customer \| in_transit` |
| `current_holder_location_id` | FK → `m_order_location`, `SET NULL`, nullable | who holds it now |
| `notes` | text | |

`GroupScopedMixin` + `AuditMixin`. **Custody attaches at OrderLocation** — "which customer holds our RTIs" is a query by `current_holder_location_id`. (Stop-level custody was considered and deferred; see Non-Goals.)

### 3. ContainerMovement (`m_container_movement`) — custody history

Mutable holder pointer answers "where now"; it cannot answer "was it returned, when, by whom". A movement log does.

| Field | Type | Note |
|---|---|---|
| `movement_id` | PK | |
| `container_id` | FK → `m_container`, `CASCADE` | |
| `movement_type` | enum | `issue \| return \| transfer` |
| `from_location_id` / `to_location_id` | FK → `m_order_location`, `SET NULL`, nullable | |
| `work_order_id` | FK → `m_work_order`, `SET NULL`, nullable | trip that moved it, if any |
| `moved_at` | datetime | |

Writing a movement updates the parent `Container.status` + `current_holder_location_id`. `AuditMixin` for who-stamped-it.

### 4. VehicleType cargo dimensions

The packer needs the truck's interior `w·h·d`; `VehicleType` today has only `max_payload_kg` + `max_volume_m3`. Add nullable `cargo_width_cm`, `cargo_height_cm`, `cargo_length_cm`. The fit-check is **only available when these are populated** — degrade gracefully (button disabled + tooltip "set vehicle cargo dimensions") otherwise.

### 5. Bin-Packing connector (BE service)

A TMS service (no business logic in controller) that:

1. Gathers a route's RTIs — Containers associated with the WO's stops / order locations.
2. Maps WO vehicle → packer `truck` (cargo dims + `max_payload_kg`), each RTI → packer `box` (`w·h·d`, `declared_gross_kg`, `destination_stop` from the stop sequence).
3. POSTs to bin-picking `POST /api/v1/pack`, returns the `PackResponse` (`fits`, `utilization`, `layout[]`, `unfit_boxes`, `warnings`) up to the controller.
4. Handles the async path (`job_id` + `GET /api/v1/jobs/{id}`) for large loads.

New config: `BIN_PACKING_BASE_URL`, `BIN_PACKING_API_TOKEN` (sent as `X-API-Token`). Reachability failure raises `OuterServicesError` (500) — the feature is advisory, never blocks planning.

### 6. UX — post-plan load viewer

- **Per-route "Check load fit" button**, shown after VRP produces routes (Work Order route view) **and** in the **Planner Console**, mounted as one shared component.
- Opens a modal that calls the connector and renders `layout[]` in **three.js**: each box drawn at its `position` + `placed_*_cm`, colored by `destination_stop` (last-on-first-off legible), truck shell as a wireframe. Header shows `volume_pct` / `weight_pct`; `unfit_boxes` + `warnings` listed below.
- Read-only. Closing it changes nothing in the plan.

## Consequences

- New cross-service dependency: TMS → Truck Packing Service over REST. Optional and advisory — the packer being down disables the viewer, nothing else.
- Migration adds `m_container`, `m_container_movement`, and three nullable `m_vehicle_type` columns. RTI custody is now first-class data instead of tribal knowledge; returns are auditable via the movement log.
- The viewer answers "will it fit" honestly using the real packing engine, without ever entering the VRP solve loop or modelling cargo contents — respecting the amended ADR-087 boundary.

## Non-Goals (deferred)

- **Packaging** — customer-supplied boxes with serials/dimensions/contents. This is the contents-aware, WMS-adjacent half. **Done on `saas`**, not here.
- **Stop-level container custody** — issue/return stamped per stop-event rather than per location. OrderLocation-level chosen for v1; the movement log already carries `work_order_id`, so stop-level is a later refinement, not a rewrite.
- **In-loop packing** — the packer never informs VRP. Permanently OUT per amended 2b.
- **Deriving RTI gross weight from contents** — `declared_gross_kg` stays operator-set; deriving it requires knowing contents (WMS).

## Open Questions

- RTI ↔ route association path: are Containers linked to an OrderLocation (custody) and pulled onto a route via the WO→stop→location chain, or explicitly assigned to a WO at plan time? v1 assumes the former (custody-driven); confirm against real loading workflow.
- `declared_gross_kg` default when unset — fall back to `tare_weight_kg`, or refuse to pack that RTI? Leaning fall-back-to-tare with a warning.
