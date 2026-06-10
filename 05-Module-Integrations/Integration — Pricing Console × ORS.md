# Integration — Pricing Console × ORS

#integration #module/pricing-console #module/external/ors #status/active

> How [[Pricing Console — Overview|Pricing Console]] talks to OpenRouteService for distance, duration, and polylines. Reuses the existing `ORSClient` at `app/transport/ors_client.py` and the directions-proxy pattern from `planning_service.py`. No new ORS integration code — just a new caller.

## Purpose

Each trip in a [[Pricing Scenario]] needs road-network-accurate distance and duration to feed the cost stack ([[Integration — Pricing Console × Cost Ledger]]). The FE also needs the encoded polyline to render the trip's route on the map. ORS provides both in one `/v2/directions` call.

V1 uses **directions only**. The matrix and optimization endpoints are reserved for VRP integration (later).

## Reuse — Existing Components

The infrastructure is already in place from [[Planner Console]]:

| Component | Path | What it does |
|---|---|---|
| `ORSClient` | `app/transport/ors_client.py` | Singleton HTTP client with `.directions()` and `.matrix()` methods |
| `planning_service.directions_proxy` | `app/services/planning_service.py:151` | Service-layer wrapper returning `{polyline, distance_m, duration_s}` |
| `mapLoader` + Google Maps `decodePath` | `tms-2-web/src/app/libs/mapLoader.ts` + Planner usage | FE decodes the encoded polyline string into `LatLng[]` |

The Pricing Console adds **one new endpoint** that wraps the existing directions call with pricing-specific input/output shape — no new ORS plumbing.

## Endpoint — Route a Trip

```
POST /pricing/scenarios/route
Body:
{
  stops: [
    { lat: number, lng: number },
    { lat: number, lng: number },
    ...
  ],
  vehicle_profile: "driving-hgv" | "driving-car",   // default 'driving-hgv'
}
→ 200
{
  polyline: string,    // ORS-encoded polyline
  distance_m: number,
  duration_s: number,
}
```

Backend:

```python
def route_trip_for_pricing(stops, vehicle_profile='driving-hgv'):
    if len(stops) < 2:
        raise ValidationError("Trip needs at least 2 stops")
    coords = [[s['lng'], s['lat']] for s in stops]   # ORS wants [lng, lat]
    client = ORSClient(...)                          # singleton, configured at app init
    return client.directions(coords, profile=vehicle_profile)
```

Coordinate ordering note: ORS uses `[lng, lat]` not `[lat, lng]`. The existing client docstring already calls this out — this endpoint follows the same convention and translates from the FE's `{lat, lng}` shape on the way in.

## Vehicle Profile Selection

ORS exposes multiple routing profiles. V1 uses two:

- `driving-hgv` — heavy goods vehicle. Default for trucks. Honours truck restrictions (height, weight, no-truck zones).
- `driving-car` — passenger vehicle. For light fleet (pickups, vans, motorcycles that the truck profile would over-restrict).

Profile selection is per-trip, derived from the chosen `vehicle_ref`:

| Vehicle type category | Profile |
|---|---|
| 4-wheeler, 6-wheeler, 10-wheeler, 18-wheeler, trailer | `driving-hgv` |
| Pickup, van, motorcycle | `driving-car` |

The mapping is read from a small lookup on the VehicleType (`routing_profile` enum column — may need adding if not present). If absent on a type, default to `driving-hgv` (the safer choice — over-restricts rather than under-restricts).

## Caching Policy

Polylines and route metrics for a given `(coords, profile)` tuple do not change unless the road network changes. ORS calls are not free (rate limits, latency, cost on paid tiers), so caching makes sense.

V1 caching shape:

- **Cache key:** `sha256(json.dumps(coords) + profile)`.
- **Cache value:** the full response payload `{polyline, distance_m, duration_s}`.
- **Backing store:** in-memory LRU at the service level, sized for ~10k entries. No Redis dependency in V1.
- **TTL:** 30 days. Road networks change slowly; cache expiry is a safety valve, not a critical correctness mechanism.
- **Invalidation:** none in V1. Cache entries naturally evict via LRU. If a road network change is suspected, restart the app process (clears the in-process cache).

V2 may upgrade to a Redis-backed cache shared across app instances. The cache key shape is forward-compatible.

## Error Handling

ORS calls go through the existing `ORSClient` which already raises `OuterServicesError` on:

- `requests.exceptions.RequestException` — network failure, timeout, DNS error.
- HTTP non-200 — `f"ORS directions returned {status}: {body[:200]}"`.
- Malformed response — `f"Unexpected ORS directions response: {error}"`.

The pricing route endpoint propagates `OuterServicesError` unchanged. The FE handles it as follows:

1. Trip's route is cleared (`route = null`).
2. Inline banner on the trip card: "Routing unavailable — please retry. ORS error: {message}."
3. Compute endpoint excludes the trip from scenario totals (per [[Integration — Pricing Console × Cost Ledger]] "Trip with no route computed yet" edge case).
4. Save button is disabled until all trips in the scenario have successful routes.

There is no **degrade to straight-line distance** in V1. Cost based on as-the-crow-flies distance would systematically underestimate; we prefer "no number" to "wrong number." The FE makes this clear.

Retry: the FE may offer a "Retry routing" button per trip. Each retry is a fresh ORS call (no cache short-circuit on previous failures).

## Coordinate Translation

The console accepts user-friendly `{lat, lng}` shapes in all its endpoints and FE state. ORS-shape `[lng, lat]` arrays are confined to:

- The body of the call to `ORSClient.directions(coords, ...)` inside the service layer.
- The internal polyline encoding (ORS returns a Google-Maps-encoded polyline; the FE decodes it back to `LatLng[]`).

Anywhere else, lat-lng order applies. The translation is one line of code in the service layer and is the only place this conversion happens.

## ORS Instance — Operational

The console reuses whatever ORS instance Planner Console is already pointed at. Two options exist:

| Option | Pros | Cons |
|---|---|---|
| Public `api.openrouteservice.org` | Zero infrastructure; works out of the box | Rate-limited (40 req/min on free tier); usage caps; some profiles restricted; external dependency |
| Self-hosted ORS Docker | No rate limits; full profile/data control; offline-capable | Requires hosting the OSM data, ~50 GB; ops effort to keep current |

V1 stays with whatever planner uses (likely public for development; production may be self-hosted). This is an ops-team decision, not a console-design one. The integration code is identical either way — only `ORS_BASE_URL` and `ORS_API_KEY` change.

## Rate Limiting

The console can hit ORS more frequently than the planner: an operator playing with scenarios might trigger 5–10 route calls per minute (each trip in each scenario). For the public free tier (40 req/min), one user can saturate the quota during heavy use.

V1 mitigations:

- **Caching** (see above) — the same coord set + profile resolves from cache without an ORS call.
- **FE debouncing** — adding a stop triggers route recompute, but the FE debounces by 500ms so a fast typer doesn't fire 5 calls in 2 seconds.

V1 does **not** add explicit rate limiting or backpressure on the BE. If the public tier becomes a bottleneck, ops swaps to self-hosted; no console code change.

## Future — VRP Integration

Once VRP arrives, the integration grows but does not change shape:

- **Matrix endpoint** — `POST /pricing/scenarios/matrix` wrapping `ORSClient.matrix(coords)` for pairwise distance/duration. The VRP solver consumes this.
- **Optimization endpoint** — `POST /pricing/scenarios/optimize` for auto-sequencing stops within a trip. Removes the V1 "manual stop ordering" limitation.
- **Service time per stop** — currently deferred; VRP arrival is when this becomes meaningful.

These all sit alongside the V1 `/route` endpoint without superseding it.

## What This Integration Does Not Do

- **Does not modify ORS configuration.** Reuses existing client and config.
- **Does not implement geocoding.** Free-text address → coordinates is out of scope for V1; users drop on map or pick from registered refs (customers/yards).
- **Does not call ORS optimization (auto-sequence) in V1.** Deferred to VRP.
- **Does not call ORS matrix in V1.** Deferred to VRP.
- **Does not handle traffic-aware routing.** ORS provides static road-network distance/duration; "real" traffic-aware ETA is out of scope.
- **Does not persist routes.** Polylines live in scenario state (FE) and the saved Quotation's `scenario_json` (per [[Integration — Pricing Console × Order Management]]). No separate route table.

## Related

- [[Pricing Console — Overview]]
- [[Pricing Scenario]]
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]
- [[Integration — Pricing Console × Cost Ledger]]
- [[Integration — Pricing Console × Order Management]]
- [[Planner Console]] — first ORS consumer; same client, same polyline pattern
- [[VRP Module]] — future matrix + optimization consumer
- `app/transport/ors_client.py` — existing singleton client
- `app/services/planning_service.py` — existing `directions_proxy` pattern
