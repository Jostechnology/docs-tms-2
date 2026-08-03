# ADR-114 — Dual-Locale Message Layer (Thai user text, English logs)

#decision #module/platform #module/cost-ledger #module/pricing-console #status/active

## Status

Accepted — 2026-07-15. **Amended same day after a four-agent codebase fact-check** (tms-2, tms-2-web, tms-mcp): pilot-table corrections (Appendix A), bypass-path specs (§3a), `wo_cost_service` warning shape (§4a), label-resolution plan (§5a), coupled FE consumers (Appendix C). **Implementation scope: BE (`tms-2`) + FE (`tms-2-web`) only** — `tms-mcp` and the mobile app are consumers that need no change in this rollout. **Phases 0 + 1 + 1.5 IMPLEMENTED & COMMITTED 2026-07-15** on `saas-dev` (BE `73eed93`, FE `9d42b99`; not pushed) — infrastructure, full pilot conversion, and the four coupled FE consumers. Phase 2+ (module-by-module, ~1,700 raises) remains; this ADR is the spec for those follow-up passes. Cross-cutting platform decision; touches `app/exception.py`, `app/app.py` (global error handler), and — incrementally — every service that raises an `AppException` or appends a cost-estimation warning. Does not conflict with any existing ADR; it is additive. Relates to [[ADR-054 — Cost Cache TTL]] (warnings ride on the same estimate responses) and the cost-estimation warnings introduced across [[ADR-090 — Typed Tractor Slot]] / [[ADR-099 — Compute-on-Read Cost Per Km; Tire Rate Includes Repair|ADR-099]].

## Context

The API speaks English to end users. Every `AppException` carries a single `message` string; the global handler in `app/app.py` returns it verbatim as the JSON `error` field **and** logs it. Cost-estimation surfaces (Pricing Console, VRP) return a `warnings: string[]` array of raw English strings straight to the FE (now rendered per the CostStackPanel work, 2026-07-15).

Two problems:

1. **End users are Thai and mostly non-technical.** Messages like `"An open rate already exists for this (driver, role, pay_basis, scope) combination [rate_id=15]. Close it first."` or `"Maintenance CPK cold-start: no per-vehicle history; using VehicleType prior"` are meaningless to an operator. They leak internal vocabulary (CPK, sibling-draft, pay_basis, entity_type) and raw numeric ids.
2. **The same string serves two masters.** Developers need the technical English (with ids, enum names, internal terms) for logs/stdout/debugging; users need friendly Thai. Today one string tries to be both and fails at both.

The system has **~1,700 raise sites** of the `AppException` family (1,519 in `app/services/`; ValidationError 802, NotFoundError 422, MissingFieldsError 286, UniqueError 37, …) plus dozens of warning sites. Locale is already ad hoc in *both* directions: ~10 files raise in **Thai** today (`auth_service`, `user_repository`, `api_auth`) while everything else is English. A find-and-replace to Thai would (a) destroy the technical detail devs rely on in logs, (b) bury ids that support needs, and (c) be unmaintainable — translations scattered across hundreds of files.

The requirement (operator ask, 2026-07-15): *"turn this into an interface where we print/stdout in our technical terms and return Thai user-friendly text back,"* and *"use human-readable code (plate, employee code) instead of numeric id."*

## Decision

Introduce a **dual-locale message layer**: one central catalog holds every message in two renderings — technical English (logs) and user-friendly Thai (client) — keyed by a stable `code`. Exceptions and warnings both flow through it. English never reaches the client; Thai never reaches the logs.

### 1. The `Msg` primitive and the catalog

New package `app/messages/` (see **Layout** below). A `Msg` is a pair of `str.format` templates plus its own code:

```python
class Msg:
    def __init__(self, code: str, en: str, th: str):
        self.code, self.en, self.th = code, en, th

CATALOG: dict[str, Msg] = {}

def register(code: str, en: str, th: str) -> None:
    if code in CATALOG:
        raise RuntimeError(f"duplicate message code: {code}")
    CATALOG[code] = Msg(code, en, th)

def render(code: str, **ctx) -> tuple[str, str]:
    """Return (english_for_logs, thai_for_user). Missing code / missing
    context key must NEVER raise into the request path — fall back to the
    code itself so a translation bug degrades to an ugly-but-safe message."""
    m = CATALOG.get(code)
    if m is None:
        return code, code
    try:
        return m.en.format(**ctx), m.th.format(**ctx)
    except Exception:
        return f"{code} {ctx}", code
```

The catalog is the single source of truth for translations. Adding/editing a message = one edit here. Codes are `SCREAMING_SNAKE`, namespaced by domain prefix (`DRIVER_RATE_*`, `COST_*`, `FUEL_*`, `SUBCON_*`, `VEHICLE_*`, `QUOTE_*`, …). See §9 for the naming rule.

