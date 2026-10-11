# ADR-145 — Driver Payout Period Setting

#decision #module/billing #module/driver-mgmt #status/active

## Status

Accepted, **v1 = display + default only**. Records the tenant's driver-pay cycle (งวด) as tenant [[System Setting]] rows so the FE can show it and pre-fill payout dates. It does **not** change payout computation and does **not** run anything on a schedule — the cron auto-snapshot that will read these keys is a future ADR (tracked in [[Unplanned Topics and Remaining Decisions]]).

## Context

The [[Driver Payout]] period is implicit: a caller passes `period_from` / `period_to` and the compute reads work in that window (`driver_payout_service.compute_preview` / `preview` / `issue`). Nothing stores *when a tenant's pay cycle falls*, so every cycle the operator picks dates by hand and nothing can derive "the current งวด." Real cycles are rule-based: *every 27th*, *last Friday of the month*, *bi-weekly*.

This is config, not structure — the [[System Setting]] catalog (key / value_type / default) already fits. No new table or model is needed; the decision is **which keys, what values, and how far v1 goes**.

## Decision

### Two tenant settings (category `driver_pay`, per [[ADR-144 — Setting Categories|ADR-144]])

| Key | type | default | meaning |
|---|---|---|---|
| `driver_payout_period_rule` | enum `day_of_month \| last_friday \| biweekly` | `day_of_month` | how the cycle boundary is defined |
| `driver_payout_period_day` | int | `27` | day-of-month boundary when `rule = day_of_month` (1–28); ignored by the other rules |

Two keys, not one: a single enum can't carry the "which day" number for the common `day_of_month` case, and a day-param alone can't express `last_friday` / `biweekly`. This mirrors the [[ADR-143 — Fuel-Saving Driver Incentive|ADR-143]] loss-seam style — model the knob now, keep the enum closed to what is understood (`biweekly`'s anchor date is deferred with it).

Both are ordinary catalog rows seeded in `seeds/system_settings.yml`; the enum carries Thai `options`. They are read/written through the existing `system_setting_service` surface and the Settings UI — no new service, controller, schema, or migration.

### v1 scope — read it, don't act on it

- The FE **displays** the cycle and uses it to **pre-fill** the default `period_from` / `period_to` on the payout draft screen. The operator can still override the dates; the compute path is unchanged and still takes explicit dates.
- The backend adds **no date-derivation** and **no scheduler** in v1. Deriving `(period_from, period_to)` from the rule, and a cron that auto-snapshots a *draft* [[Driver Payout]] per driver at each boundary for operators to verify before issue ([[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes|ADR-051]] — the auto-draft stays a draft until a human issues), are a **future ADR**. These keys are the seam that cron will read.

```mermaid
flowchart LR
  S["driver_payout_period_rule / _day<br/>(tenant SystemSetting)"] -->|v1| FE["FE: show งวด + pre-fill<br/>period_from / period_to"]
  S -.->|future ADR| CRON["cron: derive dates →<br/>auto-draft DriverPayout per driver"]
  CRON -.-> VERIFY["operator verifies → issue<br/>(ADR-051 append-only)"]
```

## Consequences

- **Good:** the งวด becomes a visible, editable tenant config instead of tribal knowledge; the payout screen stops asking for dates cold.
- **Good:** zero risk to the compute path — pure catalog seed + FE prefill. No migration (settings are rows in an existing table).
- **Good:** the cron feature has its config and its seam defined; building it later adds a scheduler and a date-derivation helper, not a schema change.
- **Tradeoff:** `day_of_month` is capped at 28 to avoid month-length edge cases (29–31 / Feb); a tenant wanting "last day" uses a future `month_end` rule value, not day 31. Noted, not built.
- **Out of scope:** date derivation, `biweekly` anchor, the cron auto-snapshot, holiday/weekend shifting, per-driver cycle overrides.

## Related

- [[System Setting]] · [[Driver Payout]] · [[ADR-144 — Setting Categories]] (the `driver_pay` category these join)
- [[ADR-141 — Driver Payout Line Taxonomy and Source Contract]] · [[ADR-051 — Billing Documents Append-Only, Reversed by Credit Notes]] (the issue model the future cron respects)
- [[Unplanned Topics and Remaining Decisions]] (the deferred cron auto-snapshot)
