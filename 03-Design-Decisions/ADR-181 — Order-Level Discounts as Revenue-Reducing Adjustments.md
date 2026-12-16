# ADR-181 — Order-Level Discounts as Revenue-Reducing Adjustments

#decision #module/order-mgmt #module/sales #module/billing #status/proposed

> The **negative mirror** of [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]]. A trip's price can go **down** as well as up — a negotiated price cut, a volume deal, a goodwill concession. Discounts have no Order entity at all today; they live only as a negative invoice free-line. This gives them a first-class Order home — `OrderAdjustment` (instance) + `DiscountRule` (policy) — AND fixes the recognition path so that `billable_revenue` reflects **base + Σ surcharge − Σ discount in every write-path**, settled or not. The scrutiny that produced this revision found that surcharges themselves only reached recognized revenue at settlement; the real load-bearing change is the recognition path, not the entity.

## Status

**Proposed — 2026-12-16. Revised post-scrutiny same day** (recognition-path correctness, PERCENT-as-rate, scope). **Phase 1 backend built same day** on `feat/adr181-discounts` (see Implementation Notes) — not committed or migrated yet; Phase 2 (DiscountRule catalog) and FE pending. Follows directly from [[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]]: once the Order is the sole revenue ledger, a revenue-reducing discount with no Order entity is a gap in that ledger. Amends [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]] (discounts no longer invoice-only), [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] (discounts get the negative-mirror entity; surcharges now recognized in `billable_revenue` without settlement too), [[ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)]] (the decline/COMPUTED path gains the surcharge + discount terms, not just the settle path), and [[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]] (point 4 — discount moves to the Order layer; only VAT / payment terms stay invoice-only).

## Context

