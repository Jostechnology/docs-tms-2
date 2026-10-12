# Unplanned Topics and Remaining Decisions

#status/active

> Topics raised during design review but deferred. Each entry frames the **problem** and the **decision needed** so the discussion can pick up cold without re-deriving context.

Groups in rough priority. The current focus has been Cost Ledger → Quotation/Service/Order → Driver/User. Everything below is the next wave.

---

## Driver / User

### Driver availability / schedule

**Problem.** Today driver assignment is fully manual; controllers carry availability in their head. As soon as VRP gains driver-aware assignment (or once roster scales beyond what a controller can mentally track), an availability model is needed.

**Decision needed.** Scope: just leave periods (`(driver_id, from, to, reason)` rows) is enough for "don't assign on holiday" UX. A full weekly schedule (`day_of_week, start_time, end_time`) is needed only if VRP picks drivers automatically. Currently driver picking is the user's responsibility; this stays deferred until VRP changes.

### Self-service password reset

**Problem.** Driver password reset today goes through a controller. Drivers in the field who lock themselves out of the mobile app are blocked until office hours.

**Decision needed.** SMS OTP flow vs. email OTP vs. controller-only. SMS OTP is the natural fit (drivers always have a phone) but pulls in an SMS provider integration. Deferred to v2 in the Driver Mgmt overview.

### Licence hard-block policy switch

**Problem.** [[ADR-026]] sets licence/class match as soft-block. A regulator audit or insurance contract may later require hard-block — no override possible.

**Decision needed.** When (if) to flip the switch. Options:

- **Per-tenant config flag.** `licence_enforcement = soft | hard`.
- **Per-vehicle-type policy.** Some classes (e.g. dangerous goods) hard-block; others soft.
- **Defer entirely.** Wait until a real driver makes the ask.

No urgency; record only when business signals it.

### Driver Payment Console + system-wide rate/settings control (in design)

> **Promoted → [[ADR-146 — Driver Payment Console and DRIVER_PAY Role Split]]** (2026-10-11). Role split locked: own `DRIVER_PAY` module + `/api/driver_pay/*` routes, menu under Employee, hand-off = create draft payout (no new status). **All four tabs now built (BE+FE):** Payout Review, Route Settings, Rate Matrix, Overview (3 attention lists). **Still open / deferred:** Overview KPI tiles (FE placeholder, pending a real KPI system), fuel-outlier attention list (no agreed definition), bulk live-compute vs persisted-drafts, scoped-rate payout parity ([[ADR-141]] §1), and granting `DRIVER_PAY` to roles (RBAC/deploy step — nothing 403-usable until then). Item kept for history.

**Problem.** Driver pay inputs are scattered and single-entity: per-driver rates are edited one driver at a time on the Driver page; the per-`(service, vehicle_type)` `FUEL_USAGE` budget ([[ADR-142]]) has only a minimal API; the payout document ([[Driver Payout]]) reads as an accountant's artifact. There is no single surface where the person who *owns* driver economics — the **Transportation Head / planner**, not the accountant — can see and control rates, deductions, and the +/− lines across the whole fleet. The accountant consumes the payout; the Transportation Head sets the policy that feeds it.

**Decision needed.** (a) Confirm the role split — rate/budget/adjustment *control* belongs to Transportation Head/planner; the DriverPayment page stays the accountant's settle-and-pay view. This implies a permission split (new module code(s)) between "control driver economics" and "run payout". (b) Scope of the console: system-wide rate matrix (bulk view/edit of what the Driver page does 1-by-1), per-`(service, vehicle_type)` settings editor (fed by settings categories, below), and a review surface for payout preview lines before issue. (c) Where it lives in nav and how it relates to the existing [[Pricing Console — Overview]] precedent. (d) **Tenant-level pay settings have no home in the mockup.** The console surfaces per-`(service, vehicle_type)` route settings ([[ADR-142]]) but not the *tenant-wide* [[System Setting]] knobs that drive driver pay: `fuel_saving_driver_share`, `fuel_saving_loss_mode` (+ reserved `fuel_saving_loss_percent` / `fuel_saving_loss_cap_thb`), and the payout period/งวด (below). The console needs a tenant-settings section fed by settings categories (`?category=driver_pay`), editing `t_tenant_setting` via `system_setting_service`. *Design in progress (UX mockup).*

### Catalog ↔ vehicle-type pairing + quotation derive (ADR-147)

