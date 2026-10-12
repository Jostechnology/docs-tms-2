# ADR-146 — Driver Payment Console and DRIVER_PAY Role Split

#decision #module/billing #module/driver-mgmt #status/active

## Status

Accepted; built incrementally. Establishes the **Driver Payment Console** — a Transportation-Head / planner surface that *controls* driver economics — as distinct from the accountant's [[Driver Payout]] settle page, and introduces a `DRIVER_PAY` permission module to gate it. Promoted from the "Driver Payment Console" backlog item. Increment 1 (Payout Review + the module + a security fix) is the first build; later tabs are staged below.

## Context

Driver-pay inputs are scattered and single-entity: per-driver [[Driver Rate]] edited one driver at a time on the Employee page (`EMPLOYEE_SAL`), the per-`(service, vehicle_type)` `FUEL_USAGE` budget ([[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog|ADR-142]]) behind a bare API, the tenant pay knobs ([[ADR-143 — Fuel-Saving Driver Incentive|ADR-143]], [[ADR-145 — Driver Payout Period Setting|ADR-145]]) under `SYSTEM_SETTING`, and the payout document under `PAYOUT`. The person who *owns* driver economics (sets rates, tunes incentives, reviews the +/− lines) is the **Transportation Head / planner**, not the accountant who settles and pays. There is no surface for that role, and the control is split across four permission modules.

Two recon passes (BE endpoints; FE repo `tms-2-web`) grounded the decisions below. Key FE/BE facts: the accountant UI is the `DriverPayout` feature under Billing (do not touch); the Pricing Console is an *immersive canvas*, not a tab precedent (use the normal `<Content>` + Metronic route-based tabs instead); there is **no** i18n framework (hardcoded Thai label maps); **no** route-level permission guard exists (sidebar hides by grant, BE enforces 403); the `service_vehicle_setting` routes currently have **no permission gate at all**.

## Decision

### Console shape

Four tabs, built in this order: **(1) Payout Review** (per-driver computed lines for a period → inline adjustments → hand off), **(2) Rate Matrix** (fleet-wide `driver × role × pay_basis × scope × rate`), **(3) Route Settings** (the `(service, vehicle_type)` catalog by `?category=driver_pay` + tenant pay settings), **(4) Overview** (KPI tiles + a "needs attention" list). FE lives under `modules/DriverPay/`, nav nested **under the Employee menu** (`main_module_code = EMPLOYEE`), normal content layout with route-based deep-linkable tabs.

### `DRIVER_PAY` is its own module with its own routes

A new permission module `DRIVER_PAY` (parent `EMPLOYEE`), actions `view / edit / create / delete`, granted to the Transportation-Head role. The console calls **new, dedicated `/api/driver_pay/*` endpoints gated solely by `DRIVER_PAY`** — it does **not** reuse the `PAYOUT`-gated accountant routes. Rationale: own-routes keeps the role split clean and avoids needing OR-semantics in `verify_permission` (whose list is AND). The new controllers are thin and call the **existing** services (`driver_payout_service`, etc.) — no business logic is duplicated. `PAYOUT` stays the accountant's module on the Billing page; `EMPLOYEE_SAL` stays salary; the console does not require either.

### "Send to accountant" = create a draft payout (no new status)

The console's hand-off is `driver_payout_service.create_draft` — it creates a **draft** [[Driver Payout]] (with the operator's adjustment lines) that the accountant's `PAYOUT` page then issues and pays ([[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes|ADR-051]]). No new "ready_for_accountant" state and no migration: *draft* already means "not yet issued," which is exactly the hand-off semantics. The console thus needs only **preview** (read) and **create-draft** (write) in increment 1.

> **Amended — two-step save/send (2026-10-12).** Increment 1's one-shot "preview → send creates the draft" conflated *authoring* with *handing off*: the Head had no way to persist a work-in-progress payout (the +/- adjustments lived only in the browser until send), revisit it, or avoid duplicate drafts on a re-click. The console now **saves and submits as two steps**, both `DRIVER_PAY`-gated: **Save draft** persists/updates a `draft` DriverPayout the Head can list, reopen and edit on the console; **Send to accountant** stamps a new **`submitted_at`** (+ `submitted_by`) marker on that draft — the hand-off — after which it is read-only on the console and the accountant issues it as before. This keeps the existing `draft → issued` status flow (no new *status* enum value) and is still append-only after issue; the only schema change is the nullable `submitted_at` / `submitted_by` columns. The console gains `DRIVER_PAY`-gated list / get / update / submit / delete of its own drafts (thin over the existing `driver_payout_service`); `update` and `delete` are refused once `submitted_at` is set (it's the accountant's then), and `create_draft` refuses a second un-submitted draft for the same `(driver, period)` to stop accidental duplicates.

### Increment 1 (this build)