**Layout:** `app/messages/` is a **package from day one** — `__init__.py` holds `Msg`, `CATALOG`, `register`, `render`, `warn`, `warn_reason`; `labels.py` holds the enum→Thai maps of §6. (A flat `app/messages.py` module cannot coexist with `app/messages/labels.py`; the original "start single-file" idea is dead.) Registration: `register(...)` calls grouped in per-domain files (`app/messages/driver.py`, `app/messages/cost.py`, …) imported by `__init__.py` once the catalog grows past ~40 entries; the pilot seed may live in `__init__.py`.

### 2. Dual-message `AppException` (backward compatible)

`app/exception.py` base gains `dev_message` / `user_message` / `code`, keeping the old single-`message` constructor working so **no existing `raise` breaks**:

```python
class AppException(Exception):
    status_code = 500
    message = "An error occurred"          # class default, still honored

    def __init__(self, message=None, *, code=None, dev=None, user=None):
        self.code = code
        # legacy: a lone positional message is used for BOTH sides
        self.dev_message  = dev  or message or self.message
        self.user_message = user or message or self.message
        # legacy alias — MUST remain a plain writable instance attribute
        # (planning_service mutates e.message in flight today; §3a)
        self.message = self.dev_message
        super().__init__(self.dev_message)

    @classmethod
    def of(cls, code: str, **ctx):
        from app.messages import render
        en, th = render(code, **ctx)
        return cls(code=code, dev=en, user=th)
```

- Legacy `raise ValidationError("x")` → `dev==user=="x"`, `code is None`. Renders identically to today. **Migration is opt-in, per call site.**
- New `raise ValidationError.of("DRIVER_RATE_OPEN_EXISTS", driver=..., ...)` → English to logs, Thai to user, stable code on the wire.
- `HandlerError` keeps its **two-positional** `__init__(status_code, message)` — 8 call sites in `app/services/event_handlers.py` depend on it; add the same `dev`/`user`/`code` kwargs *after* the positionals. Its direct `self.message = message` assignment stays legal — **never turn `message` into a property**.
- All subclasses inherit `.of()` and return the correct subclass instance (classmethod on `cls`). All other subclasses are class-attribute-only (verified: none override `__init__`, none are constructed with more than one positional). `raise AppException(str(e))` directly on the base (10 sites in `auth_service`/`user_service`) is single-positional — unaffected.

### 3. Global handler — log English, return Thai, expose `code`

`app/app.py::handle_app_exception`:

```python
@app.errorhandler(AppException)
def handle_app_exception(e):
    _log.warning("app_exception",
                 code=getattr(e, "code", None),
                 error=getattr(e, "dev_message", None) or getattr(e, "message", None),
                 status=e.status_code)
    return jsonify({
        "error": getattr(e, "user_message", None) or getattr(e, "message", None),  # Thai
        "code":  getattr(e, "code", None),   # stable machine key (may be null for legacy)
        "status": e.status_code,
    }), e.status_code
```

- `error` becomes the **Thai** string (was English). This is the observable behavior change for clients.
- `code` is **added** to the response (nullable). FE may ignore it now; it future-proofs FE-side i18n and lets FE branch on error identity without string-matching.
- The generic `Exception` handler (500) still returns `f"Error : {str(e)}"` — unhandled crashes are developer-facing by definition and stay English (they carry no `user_message`). Not in scope to translate.
- Logging idiom verified: `app/app.py` already uses structlog kwargs (`_log = structlog.get_logger()`), so the pseudocode above is the existing style. The rest of the app logs via stdlib `%`-style — fine; the dual-locale layer only requires structlog where `render`/`warn` log, i.e. inside `app/messages/` and the handler.

### 3a. Bypass paths — error responses that do NOT go through the global handler

The global handler is not the only serializer. These must be updated (or explicitly left legacy) so Thai + `code` reach the FE consistently:

1. **VRP trip-index protocol** (`planning_service.py:391`, `planning_controller.py:223-238`). Today the service *mutates* `e.message` to prepend `trip[{idx}]: ` and the controller regex-parses it back out to return `trip_index` to the FE. **Replace the string protocol with a structured attribute**: service sets `e.trip_index = idx` (no message mutation); controller reads `getattr(e, 'trip_index', None)` and returns `{success, error: user_message, code, trip_index, status}`. Kills the fragile coupling while we are touching the exception class anyway.
2. **RQ job result dicts** (`vrp/plan_job.py:34-37`, `pricing_vrp_job.py:38-39`) serialize `{"ok": False, "error": e.message, "status_code": …}`, later surfaced by `pricing_console_controller.py:250`. Change to `{"ok": False, "error": e.user_message, "code": e.code, "dev": e.dev_message, "status_code": …}`; the controller returns `error` (Thai) + `code` and logs `dev`.
3. **`vrp/commit_service.py:259-263`** embeds child-failure `e.message` into a new `ValidationError`; when converted, embed `dev_message` into the dev text and `user_message` into the user text.
4. **`api_auth.py` 401/403 bodies** use a different key (`{"message": …}`) and never raise `AppException`; several are already Thai. Out of scope for Phase 0; converted in the Auth module phase (Phase 2+), keeping the `message` key.
5. **Ad-hoc controller guards** (~20 sites of `return jsonify({"error": "…"}), 400` without raising, e.g. `order_controller.py:45`). Un-migrated legacy; each module's Phase 2+ pass converts them to proper raises.
6. **404/429/generic-500 handlers** keep their current (differing) shapes and English — developer-facing, unchanged.