> **Decided → [[ADR-147 — Catalog-Owned Service × Vehicle-Type Pairing]]** (2026-10-11), **not yet built** (docs only; build paused pending owner go-ahead). Adds a catalog-owned `m_service_vehicle_type` pairing table (a Service declares which vehicle types it serves); the [[ADR-142]] settings attach to those pairs; ownership splits by [[ADR-144]] category — catalog (`SERVICE`) owns pair creation + `route` settings (`DISTANCE`/`EXPECTED_TIME`), the Driver-Pay console (`DRIVER_PAY`) owns `driver_pay` settings (`FUEL_USAGE`) and only reads the pairs. Reverses [[ADR-021]]'s "vehicle_type off Service".

**Still open / deferred:**
- **Quotation auto-derive** — when a catalog is pulled into a quotation, auto-derive its vehicle-type list from the pairing (instead of re-declaring on `QuotationService`). Its own future ADR; until then the catalog pairing and the quoted lanes are declared independently and can disagree.
- **OSRM route/distance for the catalog** — the console's fuel-usage section wants per-catalog route/distance, but the catalog doesn't run through OSRM and the pairing carries no distance (the `quoted_distance_km` that exists is a QuotationService quote figure). v1 is a stub; real routing distance waits on OSRM for the catalog.
- **Customer-independent lane master** — Service is per-customer ([[ADR-020]]), so the same physical lane pairs once per customer-service. Deduplication deferred (inherited from [[ADR-142]]).

### Removed-driver pay policy (parked) + inclusive period convention

