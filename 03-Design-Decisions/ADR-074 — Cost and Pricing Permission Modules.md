# ADR-074 — Cost and Pricing Permission Modules

#decision #module/pricing-console #module/auth #status/active

## Status

Active. Splits two new permission modules out from the existing `REPORT.*` and `ORDER.*` namespaces to support [[Pricing Console — Overview|Pricing Console]] and adjacent cost-context surfaces.

## Context

The TMS permission tree is a flat list of `MODULE.action` strings (`VEHICLE.view`, `EMPLOYEE.edit`, …). Each module groups related capabilities; each action is the verb. Today, cost data is gated behind `REPORT.*` because the only surfaces that expose it are reports — finance-scoped by design and retrospective by lifecycle.

The Pricing Console changes that. It is:

- **Forward-looking, not retrospective.** It supports the decision *before* a quote is sent, not the audit *after* a WO is run.
- **Operational, not finance.** Its primary users are sales and planners, not the finance team.
- **Cost-reading, not report-running.** It consumes the same cost primitives reports consume, but presents them in a tool surface, not an XLSX export.

Folding pricing-console permissions into `REPORT.*` is wrong on two counts: it forces sales users to acquire finance scope to do their job, and it obscures the audit boundary between "I ran a report" (auditable artifact in `t_report_run`) and "I read cost context inline" (no artifact, just a screen read).

Folding pricing-console permissions into `ORDER.*` is also wrong. A quote precedes an order; granting order rights to access pricing would force junior sales staff to also hold order-creation rights, expanding their blast radius.

