# System Setting

#concept #module/platform #status/active

> Generic typed key/value store for tenant-tunable system parameters. Read by services as needed; cached in-process with short TTL. Introduced alongside [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]].

## Definition

A SystemSetting is a single configuration knob, addressed by a stable string key. Values are stored as strings with a companion `value_type` field that tells the caller how to coerce. The settings table is a thin abstraction over a key/value config — by design it is **not** a generic feature-flag platform, and not the right place for per-user preferences or per-customer policy. Those belong on the relevant domain entity.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `system_setting_id` | int | PK |
| `key` | string(100) | Unique stable identifier. Snake_case. e.g. `checkin_radius_m`. |
| `value` | string(500) | Stored as text; coerced on read per `value_type`. |
| `value_type` | enum | `int` / `str` / `bool` / `enum`. The caller's accessor enforces the coercion. |
| `description` | text? | Human-readable note about what this knob does and what units it is in. Surfaced in the settings UI. |
| audit fields | | per `AuditMixin` |

`UNIQUE(key)`. Indexed by key (the only access pattern).

## Read Pattern

Services read settings via a small accessor module — never raw SQL inline. The accessor caches resolved values in-process for a short TTL (5 minutes is a reasonable default, mirroring the cache strategy in [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]]). On miss the accessor queries the row, coerces by `value_type`, and stores both the coerced and raw values.

```
def setting_int(key: str) -> int: ...
def setting_str(key: str) -> str: ...
def setting_bool(key: str) -> bool: ...
def setting_enum(key: str, choices: set[str]) -> str: ...
```

A missing key raises a config error — settings the system depends on are seeded on migration; "use a default if missing" hides bugs.

## Write Pattern

Edits go through a settings controller protected by a permission node (`SYSTEM_SETTING.edit`). The service updates the row, bumps `updated_*` per `AuditMixin`, and invalidates the in-process cache for that key on the writing process. Cross-process invalidation is "wait for TTL" in v1 — settings change rarely and a 5-minute lag is fine.

## Seeded Keys

Initial seed (migration ships these rows):

| key | type | default | description |
|---|---|---|---|
| `checkin_radius_m` | int | `200` | Radius (metres) for non-ambiguous-location checkin pass/fail. Per [[ADR-060]]. |
| `ambiguous_checkin_mode` | enum(`skip`,`radius`) | `radius` | Behaviour for stops where `OrderLocation.is_ambiguous=true`. `skip` records presence without comparison; `radius` uses the wider radius below. |
| `ambiguous_checkin_radius_m` | int | `5000` | Radius (metres) applied when `ambiguous_checkin_mode='radius'`. |

Future settings (not in this ADR's scope): default fuel-price source preference, default odometer-tolerance, etc. — added per ADR as needed.

## What This Is Not

- **Not feature flags.** No targeting rules, no rollout percentages, no audience splits. If a feature needs gradual rollout, that is a separate concern.
- **Not per-customer config.** Customer-specific policy (e.g. partial-invoice rules per [[ADR-011]]) lives on the `Customer` row. SystemSetting is tenant-global.
- **Not for code-derived constants.** Things that should never differ between deployments stay in code. Settings are knobs an operator might intentionally turn.
- **Not for secrets.** Credentials, API keys, JWT secrets stay in environment variables.

## Related

- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — first consumer
- [[ADR-054 — Cost Lookup Cache with 5-Minute Read-Through TTL]] — caching pattern this borrows
