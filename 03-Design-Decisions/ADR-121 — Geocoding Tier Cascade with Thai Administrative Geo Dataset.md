# ADR-121 — Geocoding Tier Cascade with Thai Administrative Geo Dataset

#decision #module/order-mgmt #module/work-order #module/vrp #status/proposed

## Status

Proposed — 2026-07-23 (owner-decided in discussion: coordinates stay NOT NULL, cascade = pin → parser/dataset gate → geocoder provider → admin-centroid fallback; the geocoder is a swappable provider layer, never load-bearing).

**Relies on [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]]** — the `lat`/`lng` NOT NULL invariant on the checkin-target chain is **upheld, not relaxed**. Nullable coordinates were considered and rejected: they would exercise unguarded paths (check-in haversine), drop stops from ETA, and tax every consumer with NULL guards forever. `is_ambiguous` keeps its meaning (check-in tolerance); this ADR adds a *distinct* concept, `coords_approximate` (routing precision).

**Extends [[ADR-095 — Pricing Console Scenario Commit]]** — `OrderLocationPurpose.AD_HOC` (coordinate-only stop, `customer_location_id` NULL) becomes reachable from general order creation, not only the Pricing Console spot commit.

**Follows the provider pattern of [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]]** — geocoding gets the same abstraction the routing engine got: an ABC + env-selected implementation, no concrete provider in call sites.

Relies on [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] (new columns snapshot like the rest) and [[ADR-114 — Dual-Locale User-Facing Messages]] (all new guards carry codes). Resolves the Unplanned-Topics item *"Thai administrative geo dataset — address → approximate coords for unroutable stops"*.

## Context

The PO needs orders opened **without a CustomerLocation** — an address typed at order time, no master record. Mechanically the snapshot model already allows it (`AD_HOC` purpose; spot-mode lines accept inline-coord stops today), but the stop still needs coordinates: ADR-060 made `lat`/`lng` NOT NULL, and a stop without them cannot enter the VRP travel matrix, receive an ETA, or host a check-in. The current last-resort behavior (VRP `split_coordless` guard: exclude-with-warning) is defense-in-depth, not UX.

Addresses are a single free-text string — no province/อำเภอ/ตำบล columns exist anywhere (only Garage has structured address). The only geocoding today is `/api/geocode/forward` hard-wired to the Google Maps client, and the solver repo carries a Bangkok-only district table (50 khet, RapidFuzz-matched against `location_detail`) used solely for the traffic-speed model. External geocoders — Google *and* any self-hosted OSM-based one — fail routinely on valid Thai addresses (sparse house-number coverage, `99/1 หมู่ 4` conventions), so a geocoder can never be a gate: a miss usually means a map-data gap, not a bad address.

## Decision

### 1. Coordinates remain NOT NULL; precision becomes metadata

`CustomerLocation.lat/lng` and `OrderLocation.lat/lng` stay NOT NULL. New columns on both (OrderLocation snapshots them per ADR-009):

- `coords_approximate BOOL NOT NULL DEFAULT FALSE` — coords are an admin centroid, not a real pin. Distinct from `is_ambiguous` and never widens check-in tolerance on its own.
- `geocode_precision ENUM('exact','street','tambon','amphoe','province') NOT NULL DEFAULT 'exact'` — the tier that produced the coords.
- `geocode_source VARCHAR` nullable — provider name or `dataset` / `operator`.

### 2. Thai administrative reference dataset (tier-3 floor)

Tenant-independent master tables `m_geo_province` → `m_geo_amphoe` → `m_geo_tambon` keyed by TIS-1099/DOPA codes (`CC` / `CCAA` / `CCAATT`), each row with Thai+English name, postcode(s), and centroid `lat`/`lng`. Seeded by `flask seed-geo` from a **vendored** merged file (`seeds/thai_admin_geo.json`, ~1.1 MB) built offline from **kongvut/thai-province-data** (MIT; 77/930/7,452 rows; the only ready-made JSON with tambon centroids — but its province ids are sequential, NOT DOPA codes; the merge remaps via the CCAA prefix) back-filled with the precomputed `center_lat/lon` from **HDX COD-AB Thailand** ADM3, with amphoe/province centroids derived as the mean of child tambons. Residue after backfill: 36 tambons + 2 municipal amphoe oddities without coords — the parser degrades those a level rather than failing. The lookup is in-process MySQL — offline, deterministic, cannot be down.

### 3. Address parser + structure gate (the only hard gate)

The parser is an **in-house hierarchical matcher against the dataset itself** (`geo_admin_service`): province first (constrains amphoe candidates), then amphoe, then tambon; marker-prefixed forms (จ./อ./ต./เขต/แขวง, Bangkok aliases incl. กทม.) beat bare-substring hits, longest name wins, 5-digit postcode narrows candidates when names are absent. No new dependencies — the thaiaddress CRF remains a future upgrade if matcher recall proves insufficient. It cuts province/amphoe/tambon/postcode out of the free-text address and validates them against the dataset. This is the *only* rejection point in the cascade, and it is deterministic and explainable:

- resolves to a real admin hierarchy → proceed, centroid in hand
- names an amphoe that doesn't exist in that province, or yields no admin level at all → reject with `GEO_ADDRESS_UNRESOLVED` / `GEO_ADMIN_MISMATCH` (dual-locale, ADR-114)

Minimum acceptable level: **amphoe** (province-only centroids can be ~50 km off; see Consequences → open point).

### 4. Geocoder provider abstraction (tier-2, swappable, never load-bearing)