### 4. Warnings interface (cost estimation and anywhere else)

Cost services accumulate `warnings: list[str]` returned on the estimate payload and rendered by the FE. Keep the wire shape `string[]` (FE untouched), but make the strings **Thai** while logging the **English**:

```python
# app/messages.py
def warn(code: str, warnings: list | None = None, **ctx) -> str:
    """Render a warning: log the English detail, return the Thai string.
    If `warnings` is passed, also appends the Thai string to it (convenience)."""
    en, th = render(code, **ctx)
    _log.info("estimate_warning", code=code, detail=en)
    if warnings is not None:
        warnings.append(th)
    return th
```

Call sites change from `warnings.append("missing km/L — fuel cost is 0")` to `warn("FUEL_NO_KMPL", warnings, plate=plate)`. The dev sees the English (with vehicle id/plate, fuel_type_id, date) in structured logs; the user sees Thai in the response.

> **Optional richer shape (deferred).** A future revision may change the wire to `warnings: [{code, text, severity}]` so the FE can style by severity and localize independently. Out of scope here to avoid an FE contract change; the `code` is already logged, so upgrading later is non-breaking. If adopted, `severity ∈ {info, warn, error}` with cost cold-starts = `info`, missing-rate = `warn`.

Notes from the fact-check: `trip_cost_service` threads `warnings: list[str]` as a parameter into every private helper and de-dups the rendered strings (`list(dict.fromkeys(warnings))`) — `warn()` drops in cleanly, and since it returns strings the de-dup and the FE `string[]` contract are preserved. Neither cost service logs/prints anything today, so the English log line from `warn()` is strictly new signal.

### 4a. `wo_cost_service` close-time warnings are a dict, not a string list

`wo_cost_service` builds `warnings: dict[bucket → {"reason": str, …ids}]` (`:857-859`, `:912`, `:928`) attached to the cost breakdown — `warn()`'s list-append does not fit. Rule: the **`reason` string** goes dual-locale (Thai out, English logged) via a second helper; sibling id keys (`fuel_type_id`, `vehicle_id`, `fallback_effective_from`) stay raw:

```python
def warn_reason(code: str, **ctx) -> str:
    """render + log the English detail, return the Thai reason string (dict-shaped warnings)."""
    en, th = render(code, **ctx)
    _log.info("estimate_warning", code=code, detail=en)
    return th
```

Pilot converts the two fuel reasons (`WO_FUEL_NO_DATE`, `WO_FUEL_PRICE_FALLBACK`) and the tire-default note (`WO_TIRE_AMORT_DEGENERATE` — the Vehicle here is a real ORM object, plate available). The raw exception passthrough at `:912` (`{'reason': str(e), …}`) stays un-migrated — it carries arbitrary dev text by design.

### 5. Human-readable codes, not numeric ids

User-facing Thai templates must reference **business-readable identifiers**, never raw PKs:

| Raw (dev/log) | User-facing (Thai template) | Source |
|---|---|---|
| `driver_id=8` | driver `full_name` (e.g. "สมชาย ใจดี"), or `employee_code` | `Driver.full_name` / `employee_code` |
| `vehicle_id=13` | `plate_number` (e.g. "หก 6666") | `Vehicle.plate_number` |
| `vehicle_type_id=12` | `VehicleType.name` (e.g. "4W") | `VehicleType.name` |
| `fuel_type_id=9` | `FuelType.name_th` (e.g. "ดีเซล B20") | `FuelType.name_th` |
| `rate_id=15` | omit from Thai, or show as "(รหัส 15)" only if needed for support | — |
| enum `MAIN` / `PER_KM` / `DEFAULT` | Thai label ("คนขับหลัก" / "ต่อกิโลเมตร" / "ค่าเริ่มต้น") | label maps (§6) |

The **English** template keeps the ids (for log correlation); the **Thai** template takes the resolved human labels as context. The caller is responsible for passing resolved values — e.g. the service already holds the `Driver`/`Vehicle` object, so `driver=driver.full_name, plate=vehicle.plate_number`. Where the caller only has an id and no cheap object, it may pass the id and the Thai template shows "(รหัส {id})" as a last resort — but the preference is always the human label.

### 5a. Label resolution plan — `trip_cost_service` holds cache dicts, not ORM objects

The "service already holds the object" assumption is false in the pilot's biggest file: `trip_cost_service` consumes **`cost_cache` dicts**, never ORM instances. Per-site reality and the additions needed:

