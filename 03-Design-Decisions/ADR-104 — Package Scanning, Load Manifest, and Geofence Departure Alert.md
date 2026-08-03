# ADR-104 — Package Scanning, Load Manifest, and Geofence Departure Alert

#decision #module/work-order #module/driver-mgmt #status/active #scope/saas

## Status

Active (2026-06-20), **saas branch**. Builds the **Packaging** half that
[[ADR-103 — Returnable Containers and Post-Plan Load Visualization|ADR-103]]
deferred, and **completes [[ADR-087 — TMS Scope and Non-Goals|ADR-087]] row 7**
("load verification in the driver app"). Consumes the GPS pipeline of
[[ADR-089 — Domain Event Backbone and Outbound Notification Boundary|ADR-089]],
the notifications of
[[ADR-091 — In-App Notification System for TMS Users (Web and Mobile)|ADR-091]],
and the soft-block + dispatcher-override of
[[ADR-084 — BEWAGON Pre-Work Readiness Checklist and Gate|ADR-084]].

**Phased.** Phase 1 = the package model, scan, manifest, and start-gate. Phase 2 =
the geofence departure alert. The split is **foundation-first, not cost** — the
alert is meaningless until scan/manifest exist, and the alert itself is *cheap*
(see Phase 2: it rides the existing eta-worker). Needs mobile + GPS +
notifications, so saas-only; `iso` keeps Containers (ADR-103) without scanning.

> **Build status (2026-06-20).** Phase 1 **backend + web are built** on branch
> `feat/package-scanning` (both repos, pushed, not merged; migrations `a104pkg` +
> `a104gate` not yet applied). The **mobile load-scan screen (P1-9) is NOT
> implemented** — the driver-facing scan UI in `JOS-TMS-mobile` is still
> outstanding, so the loop is not yet usable end-to-end by a driver. The scan +
> load-manifest + override endpoints exist and are tested server-side; they just
> have no mobile client yet. **Phase 2 (geofence alert) not started.**

## Scope & Phase Map

Where ADR-103 ends, where ADR-104 Phase 1 / Phase 2 begin, and the ADR-087
boundary. **Blue = ADR-103, green = ADR-104 P1, yellow = ADR-104 P2, grey = not
ours (WMS/OMS).**

```mermaid
flowchart LR
    subgraph WMS["Sibling WMS / OMS — NOT TMS · ADR-087"]
        W1["SKU · inventory · contents · putaway"]
        W2["barcode origin"]
    end

    subgraph A103["ADR-103 · Containers + Load Viz · iso + saas"]
        C1["Container = master RTI<br/>m_container"]
        C2["RTI manifest<br/>m_order_location_container"]
        C3["Load-fit 3D viewer<br/>+ bin-picking connector"]
    end

    subgraph K["ADR-104 Phase 1 · saas"]
        K1["Package = order snapshot<br/>m_package"]
        K2["Scan log<br/>m_package_scan"]
        K3["Derived load manifest"]
        K4["Start-gate soft-block<br/>ADR-084 override"]
    end

    subgraph G["ADR-104 Phase 2 · saas"]
        G1["Geofence-exit check<br/>on existing eta-worker"]
        G2["Noti: load_departed_unscanned"]
    end

    W2 -. "external_code · optional seam" .-> K1
    K1 --> K3
    C2 --> K3
    K3 --> K4
    K2 --> K4
    K4 --> G1
    G1 --> G2
    K1 -. "package dims" .-> C3

    class C1,C2,C3 a103
    class K1,K2,K3,K4 p1
    class G1,G2 p2
    class W1,W2 wms
    classDef a103 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a;
    classDef p1 fill:#dcfce7,stroke:#22c55e,color:#14532d;
    classDef p2 fill:#fef9c3,stroke:#eab308,color:#713f12;
    classDef wms fill:#f1f5f9,stroke:#94a3b8,color:#475569;
```

Operational lifecycle — the same colours, following one trip end to end:

```mermaid
flowchart TD
    A["Order created"]:::p1 --> B["Package snapshots written<br/>m_package"]:::p1
    A --> C["RTIs assigned to OrderLocation<br/>m_order_location_container"]:::a103

    B --> D["VRP plan → Load-fit 3D viewer<br/>packs RTIs + package dims"]:::a103
    C --> D

    B --> E["Depot: scan package / container<br/>m_package_scan"]:::p1
    C --> E
    E --> F{"Load scan complete?"}:::p1

    F -- "no" --> H["Soft-block + dispatcher override<br/>noti: load_scan_incomplete"]:::p1
    F -- "yes" --> Go["Start WO · driving_started"]:::p1
    H --> Go

    Go --> I["eta-worker tick · live GPS<br/>existing ADR-089 loop"]:::p2
    I --> J{"Exited depot geofence<br/>+ scan still incomplete?"}:::p2
    J -- "yes" --> K["Noti: load_departed_unscanned<br/>driver + dispatcher"]:::p2
    J -- "no" --> I

    classDef a103 fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a;
    classDef p1 fill:#dcfce7,stroke:#22c55e,color:#14532d;
    classDef p2 fill:#fef9c3,stroke:#eab308,color:#713f12;
```

