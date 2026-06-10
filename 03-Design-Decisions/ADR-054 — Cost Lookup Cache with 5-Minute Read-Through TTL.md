# ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL

#decision #module/cost-ledger #module/work-order #module/billing #status/proposed

## Status

Proposed. Establishes a uniform read-through cache layer in front of slow-changing cost-lookup data — [[Cost Rule]], [[Subcontractor Rate]], [[Price Rule]], [[Driver Rate]], [[Vehicle Type]] defaults, and the resolved per-[[Vehicle]] override overlay — to absorb the read amplification of planning-time cost estimation. Concretises [[ADR-002 — Compute on Read, Cache When Needed]] for the cost domain specifically.

## Context

The system is cost-oriented. A single planner session — drafting trips, swapping vehicles, comparing in-house vs sub-contract — re-reads the same handful of rate / rule rows tens to hundreds of times. Today every read hits the database. The same pattern repeats during quotation pricing, AP draft preview, and any "what would this cost" UX.

Three properties make this a clean caching target:

1. **Slow-changing.** Cost rules and rates are time-versioned and immutable per [[ADR-001 — Close and Replace, Never Mutate]] — a row is never mutated, only superseded by a successor with `effective_from` set to the cutover. The "active set as of date D" only changes when the operator explicitly opens a new rule.
2. **Hot-read in exploratory paths.** Planning is a sit-and-contemplate workflow. Operators sketch, swap, undo, swap again. Each iteration re-resolves cost. Driver salary share, vehicle CPK defaults, fuel LPK, sub-contract per-trip rates — all of these are touched repeatedly across one session.
3. **Cold-read where staleness matters.** Paths where the cost is being *recorded* — not previewed — already do their own DB read inside the same transaction that writes [[Cost Event]] rows or freezes a [[Subcontractor Bill]] line. WO close, AP issue, [[Customer Invoice]] issue, the `commit_trips` planner-to-WO bridge, and the per-WO cost recompute that runs at close time are all in this category.

So the read amplification we want to absorb is the *planning / preview* amplification, not the *posting* read. The posting read can stay uncached without losing anything, and that detail is what makes a generous TTL safe.

The previous-system equivalent (no cache) made the planner page feel like a database stress tool every time someone opened it. A naive "cache forever and bust on write" approach would invert the problem — fast reads, but every code path that closes-and-replaces a rule has to know which keys to invalidate, across every app instance, forever. Miss one and the planner quotes a stale rate the operator can't see is stale. Mid-ground: a TTL short enough that staleness self-heals before anyone consequential acts on it.

Five minutes is the chosen TTL. Justification:

- A planner session is minutes long; within one session a 5-minute window is "as good as fresh" for the same operator.
- Rate edits are rare (operator-side discipline per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] and [[ADR-007 — PriceRule Mirrors CostRule]]). The probability that rate R is edited *and* an operator quotes against R within the same 5-minute window is small.
- The paths where staleness would cause an actual posted error (commit, AP issue, WO close) bypass the cache. So the worst case is "planner sees old number for ≤5 minutes" — visible before commit; impossible to leak into a CostEvent or BillLine.

## Decision

**A uniform service-layer read-through cache fronts cost-lookup queries with a 5-minute TTL, backed by the existing Redis service (`app/services/cache_service.py`). All lookups in the table below pass through this layer; all posting paths bypass it.**

### Scope — What Is Cached

| Lookup | Cache key | Returns |
|---|---|---|
| Active [[Cost Rule]] set for an entity | `cost_rule:{entity_type}:{entity_id}:{date}` | list of CostRule rows active on `date` |
| Active [[Subcontractor Rate]] for `(sub, vehicle_type)` | `sub_rate:{sub_id}:{vt_id}:{date}` | the open SubcontractorRate or None |
| Active [[Price Rule]] for a customer scope | `price_rule:{customer_id}:{lane_key}:{date}` | the resolved PriceRule |
| Active [[Driver Rate]] for `(driver, scope)` | `driver_rate:{driver_id}:{scope_key}:{date}` | resolved DriverRate |
| [[Vehicle Type]] defaults | `vehicle_type:{vt_id}` | LPK, fuel_type_id, capacity, axle_count |
| [[Vehicle]] effective overlay | `vehicle_effective:{vehicle_id}` | resolved LPK / fuel / capacity per [[ADR-044]] |
| [[Cost Per Km]] active bucket per (vehicle, classification) | `cpk:{vehicle_id}:{classification}:{date}` | active CPK row |

Actual key shape is `cost_rule:{entity_type}:{entity_id}:{date}` etc. — no tenant prefix; the platform is single-tenant per [[ADR-031 — Multi-Tenancy via group_id on Tenant Data]] (superseded).

### Scope — What Is Not Cached

The following reads always hit the database:

- Any read that occurs inside a transaction that will write a [[Cost Event]], a [[Customer Invoice]] line, a [[Subcontractor Bill]] line, a [[Payment]], or a [[Credit Note]].
- The per-WO cost recompute triggered at WO close ([[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]]).
- The eligible-WOs query for AP draft creation.
- Audit / history queries that resolve "as of past date" further than the rolling 5-minute window (these go straight to DB; the cache is implicitly today-anchored).