- **Plate**: available wherever a `vehicle` dict is in scope (`_ser_vehicle` includes `plate_number`) — the fuel sites have it; `_compute_maintenance_cpk` / `_compute_tire_amortization` receive only `vehicle_id` → **pass the vehicle dict (or plate) down** from `_estimate_in_house`, which holds it.
- **VehicleType name**: in the `vt` dict — but `vt` may be `{}` (unknown type); Thai templates degrade to "ประเภทรถนี้".
- **FuelType label**: NOT exposed by cost_cache today (`get_fuel_emission_factor` returns only a float). **Add read-through `cost_cache.get_fuel_type_label(fuel_type_id)`** returning `name_th or name` (`FuelType.name_th` exists at `con_sqlalchemy.py:2124`, nullable).
- **Driver names** (`COST_ASSIGNED_DRIVER_NO_RATE`): `assigned` entries carry only `driver_id` (built in `wo_cost_service.py:355-363` / `pricing_console_service.py:262-265`) — **add read-through `cost_cache.get_driver_names(ids)`** returning `full_name`s; degrade to "คนขับที่เลือก" when unavailable.
- **Subcontractor name** (`SUBCON_NO_RATE`): id only in scope — **add read-through `cost_cache.get_subcontractor_name(sub_id)`**.
- **`COST_RULE_OPEN_EXISTS`** (`cost_ledger_service`): the hard one — no entity object in scope, only `(entity_type, entity_id)`; a human `{entity}` label needs an entity_type-dispatched lookup. Acceptable v1 fallback: "(รหัส {entity_id})" per the degrade rule.

The other pilot raise sites already hold the needed object (Driver / Subcontractor + VehicleType / Vehicle / QuotationService) — no extra queries.

### 6. Enum → Thai label maps

A small module `app/messages/labels.py` maps domain enums to Thai display strings, reused by templates and (optionally) exported for FE parity later:

```python
TH_DRIVER_ROLE   = {DriverRole.MAIN: "คนขับหลัก", DriverRole.HELPER: "ผู้ช่วย"}
TH_PAY_BASIS     = {DriverPayBasis.PER_TRIP: "ต่อเที่ยว",
                    DriverPayBasis.PER_STOP: "ต่อจุดจอด",
                    DriverPayBasis.PER_KM:   "ต่อกิโลเมตร"}
TH_RATE_SCOPE    = {DriverRateScope.DEFAULT: "ค่าเริ่มต้น",
                    DriverRateScope.SERVICE: "ตามบริการ",
                    DriverRateScope.CUSTOMER:"ตามลูกค้า"}
# extend per domain as conversion reaches it
```

Helper `th_label(map, enum_value, fallback=None)` that tolerates already-stringified/UPPERCASE values (backend enums serialize inconsistently — mirror the FE convention of normalizing) and falls back to the raw value.

### 7. Wire-contract change (summary for FE / API consumers)

| Field | Before | After |
|---|---|---|
| `error` (on AppException responses) | English | **Thai user text** |
| `code` (on AppException responses) | — | **new**, nullable stable machine key |
| `warnings[]` (estimate payloads) | English strings | **Thai** strings (same array type) |
| logs (`app_exception`, `estimate_warning`) | English | English (unchanged; now always carries `code`) |

No status codes change. No response *shapes* change except the additive `code`.

**Correction (fact-check): "FE needs no change" is false as originally stated.** All FE *display* paths render `error`/`warnings[]` verbatim (no interceptor; per-caller `openAlertModal`; all 8 warnings consumers are `warnings.map` display-only) and are Thai-safe — but **four `tms-2-web` sites string-match English error text for control flow** and break when their messages turn Thai. Worst: the ADR-028 vehicle-overlap override at `AddVehicleModal.tsx:105` — dispatchers would lose force-assign entirely. Full inventory in Appendix C.

**Coupled-consumer rule:** a message whose consumer string-matches it may only be converted in the same wave that migrates that consumer to the new `code` field. Until then, that message stays English.

Other consumers (out of implementation scope, verified unaffected): `tms-mcp` reads `message`/`code`, never `error` — it never saw AppException text to begin with, and picks up the new `code` automatically (a net improvement). The mobile app is display-verbatim except gate-detection token matches; untouched in this rollout.

### 8. Rollout plan (incremental — the catalog grows as we go)

Do **not** attempt all hundreds of sites in one commit. Phased:

**Phase 0 — infrastructure (single PR).** `app/messages/` package (+ `labels.py`), dual-message `AppException`, `.of()` factory, `warn()`/`warn_reason()` helpers, handler update, bypass-path fixes (§3a: `trip_index` attribute, RQ job dicts), cost_cache label read-throughs (§5a). Ship with the catalog seeded by the pilot set only (Appendix A) plus the Appendix C codes. Existing English `raise`s keep working untouched.

