# ADR-055 — Vehicle-Type-Only Planning Draft Assignment

#decision #module/work-order #module/cost-ledger #module/vrp #status/proposed

## Status

Proposed. Extends the planning draft schema so a trip can be sketched against a [[Vehicle Type]] (and, for sub-contract intent, a [[Subcontractor]]) without yet binding a specific [[Vehicle]]. Specific binding becomes a precondition of `commit_trips`, not of drafting.

## Context

Today the [[Planner]] requires a concrete `vehicle_id` on every drafted trip — there is no other way to evaluate cost or produce a [[Work Order]] from the draft. In practice the planner's earliest decisions are class-shaped, not asset-shaped: "this lane wants a 22-wheel," "split this one across two 10-wheelers," "send this through Partner X." The specific plate is decided later — sometimes minutes later, sometimes the morning of.

Forcing vehicle-level binding upfront has two costs:

1. **It wastes the planner's first pass.** They pick a representative vehicle of the right type just to make the cost number light up, then change it later. The intermediate binding is fictional and pollutes overlap-checks ([[ADR-028 — Driver and Vehicle Overlap Soft-Block]]).
2. **It misrepresents sub-contract trips.** Per [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]], the sub-contract Vehicle row is already a class-shaped supply slot — there is no specific plate at draft time. The "actual plate" lands per-trip on the WO at execution. So sub-contract trips are *intrinsically* type-only at draft.

Three options were considered:

- **Vehicle-type-only as a separate draft entity.** Keeps the existing `PlannedTrip` schema clean. But VRP, cost preview, and the trip card UI all have to handle two trip flavours throughout — read paths multiply. Rejected.
- **Synthetic placeholder Vehicle per type.** A "Type 22-wheel — placeholder" Vehicle row used to satisfy the existing FK. Bloats the [[Vehicle]] pool with non-assignable rows; would have to be filtered out of every operational query. Rejected for the same reason ADR-029 rejected per-trip sub-contract Vehicle rows.
- **Make `vehicle_id` optional on draft, add `vehicle_type_id` and `subcontractor_id` as siblings, gate at commit.** One schema; one VRP read path; binding is just the normal narrowing operation a planner already performs. Chosen.

The third option is also the only one that lines up with the cache strategy from [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — a vehicle-type-only cost preview is computed by aggregating per-vehicle CPK lookups that the cache already serves cheaply.

## Decision

**The planning draft schema gets `vehicle_type_id` and `subcontractor_id` as siblings of `vehicle_id`. At least one of `(vehicle_id, vehicle_type_id)` must be set on a drafted trip. `vehicle_id` is required to commit. Cost preview branches on which fields are bound.**

### PlannedTrip Draft Fields

| Field | Required at draft | Required at commit | Notes |
|---|---|---|---|
| `vehicle_id` | No | **Yes** | Binds to a specific [[Vehicle]] row |
| `vehicle_type_id` | At least one of the pair | No (derivable) | Class-level intent |
| `subcontractor_id` | No | No (derivable from `vehicle_id`) | Sub-contract intent at draft |
| `stops`, `polyline`, `distance_m`, `duration_s` | (existing) | (existing) | Unchanged |

Derivation rules:

- If `vehicle_id` is set, `vehicle_type_id` and `subcontractor_id` are computed from the bound Vehicle row at the moment of binding and persisted in the draft (denormalised). They are not re-read on every render — the bound Vehicle is the truth.
- If only `vehicle_type_id` is set:
  - With `subcontractor_id = NULL` → **in-house type-only** intent. Cost preview is a range across active in-house Vehicles of that type.
  - With `subcontractor_id ≠ NULL` → **sub-contract type-only** intent. Cost preview is the single value from [[Subcontractor Rate]] evaluation.
- A trip carries exactly one `vehicle_type_id`. Multi-type "or" proposals (e.g. "22-wheel or 10-wheel") are explicitly out of scope; the planner duplicates the trip and assigns each variant separately if comparison is needed.

### Cost Preview Branching

| Draft state | Estimate |
|---|---|
| `vehicle_id` set | Single value. Existing per-WO formula ([[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]]) for in-house ownership; [[Subcontractor Rate]] evaluation for sub-contracted ownership |
| `vehicle_type_id` set, `subcontractor_id` NULL | **Range** across active in-house Vehicles of that type. For each candidate Vehicle: resolve effective CPK ([[ADR-016 — Cost Per Km Buckets]], [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]] for cold-start), apply the per-WO formula. Present `{ min, median, max, sample_n }`. |
| `vehicle_type_id` set, `subcontractor_id` set | Single value. [[Subcontractor Rate]].evaluate(method, params, planned_distance_km, stop_count) for the active rate of `(subcontractor_id, vehicle_type_id)` |

