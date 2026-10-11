# ADR-144 — Setting Categories

#decision #module/platform #status/active

## Status

Accepted. Adds a single `category` column to both setting-definition catalogs — `m_system_setting` ([[System Setting]]) and `m_service_vehicle_setting_def` ([[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog|ADR-142]]) — so the FE can section a flat settings list and a consumer can fetch just the settings it needs. Promoted from the "Settings categories / tags" backlog item.

## Context

Both setting catalogs are flat lists of codes. Two concrete needs:

1. **The Settings page has no sections.** `list_settings()` returns every key in one alphabetical blob. As the catalog grows (check-in, finance, inventory, depot, tracking, driver-pay…) this is unreadable.
2. **No consumer can fetch a subset.** The forthcoming Driver Payment Console (see [[Unplanned Topics and Remaining Decisions]]) needs "just the driver-pay settings" — the tenant knobs that drive pay (`fuel_saving_*`, the payout period of [[ADR-145 — Driver Payout Period Setting|ADR-145]]) and the per-`(service, vehicle_type)` `FUEL_USAGE` budget — without pulling the whole catalog and filtering client-side.

## Decision

### One `category` string, not tags

Each catalog def gets `category` — `VARCHAR(50)`, **nullable**, a lowercase machine key (`driver_pay`, `tracking`, `checkin`…). One category per setting, not a tag array: sectioning and "fetch my settings" both need exactly a single grouping key, and a nullable column is a trivial additive migration. Multi-tag classification is a [[Unplanned Topics and Remaining Decisions|backlog]] item if a real need appears; it is deliberately **not** built now.

- **Machine key, not a label.** `category` is a stable snake_case token. The Thai section heading is the FE's concern (it maps token → heading), exactly as the FE already owns everything else chrome-side. The stored Thai text stays on `description` (the per-setting operator label).
- **Nullable = ungrouped.** A def with no category is valid; the FE drops it into an "อื่นๆ / Other" section. No backfill is forced, though this ADR seeds categories onto every existing key.
- **Seeded from YAML.** Both seed files gain an optional `category:` field per entry; the two seeders (`seed-system-settings`, `seed-service-vehicle-settings`) read it and set/refresh it alongside the other metadata, under the same non-destructive upsert contract (value rows in `t_tenant_setting` / `t_service_vehicle_setting` untouched).
- **Filterable endpoint.** `GET /api/system_settings?category=driver_pay` and `GET /api/service_vehicle_settings/defs?category=driver_pay` return only matching defs; no param returns all (unchanged default). The filter is applied in the service / repository, not the controller.

### Category vocabulary (seeded)

The vocabulary is a convention, not an enum — a new category is just a new string in the seed. Initial assignment:

| Category | `m_system_setting` keys | `m_service_vehicle_setting_def` codes |
|---|---|---|
| `checkin` | `checkin_radius_m`, `ambiguous_checkin_mode`, `ambiguous_checkin_radius_m` | — |
| `finance` | `tenant.vat_rate`, `billing.payment_overpay_cap_multiplier` | — |
| `inventory` | `inventory.cogs_window_months` | — |
| `depot` | `company_depot_lat`, `company_depot_lng` | — |
| `bewagon` | `bewagon.enforcement_enabled` | — |
| `maintenance` | `maintenance_credibility_k` | — |
| `cost` | `cpk_true_visible`, `type_cpk_true_min_km_coverage`, `type_avg_min_vehicle_km` | — |
| `detention` | `detention_free_time_min`, `detention_rate_per_hour` | — |
| `route` | `route_deviation_corridor_m` | `DISTANCE`, `EXPECTED_TIME` |
| `planner` | `planner.settings.presets`, `planner.settings.workspace` | — |
| `tracking` | the nine `tracking_link_*` keys | — |
| `driver_pay` | `fuel_saving_driver_share`, `fuel_saving_loss_mode`, `fuel_saving_loss_percent`, `fuel_saving_loss_cap_thb`, `driver_payout_period_rule`, `driver_payout_period_day` | `FUEL_USAGE` |

`driver_pay` is the first category with a real second consumer (the console, via `?category=driver_pay`); the rest exist to make the Settings page legible today.

## Consequences

- **Good:** the Settings page sections cleanly; the console fetches `?category=driver_pay` server-side and gets exactly its knobs across both catalogs with one vocabulary.
- **Good:** purely additive — a nullable column + optional YAML field + an optional query param. No existing read path changes behaviour when `category` is absent.
- **Tradeoff:** one category per setting. A setting that logically belongs to two sections (rare) picks one. Tags remain a backlog option.
- **Tradeoff:** the vocabulary is seed-convention, not a constrained enum — a typo'd category in the YAML silently makes a one-off section. Acceptable; the seed files are small and reviewed.
- **Out of scope:** tag arrays; per-tenant category overrides; a category catalog table. The string is enough.

## Related

- [[System Setting]] · [[ADR-142 — Per-(Service, Vehicle Type) Settings Catalog]] (the two catalogs this amends)
- [[ADR-145 — Driver Payout Period Setting]] (adds `driver_pay` keys that rely on this)
- [[ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)|ADR-114]] (Thai labels stay on `description`; `category` is a machine key)
- [[Unplanned Topics and Remaining Decisions]] (origin — "Settings categories / tags"; Driver Payment Console is the consumer)