**Phase 1 — pilot conversion (same or next PR).** Convert the two families that motivated this ADR, proving the pattern end-to-end:
- The **6 "Close it first"-family** conflict errors (raise-statement lines as of 2026-07-15): `driver_service.py:272`, `subcontractor_service.py:297`, `vehicle_service.py:521` (**ValidationError**, not UniqueError — keep class/status as-is), `cost_ledger_service.py:168`, `quotation_service.py:428`, and the missed sibling `vehicle_service.py:839` (open lease rule).
- **All 14 `trip_cost_service.py` cost-estimation warnings** (Appendix A.2; pass the vehicle dict down to the maintenance/tire helpers per §5a) + the `wo_cost_service` reason strings via `warn_reason()` (§4a).

**Phase 1.5 — FE coupled consumers (`tms-2-web`, one PR).** Migrate the four string-match sites of Appendix C to branch on `code`, and convert their backing BE messages in the same wave (`WO_VEHICLE_OVERLAP`, `VEHICLE_DUP_CHASSIS`, `VEHICLE_DOC_EXISTS`, and the actual-cost recompute family). Until this lands, those specific BE messages stay English.

**Phase 2+ — module-by-module.** Each subsequent PR takes one module (Orders → Work Order → Maintenance → Spare Parts → Auth → …), appends its codes to the catalog, and converts its `raise`/`warn` sites. A message is "converted" when it uses `.of(code, …)` / `warn(code, …)`; anything still passing a bare English string is simply un-migrated (and still works). Track progress by grepping for bare-string raises per module.

**Definition of done (per module):** no `raise <AppException subclass>("...english...")` with a human-facing string remains; every user-facing warning goes through `warn()`. Internal-only guards that never reach a user (e.g. asserts, dev-only 500 paths) may stay English. Messages that are **already Thai** at raise-time (`auth_service`, `user_repository`, `api_auth`, …) migrate by keeping the Thai as `th` and writing a fresh English `en` — never let today's Thai land in the dev/log slot. Ad-hoc `jsonify({"error": …})` controller guards convert to proper raises in the same module pass (§3a-5).

### 9. Message-code naming convention

`DOMAIN_SUBJECT_CONDITION`, SCREAMING_SNAKE, stable forever (they appear in logs and may reach FE):
- Domain prefix: `DRIVER_RATE_`, `SUBCON_`, `COST_`, `FUEL_`, `TIRE_`, `MAINT_`, `VEHICLE_`, `ORDER_`, `WO_`, `QUOTE_`, `AUTH_`, `INVENTORY_`, …
- Examples: `DRIVER_RATE_OPEN_EXISTS`, `FUEL_NO_KMPL`, `FUEL_NO_PRICE`, `COST_NO_ELIGIBLE_DRIVER`, `MAINT_CPK_COLD_START`.
- Never renumber or reuse a code. Deprecate by leaving it in the catalog.

### 10. Testing implications

- Tests that assert on the English `error` string must switch to asserting on **`response["code"]`** (stable) rather than the human text (which will change and is now Thai). Suite-wide audit (2026-07-15): the pilot strings are **not** asserted anywhere; only three message-content assertions exist in all 35 test files — `test_adr112_direct_trip.py:355` (`match="DEDICATED_TRIP_MIX"`, a code token) and `:424` (Thai token) survive; **`test_record_only_cogs.py:141`** (`'record_only' in str(exc.value)`) must switch to a `code` assertion when that message converts.
- Unit-test `render()` for: known code, unknown code (returns code, no raise), missing context key (returns safe fallback, no raise).
- A **catalog completeness test**: iterate `CATALOG`, assert every `Msg.en`/`.th` is non-empty and that `en`/`th` share the same `{placeholder}` set (catch a Thai template that forgot a variable). This is the single highest-value test.
- Add a lint/test that fails if two codes collide (the `register` guard already raises at import).

### 11. Non-goals

- **No runtime locale negotiation.** Thai is the only user locale. No `Accept-Language`, no per-user language preference. English is *logs only*, not a selectable user locale. (The `en`/`th` split is what makes a future third locale cheap, but that is explicitly not built now.)
- **No FE-side i18n framework.** FE keeps displaying server strings; the added `code` merely enables it later.
- **No translation of developer-facing 500s / stack traces / internal asserts.**
- **No change to the `warnings[]` array type** (stays `string[]`; richer object shape is deferred, §4).
- **No gettext/.po tooling.** The Python-dict catalog is deliberately simple and reviewable in-repo (see Alternatives).

### 12. Consequences

**Positive.** Users get plain Thai; devs keep full English + ids in logs; every message gains a stable machine `code`; translations live in one auditable place; the exception change is backward-compatible so rollout is safe and incremental; future locales/FE-i18n are cheap.

**Negative / costs.** Hundreds of call sites to migrate (mitigated by incrementality). Every new user-facing `raise`/`warn` now costs a catalog entry (enforced by convention/review). Templates must keep `en`/`th` placeholder sets in sync (caught by the completeness test). Callers must resolve human labels (pass `full_name`/`plate_number`), a small extra line where only an id was passed before.

## Alternatives considered