The Phase 1 → Phase 2 seam is the single edge `Start WO → eta-worker tick`:
everything up to departure is Phase 1 (foundation); the geofence alert is Phase 2
riding the worker that already runs for ETA.

## Context

Operators want to stop trucks leaving with the wrong load. Three capabilities,
now unlocked because the saas product has the driver app (ADR-077), live GPS
(ADR-089), and notifications (ADR-091):

1. **A scannable physical unit** — the customer's box on our truck. ADR-103
   added `Container` (our reusable RTI) but deferred this.
2. **A load manifest + scan** — ADR-087 row 7 already ruled this in-app-scope;
   the only flagged boundary is where the barcodes come from.
3. **A safety net** when a unit is missed — possible now we have live GPS.

### Boundary (ADR-087)
We own the **scan flow, the manifest, and the unit's outer geometry** — never its
inventory/SKU semantics. The WMS seam is one optional field (`external_code`): if
the upstream supplies a barcode we store and scan it; if not, we mint our own. We
never become the source of inventory truth.

### Package is a snapshot, not a master — and that is deliberate
The TMS does **not** keep a package master. A `Package` is created **as part of
an order** and stores a **snapshot** of the box's identity and geometry — exactly
how product lines work today (`OrderProductLine` snapshots name/sku, no live FK
to a product master). Contrast with `Container` (ADR-103), which **is** a master:
the RTI is *our durable reusable asset*; the package is *the customer's box for
this one order*. Master for what we own and reuse; snapshot for what passes
through. This also closes the lifecycle gap — packages exist from order creation,
long before loading, so the manifest is never empty at departure.

## Decision — Phase 1 (package, scan, manifest, start-gate)

### 1. `Package` — snapshot scannable unit (`m_package`)

Tenant-scoped (`GroupScopedMixin` + `AuditMixin`). A child of the order, created
at order time; opaque outer geometry only (contents stay WMS).

| Field | Type | Note |
|---|---|---|
| `package_id` | PK | |
| `group_id` | FK t_group | tenant |
| `order_id` | FK m_order, `CASCADE` | the order it was declared on |
| `order_location_id` | FK m_order_location, `SET NULL`, nullable | destination stop (snapshot binding, like OrderProductLine) |
| `code` | str | our scan code; **minted at creation** (e.g. `PKG-xxxx`) when none supplied |
| `external_code` | str, nullable | customer/WMS barcode — the boundary seam. Scans resolve either code |
| `container_id` | FK m_container, `SET NULL`, nullable | the RTI it rides in, if any |
| `width_cm`/`height_cm`/`depth_cm` | Numeric, nullable | outer dims, **declared by the operator at order entry** (same form as code); optional, feed ADR-103 load-fit when present |
| `weight_kg` | Numeric, nullable | |
| `status` | enum | `registered \| loaded \| delivered \| exception` |
| `notes` | text | |

Uniqueness on `code` is **per tenant** (`uq_package_group_code`) — packages are
hand/intake-sourced, not from the global GenNumber sequence. (Note: ADR-103's
`Container.code` is currently global-unique, matching `VehicleType`; left as-is.)

**Lifecycle.** Created at order creation, or any time before the order is
exercised (a WO exists), via the order editor — same window as adding product
lines. Pure snapshot: editing/deleting a package never reaches back into any
master. A read-only **Packages tracking page** indexes `m_package` across orders
(search by code/external_code, filter by status / order / customer / WO) — a
*view*, not a master CRUD.

### 2. Container is scannable too

`Container.code` (ADR-103) **is** its scan code; add `external_code` to
`m_container` for parity. **Scanning a container resolves to it and marks every
`Package` with that `container_id` as `loaded` in one action** — scan the pallet,
not each box.

### 3. Load manifest (derived, not a new table)

The expected units for a WO are derived: **all `Package` rows whose
`order_location_id` is a stop on the WO**, plus RTIs via the existing
`OrderLocationContainer` manifest (ADR-103). A package inside a manifested
container is covered by that container's scan. Same grain as ADR-103 — a query
over the route's stops, no manifest table.

### 4. Scan events (`m_package_scan`)

Tenant-scoped, append-only. Mobile posts a scanned code; the service resolves it
(`code` or `external_code` → Package or Container) and stamps the unit `loaded`.

| Field | Note |
|---|---|
| `scan_id` PK, `group_id` | |
| `work_order_id` FK | the trip being loaded |
| `scanned_code` | raw string scanned |
| `resolved_type` | `package \| container \| unknown` |
| `package_id` / `container_id` | nullable resolution |
| `scan_kind` | `load` (v1). `delivery` reserved for a later phase — do **not** wire delivery branches in v1 |
| `lat` / `lng` | from device GPS |
| `scanned_at`, audit | driver via ADR-077 |