There is a related but distinct need: small cost-context widgets at non-console surfaces (Quotation detail card, Order detail card, dashboard tile, Monthly Operational Cost FE page top panel — per [[Pricing Console — Overview]]#Other Surfaces). These surfaces need cost-read scope too, but not pricing-write scope. A planner viewing today's overhead burn doesn't need to create quotes.

## Decision

**Introduce two new permission modules: `COST` (cost-context read) and `PRICING` (pricing console + quote write). Both are independent of `REPORT.*` and `ORDER.*`.**

### Module definitions

| Module    | Action   | Grants                                                                                                                                                                                                                                                                                                         |
| --------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `COST`    | `view`   | Read the [[Operation Cost Snapshot]] endpoint and the cost rate primitives that feed it (CostRules, CostEvents, CostPerKm, DriverRate). Required by any surface that displays cost numbers inline — Pricing Console, [[Monthly Operational Cost]] FE page, Quotation/Order detail cost cards, dashboard tiles. |
| `PRICING` | `view`   | Open the Pricing Console page in read mode (existing Quotation draft loads, but save and scenario-edit are disabled).                                                                                                                                                                                          |
| `PRICING` | `create` | Create new Quotation drafts from the console.                                                                                                                                                                                                                                                                  |
| `PRICING` | `edit`   | Modify existing Quotation drafts from the console.                                                                                                                                                                                                                                                             |
| `PRICING` | `delete` | Delete Quotation drafts from the console.                                                                                                                                                                                                                                                                      |

Action naming follows the existing codebase convention (`create/edit/view/delete`) used by every other module in `seeds/permissions.yml` — not the custom `quote_*` names initially drafted. Same semantic intent, codebase-consistent shape.

**Main-vs-sub-module convention.** Permission checks always target sub-modules (level 2), never main modules (level 1). Main modules group related sub-modules in the seed and sidebar; they do not gate endpoints. So this ADR introduces:

- `PRICING` (level 1, main) — sidebar grouping for pricing-related surfaces. Not used in any `@decode_and_verify_permission_jwt` call.
- `PRICING_CONSOLE` (level 2, parent_code: PRICING) — the actual permission target for the Pricing Console endpoints.

Likewise the existing `COST` main module groups operation-cost surfaces; the snapshot endpoint reuses the existing `OPERATION_COST` sub-module under it (since the data being read is operation-cost data). No new sub-module added under `COST`.

`COST` reuses the pre-seeded module at `seeds/permissions.yml` (which already exposes `create/edit/view/delete`). The console only requires `OPERATION_COST.view`; the other COST actions remain available for the dedicated cost CRUD surfaces (CostRule editor, etc.).

`PRICING_CONSOLE.create` strictly requires `PRICING_CONSOLE.view`. Likewise for `edit` and `delete`. The framework enforces transitive prerequisites — see [[Authorization]] for the existing pattern.

### Role suggestions (seeds)

Tenant role seeds set these at bootstrap per [[ADR-068]]. Defaults:

| Role | Permissions added |
|---|---|
| Sales / Pricing | `OPERATION_COST.view`, `PRICING_CONSOLE.view`, `PRICING_CONSOLE.create`, `PRICING_CONSOLE.edit`, `PRICING_CONSOLE.delete` (Thai: "คำนวณราคา" — create/edit/delete refer to Quotation drafts originated in the console) |
| Planner | `OPERATION_COST.view`, `PRICING_CONSOLE.view` (read-only — planners can review a quote's pattern but not modify) |
| Finance | `REPORT.*` (unchanged); optionally `OPERATION_COST.view` if they want inline overhead context outside reports |
| Owner / Admin | All of the above |
| Driver-mobile | None — drivers do not see cost surfaces |
| Controller | `OPERATION_COST.view`, `PRICING_CONSOLE.view` (operational read, no create) |

Tenants override these per their org structure. The seed is a starting point, not a constraint.

### `REPORT.*` stays separate

The existing `REPORT.monthly_operational_cost.run`, `REPORT.wo_burdened_pl.run`, and other report scopes are unchanged. A finance user with `REPORT.*` and no `OPERATION_COST.view` can still run the Monthly Operational Cost report and read its XLSX output — the report's permission gate is independent. The two scopes serve different needs:

- `REPORT.*` = "I want an exported, audited, finance-grade artifact for this period."
- `OPERATION_COST.view` = "I want to read cost numbers in an operational tool I'm using right now."

A user can have either, both, or neither.

## Alternatives Considered

### A. Extend `REPORT.*` to cover the console

Add `REPORT.pricing_console.run` and call the console "a special interactive report." **Rejected.** The console is not a report — it has no run record, no exportable artifact, no period scope. Forcing it into `REPORT.*` conflates two genuinely different things and trips up role-based access controls (sales would inherit finance scope it does not need).

### B. Single combined `PRICING` module covering cost view + quote write

Drop `COST` and have `PRICING_CONSOLE.view` also grant cost-read everywhere. **Rejected.** The Quotation card and Order card widgets need cost read but live outside the Pricing module. A planner who reads quotes shouldn't auto-acquire pricing rights, and a user who reads cost context on the dashboard shouldn't need to inherit pricing scope. The two concerns are different in audience and intent.

### C. Reuse `ORDER.*` for `quote_*` actions

Map `PRICING_CONSOLE.create` onto `ORDER.create` (since Quotation is in Order Management). **Rejected.** A quote precedes an order. Granting order-creation to a junior sales user expands their blast radius beyond what their role needs. The Quotation lifecycle (`draft → sent → accepted/rejected/expired`) is upstream of the Order lifecycle, and the permissions should follow the lifecycle boundary.

### D. Per-surface micro-permissions

Define `QUOTATION_CARD.view`, `ORDER_CARD.cost_view`, `DASHBOARD_TILE.cost_view`, etc., one per widget. **Rejected.** Granularity bloat for no benefit. The user-facing distinction is "can read cost numbers" vs "cannot." `OPERATION_COST.view` captures it once.

### E. Permission inheritance from `MONTHLY_OPERATIONAL_COST.*`

Tie cost-read to whichever permission gates the existing Cost Ledger CRUD surfaces. **Rejected.** Those CRUD surfaces are admin-edit scopes (`COST_RULE.create`, `COST_RULE.edit`), held by accountants. The read scope for operational use is a different audience.

## Consequences

- **Good:** Sales and planners get the read scope they need without finance scope. Finance keeps `REPORT.*` clean. Clear audit boundary between "interactive read" and "exported artifact."
- **Good:** `OPERATION_COST.view` is reusable for every surface that displays cost numbers — current (console, MOC page panel, Quotation card, Order card) and future (dashboard tile, ad-hoc inline tooltips, etc.). One gate, many surfaces.
- **Good:** `PRICING.*` actions split cleanly along lifecycle stages — `view` (open), `create` (save new), `edit` (modify), `delete` (remove draft). Matches the standard CRUD shape used by every other module in `seeds/permissions.yml`.
- **Good:** Tenants can fine-tune at the action level. A read-only sales-support role gets `PRICING_CONSOLE.view` and `OPERATION_COST.view`, no creation.
- **Tradeoff:** Two new modules to bootstrap into the permission tree at every tenant. Coordinate with [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]] — both modules must be in the manifest, both must seed default roles.
- **Tradeoff:** Existing tenants need a one-time role update to grant the new permissions to the right users. Migration: at the rollout window, seed `OPERATION_COST.view` to all current `REPORT.monthly_operational_cost.run` holders (preserves finance access pattern), and seed `PRICING.*` to whichever role currently holds Quotation CRUD rights.
- **Tradeoff:** Forgetting `OPERATION_COST.view` when granting `PRICING_CONSOLE.create` makes the console useless (cost numbers won't render). The framework's transitive-prerequisite enforcement should catch this — `PRICING_CONSOLE.create` declares dependency on `OPERATION_COST.view` at the role-binding layer, so the bootstrap UI flags the omission.

## Migration

- Add `COST` and `PRICING` to the module manifest per [[ADR-068]].
- Seed default role permissions per the table above at next tenant provision.
- One-off backfill for existing tenants: cron or migration script grants `OPERATION_COST.view` + `PRICING.*` to current Quotation-CRUD role-holders. Conservative — keeps existing capability, adds the new explicit scope.
- Update the FE permission-checking helpers to recognise the new module/action combinations.

## Related

- [[Pricing Console — Overview]]
- [[ADR-073 — Pricing Console as Sandbox-and-Quote-Editor]]
- [[ADR-068 — Tenant Bootstrap, User Provisioning, and Module Manifest]]
- [[ADR-067 — Permission Token Binding to Authenticated User]]
- [[ADR-066 — Entitlement Enforcement via Write-Time Permission Strip]]
- [[Authorization]]
- [[Report — Monthly Operational Cost]] — uses `REPORT.*` (unchanged)
- [[Report — WO Burdened P&L]] — uses `REPORT.*` (unchanged)
- [[Quotation]] — destination entity for `PRICING_CONSOLE.create/edit/delete` actions