1. **Inline dual-message** — `raise ValidationError(dev="...", user="...")` at each site, no catalog. Rejected as the *primary* mechanism: scatters Thai across hundreds of files, no single place to review translations, invites drift. **Retained as an escape hatch** for genuinely one-off messages not worth a code (the constructor supports it).
2. **`gettext` / `.po` files** — industry-standard i18n. Rejected: heavyweight for a two-locale, Thai-only-user system; `.po` tooling and message extraction add build complexity; the dict catalog is simpler to review in PRs and needs no extraction step. The `Msg`/code design can be swapped to gettext later without touching call sites (they only reference codes).
3. **Translate at the FE** — ship codes+context, let FE render Thai. Rejected for now: duplicates the catalog on the FE, requires an FE contract change and a shared code registry, and blocks non-FE consumers (MCP, exports, mobile) from getting Thai. The added `code` keeps this option open for later.
4. **Mass find-replace to Thai (no English kept)** — the naive ask. Rejected: destroys log usefulness and buries ids support needs; unmaintainable.

---

## Appendix A — Pilot catalog seed (implement these codes in Phase 0/1)

Exact current English → `code` + Thai. English column is the log rendering (keeps ids/internal terms); Thai is the user rendering (human labels).

### A.1 "Close it first" conflict errors (`UniqueError` 409 — except the two `vehicle_service` sites, which raise `ValidationError` 400 today; keep classes/statuses as-is)

Raise-statement lines as of 2026-07-15. Label scope verified: sites 1–3 and 6 hold the Driver / Subcontractor+VehicleType / Vehicle ORM object at the raise (no extra query); site 5 holds the QuotationService; site 4 has no entity object (see §5a).

| code | site | current English (→ `en`, keep ids) | `th` (user) |
|---|---|---|---|
| `DRIVER_RATE_OPEN_EXISTS` | `driver_service.py:272` | `Open driver rate exists (driver_id={driver_id}, role={role}, pay_basis={pay_basis}, scope={scope}) [rate_id={rate_id}]. Close it first.` | `มีอัตราค่าตอบแทนที่เปิดใช้งานอยู่ของ {driver} (บทบาท{role} · {basis} · {scope}) อยู่แล้ว กรุณาปิดอัตราเดิมก่อนจึงจะเพิ่มใหม่ได้` |
| `SUBCON_RATE_OPEN_EXISTS` | `subcontractor_service.py:297` | `Open subcontractor rate exists (sub={sub_id}, vt={vt_id}, method={method}) [rate_id={rate_id}]. Close it first.` | `มีเรตผู้รับเหมาช่วงที่เปิดใช้งานอยู่ของ {subcontractor} (ประเภทรถ {vehicle_type} · {method}) อยู่แล้ว กรุณาปิดเรตเดิมก่อน` |
| `VEHICLE_DEPRECIATION_OPEN_EXISTS` | `vehicle_service.py:521` (**ValidationError**) | `Open depreciation rule exists (rule_id={rule_id}). Close it first.` | `มีรายการค่าเสื่อมของรถ {plate} ที่เปิดใช้งานอยู่แล้ว กรุณาปิดรายการเดิมก่อน` |
| `COST_RULE_OPEN_EXISTS` | `cost_ledger_service.py:168` | `Open cost rule exists ({entity_type}, {entity_id}, {cost_type}) [rule_id={rule_id}]. Close it first.` | `มีรายการต้นทุนที่เปิดใช้งานอยู่แล้วสำหรับ {entity} กรุณาปิดรายการเดิมก่อน` |
| `QUOTE_PRICE_RULE_OPEN_EXISTS` | `quotation_service.py:428` | `Open price rule exists (price_rule_id={price_rule_id}). Close it first.` | `มีอัตราค่าบริการที่เปิดใช้งานอยู่แล้ว กรุณาปิดอัตราเดิมก่อน` |
| `VEHICLE_LEASE_OPEN_EXISTS` | `vehicle_service.py:839` (**ValidationError**; missed in the original draft) | `Open lease rule exists (rule_id={rule_id}). Close or replace it first.` | `มีรายการค่าเช่าของรถ {plate} ที่เปิดใช้งานอยู่แล้ว กรุณาปิดหรือแทนที่รายการเดิมก่อน` |

### A.2 `trip_cost_service.py` cost-estimation warnings (`warn(...)`)