A `Geocoder` ABC in `app/transport/geocoding.py`, mirroring the ADR-086 routing abstraction:

```python
class Geocoder(ABC):
    def forward(self, address: str, *, structured: GeoAdminParts | None = None) -> GeocodeResult | None
# GeocodeResult: lat, lng, precision, formatted_address, provider
```

- Implementations: `GoogleMapsGeocoder` (wraps the existing client) and `NominatimGeocoder` (new; **structured queries** — tambon→city, amphoe→county, province→state — which outperform freeform Thai against OSM).
- Selection by env `GEOCODE_PROVIDER=google|nominatim` (+ optional ordered fallback chain `GEOCODE_FALLBACK`), resolved by a `get_geocoder()` factory. **No call site imports a concrete provider** — the `/api/geocode/forward` controller and the cascade consume the ABC only, so swapping (or adding Longdo, Photon, …) is config + one new class.
- A provider result is **cross-checked against the parse**: until polygons exist, containment is proxied by distance to the parsed admin centroid (30 km for a tambon-level parse, 60 km amphoe, 150 km province) — a hit outside the radius is distrusted and falls through to the centroid.
- Any miss, timeout, or provider outage falls through silently to tier 3. The geocoder can improve precision; it can never block a flow.
- The ABC + `GoogleMapsGeocoder` shipped with Phase 2. Phase 3 adds `NominatimGeocoder` + the self-hosted container: Nominatim lives in its **own sibling repo** (`../nominatim`, mediagis image, Thailand Geofabrik extract, joined to the shared `tms-2` docker network) — same pattern as the VRP solver repo. The client tries the **structured query first** (`street` = the parser's post-admin remainder, `city`/`county`/`state` = tambon/amphoe/province, `postalcode`), falling back to freeform; a structured query without a street part is skipped outright since an admin-only hit adds nothing over the dataset centroid.

### 5. The cascade

On CustomerLocation save and on ad-hoc order-stop entry:

1. **Operator pin** (map click / manual lat,lng) → `exact`, skip everything else.
2. **Parse + dataset gate** (§3) → reject only here; otherwise admin hierarchy + centroid in hand.
3. **Provider geocode** (§4, structured, cross-checked) → `street`-level coords.
4. **Centroid fallback** → tambon (else amphoe) centroid, `coords_approximate=true`.

Precision order is pin > provider > centroid; execution order is parse → geocode → fallback (the centroid is computed in step 2 anyway, so step 4 is free).

### 6. Ad-hoc stops in general order creation

Ad-hoc stops (`purpose=AD_HOC`, `customer_location_id` NULL) become reachable from the normal order page, with the FE offering the same pin-picker map as the CustomerLocation modal plus (Phase 2) address-only entry through the cascade. Scope per line mode:

- **Spot lines** — ad-hoc stops at create time (the ADR-095 path, now surfaced in the UI).
- **Quotation lines** — no create-time ad-hoc: their stops are snapshots of the *priced* Service stop sequence, and injecting unpriced stops would silently change the quoted scope. They gain ad-hoc capability through the post-create append endpoint (`add_order_location`), which accepts a coordinate-only stop on any non-cancelled line (append-only per ADR-024).

Ad-hoc stops never write back to customer masters automatically (promotion to CustomerLocation is a separate, explicit action — out of scope here).

### 7. Planner / VRP semantics

An approximate stop enters the travel matrix at its centroid and is **flagged** — rendered distinctly on planner maps, its pin draggable so the dispatcher's correction re-runs the cascade at `exact`. The `split_coordless` exclude-with-warning guard (`VRP_OL_NO_COORDS`) remains as last-resort defense for drifted data, but under this ADR it should never fire for well-formed input. `coords_approximate` is ignored by check-in geofencing; if an approximate stop also needs wide check-in tolerance the operator sets `is_ambiguous` as before (ADR-060 machinery unchanged).

## Consequences

- **Phasing.** Phase 1 — ad-hoc stops in order creation + FE pin picker (no geo infra; nearly pure FE since the spot path exists). Phase 2 — dataset tables + seed CLI + parser + new columns + cascade. Phase 3 — `NominatimGeocoder` + self-hosted container (Thailand Geofabrik extract ~308 MB PBF; ~4–8 GB RAM, tens of GB disk, structured-query mode). Phases 1 and 2 ship without any new container.
- Migration: three `m_geo_*` reference tables + three columns on CustomerLocation and OrderLocation (backfill `exact` / `FALSE` for existing rows).
- The same dataset later powers import validation ("address names a district that doesn't exist") and generalizing the solver's Bangkok-only traffic matcher — both out of scope here.
- Dataset licensing: kongvut MIT, HDX humanitarian-open — both fine for internal lookup; freshness reviewed at seed time, re-seed is idempotent by DOPA code.
- **Open point:** whether amphoe-level centroids are acceptable for routing or the gate should demand tambon; and whether `coords_approximate` stops should get automatic service-time padding in the solver. Decide when Phase 2 lands.
- The FE shows approximate pins distinctly and surfaces them for correction (AmbiguousLocationReview is the existing pattern to follow).

## Related

- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — NOT NULL invariant + `is_ambiguous`, both unchanged
- [[ADR-086 — GPS Map Matching, Routing-Engine Abstraction, and GPS Storage Interface]] — the provider-abstraction pattern this copies
- [[ADR-095 — Pricing Console Scenario Commit]] — origin of `AD_HOC` purpose
- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] · [[ADR-114 — Dual-Locale User-Facing Messages]]
- `00-Systems/Unplanned Topics and Remaining Decisions.md` — the deferred item this promotes