1. Seed the `DRIVER_PAY` module in `seeds/permissions.yml` (applied by `flask seed-apply`; the sentinel group's all-module entitlement reconciles on each run).
2. **Security fix:** add `verify_permission` to the three `service_vehicle_setting_controller` routes — GETs `DRIVER_PAY.view`, PUT `DRIVER_PAY.edit`. They ship today with `@verify_required` only, so any authenticated user can write route fuel budgets (a payout input). Closed here.
3. New `driver_pay_console_controller`: `POST /api/driver_pay/payout_preview` (`DRIVER_PAY.view` → `compute_preview`) and `POST /api/driver_pay/payouts` (`DRIVER_PAY.create` → `create_draft`), both reusing `driver_payout_service`, `redact_sensitive`, and the existing payout schemas.
4. FE Payout Review tab under `modules/DriverPay/`, reusing the existing `CreateDriverPayoutModal` preview + adjustment logic, gated by `hasPermission('DRIVER_PAY.*')`. Add the missing `per_stop` value to the FE `DriverPayoutLineType` + its exhaustive label/badge maps (a `tsc` build-breaker otherwise).

### Staged (later increments, not this build)

- **Rate Matrix** — *built (2026-10-11).* Fleet-wide `GET /api/driver_pay/rates` (paginated, filtered by driver/role/pay_basis/scope/is_active/search) plus **console-own `DRIVER_PAY`-gated** `POST /rates` + `PATCH /rates/<id>/close` + `POST /rates/<id>/replace`, thin over the existing `driver_service` effective-dated rate functions (so the console edits rates without `EMPLOYEE_SAL`). Scope note: payout compute still resolves DEFAULT scope only ([[ADR-141 — Driver Payout Line Taxonomy and Source Contract|ADR-141]] §1), so service/customer rows display with an advisory note but don't yet affect pay.
- **Route Settings** — *built (2026-10-11).* `GET /api/service_vehicle_settings/matrix?category=` returns every configured `(service, vehicle_type)` value row in one call (joined with service + vehicle-type names) for the grid; inline edits upsert via the existing `PUT`. The tenant pay-settings (`fuel_saving_*`, `driver_payout_period_*`) are edited in-console through **console-own `GET`/`PUT /api/driver_pay/tenant_settings[/<key>]`** routes, `DRIVER_PAY`-gated; the `PUT` is **category-guarded** (`update_driver_pay_setting` refuses any key whose category ≠ `driver_pay`, `AuthorizationError SETTING_NOT_DRIVER_PAY`) so `DRIVER_PAY.edit` is not a backdoor to all system settings. Consistent with own-routes — no `SYSTEM_SETTING` grant needed. **Reworked by [[ADR-147 — Catalog-Owned Service × Vehicle-Type Pairing|ADR-147]]:** the first cut let the console invent arbitrary `(service, vehicle_type)` pairs via free pickers. ADR-147 moves pair ownership to the catalog (`m_service_vehicle_type`, `SERVICE`-gated); the console's grid now reads the pairs on hand (`GET /api/driver_pay/service_lanes`), drops the pickers, and assigns only the `driver_pay` values (`FUEL_USAGE`). Route-category values (`DISTANCE`, `EXPECTED_TIME`) move to the catalog page.
- **Overview** — *built (2026-10-11), scoped down.* `GET /api/driver_pay/overview/attention?period_from=&period_to=` (default last 30d) returns three "needs attention" lists: **missing_fuel_budget** (`(service, vehicle_type)` pairs whose closed WOs have fuel data but no `FUEL_USAGE` budget — `driver_payout_service.fuel_budget_gaps` reuses the `_compute_fuel_saving_lines` gate steps 1–5 fleet-wide, placed in the same module so the two can't drift), **drivers_missing_default_per_km** (active drivers with no open DEFAULT `per_km` MAIN rate, anti-join), and **split_merge_excluded** (WOs in period excluded from fuel-saving). **KPI tiles are a deliberate FE placeholder** ("under construction") pending a real KPI system, and **fuel outliers are deferred** (no agreed definition) — both per the owner's call, so neither the structured skip-reason refactor nor a bulk live/persisted compute was needed for v1.

## Consequences

- **Good:** one surface for the role that owns driver economics; the accountant's settle flow is untouched and still gated by `PAYOUT`.
- **Good:** own-routes means a clean single-module gate, no `verify_permission` OR-semantics, no duplicated logic (thin controllers over existing services).
- **Good:** the hand-off reuses the existing draft→issue lifecycle — no new status, no migration.
- **Good:** the long-standing `service_vehicle_setting` auth hole is closed as part of increment 1.
- **Tradeoff:** parallel `/api/driver_pay/*` routes partly mirror `PAYOUT` routes. Accepted for a clean role boundary; the duplication is a thin controller layer only.
- **Tradeoff — FE:** no i18n and no route guard exist, so Thai labels stay hardcoded (label maps) and the console adds a `hasPermission` guard in-page (BE still enforces the real 403). Consistent with the app as-is.
- **Out of scope:** Rate Matrix / Route Settings matrix / Overview endpoints; scoped-rate payout parity; the fuel-outlier definition; bulk live-compute; the [[ADR-145]] cron auto-snapshot.

## Related

- [[Driver Payout]] · [[Driver Rate]] · [[ADR-141 — Driver Payout Line Taxonomy and Source Contract]]
- [[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog]] · [[ADR-143 — Fuel-Saving Driver Incentive]] · [[ADR-144 — Setting Categories]] · [[ADR-145 — Driver Payout Period Setting]]
- [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] (the draft→issue lifecycle the hand-off rides)
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)|ADR-114]] (new user-facing errors go through the catalog)
- [[Unplanned Topics and Remaining Decisions]] (origin; staged increments tracked there)