| code | current English (→ `en`) | `th` (user) |
|---|---|---|
| `COST_TYPE_NO_INHOUSE_VEHICLE` | `no active in-house vehicle for vehicle_type_id={vehicle_type_id}; using vehicle-type CPK defaults for maintenance/tire` | `ไม่มีรถของบริษัทที่พร้อมใช้งานในประเภท {vehicle_type} จึงใช้ค่าประมาณต้นทุนตามประเภทรถแทน` |
| `COST_TYPE_ALL_VEHICLES_FAILED` | `all in-house vehicles for vehicle_type_id={vehicle_type_id} failed cost estimation; using vehicle-type CPK defaults` | `คำนวณต้นทุนจากรถทุกคันในประเภท {vehicle_type} ไม่สำเร็จ จึงใช้ค่าประมาณตามประเภทรถแทน` |
| `COST_VEHICLE_EXCLUDED_FROM_AVG` | `vehicle {vehicle_id} excluded from type average: {detail}` | `ไม่นำรถ {plate} มาคำนวณค่าเฉลี่ยของประเภทรถ เนื่องจากข้อมูลไม่ครบ` |
| `COST_FIXED_SOLE_TRIP` | `dedicated mode without sibling-draft context — treating as sole trip` | `คิดค่าใช้จ่ายคงที่แบบเต็มจำนวน เพราะถือว่าเป็นทริปเดี่ยว (ไม่มีทริปร่วมวันเดียวกัน)` |
| `FUEL_NO_KMPL` | `missing km/L for vehicle {vehicle_id} — fuel cost is 0` | `ยังไม่ได้ตั้งค่าอัตราสิ้นเปลือง (กม./ลิตร) ของรถ {plate} จึงคิดค่าน้ำมันเป็น 0` |
| `FUEL_NO_TYPE_OR_KMPL` | `missing fuel type or km/L for vehicle {vehicle_id} — fuel cost is 0` | `ยังไม่ได้ตั้งค่าชนิดน้ำมันหรืออัตราสิ้นเปลืองของรถ {plate} จึงคิดค่าน้ำมันเป็น 0` |
| `FUEL_NO_PRICE` | `no fuel price for fuel_type_id={fuel_type_id} on {on_date}` | `ยังไม่มีราคาน้ำมัน {fuel_type} ณ วันที่ {on_date} จึงคิดค่าน้ำมันเป็น 0` |
| `MAINT_CPK_COLD_START` | `Maintenance CPK cold-start: no per-vehicle history; using VehicleType prior` | `ยังไม่มีประวัติค่าซ่อมบำรุงของรถ {plate} จึงใช้ค่าประมาณตามประเภทรถ` |
| `TIRE_AMORT_DEGENERATE` | `vehicle {vehicle_id} tire amortization ~0 on {on_date} (no tires / zero-cost tires); using VehicleType default_tire_per_km` | `รถ {plate} ยังไม่มีข้อมูลยาง (หรือยางต้นทุน 0) จึงใช้ค่าเฉลี่ยยางตามประเภทรถ` |
| `COST_NO_ELIGIBLE_DRIVER` | `no active drivers eligible for vehicle_type_id={vt_id}` | `ไม่มีคนขับที่ขับรถประเภท {vehicle_type} ได้ จึงไม่สามารถประมาณค่าแรงคนขับ` |
| `COST_NO_DRIVER_RATE_DATA` | `no driver-cost data (salary or rate) for any eligible driver` | `ยังไม่มีข้อมูลค่าจ้าง/เงินเดือนของคนขับที่เกี่ยวข้อง จึงคิดค่าแรงคนขับเป็น 0` |
| `COST_ASSIGNED_DRIVER_NO_RATE` | `driver(s) {who} have no salary/rate on file — substituted fleet-type average for the driver cost` | `คนขับที่เลือก ({who}) ยังไม่มีข้อมูลค่าจ้าง/เงินเดือน จึงใช้ค่าเฉลี่ยของคนขับประเภทรถนี้แทน` |
| `SUBCON_MISSING_REF` | `subcontract vehicle missing subcontractor_id or vehicle_type_id` | `ข้อมูลรถผู้รับเหมาช่วงไม่ครบ (ไม่มีผู้รับเหมาหรือประเภทรถ) จึงไม่สามารถคิดค่าจ้างเหมาช่วง` |
| `SUBCON_NO_RATE` | `no active subcontractor rate for (sub={sub_id}, vt={vt_id})` | `ยังไม่มีเรตผู้รับเหมาช่วงของ {subcontractor} สำหรับประเภทรถ {vehicle_type} จึงคิดค่าจ้างเหมาช่วงเป็น 0` |

> Where a Thai template needs a human label the current English lacks (e.g. `{plate}`, `{driver}`, `{vehicle_type}`, `{subcontractor}`, `{fuel_type}`), the converting session must resolve it at the call site per the §5a plan (vehicle/vt dicts in scope; new cost_cache read-throughs for fuel-type, driver names, subcontractor). If a value is genuinely unavailable, the Thai template should degrade gracefully (e.g. "รถคันนี้" instead of a plate) rather than print an id.

Fidelity notes (verified against `trip_cost_service.py`, 14/14 sites present): the current code for `FUEL_NO_KMPL` / `FUEL_NO_TYPE_OR_KMPL` reads `missing km/L — fuel cost is 0` (no vehicle ref) — the `en` above is the *new* log template; the vehicle dict is in scope, include the id. `{who}` in `COST_ASSIGNED_DRIVER_NO_RATE` is a comma-joined list of raw driver ids today (or the literal `assigned`); the Thai side uses names via `get_driver_names`, English keeps the ids.