[[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] gave the revenue side an **additive** layer: surcharges (OT, motorway, waiting) sit on top of the frozen base and flow to finance as suggested invoice lines. It explicitly stopped at positive amounts:

> *"`amount > 0` only; negative credits/discounts remain an invoice-line concern (ADR-153)."* — ADR-154 §Guards

[[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]] made that boundary a problem. P&L income is `Σ Order.billable_revenue` (`finance_accrual_service.py:164`), and a discount that exists only as a negative `CustomerInvoiceLine` never touches `billable_revenue` — so Order-based revenue and margin are overstated versus what the customer is billed, with no order-level provenance for the discount.

**What the scrutiny surfaced (and widened the fix).** Tracing the recognition path showed the gap is not discount-specific. `billable_revenue` is written by three paths, and **only one of them recognizes surcharges**:

| Path | Writer | Recognizes surcharge? | Recognizes discount? (today) |
|---|---|---|---|
| Settled | `settle_order_revenue` (`order_service.py:2060-2074`) | ✅ `base + accessorial_total` | ❌ none |
| Declined / policy close | `_compute_billable_revenue` (`order_service.py:1769-1803`) | ❌ base/policy only | ❌ none |
| Manual close | `close_order_manually` MANUAL_OVERRIDE (`order_service.py:1744-1750`) | ❌ hand-typed | ❌ none |

Settlement is **optional** (ADR-177 has a decline path). So a COMPLETED order the operator didn't settle recognizes **base only** — its confirmed surcharges are absent from P&L, exactly the hole we were about to open for discounts. Wiring discounts into settlement alone would reproduce that bug symmetrically. The fix must land in the **recognition path itself**, for both signs.

(Product discounts are a separate, different-layer precedent: `OrderProductLine.discount` reduces `pl.total` → `Order.revenue`, i.e. the **frozen quote** (ADR-049), not `billable_revenue`. Same word, different ledger field; it does not compose with the transport discount here and is left as-is.)

The frozen base ([[ADR-006 — Revenue Lives on Order, Not Work Order]], [[ADR-007 — PriceRule Mirrors CostRule]]) stays untouched — surcharge and discount are separate additive / subtractive layers over it.

## Decision

**Two moves. (1) Make recognized revenue net, in every write-path: `billable_revenue = recognized base + Σ active surcharge − Σ active discount`, floored at 0. (2) Give discounts the negative-mirror-of-ADR-154 entity pair — `DiscountRule` (policy) + `OrderAdjustment` (instance) — so the subtractive layer has provenance and a standing-policy option, exactly as surcharges do. The base is never mutated.**

```mermaid
flowchart LR
    subgraph POLICY["Policy layer (mirrors Surcharge Rule / Cost Rule)"]
      DRc["DiscountRule\nscope=CUSTOMER\n(5% contract discount)"]
      DRo["DiscountRule\nscope=ORDER\n(override)"]
    end
    DRo -. shadows .-> DRc
    POLICY -->|apply / pre-fill| OADJ["OrderAdjustment\nFLAT amount OR PERCENT rate\n(snapshot, source_rule_id)"]
    MAN["Ad-hoc\n(no rule)"] -->|source=MANUAL\nsource_rule_id=NULL| OADJ
    BASE["recognized base\n(policy, or actual if settled)"] --> TOT
    SUR["Σ OrderAdditionalCharge\n(additive, ADR-154)"] --> TOT
    OADJ -->|subtract| TOT["billable_revenue\n= max(0, base + Σ surcharge − Σ discount)"]
    TOT --> PNL["P&L / ops income\n(Order-sourced)"]
    TOT -.suggested lines.-> INV["Invoice draft\n(operator edits, ADR-153)"]
```

### 1. `DiscountRule` — the when / why (policy)

Mirrors [[Surcharge Rule]] / [[Cost Rule]] / [[Price Rule]]: method-parameterised, time-ranged, **close-and-replace, never mutated**.

- `discount_rule_id` (PK)
- `scope_type` — enum `CUSTOMER` | `ORDER`
- `scope_id` — the customer or order it binds to (polymorphic, discriminated by `scope_type`)
- `discount_type` — enum `PROMOTIONAL` | `VOLUME` | `CONTRACT` | `GOODWILL` | `OTHER` (shared with `OrderAdjustment`, extensible)
- `label` — human/Thai-facing name shown on the adjustment and the invoice line
- `method` + `params` (JSON) — `FLAT {amount}` (a fixed ฿ reduction) or `PERCENT {rate}` (`rate` ∈ (0, 1], applied to the **base** — see §2 and the §Open-questions base note)
- `condition_note` — **free text** describing the circumstance. **v1 is descriptive, not auto-evaluated** (see §4).
- `effective_from` / `effective_until` — time-ranged
- `status` — enum `ACTIVE` | `ARCHIVED`

**Resolution (order shadows customer).** An order-scoped rule **shadows** a customer-scoped rule for the same `discount_type` — same rule as ADR-154 and the spirit of [[ADR-040 — Single Active QuotationService per Customer Lane]]: **one effective rule per `(scope target, discount_type)`** at a time, "open" = `status ACTIVE` and `effective_from ≤ today(Bangkok) ≤ effective_until|NULL`. Single-active-per-key enforced **in-service** (MySQL cannot express "unique where open"); create rejects against an open rule; pricing changes go through explicit close-and-replace.

### 2. `OrderAdjustment` — the how much + facts (instance)

Mirrors [[Order Additional Charge]] / [[Cost Event]]: a point-in-time record carrying the facts of one discount.

- `order_adjustment_id` (PK)
- `order_id` — FK → `m_order`, `ondelete=CASCADE`. Order-level in v1 (same as ADR-154).
- `source_rule_id` — FK → `DiscountRule`, **nullable**, `ondelete=SET NULL`. Null = **ad-hoc** ("gave them 500฿ off on the phone").
- `discount_type`, `label` — copied from the rule at creation (or set directly when ad-hoc)
- `method` — enum `FLAT` | `PERCENT`
- `amount` — `Numeric(14,4)`, **the frozen ฿ magnitude for `FLAT`** (NULL for `PERCENT`). A positive number that *subtracts*.
- `rate` — `Numeric(6,4)`, **the frozen fraction for `PERCENT`** (NULL for `FLAT`). Its ฿ magnitude is **computed on read** as `rate × base-in-context`, never frozen — see below.
- `source` — enum `RULE_APPLIED` | `MANUAL`
- `note` — free text; `occurred_at` — when agreed; `voided_at` — soft-remove (void, never hard-delete)
- Audit via `AuditMixin`.

**FLAT freezes an amount; PERCENT freezes a rate.** This is the one deliberate divergence from `OrderAdditionalCharge` (which freezes a computed amount), and it exists because a percentage discount is *inherently relative*. If a 5% discount froze `5 = 5% × ordered-100` at apply, then settlement repricing the base to 130 would leave a frozen 5 subtracted from 130 — neither 5% nor meaningful. So `PERCENT` stores the **rate** and resolves its magnitude against the base in whatever context reads it: the live base on the Order detail, the settled base at settlement, the invoice's own base on the draft. "5% off" always means 5% of what is actually recognized. `FLAT` is a fixed ฿ figure and is frozen as such. The `amount > 0` / `rate ∈ (0,1]` discipline keeps a discount from masquerading as a surcharge. Native enums store member NAMES (per [[ADR-140 — Retire Sourced Product Mode (Record-Only Only)|ADR-140]]).

### 3. The recognition path — one net formula, every write-path

This is the load-bearing change. Define one helper, `net_billable(recognized_base, order)`:

```
discount_total = Σ over active OrderAdjustment:  FLAT → amount ;  PERCENT → rate × recognized_base
surcharge_total = order_additional_charge_service.accessorial_total_for_order(order)   (active, non-void)
net_billable    = max(0, recognized_base + surcharge_total − discount_total)
```

and route **every** `billable_revenue` writer through it, so recognition no longer depends on whether the operator settled:

- **`_compute_billable_revenue` (declined / policy close, ADR-011).** Today returns base/policy only (`order_service.py:1769-1803`). It now returns `net_billable(policy_base, order)`. **This amends ADR-177's decline path and ADR-154**: a COMPLETED-but-unsettled order with confirmed surcharges now recognizes them — the under-recognition the scrutiny found. Guard: if `policy_base == 0` (ALL_OR_NOTHING not fully delivered → nothing billable yet), return `0` — additives/subtractives do not create recognized revenue on their own before there is a base to ride.
- **`settle_order_revenue` / `resettle_order_revenue` (ADR-177).** `recognized_base = actual repriced base`; returns `net_billable(actual_base, order)`. Previously `base + surcharge` with no floor and no discount; now the full net, floored.
- **`close_order_manually` MANUAL_OVERRIDE.** A hand-typed figure is the operator's explicit authority and is **not** re-netted — but applying a discount is still blocked from driving any recognized figure below 0 (the floor below).
- **Floor + guard.** `max(0, …)` everywhere. Applying an `OrderAdjustment` (or a surcharge void) that would drive the current recognized figure below 0 is rejected at the mutation with `DISCOUNT_EXCEEDS_BILLABLE` (dual-locale, [[ADR-114]]), so the floor is a validation, not a silent clamp operators can't see.

**Order detail (computed on read).** Alongside ADR-154's `accessorial_total`, the Order detail gains `discount_total` and a net `billable_total = max(0, base + accessorial_total − discount_total)`. Base `Order.revenue` / `OrderLine.revenue` stay untouched.

**Ops income follows (mirrors ADR-177 Phase 2 exactly).** Discounts ride as a **pro-rata-by-base negative layer** on [[Work Order]] `display_revenue` (`wo_cost_service._wo_surcharge_layer`'s sibling), weighted by each WO's base contribution to the order — the surcharge treatment with the opposite sign, and gated the **same** way: **settled orders only** (`billable_revenue_source == ACTUAL_REPRICE`). `allocated_share` stays the pure base split.

> **Known asymmetry (open question).** Finance accrual recognizes surcharge/discount in `billable_revenue` for *any* completed order now (§3), but the WO ops-income layer stays settled-gated as ADR-177 Phase 2 built it. So for a completed-but-unsettled order, finance P&L nets the discount while WO `display_revenue` does not. This is deliberate scope control — removing the settled-gate on the WO layer is an ADR-177 change with its own blast radius (mid-trip charges on in-progress orders, pro-rata base choice), left for a follow-up. Flag it if ops-vs-finance drift on unsettled orders becomes visible.

**Invoice (no double-count — verified).** At invoice draft each active `OrderAdjustment` yields a **suggested negative free line** (`order_id = NULL`, `amount = −(resolved magnitude)`, `description = label`, provenance `CustomerInvoiceLine.source_order_adjustment_id` + `order_code`). `suggested_amount` reads `allocated_share` (base) and does **not** read `billable_revenue` (`customer_invoice_service.py:115-132`); surcharges already ride as their own lines. So the invoice total `= base + Σ surcharge − Σ discount` = the Order's `billable_revenue`, counted once. A `PERCENT` discount line resolves against the invoice's own base (= the settled/allocated base), matching the Order figure. Redraft idempotent via the provenance column.

**Permissions / guards.** `DiscountRule` CRUD gated on **`PRICING_CONSOLE`** (as `SurchargeRule`, [[ADR-074 — Cost and Pricing Permission Modules]]). `OrderAdjustment` mutation reuses `ORDER_LIST`. Adjustment rejected on a CANCELLED order (COMPLETED allowed — post-trip concessions are real). Soft-void only.

### 4. v1 is a catalog, not an auto-firing engine

`DiscountRule` defines **available** discount types and default amounts; an operator **applies** a rule and it pre-fills an `OrderAdjustment`. Nothing fires automatically — same stance as ADR-154 §4. `FLAT` snapshots its ฿ amount at apply; `PERCENT` snapshots its rate and resolves live (§2), so there is no stale-percent problem across a re-settle. Deferred, mirroring [[ADR-164 — Computed-Charge Resolver Registry]]: **computed discounts** (e.g. a volume discount off Σ delivered weight) through a discount resolver registry.

## Alternatives Considered

### A. Keep discounts as negative invoice free-lines (status quo)
**Rejected.** The hole [[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]] exposed: invoice-only discounts never reach `billable_revenue`, so Order-based P&L overstates, with no provenance. A negotiated price cut is a reduction of earned revenue; it belongs on the ledger that owns revenue.

### B. Wire discounts into settlement only (the first draft of this ADR)
**Rejected after scrutiny.** Settlement is optional; a declined order would recognize the base but not the discount — the same under-recognition surcharges already suffer. Recognition must live in the shared path, not one branch. (This is why the ADR grew to fix the surcharge side too.)

### C. Extend `OrderAdditionalCharge` to allow negative amounts (signed charges)
**Rejected.** One table, but it overturns ADR-154's `amount > 0` guard, mixes two opposite intents in one row type, and muddies every reader that assumes a charge is additive. A separate entity keeps each layer's sign unambiguous; the extra table is paid once.

### D. A single discount field / percent on the Order header
**Rejected.** Cannot itemise multiple distinct discounts, carries no provenance or timing, has no policy layer — the reasons ADR-154 Alt C rejected a field-only design.

### E. Split: price discounts on the Order, goodwill on the invoice
**Rejected for v1.** Forces the operator to classify every discount into a locus and splits the record across two systems — reintroducing the P&L hole for the goodwill half. One locus (the Order) with `discount_type = GOODWILL` as a category keeps the ledger whole; the type still distinguishes a concession from a negotiated rate in reporting.

### F. Build the computed/auto-firing engine now
**Deferred, not rejected** (§4), as ADR-154 §4 deferred it for surcharges.

## Consequences

- **Good:** The [[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]] invariant is made whole for **both** signs — recognized revenue is net of discounts and inclusive of surcharges in every write-path, settled or not.
- **Good:** Discounts get provenance (policy, type, who, why, when), symmetric to surcharges — a shape operators already understand.
- **Good:** The frozen base is untouched; the ordered-vs-billed gap stays first-class signal; the invoice still itemises each discount, counted once.
- **Behavior change to flag — surcharges now recognize without settlement.** A COMPLETED-but-unsettled order with active surcharges will recognize **more** revenue than before (base → base + surcharge). This is the intended fix, but it **moves live numbers** on the accrual dashboard / revenue-by-customer / WO margin for such orders. Existing tests asserting base-only `_compute_billable_revenue` / finance totals must be updated, and the change should be called out at deploy.
- **Tradeoff — two new tables** (`m_discount_rule`, `m_order_adjustment`) + enums; additive migration, no backfill, no change to issued invoices or the base pricing spine.
- **Tradeoff — the net formula now lives in a shared helper** that three writers and two read surfaces (order detail, ops income) call; a regression there moves revenue everywhere. Mitigated by one helper, one test suite.
- **Open question — order-level vs order-line-level.** v1 attaches discounts to the Order (as ADR-154 for charges); revisit `order_line_id` if a per-line discount is needed.
- **Open question — PERCENT base.** v1 applies a percent to the **base** only (not base + surcharges). "X% off the whole bill including OT" is a later rule variant.

## Implementation Notes (backend Phase 1, 2026-12-16, branch `feat/adr181-discounts`)

Built across two slices (scaffolding → recognition wiring), verified: 9 new `test_adr181_discount.py` + 10 `test_adr177_settlement.py` pass; full suite shows zero new failures vs the 46-failure pre-existing baseline. Not yet committed; migration `a181orderadjustment` not yet `flask db upgrade`d.

- **Entities.** `m_order_adjustment` (`OrderAdjustment`) + enums `DiscountType` / `DiscountSource` / `DiscountMethod`. `source_rule_id` is nullable + **FK-less** in Phase 1 (the FK → `m_discount_rule` lands with Phase 2). `CustomerInvoiceLine.source_order_adjustment_id` (FK-less) is the invoice provenance column. Native enums store member NAMES.
- **Recognition.** One `net_billable(base, order) = max(0, base + Σ surcharge − Σ discount)` helper; `base ≤ 0 ⇒ 0`. `_compute_billable_revenue = net_billable(_policy_base(order), order)` (the old body is now `_policy_base`, unchanged). `settle_order_revenue` and `preview_settlement` both go through it.
- **Double-discount bug found + fixed.** `_settled_base`'s PER_STOP branch returned `_compute_billable_revenue`; once that netted, settlement subtracted the discount twice. Fixed to return the un-netted `_policy_base` — netting happens exactly once, at the caller.
- **Floor guard** in `order_adjustment_service._create_adjustment`: rejects with `DISCOUNT_EXCEEDS_BILLABLE` when `existing + new_magnitude > recognized_base + Σ surcharge` (`recognized_base_for_guard` = settled base if ACTUAL_REPRICE else policy base). Lazy imports both ways to avoid the order_service ↔ order_adjustment_service cycle.
- **Ops income.** `wo_cost_service._wo_discount_layer` mirrors `_wo_surcharge_layer` (settled-gated, pro-rata-by-base), subtracted in `compute_display_revenue`.
- **Invoice.** `_adjustment_lines_to_suggest` + `_add_adjustment_lines` emit one negative free line per active discount (FLAT → −amount; PERCENT → −(rate × the order's transport suggested base), a contextual editable suggestion), idempotent via the provenance column, wired into `create_draft` + `update_draft`. The create-draft subtotal subtracts them once (no double-count with the stored negative lines).

### Status note — discount UI gated OFF (2026-12-16)
The FE below is **built and committed but disabled** behind a single `DISCOUNTS_ENABLED = false` flag in `OrderDetail.tsx` (commit `913c087`) — a business decision not to open discounts to operators yet. The flag hides the panel, zeroes the economics-summary discount math, and hides the breakdown rows. The backend is fully functional and untouched; re-opening is flipping the boolean. Discounts therefore cannot be created from the UI, so no discount invoice lines are suggested.

### Frontend (Phase 1, built 2026-12-16, `tms-2-web` `feat/adr181-discounts`)
- `OrderAdjustmentsPanel` on OrderDetail (list / add / void / show-voided, `ORDER_LIST`-gated) + `AddOrderAdjustmentModal` (FLAT ฿, or PERCENT typed as `%` → sent as fraction `5 → 0.05`); `adjustmentService` + `OrderAdjustmentType`.
- Net billable breakdown (base + accessorial − discount); invoice-draft negative discount lines render + stay editable (signed input + validation carve-out for `source_order_adjustment_id`) with a provenance badge.
- **VAT input removed from order creation** (ADR-180 follow-through): no อัตรา VAT field / no VAT-inclusive total; sends `vat_rate_override: null`.
- **Two gaps caught in review (fixed):** (a) BE `get_order_detail_by_id` wasn't calling the discount `attach_totals`, so the detail's `billable_total` ignored discounts and `discount_total` wasn't in `OrderDetailSchema` — the recognized `billable_revenue` was always correct, this was the read/display path; (b) FE `revenueWithExtra` double-subtracted the discount for settled orders (BE `billable_revenue` is already net) — now uses it as-is and recovers the gross base for the breakdown.

### Known limitations (Phase 1 — flagged, not blocking)
1. **Negative discount lines are not amount-editable via `line_overrides`.** `update_draft` rejects any override amount < 0 (`INVOICE_LINE_AMOUNT_NEGATIVE`), so a suggested discount line can be removed but not re-priced in place; the operator removes it and adds a free line. If PERCENT lines should be editable, that guard needs a carve-out for lines carrying `source_order_adjustment_id`. (ADR-153 "operator-editable" caveat.)
2. **No explicit guard on a surcharge *void* driving the figure below 0.** `net_billable` floors at 0, so recognized revenue never goes negative — but the operator gets no rejection message in that edge case, unlike adding a discount.
3. **`close_order_manually` MANUAL_OVERRIDE is not re-netted** (by design — a hand-typed figure is the operator's authority), so a discount does not auto-reduce a manual override.

## Build Plan

Sliced like ADR-154. **Phase 1 + the recognition-path wiring is the whole load-bearing change** — it closes the P&L gap for both signs and ships hand-entered discounts. Phase 2 (standing-policy catalog) waits on real evidence that customers have *standing* discount policies operators re-key; it is a mirror built on symmetry, not yet on a stated need.

### Phase 1 — recognition path + `OrderAdjustment` (ad-hoc), the keystone
- Models + enums (`DiscountType`, `DiscountSource`, `DiscountMethod`; `OrderAdjustment`) + migration (additive, no backfill).
- **`net_billable` helper** + route all three `billable_revenue` writers through it (§3): `_compute_billable_revenue`, `settle_order_revenue`/`resettle_order_revenue`, and the manual-override floor. This is the change that must be reviewed hardest.
- `order_adjustment_{repository,service,controller}.py` mirroring `order_additional_charge_*`: `add_adjustment`, `void_adjustment`, `get_adjustments_for_order`, `adjustment_total_for_order` (FLAT amount; PERCENT rate × base passed in), `attach_totals`.
- Fold `discount_total` + net `billable_total` into `order_service.get_order_detail_by_id` (beside the ADR-154 accessorial attach, before dump/cache).
- `DISCOUNT_EXCEEDS_BILLABLE` error code (dual-locale); floor-at-zero everywhere.
- WO `display_revenue` pro-rata negative discount layer (mirror ADR-177 Phase 2).
- Invoice negative suggested line: `CustomerInvoiceLine.source_order_adjustment_id` provenance, PERCENT resolved against the invoice base, idempotent redraft.
- Marshmallow schemas; **update existing `_compute_billable_revenue` / finance / ADR-177 tests** for the surcharge-now-recognized change; `tests/test_adr181_discount.py` (FLAT nets in unsettled + settled paths; PERCENT resolves against base-in-context; surcharge recognized without settlement; discount > base rejected; void drops it; invoice composition; ops income follows; zero-base guard).

### Phase 2 — `DiscountRule` catalog (standing policy, on evidence)
- Models + enums (`DiscountRuleScope`, `DiscountRuleMethod` = FLAT/PERCENT, `DiscountRuleStatus`; `DiscountRule`) + migration.
- `discount_rule_{repository,service,controller}.py` mirroring `surcharge_rule_*`: resolve-and-apply (order shadows customer), single-active-per-key in-service, close-and-replace, `PRICING_CONSOLE`-gated. Apply snapshots an `OrderAdjustment` (`source = RULE_APPLIED`).

### Phase 3 — computed discounts (deferred)
Discount resolver registry mirroring [[ADR-164 — Computed-Charge Resolver Registry]]; auto-firing. Out of scope now.

### Frontend (`tms-2-web`, after backend — noted, not detailed)
`OrderAdjustment` apply/void panel on OrderDetail, net billable breakdown (base + surcharge − discount), negative suggested invoice lines; `DiscountRule` console under `PRICING_CONSOLE` with Phase 2. Bespoke components; check whether a new discount enum needs the parallel of the two existing charge-type enum files.

## Related

- [[ADR-154 — Accessorial Charges — SurchargeRule and OrderAdditionalCharge]] — the additive twin this mirrors; surcharge recognition extended to the unsettled path here
- [[ADR-180 — Order Is the Revenue Ledger, Invoice Is an Output Document]] — the invariant this makes whole for both signs; amended (point 4)
- [[ADR-177 — Operator-Accepted Post-Trip Settlement (Billed Revenue, Re-Allocation, Ops Income off Reality)]] — settlement formula extended with a discount term; decline/COMPUTED path gains surcharge + discount recognition
- [[ADR-153 — Operator-Driven Invoicing off Delivery Truth]] — the mutable invoice lines discounts feed; the negative-free-line stopgap this supersedes for recognized revenue; amended
- [[ADR-006 — Revenue Lives on Order, Not Work Order]] / [[ADR-007 — PriceRule Mirrors CostRule]] — the frozen base this subtractive layer protects
- [[ADR-164 — Computed-Charge Resolver Registry]] — the deferred Phase 3 computed-discount shape
- [[ADR-040 — Single Active QuotationService per Customer Lane]] — single-active-per-key resolution
- [[ADR-074 — Cost and Pricing Permission Modules]] — `PRICING_CONSOLE`
- [[Surcharge Rule]] / [[Order Additional Charge]] — the concept docs this pair mirrors
