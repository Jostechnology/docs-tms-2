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

### Billing schedule (ADR-063)

- **Per-`Order.billing_schedule_override`** (JSON) — add when a real customer asks for split-schedule behaviour. Default path of `on_demand` covers manual one-offs today.
- **Holiday-aware scheduling** — schedules currently ignore weekends and public holidays. The 3-day "closing window" warning is wider than any single-day holiday, so this is a polish item, not a correctness issue.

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