The in-house range uses **actual fleet vehicles**, not the [[Vehicle Type]] cold-start default alone. Rationale: a vehicle-type-only preview that returns a single number derived from the type-default would understate the spread between an old, fuel-thirsty 22-wheel and a recently-overhauled one. The range surfaces that variance to the planner; if they want to lock the cheaper one, they bind to the specific Vehicle and the preview collapses to a single number.

Each per-vehicle resolve in the range path goes through [[ADR-054]]'s cache, so the aggregate cost is N small Redis hits rather than N database round-trips.

### Validation at Commit

`commit_trips` rejects any trip where `vehicle_id IS NULL`. The error is per-trip-index, surfaced to the FE through the existing `trip_index` channel in `app/controllers/planning_controller.py:_TRIP_PREFIX_RE` so the trip card highlights the offending row.

If `vehicle_id` is set, the bound Vehicle's `ownership` and `subcontractor_id` are validated against the draft's `subcontractor_id` (when set):

- Draft `subcontractor_id = NULL`, Vehicle `ownership = sub_contracted` → reject. The planner originally framed this as in-house; binding to a sub-contract slot changes intent and should be an explicit re-pick.
- Draft `subcontractor_id = S`, Vehicle `subcontractor_id = T ≠ S` → reject. Same rationale.
- Draft `subcontractor_id = S`, Vehicle `ownership = owned/leased` → reject.

In all reject cases the planner can either change the bound Vehicle or clear `subcontractor_id`. No silent reconciliation.

### Picker UX

The trip card's vehicle picker offers a top-level **In-House / Sub-Contract** segmented control. The picker contents follow:

- **In-House mode.**
  - `vehicle_type_id` dropdown (required to enable the rest).
  - `vehicle_id` dropdown, filtered to active in-house Vehicles of the chosen type. Optional. Selecting it collapses the cost preview to a single number.
- **Sub-Contract mode.**
  - `subcontractor_id` dropdown (typeahead, lists partners with at least one active Vehicle row).
  - `vehicle_type_id` dropdown, filtered to vehicle types the chosen sub offers (one row per `(sub, vehicle_type)` per [[ADR-029]]). Required.
  - `vehicle_id` is auto-resolved from `(subcontractor_id, vehicle_type_id)` since the unique-slot constraint guarantees at most one — no separate Vehicle picker on this side.

The mode switch clears the unrelated fields. Switching from In-House to Sub-Contract clears any bound in-house `vehicle_id`; vice-versa.

## Consequences

- **Good:** Aligns the draft schema with how planners actually work — class-first, asset-second.
- **Good:** Sub-contract trips no longer pretend to bind a plate at draft; the design matches ADR-029's supply-slot model.
- **Good:** The in-house range preview surfaces real fleet variance without modelling work — it's an aggregate of cached per-Vehicle resolves.
- **Good:** Commit-time validation catches every intent-mismatch case explicitly, not silently.
- **Tradeoff:** `PlannedTrip` JSON shape grows from one assignment field to three. Mitigated by clear required-at-draft / required-at-commit gates and the picker mode that prevents inconsistent combinations from being constructed.
- **Tradeoff:** The in-house range preview costs O(N) cache reads per drafted trip where N is the number of active Vehicles of the chosen type. Acceptable — N is bounded by fleet size; reads are cached. If N grows large enough to matter, sample down to a representative subset; not a v1 concern.
- **Tradeoff:** Multi-type "or" proposals are unsupported. Acceptable per the design discussion — operators duplicate the trip if they want to compare types side-by-side.

## Related

- [[ADR-029 — Vehicle Pool Unified for In-House and Sub-Contract]] — the supply-slot model that makes sub-contract type-only natural
- [[ADR-016 — Cost Per Km Buckets]] — per-vehicle CPK feeding the in-house range
- [[ADR-032 — Cost Per Km Cold-Start Default from Vehicle Type]] — fallback for vehicles without history in the in-house range
- [[ADR-023 — Cost-Back-to-OrderLine Canonical Formula]] — the per-vehicle formula applied inside the range
- [[ADR-044 — Fuel Price Decoupling via FuelType and FuelPriceLog]] — effective LPK / fuel resolution per Vehicle inside the range
- [[ADR-028 — Driver and Vehicle Overlap Soft-Block]] — overlap checks fire only on bound Vehicles, not on vehicle-type-only drafts
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — makes the range preview cheap
- [[Vehicle]] · [[Vehicle Type]] · [[Subcontractor]] · [[Subcontractor Rate]] · [[Work Order]]