**Context (fixed 2026-10-12).** A date-range audit found the driver-payout WO queries compared `work_ended_at` (DateTime) to `period_to` (date), silently dropping the last day of every period (drivers under-paid; salary counted the day, trips didn't). Fixed with a half-open datetime window (`>= from 00:00`, `< to+1day`) across `get_driver_wo_assignments` / `get_closed_wos_in_period` / `get_split_merge_wos_in_period` / `list_payouts`. **Period convention is inclusive `[from, to]` by date** everywhere (salary already was). Also: `get_driver_wo_assignments` now applies the WorkOrderDriver membership window (it previously ignored it), and `_compute_trip_lines` dedupes by `work_order_id`.

**Parked decision — removed-driver pay.** A driver *removed* from a WO mid-period: are they still paid trip/per_km/per_stop/fuel for it? Implemented as a **swappable one-line policy** `EXCLUDE_REMOVED_DRIVERS` in `driver_payout_repository` — **default `True`** (exclude removed, matching the function's own docstring; the safe default). The owner's leaning is actually the opposite (**pay regardless**, on the rationale that the [[ADR-010 — Work Order Migration on Failure|migration system]] already creates new WOs for reassigned work, so a removal maps to a migrated WO), but that opens many scenarios. Flip the constant to `False` to enable pay-regardless. Decide for real when reassignment/removal cases are common enough to matter; promote to an ADR then.

**Still open (low):** the `closed_partial` migrate path stores a tz-aware `work_ended_at` while other paths store naive Bangkok (harmless on a naive column, but inconsistent — triage); legacy/imported rows written as UTC would shift `.date()` (none in app code).

### Settings categories / tags

> **Promoted → [[ADR-144 — Setting Categories]]** (2026-10-11). Single nullable `category` string on both catalogs, seeded from YAML, filterable via `?category=`. One category per setting (tags stay deferred below). Item kept for history.

**Problem.** [[System Setting]] and the new `m_service_vehicle_setting_def` ([[ADR-142]]) catalogs are flat lists of codes. The FE has no way to group them into sections, and a consumer (e.g. the driver-payment console) cannot fetch "just the driver-pay settings."

**Still open — tags.** ADR-144 did single-category only. Multi-tag classification (a setting in two sections) is deferred until a real need appears.

### Payout ↔ work_order.cost parity (scoped rates, per-WO override)

**Problem.** The payout path resolves trip rates at **DEFAULT scope only** and ignores the per-WO `rate_override_amount`, and `per_km` uses WO-total distance — so a driver on customer/service-scoped rates (or an overridden WO) is paid differently at payout than `work_order.cost` records ([[ADR-141]] / [[ADR-143]] §1 limitation). Reconciles only for DEFAULT-scoped drivers today.

**Decision needed.** Whether/when to make the payout faithfully mirror `work_order.cost` across all bases (per-stop scope resolution + per-stop distance + honour the override). A larger rewrite of the trip-line computation; own ADR. Deferred until scoped-rate drivers or overrides are common enough to matter.

### Fuel-saving incentive follow-ups (ADR-143)

**Problem / decisions deferred by [[ADR-143]]:**
- **Loss-recovery modes.** Only `fuel_saving_loss_mode = none` (floor at 0) is live. `percent` / `capped` / `kpi` (collect a share of overage, up to a cap, or route it to KPI) are a designed seam — each needs its own ADR + widening `allowed_values` when the business wants deductions.
- **Split/merge apportionment.** A flat-litre `FUEL_USAGE` budget can't be divided across a `CLOSED_PARTIAL` + migrated WO pair, so those WOs pay no fuel line. A per-km budget model would fix it — future ADR if coverage matters.
- **Multi-driver / helper split.** v1 pays the saving to the main driver only. Revisit if helpers should share.

### Payout period / งวด as a configurable setting (+ future cron auto-snapshot)

> **Partly promoted → [[ADR-145 — Driver Payout Period Setting]]** (2026-10-11). The tenant settings (`driver_payout_period_rule`, `driver_payout_period_day`, category `driver_pay`) are built, v1 = display + date-prefill only. **Still open below:** the date-derivation helper and the cron auto-snapshot (their own future ADR).

**Problem.** The [[Driver Payout]] period (งวด) is implicit today — the caller passes `period_from` / `period_to` and the compute reads WOs in that window. There is no stored notion of *when a tenant's pay cycle falls*, so the console/accountant must pick dates by hand every cycle, and nothing can run a payout on a schedule. Real cycles are rule-based: "every 27th", "last Friday of the month", "bi-weekly".

**Decision needed.**
- **Model the cycle as a tenant [[System Setting]]** (e.g. `driver_payout_period_rule`) holding a schedule expression — day-of-month, last-weekday-of-month, or bi-weekly anchor. Belongs in the `driver_pay` settings category, edited from the console's tenant-settings section (above).
- **v1 scope is display + default only** — the setting drives the default `period_from`/`period_to` the console pre-fills and shows the next cycle boundary; it does **not** enforce or auto-run anything. No compute change: the payout still takes explicit dates.
- **Future (own ADR):** a cron auto-snapshots a *draft* [[Driver Payout]] per driver at each cycle boundary for operators to verify, then issue ([[ADR-051]] append-only — the auto-draft is still a draft until a human issues it). Needs: a scheduler, idempotency per `(driver, period)`, and a notify surface. Deferred until the console and the period setting exist.

---

## Planner / VRP

### Thai administrative geo dataset — address → approximate coords for unroutable stops

> **Promoted → [[ADR-121 — Geocoding Tier Cascade with Thai Administrative Geo Dataset]]** (2026-07-23, proposed). Driver was the PO's open-order-without-CustomerLocation requirement; the ADR keeps coords NOT NULL and designs the pin → parser/dataset gate → swappable geocoder provider → centroid cascade. Item kept below for history.

**Problem.** A stop without lat/lng cannot enter the VRP travel matrix. Today the schema prevents this for own data (CustomerLocation and OrderLocation enforce NOT NULL coords; SupplierSite validates before snapshot), and the planner excludes any drifted coord-less OL with a warning rather than failing the plan. But "exclude + warn" is weak UX: the operator must go geocode the location by hand before it can be planned at all. Meanwhile the solver repo already contains a Thai geo primitive — `match_strings_to_districts` fuzzy-matches `location_detail` strings against a Bangkok district table (used only for the traffic-ellipse speed model today).

**Idea.** Import a full Thai administrative dataset — จังหวัด / อำเภอ / ตำบล (/ หมู่บ้าน where available) with centroids and polygons — so an address-only stop can be resolved to an *approximate* coordinate (subdistrict centroid) instead of being excluded. Candidate sources: TH administrative boundaries (e.g. GADM / HDX / กรมการปกครอง datasets); needs licensing + freshness review.

**Sketch of the shape (not designed).**
- New reference tables (province → district → subdistrict, centroid + polygon), tenant-independent master data.
- An address parser/matcher (the solver's rapidfuzz district matching generalized beyond Bangkok) that yields `(centroid, confidence, admin_level)`.
- Planner semantics: an approximated stop enters the matrix at its centroid but is **flagged** (`coords_approximate`) — shown distinctly on the map, never used for geofence/check-in tolerance (ADR-060 ambiguity stays its own concept), and re-resolved once real coords are entered.
- Possibly the same dataset powers import validation ("address names a district that doesn't exist") and the traffic model beyond Bangkok.

**Decision needed.** Whether approximate routing is acceptable at all (a subdistrict centroid can be tens of km off in rural provinces — bad ETAs, bad deadhead); which dataset + update cadence; where matching lives (TMS vs solver repo); and whether the first consumer is actually the planner or the import validator. Deferred — the current exclude-with-warning behavior plus the `time_window_sensitive` relaxation option covers the immediate operational pain.

---

## Smaller spec gaps

### Future: variable per-stop pricing (was `by_quoted_sub_price`)

**Status.** `BY_QUOTED_SUB_PRICE` was removed from `AllocationMethod` on 2026-05-13 (migration `d6e7f8091a01`) because it was offered in the FE but silently fell back to `equal` in the backend — a stealth bug. No concrete customer use case yet. Re-introduce when a real ask lands.

**Why it's not a simple add-back.** The conversation that led to removal surfaced a real design question this method exposes: **per-stop quoted prices ARE absolute baht** (e.g. drop A = ฿8,000, drop B = ฿7,000 → ฿15,000), which means they redefine OrderLine revenue rather than just splitting it like other allocation methods do. This puts them in conflict with [[Price Rule]], which is also a source of revenue.

For comparison, the other allocation methods only define **how** to split:
- `equal` — ratio is `1/N`, derivable
- `by_weight` — ratio is `weight_i / Σweight`, derivable
- `by_distance` — ratio is `leg_distance / total_distance`, derivable
- `by_quoted_sub_price` — **no derivable ratio**; absolute amounts must be hand-entered per location

**Design paths to weigh when reviving:**

| Path | Where per-stop amounts live | PriceRule status | Tradeoff |
|---|---|---|---|
| 1 | New `m_quotation_service_stop_price` table + new `OrderLocation.quoted_stop_price` snapshot column. Reference from `AllocationRule.method = BY_QUOTED_SUB_PRICE`. | Suppressed for this method; revenue = Σ per-stop. | Bundles pricing into the allocation enum; muddles "PriceRule defines revenue, AllocationRule splits it". |
| 2 | New `PriceRuleMethod.QUOTED_PER_STOP` with `params = {stop_id: price}`. | This *is* the PriceRule for the QS. | Architecturally honest — revenue stays on the price side. Removes need for `BY_QUOTED_SUB_PRICE` allocation entry; the natural per-stop split is implicit. |
| 3 | Both fields exist independently; system validates Σ(per-stop) = PriceRule revenue at QS save. | Required, must reconcile. | Most explicit, but operator types the total twice in two forms. |

**Decision needed when reviving:** which path? Lean is **Path 2** (cleanest data model). If the customer use case wants per-stop quotes that *don't* sum to contract revenue (e.g. quotes for billing reference but actual contract is flat-rate), then Path 1 + Path 3 reconciliation makes more sense.

**Concrete customer questions to ask before designing:**
- Is the per-stop quoted amount always exactly the customer-invoice line revenue for that order?
- Can per-stop prices differ from the contract total (e.g. for tax / customs / internal cost-tracking reasons)?
- Can the same Service have different per-stop prices for different vehicle types (i.e., per-QS, not per-Service)? *(Working assumption: yes, per-QS.)*

### Container / pickup requirements

**Problem.** Some pickups need specific containers, dunnage, or equipment (forklift at the stop, refrigerated trailer for the leg). Not modelled today. Operators tell drivers in notes.

**Decision needed.** Whether to type these requirements (`requires_forklift`, `requires_reefer`) on [[Order Location]] / [[Service Stop]] for VRP filtering and driver pre-trip checks, or keep as free-text notes. Likely a `requirements: array<string>` field with a small controlled vocabulary.

---

## Implementation TODOs (post-build deferrals)

> Items from active builds where the **decision is already made** but the work is parked behind something else. Distinct from the design-review backlog above — these are engineering TODOs, not "what should we do."

### Dashboards (ADR-062)

- ~~**Reports module**~~ — picked up in [[ADR-069 — Reports Module]] and [[Reports — Overview]] (2026-05-17).
- **Single-flight lock** for dashboard cache stampede mitigation. Add when measurement shows a real problem (Tier 1 query >2s + >10 concurrent operators). Pattern documented in [[ADR-062]].
- **Tier-3 pre-aggregation tables** (`t_daily_stat_{module}`) — lazy add per module if long-range queries get slow. Skeleton documented in [[ADR-062]].
- **Standalone Vehicle dashboard** — only build if Maintenance + Work Order dashboards leave a real gap. Fleet KPIs mostly land on those two; redundant standalone is not worth the maintenance cost.

### Fleet fixed cost / idle gap (ADR-122)

- **Per-yard idle split.** `fleet_fixed_incurred` is fleet-global in v1. Splitting it by yard needs the [[ADR-119 — Own-Fleet Yards and Vehicle Home-Yard Assignment]] migrations applied first; `compute_overhead` already pots by `yard_id`, so the shape exists to copy.
- **Fleet-configuration completeness check.** A vehicle with no `fixed_time` CostRule contributes 0 to both incurred and absorbed, so the idle gap cannot distinguish a mis-configured asset from a correctly-costed one. Needs a separate audit surface — "in-house vehicles with no depreciation/insurance rule active on date X" — probably alongside the fleet-health widgets rather than inside the cost path.
- **Re-derivation sweep for frozen `ActualCost.fixed_cost_share`.** Existing ACTIVE snapshots hold whatever share was computed at derivation time, including the pre-fix inflated values. Correcting them is a bulk re-derivation per [[ADR-118 — ActualCost Creation Methods and Re-Derivation]], not a side effect of the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] fix. Decide whether historical rows are worth restating before running it.

### Odometer ledger integrity (ADR-079 — now split across ADR-126 Phase 0 and ADR-127)

> **Decided 2026-07-29 — most of this section has moved into ADRs.** The correction-propagates-to-cost gap and the missing cache-bust hooks are now [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]] (`#status/accepted`, not built). The remaining four write-path defects are [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] Phase 0. What is left below is the reconciliation report and the fleet-behaviour diagnostic.
>
> The root cause of all of them: the [[ADR-079 — Odometer Reading Ledger]] ledger has **never been read by any analytics code path** — `reading_km` is consumed by zero aggregate queries, and `odometer_reading_repository` contains no `MIN`/`MAX`/`SUM`. Nothing has ever forced the data to add up. These are live defects; they corrupt the correction flow today, not just an unbuilt rate.

**Moved to [[ADR-126 — Two Cost-Per-Km Bases: Recovery Rate and True Unit Cost]] Phase 0** — corrections stamped with `bangkok_now()` instead of inheriting `replaces.recorded_at`; vehicles created with a `current_odometer` and no ledger row; fuel-log edits and deletes orphaning their readings; and the deliberately non-monotonic ACTIVE ledger, which is a constraint to write aggregates against rather than a bug (ADR-126 §Aggregate defines the ordered clamped-successive-difference form).

**Moved to [[ADR-127 — Odometer Correction Propagates to Cost; Pre-Edit Impact Preview]]** — `cost_cache.bust_cpk` missing from every odometer path, and the larger finding behind it: a correction repairs `wo.total_distance_actual_km` but leaves `wo.cost`, `wo.fixed_cost_share`, every `stop.cost`, the [[ADR-056 — Fixed Cost Amortization Mode per Vehicle Type]] sibling cascade and any `ActualCost` untouched. The ledger reverted the value and not the money.

Still open here:

- **Reconciliation report, before anything trusts the ledger.** Per vehicle per month: ledger distance vs WO-sum distance vs the `vehicle_distance` report's `effective_distance_km`, with the discrepancy distribution. Acceptance gate for ADR-126 Phase 1. Lower stakes than it first appeared — since `cpk_recovery` no longer moves, failing the gate withholds a new column rather than corrupting a live rate.
- **`return_leg_km` fleet-behaviour diagnostic — cheap, independent, worth doing first.** `wo.odometer_end − MAX(stop.odometer_end)` per WO; distribution per vehicle, per driver, per tenant. Needs no ledger work and no Phase 0 — both columns exist today. **Not a correctness check**: the WO close point is operator discretion by design, so there is no wrong answer. It reports how a fleet actually runs (consistently large → returns to yard; ≈ 0 → chains jobs from where it finished) and therefore how far apart `cpk_recovery` and `cpk_true` will sit before either is built.

### Billing schedule (ADR-063)

- **Per-`Order.billing_schedule_override`** (JSON) — add when a real customer asks for split-schedule behaviour. Default path of `on_demand` covers manual one-offs today.
- **Holiday-aware scheduling** — schedules currently ignore weekends and public holidays. The 3-day "closing window" warning is wider than any single-day holiday, so this is a polish item, not a correctness issue.

### Driver payment (ADR-141 / ADR-142 / ADR-143)

- **Settings controller permission gate.** `service_vehicle_setting_controller` ships with `@verify_required` only; `system_setting_controller` adds `verify_permission`. Add a permission check (new module code) once the driver-payment-control role split is decided (see Driver Payment Console above).
- **FE work (tms-2-web).** Backend-only so far: build the settings-entry UI (per-`(service, vehicle_type)` values, dropdown from the def catalog), surface `fuel_saving` / `per_stop` lines on the payout view, and the Driver Payment Console itself.
- **`fuel_saving_*` tenant seeding.** Existing tenants have no `t_tenant_setting` rows for the four new keys; reads use `effective_decimal`/`effective_enum` (catalog-default fallback) so nothing crashes. If operators should see/tune these per-tenant, backfill `t_tenant_setting` rows (cross-tenant data migration) rather than relying on the fallback.
- **Payout notes are bare English.** `_compute_trip_lines` / `_compute_fuel_saving_lines` append English skip-notes (matching existing style), not the dual-locale catalog. Move to [[ADR-114]] catalog if these notes become operator-facing in the console.

### Hygiene

- **Enum storage convention — two valid patterns coexist (audited 2026-05-13).** The codebase has two internally-consistent ways of storing `db.Column(db.Enum(...))`:
  - **Pattern A — NAME storage** (~40 columns, older code). No `values_callable` on the column → SQLAlchemy stores the enum NAME (uppercase, e.g. `'CASH'`). Migrations declare `sa.Enum('CASH', 'COMPANY_CARD', ..., name='...')`. Used by: `FuelPaymentMethod`, `FuelLogStatus`, `ActualCostStatus`, `ProblemType`, `VehicleStatus`, `OrderStatus`, `WorkOrderStatus`, `MAOrderStatus`, `CostEntityType`, `DriverPayBasis`, etc. — ~40 enums total.
  - **Pattern B — VALUE storage** (~8 columns, newer code from billing onward). `values_callable=lambda x: [m.value for m in x]` on the column → SQLAlchemy stores the enum VALUE (lowercase, e.g. `'cash'`). Migrations declare `sa.Enum('cash', 'company_card', ..., name='...')`. Used by: `BillingScheduleMode`, `SystemSettingValueType`, `FixedCostAmortizationMode`, `PaymentDirection`, `PaymentDocumentType`, `PaymentMethod`, `CreditNoteReason`, `DriverPayoutLineType`, `DriverPayoutSourceRefType`.
  - **No live bugs**: each enum's model declaration and migration agree internally. The earlier note about "latent casing bugs" was misleading — the inconsistency is stylistic, not functional. Cross-pattern bugs only happen if someone writes a NEW enum where the model and migration disagree (e.g., `values_callable` on the column but `sa.Enum('CASH', ...)` in the migration).
  - **Convention for new enums**: prefer **Pattern B** (`values_callable` + lowercase migration). It aligns Python `.value`, DB storage, and API response without translation.
  - **Standardization sweep**: not recommended without a triggering need. Converting all Pattern A enums to Pattern B is ~half-day of careful migration work (UPDATE rows from upper to lower + ALTER ENUM definition per table) for zero functional improvement against currently-working code. Fix individual enums only if they're actively being touched for another reason.
  - **Migration `a0b1c2d3e4f6_fixup_enum_uppercase.py`** is the precedent for converting Pattern B → Pattern A (used to fix a real mismatch on `t_tire.status` and `t_maintenance_order_item.tire_action` after ADR-053 landed). Future per-enum conversions in either direction should follow that template.

---

## How to use this doc

When picking up the next group, copy the relevant section's "Decision needed" line into the chat to start the conversation. The Considerations bullets are not the answer — they are anchors so we don't restart from zero.

When a decision is locked, the item moves out of here and into:

- An ADR under `03-Design-Decisions/` (the **why**).
- One or more concept-doc / overview / integration edits (the **what**).
- An update to [[Home]] and any affected [[Model — Order to Work Order Chain]] sections.

The progress notes in the project memory file (outside the vault) track which groups are complete.
