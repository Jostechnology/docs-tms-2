# ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface

#decision #module/work-order #module/driver #status/active

## Status

Active. **Resolves the open item in [[ADR-076 — Driver Mobile App Flow on TMS v2]] §6** ("The standalone GPS service host is being migrated … the GPS service is rebuilt separately"). ADR-076's driver-flow decisions are unchanged; this ADR rebuilds the GPS service's internals (route reconstruction + storage) and introduces a routing-engine abstraction shared with the [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]] / [[ADR-085 — Pricing Calculator Suite — Suggested Price, Simulators, and Persisted Rate Cards]] and VRP routing consumers.

> **In progress 2026-06-07** (code on branch `gps-osrm-integration` in `tms-2`, `vrp`, `tms_gps_service`; not merged). Mobile host fix shipped (`saas-mobile` commit `a459da4`). OSRM server provisioning, the `ROUTING_PROVIDER=osrm` cutover, and end-to-end testing are pending — everything defaults to ORS / Firestore so nothing changes until the env flags are flipped.

## Context

Three problems, one service.

**1. The driver route polyline is inaccurate.** The GPS service reconstructed the driven path by calling ORS `/v2/directions` over the accumulated GPS points with `radiuses:[-1]`. ORS directions is a *routing* API — it computes the optimal route that must pass through each coordinate as a mandatory waypoint. Fed a noisy GPS breadcrumb trail it either snakes through every jittery point or, when points are sparse, draws an optimal A→B that ignores the road actually driven. ORS has **no map-matching endpoint**. The result on screen was straight lines / wrong roads, not the real route.

**2. Route reconstruction was slow and unbounded.** `save_gps_batch` re-read *all* stored points and re-ran ORS directions on the whole growing trail **on every batch**. Cost grew with trip length (re-reads + re-routes), and once a trip exceeded the ORS directions waypoint cap the call failed outright with no fallback. This is the "too many driver locations → route calculation takes forever, unlike a simple point-A-to-B delivery route" pain carried over from the legacy TMS.

**3. Storage economics and lock-in.** History was stored in Firestore as **one document per GPS point**, and the reconstruction path read the entire points collection on every batch. Firestore bills per document read+write, so continuous GPS over a long trip is needlessly expensive (thousands of writes + repeated full-collection reads), and Firestore offers no spatial/time-range queries. There was no seam to migrate off it.

Constraints that shaped the decision:

- **One routing profile.** Operations route on `driving-car` only; truck (`driving-hgv`) constraints are not used in practice (the Pricing Console default was HGV but is treated as car-equivalent). This removes the only reason to prefer a truck-aware engine.
- **ORS must remain available as a fallback.** ORS is currently stable and also serves Pricing Console + VRP matrix/directions. Any new engine must be switchable back to ORS instantly if it has trouble.
- **The web does not consume live GPS yet.** Today the front-end fetches a pre-defined route polyline and draws it; there is no live-driver layer reading Firestore. So changing how/where the polyline is produced is low-risk, provided the polyline is still fetchable from an endpoint.

## Decision

### 1. Map matching via OSRM, not routing via ORS

Route reconstruction moves to **OSRM `/match`** (HMM map matching) — the correct tool for snapping a GPS trace to the road network. A new `route_matcher` module:

- Filters fixes noisier than `GPS_MATCH_ACCURACY_MAX` (default 50 m) so jitter can't drag the line onto the wrong road.
- Sends per-point search `radiuses` derived from reported accuracy and `timestamps` to aid the matcher; uses `tidy=true` and `gaps=split`.
- **Chunks** the trace into `GPS_MATCH_CHUNK` (default 100) coordinate segments with a one-point overlap, so traces of any length work under OSRM's default `--max-matching-size` (100) **without reconfiguring the server**, and cost grows linearly. A chunk that fails to match degrades to a straight line for *its own span* only.
- Downsamples to `GPS_MATCH_MAX_POINTS` (default 2000) to bound total work on very long trips.
- Returns an encoded polyline at precision 5 (matching ORS's encoding, so the front-end decoder is unchanged), plus distance.

`raw_polyline` (straight segments through the points) is the graceful fallback when OSRM is unreachable, so the caller always gets *some* line.

### 2. Reconstruction is lazy and cached, not per-batch

`POST /gps/batch` now **only persists points + the latest position**. The matched polyline is computed **on demand** via a new endpoint:

- `GET /gps/track/{work_order_id}` — returns the cached matched polyline, or computes it (match → cache) on a miss; `?refresh=true` forces recompute. Response: `{ polyline, distance, speed, source }` where `source ∈ {cache, matched, raw, none}`.
- `GET /gps/latest/{work_order_id}` — latest position, added so consumers never need to read the store directly.

This removes the quadratic per-batch re-read/re-route entirely. **Contract change:** the polyline is no longer written to Firestore `gps_history/{wo}.polyline` on every batch; consumers fetch `GET /gps/track/{wo}`. (Safe today — no live consumer reads that field.)

### 3. Routing-engine abstraction with an env kill-switch

Both `tms-2` and the `vrp` service gain a provider seam exposing the same contract:

```
directions(coords, profile) -> { polyline, distance_m, duration_s }
matrix(coords, profile)     -> { distances: [[m]], durations: [[s]] }
```

- **`tms-2`**: `app/transport/osrm_client.py` (OSRM `/route` + `/table`) + `app/transport/routing.py::get_routing_provider()`. The Pricing Console and planning callers go through the factory instead of `ORSClient._instance`.
- **`vrp`**: `services/compute_route_helper/routing_provider.py` (`distance_matrix` via OSRM `/table` with `sources`/`destinations`; `route_geometry` via OSRM `/route`). `matrix.py` and `vrp.py` delegate to it; the ORS code path is byte-identical to before.

Selection is `ROUTING_PROVIDER=ors|osrm` (**default `ors`**). OSRM returns `null` for unroutable matrix pairs, normalised to `NaN` so the VRP's existing haversine fallback still fires. Flipping back to `ors` is the instant kill-switch.

### 4. GPS storage behind a `GpsStore` interface

A `GpsStore` ABC (`save_points / get_points / save_track / get_track / save_latest / get_latest`) with two adapters selected by `GPS_STORE=firestore|mysql` (**default `firestore`**):

- `FirestoreGpsStore` — the current layout, refactored behind the interface (kept as a fallback).
- `MySQLGpsStore` — `gps_point` / `gps_track` / `gps_latest` tables via SQLAlchemy Core. The point table is a wide, append-only events table keyed by `(work_order_id, ts)` — deliberately **Timescale-shaped**, so a future move to a TimescaleDB hypertable (or PostGIS) is close to 1:1. Bulk insert, per-row storage, plain SQL reads — no per-document billing.

GPS history is append-only and not relationally entangled, so a later MySQL→Timescale migration is a background bulk-copy + one adapter swap. Keeping the interface now is the cheap insurance.

### 5. Mobile host

`gps_batch_manager.dart` / `background_service.dart` point at the real host `https://gps-tms.jostechnology.co.th/gps` (was the ADR-076 §6 placeholder), `--dart-define=GPS_URL` overridable. Payload contract (`/gps/batch`, `/gps/latest`) is unchanged.

## Alternatives considered

- **Valhalla instead of OSRM.** Valhalla's Meili matcher is more robust on noisy GPS and has first-class truck costing. Rejected as the consolidation engine because we route car-only, OSRM's `/table` matrix is faster for the VRP, and OSRM is lighter to operate. Revisit if truck constraints ever become real.
- **Keep ORS, add only map matching.** ORS has no map-matching endpoint, so this is impossible without a second engine anyway. Given a second engine is required, OSRM also subsumes ORS's `directions`/`matrix`, enabling eventual single-engine consolidation.
- **ORS `/v2/snap`.** Snaps individual points to the nearest road but does not reconstruct the travelled path between them — insufficient.
- **Stay on Firestore, just fix the access pattern.** Decoupling match from ingest (decision 2) already removes most of the cost on Firestore. The `GpsStore` interface is added regardless so the store can change later without another rewrite; defaulting to Firestore keeps the change low-risk.
- **Raise OSRM `--max-matching-size` instead of chunking.** Reconfiguring the server works but couples correctness to deploy config and still has an upper bound. Chunking is robust against any trace length on a default server.
- **Reconfigure once at trip end only.** Considered computing the polyline solely on WO completion. Lazy+cached `GET /track` is a superset (works mid-trip and at end) at no extra cost, so it was preferred.

## Consequences

- **The route on screen follows real roads** and long trips no longer hang or fail — matching is chunked, linear, lazy, and cached.
- **Two engines can run in parallel** during cutover; ORS stays the default and the instant fallback. Eventual goal: validate OSRM `/table` + `/route` against ORS on real quotes/plans, then retire ORS for one engine.
- **A new endpoint contract** (`GET /gps/track`) replaces the implicit Firestore-document polyline. Any future consumer must use the endpoint.
- **Tradeoff — operational surface grows**: a self-hosted OSRM (Thailand OSM extract, car profile) must be provisioned and kept built, and a MySQL/Timescale instance when the store flips. Both are behind env flags so they can be adopted independently and rolled back.
- **Tradeoff — first `GET /track` after a long trip pays the match cost** (sequential chunk calls), then it is cached. Acceptable; can be precomputed at WO completion later if needed.
- **Not yet verified end-to-end.** Code is syntax-checked only; OSRM match quality (radius/accuracy tuning, chunk stitching seams) and the MySQL adapter need a live test pass before the `osrm`/`mysql` flags are turned on in production.
