# ADR-117 — Unit Registry (Verified Units, Not UoM)

#decision #module/sales #module/order-mgmt #status/active

## Status

Accepted — 2026-07-20 (owner-approved). Builds on [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]] (whose catalog `unit` fields become the hard-validation targets, and whose autofill precedence gains a product-base fallback tier) and [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]] §6 (whose "no unit registry" deferral this partially resolves — `buy_unit` itself stays permissive). Amends [[ADR-049 — Product Sales Extension (Model B)]]'s `m_product` field set: `default_unit` / `default_unit_price` are renamed and split into sell-side and buy-side base fields.

## Context

Product units across the system are free-text strings, and free text drifts: the same tenant's data holds `กก.`, `kg`, and `กิโลกรัม` for one physical unit. Worse than the cosmetic drift, a real vendor mistake slipped through — a purchase entered against the wrong unit magnitude (gram vs kilogram) with nothing in the system positioned to even notice.

[[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)|ADR-116]] amplified the problem: catalog rows (`m_supplier_product`, `m_customer_product`) are now **autofill sources**, so a misspelled or wrong unit on a catalog row propagates onto every order line and sourcing allocation it prefills. The catalogs made unit strings load-bearing.

Both ADR-115 §6 and ADR-116 explicitly deferred "a full UoM system" as a possible future. The owner reviewed that future and rejected it: no conversions, no dimensional typing — just **stop the spelling drift and catch obvious mismatches**. What was approved is a *registry*: a per-tenant list of verified unit strings that master data must draw from, while transactional history keeps accepting anything.

## Decision

### 1. New entity — `m_unit`, a per-tenant list of verified unit strings