The scan endpoint **derives `g.group_id` from the driver's ADR-077 token** before
resolving, so the auto-tenant-filter applies and a scanned code can never resolve
to another tenant's unit. Unknown codes are logged (`resolved_type=unknown`) and
surfaced as an exception, never dropped.

### 5. Start-gate enforcement (soft-block)

Load-scan completeness gates `load_end → driving_started` (ADR-087 row 6 stamps).
Incomplete → BEWAGON-style soft block: warn, require a **driver self-override with
reason (+ optional photo)**, logged as an exception (ADR-084 self-confirm
authority). The dispatcher is **not** in the blocking path but receives the new
`load_scan_incomplete` notification (ADR-091) for visibility. Reuses the ADR-084
override mechanism — no new gate engine.

## Decision — Phase 2 (geofence departure alert)

Built after Phase 1. **Value is narrow and specific:** the start-gate already
blocks departure on an incomplete scan, so the geofence net exists to **catch the
case where the gate was overridden but the load was in fact wrong** — and any
truck that leaves the yard without hitting the gate. It is an **alert, not a
block** (you cannot stop a moving truck).

**This rides the existing eta-worker — it is not new infrastructure.** The
worker (`app/services/eta/eval_job.py` → `eta_service.py`) already, every tick:
enumerates tenants and **sets `g.group_id` per tenant** (so the tenant-scoping
concern is already solved — no unscoped worker query), iterates each tenant's
active WOs, pulls the live GPS fix via `GPSClient.get_latest()`, computes ETA, and
**pushes domain events to the outbox** → notifications (ADR-091). The geofence
check is a strict *addition* to that loop, and a **cheap** one:

- The expensive part (per-WO GPS pull + compute + tenant scoping + outbox emit) is
  **already running** for ETA.
- The check itself is a single **haversine** of the live fix against the depot
  centre — reuse `work_order_stop_checkin_service._haversine_m` (the ADR-100
  check-in-radius helper). Cheaper than the ETA route-math already in the loop.
- "Exit" (was-inside → now-outside) needs prior-tick state; the worker **already
  reads the previous-tick blob** (`eta_service` keeps `prev`), so transition
  detection is an available pattern, not new machinery.

On exit-with-incomplete-scan the loop emits a `load_departed_unscanned`
notification to the **driver** ("packages not scanned: …") and the **dispatcher**.

**The one genuinely new data read:** load-scan completeness per active WO (manifest
count vs `m_package_scan`). Cache it per WO and refresh on scan, so the tick stays
cheap.

**The one unresolved design input — the depot geofence centre.** ADR-100's radius
is per *customer stop*, not a yard. Phase 2 must first define the depot geofence
(office lat/lng + configured radius? first-stop-departure semantics?) — see Open
Questions. This is the gating unknown for Phase 2, and the real reason it follows
Phase 1 — *not* worker cost.

## Consequences

- The "box on the truck" becomes first-class as an **order snapshot**, with no
  package master to maintain and no inventory coupling — `external_code` is the
  only (optional) WMS seam.
- Phase 1 ships real load verification (scan + manifest + start-gate) entirely on
  existing spines; the only genuinely new tables are `m_package` and
  `m_package_scan`.
- ADR-103's load-fit viewer gains real package geometry to pack when dims are
  present (today it packs RTIs only).
- Phase 2 is an *addition to the existing eta-worker loop* (a haversine + one
  cached scan-completeness read), not new infrastructure — its only gating unknown
  is the depot-geofence centre. It can be cut or deferred without touching Phase 1.

## Non-Goals (deferred)

- **Piece/SKU-level scan, putaway, inventory truth** — WMS, out (ADR-087).
- **Delivery-side scan + proof-of-delivery reconciliation** — `scan_kind` reserves
  `delivery`; not wired in v1.
- **A package master / catalog** — packages are order snapshots, never master data.
- **Hard blocking / immobilisation** — soft-block + alert only.

## Open Questions

- ~~**Package dims/weight source**~~ — RESOLVED (2026-06-20): **declared by the
  operator at order entry**, in the same editor as the package code/external_code.
  Optional per package; feeds ADR-103 load-fit when present.
- ~~**Start-gate override authority**~~ — RESOLVED (2026-06-20): **driver
  self-override** (reason + optional photo), per ADR-084 self-confirm. Dispatcher
  is notified, not gating.
- **Offline scan buffer + sync** (ADR-087's noted question) — depot scans may be
  offline; queue locally, reconcile on reconnect (reuse the offline-stops pattern).
- **(Phase 2) Depot geofence center** — office lat/lng + radius, or "first-stop
  departure" semantics. Must be settled before Phase 2 starts.
- **(Phase 2) Geofence exit hysteresis** — distance/dwell debounce so yard
  shuffling doesn't false-fire (reuse ADR-100 radius + a small exit-debounce).