## Appendix B — Implementation checklist for the task session

**Phase 0 — BE infrastructure (one PR, `tms-2`)**
- [ ] `app/messages/` package: `__init__.py` (`Msg`, `CATALOG`, `register`, `render`, `warn`, `warn_reason`), `labels.py` (enum→Thai maps + `th_label`).
- [ ] `app/exception.py`: `code`/`dev`/`user` kwargs on `AppException.__init__`, legacy `self.message` alias kept as a plain writable attribute, `.of()` classmethod; `HandlerError` keeps `(status_code, message)` positionals + new kwargs.
- [ ] `app/app.py`: `handle_app_exception` logs `dev_message`+`code`, returns `user_message`+`code`.
- [ ] Bypass paths (§3a): `e.trip_index` structured attribute replaces the `trip[N]:` string protocol (`planning_service` + `planning_controller`); RQ job result dicts carry `error`(Thai)/`code`/`dev`; `commit_service` dev/user embedding.
- [ ] cost_cache read-throughs (§5a): `get_fuel_type_label`, `get_driver_names`, `get_subcontractor_name`.
- [ ] Seed catalog with Appendix A + the Appendix C codes.
- [ ] Tests: `render()` edge cases (unknown code, missing ctx key — never raises); catalog completeness (en/th placeholder-set parity — highest-value test); code-collision guard.

**Phase 1 — BE pilot conversion (same or next PR)**
- [ ] Convert the 6 A.1 sites (keep the two `ValidationError` classes as-is).
- [ ] Convert all 14 `trip_cost_service` warnings (pass vehicle dict down to maintenance/tire helpers).
- [ ] Convert `wo_cost_service` reason strings via `warn_reason()` (§4a); leave the `:912` raw-exception passthrough.

**Phase 1.5 — FE coupled consumers (one PR, `tms-2-web`)**
- [ ] Appendix C four sites branch on `res.code`; convert their backing BE messages in the same wave.
- [ ] `test_record_only_cogs.py:141` → `code` assertion when its message converts.

**Phase 2+ — module-by-module backlog**
- [ ] Grep sweep: enumerate remaining bare-string user-facing `raise`s per module (~1,700 total; top: work_order 121, order 92, vehicle 76, spare_parts 76).
- [ ] Already-Thai raises keep Thai as `th`, gain fresh English `en`; `api_auth` `{"message"}` bodies convert in the Auth pass; ad-hoc controller `jsonify` guards become raises.
- [ ] FE note: `error` turns Thai per converted message; nullable `code` available from Phase 0; `warnings[]` turns Thai in Phase 1.

## Appendix C — Coupled FE consumers (`tms-2-web`) — migrate WITH their messages

Display paths are safe (no interceptor; `error` and `warnings[]` rendered verbatim everywhere). These four sites use English error text for **control flow** and must switch to `code` in the same wave their message converts:

| FE site | Current match | Backing BE message | New code | FE change |
|---|---|---|---|---|
| `modals/work_order_modal/AddVehicleModal.tsx:105` | `/overlap\|409/i.test(err)` → enters override mode (ADR-028 force-assign) | vehicle-overlap soft-block, `work_order_service.py:909` | `WO_VEHICLE_OVERLAP` | branch on `res.code === 'WO_VEHICLE_OVERLAP'` — **highest impact; break kills force-assign** |
| `modals/vehicle_modal/AddEditVehicleModal.tsx:288` | `res?.code === 409 && error.includes('chassis_number')` (the `code === 409` half is already dead — BE never sent `code`) | duplicate-chassis `UniqueError` | `VEHICLE_DUP_CHASSIS` | rewrite to `res.code === 'VEHICLE_DUP_CHASSIS'` → inline field error |
| `modals/vehicle_modal/AddEditVehicleDocumentModal.tsx:139` | `error.includes('already exists') \|\| includes('use replace')` | vehicle-document conflict | `VEHICLE_DOC_EXISTS` | branch on code → replace-document flow |
| `modules/ActualCost/components/ActualCostList.tsx:124` | `/F1\|F2\|fuel\|sub_contract\|409/i.test(err)` → offers manual-cost fallback | ADR-097 recompute bracket reasons, `actual_cost_service.py:163,293` | `COST_RECOMPUTE_*` family (assign codes when converting `actual_cost_service`) | membership check on a code set/prefix |

Related, not a break: **`DEDICATED_TRIP_MIX` has no FE detection at all** — `dedicated_mix_override_reason` appears nowhere in `tms-2-web`; the raw English instruction is currently shown to Thai users via `openAlertModal`. Converting it (code `WO_DEDICATED_TRIP_MIX`) both fixes the Thai UX and enables the override dialog the ADR-112 design implied (FE backlog item, optional — the ADR-112 test already matches the `DEDICATED_TRIP_MIX` token, so keep that token in the `en` template or move the test to a `code` assertion).