| Field | Type | Notes |
|---|---|---|
| `unit_id` | integer PK | |
| `code` | string(50) | **The display string itself** — "กก.", "ตัน", "คัน", "ลัง". Unique per tenant (`uq_unit_group_code`) |
| `label` | string(100)? | Optional human note ("กิโลกรัม") — never shown in place of `code` |
| `is_active` | boolean | Deactivate instead of delete |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin` |

**No FKs anywhere.** Every `unit` column in the system stays a plain string; the registry is a **validation set and dropdown source**, not a referenced entity. Rows that were valid when written stay explainable forever, even if the registry row is later deactivated — hard validation (§3) applies at write time only.

Management is plain CRUD (`GET /units` with active filter · `POST /units` · `PUT /units/<id>`); a unit that appears anywhere in data is deactivated, not deleted.

### 2. Seeding — template units + auto-registration of existing data

Two sources, so the registry is never empty and never invalidates existing rows:

- **Tenant-template seed:** common Thai logistics units (กก., ตัน, ลิตร, คัน, เที่ยว, ลัง, ขวด, ชิ้น, พาเลท, กล่อง, ถุง, ...) seeded per the tenant-template pattern — new tenants start with a sensible list.
- **Auto-registration (migration):** every distinct non-empty `unit` string already present in `m_product`, `m_supplier_product`, and `m_customer_product` is registered as an active unit for its tenant. Existing catalogs are therefore valid against the hard validation on day one, by construction.

### 3. Hard vs permissive — the validation split

| Field | Validation | Rationale |
|---|---|---|
| `m_product.base_sales_unit` / `base_buy_unit` (§5) | **Hard** — must be a registered, active unit | Master data: few rows, edited calmly, feeds autofill |
| `m_supplier_product.unit` | **Hard** | Same — a wrong catalog unit propagates (ADR-116 §2) |
| `m_customer_product.unit` | **Hard** | Same (ADR-116 §3) |
| `OrderProductLine.unit` | **Permissive** — any string accepted | Transactional + third-party imports; history must never break |
| `SourcingAllocation.buy_unit` | **Permissive** — any string accepted | Stop-completion actuals and driver-entered facts must never be blocked |

Hard validation raises `ValidationError` on create/update of the master row. Permissive fields get **no backend validation at all** — the safety net there is the FE warning (§4).

### 4. FE mismatch warnings — non-blocking, on the permissive side

Where validation is permissive, the FE shows a **non-blocking warning** (never an error, never a save block) when a unit disagrees with the relevant catalog:

- **Buy side:** `SourcingAllocation.buy_unit` differs from the matched `m_supplier_product.unit` → "supplier catalog sells this in คัน — you entered กก." This is the check that would have caught the gram-vs-kg vendor mistake.
- **Sell side:** order-line `unit` differs from the matched `m_customer_product.unit` (or, absent a catalog row, `m_product.base_sales_unit`) → same pattern.

No match, no warning — a line with no catalog counterpart has nothing to disagree with. The warning is advisory UI only; nothing is persisted about it.

### 5. `m_product` base fields — sell/buy split (rename + addition)

`m_product.default_unit` / `default_unit_price` are **renamed** and a buy-side twin is **added**:

| Field | Was | Role |
|---|---|---|
| `base_sales_unit` | `default_unit` | Master-level sell-side fallback unit |
| `base_sales_price` | `default_unit_price` | Master-level sell-side fallback price |
| `base_buy_unit` | *(new)* | Master-level buy-side fallback unit |
| `base_buy_price` | *(new)* | Master-level buy-side fallback price |

These are **master-level fallback prefills** for when no per-partner catalog row matches. Autofill precedence on both sides becomes:

```
sell side:  m_customer_product match  →  m_product.base_sales_unit / base_sales_price  →  empty
buy  side:  m_supplier_product match  →  m_product.base_buy_unit  / base_buy_price     →  empty
```

(The buy-side product-base tier is new — ADR-116 §2 previously fell straight to "fields stay blank" on a sku miss.) Everything remains auto-fill-only and override-able per ADR-116 §1's central invariant; the saved line/allocation is self-contained and never re-reads any of it.

## Non-Goals

Each of these, if ever wanted, is a **future separate ADR** — none is partially implemented here:

- **No conversion factors.** The registry knows "กก." and "ตัน" exist; it does not know 1 ตัน = 1,000 กก.
- **No cross-unit quantity math.** ADR-115 §6's single division (`buy_qty × buy_unit_price / qty`) remains the only buy/sell bridge; nothing converts quantities between units.
- **No dimension typing.** Units carry no weight/volume/count classification; the system cannot know that comparing กก. to ลิตร is a category error.
- **No synonym unification.** `กก.` and `kg` may both be registered; the registry stops *future* drift by offering a dropdown, it does not merge or normalize what history already wrote.

## Consequences

- **Good:** Master-data units become a curated dropdown instead of a text box — spelling drift stops at the source, where it was entering the system.
- **Good:** The gram-vs-kg class of mistake now has a tripwire (§4 warning at the moment of entry) without a single import or historical row ever being rejected.
- **Good:** Auto-registration means the migration cannot strand existing catalogs — day-one data is valid by construction.
- **Good:** The buy-side product-base fallback (§5) gives single-supplier materials a prefill even before any `m_supplier_product` row exists.
- **Tradeoff:** Auto-registration faithfully imports the *existing* drift — the registry starts polluted ("กก." and "kg" both active) and needs a one-time human pass to deactivate the unwanted spellings. Accepted: deactivation is one click, and hard validation only bites on future master-data writes.
- **Tradeoff:** Reports that group by unit string still see historical drift on transactional rows; the registry cleans the future, not the past.
- **Tradeoff:** Two more nullable columns on `m_product` that most catalog-less operators will never fill. Accepted — same stance as every ADR-116 convenience field.

## Related

- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]] — catalog `unit` fields are the hard-validation targets; autofill precedence extended here
- [[ADR-115 — Spot-Only Product Sourcing (Retire Stocked Inventory)]] — §6 `buy_unit` stays permissive; its "no unit registry" deferral partially resolved here
- [[ADR-049 — Product Sales Extension (Model B)]] — `m_product` base-field rename amends its field set; snapshot/self-contained-line contract unchanged
- [[Unit]] — new concept · [[Product]] · [[Customer Product]] · [[Sourcing Allocation]] · [[Order Product Line]]