A simple convention enforces this: the cached helpers live in a `cost_cache` service module; the uncached path is a direct repository call. A function never calls both for the same lookup — it picks one based on whether it's previewing or posting.

### TTL

Default 5 minutes (300 seconds). Configurable per key namespace via env var (e.g. `COST_CACHE_TTL_SUB_RATE`) for tuning, but a single global default is the starting state. No per-call override — call sites either use the cache or they don't.

### Invalidation

TTL is the primary eviction mechanism. Self-healing within 5 minutes is the contract.

Explicit invalidation is added only where the same operator can plausibly trip on their own staleness:

- When a service closes-and-replaces a Cost Rule / Sub Rate / Price Rule / Driver Rate, it busts the matching key for the affected entity *after* the DB commit succeeds.
- When a Vehicle's per-vehicle override is updated, bust `vehicle_effective:{vehicle_id}`.
- When a Vehicle Type default is updated, bust `vehicle_type:{vt_id}` and any `vehicle_effective:*` keys for vehicles that inherit from it (cheap to do; small fan-out).

Cross-instance coherence is provided by Redis natively — explicit busts affect every worker and every app instance at once. The 5-minute TTL remains the upper bound on staleness should a bust be missed in code review.

### Implementation

A new `cost_cache` service module wraps the existing `app/services/cache_service.py` Redis helpers (`get`, `setex`, `delete`) with one function per cached lookup:

```
cost_cache.get_active_cost_rules(entity_type, entity_id, as_of_date)
cost_cache.get_active_sub_rate(sub_id, vt_id, as_of_date)
cost_cache.get_active_price_rule(customer_id, lane_key, as_of_date)
cost_cache.get_active_driver_rate(driver_id, scope_key, as_of_date)
cost_cache.get_vehicle_type(vt_id)
cost_cache.get_vehicle_effective(vehicle_id)
cost_cache.get_active_cpk(vehicle_id, classification, as_of_date)
```

Each function does the read-through pattern: check Redis → on miss, call the underlying repository → store result with `setex(key, 300, json)` → return. Bust functions (`bust_cost_rule(entity_type, entity_id)`, etc.) are exposed for the close-and-replace flows. Repositories stay unaware of caching. Controllers never bypass the module; posting paths import the repository directly instead.

Key shape follows the convention `{namespace}:{...scope}:{date}`. Values are JSON-serialised dicts or lists matching the repository return shape.

### Memory Bound

Per-key payload size is small (a few rows of JSON-serialisable data, ≤1 KB typical). Active cost-lookup keyspace is bounded by `O(entity × date_window)`. With a 5-minute TTL the date window is effectively "today, plus whatever planner sessions touched recently" — a few hundred to a few thousand keys per Redis instance under realistic load. Comfortably inside a 1 GB Redis envelope.

## Consequences

- **Good:** Planner cost preview is responsive without changing the underlying domain.
- **Good:** Posting paths (commit, AP issue, invoice issue, WO close) keep DB-authoritative reads — no risk of a stale rate freezing into a CostEvent or bill line.
- **Good:** Operator's own rate edits become visible to their own planner within the natural rhythm of a session refresh; the 5-minute bound is shorter than a typical "edit a rate then re-plan" loop.
- **Good:** Redis-backed from day one — coherent across all gunicorn workers and app instances; explicit busts propagate immediately.
- **Good:** Cache scope is closed-form — only the lookups in the table above are cached, and the boundary between "cacheable preview" and "DB-authoritative posting" is enforceable in code review.
- **Good:** Reuses the existing `cache_service.py` Redis wrapper; no new operational dependency.
- **Tradeoff:** Two read paths (cached and uncached) for the same lookup. Mitigation: enforced via the `cost_cache` service module — repositories never know about the cache; controllers never bypass it.
- **Tradeoff:** Up to 5 minutes of staleness if a bust is missed in code review. Acceptable per the Decision rationale; the worst-case symptom is a planner preview off by ≤5 minutes, never a posted cost.
- **Tradeoff:** Explicit busts add a small amount of write-path complexity to the close-and-replace flow. Mitigation: bust happens in one place (the service that owns the close-and-replace), after the DB commit — never inside the transaction.

## Related

- [[ADR-001 — Close and Replace, Never Mutate]] — the immutability that makes generous TTL safe
- [[ADR-002 — Compute on Read, Cache When Needed]] — the parent principle this ADR concretises
- [[ADR-007 — PriceRule Mirrors CostRule]] — both fall under the same cache scope
- [[ADR-016 — Cost Per Km Buckets]] — CPK lookup is a primary cache consumer
- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — SubcontractorRate is a primary cache consumer
- [[ADR-043 — ActualCost Cron Overrides wo.cost with Fuel-Derived Cost]] — explicitly excluded (uncached)
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] — Vehicle effective LPK / fuel resolution sits in the cache
