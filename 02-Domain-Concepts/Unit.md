# Unit

#concept #module/sales #status/active

> Per-tenant registry of verified unit strings ("กก.", "ตัน", "คัน"). A validation set and dropdown source — **not a UoM system**: no conversions, no dimension typing, no FKs. Introduced by [[ADR-117 — Unit Registry (Verified Units, Not UoM)]].

## Definition

A Unit is one verified spelling of a unit of sale or purchase within a tenant. The registry exists to stop free-text unit drift ("กก." / "kg" / "กิโลกรัม") at the master-data source: catalog and product-master unit fields must name a registered, active unit, while transactional fields keep accepting anything.

Every `unit` column in the system remains a **plain string** — nothing carries an FK to this table. Validation is string membership at write time; deactivating a Unit later never invalidates rows already written.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `unit_id` | integer | Unique identifier |
| `code` | string(50) | **The display string itself** — "กก.", "ตัน", "คัน", "ลัง". Unique per tenant |
| `label` | string(100)? | Optional human note ("กิโลกรัม"); never displayed in place of `code` |
| `is_active` | boolean | Deactivate instead of delete — units appearing in data are never removed |
| group scope + audit | | `GroupScopedMixin` + `AuditMixin` |

## Validation split (ADR-117 §3)

| Field | Validation |
|---|---|
| [[Product]] `base_sales_unit` / `base_buy_unit` | **Hard** — registered + active required |
| `m_supplier_product.unit` | **Hard** |
| [[Customer Product]] `unit` | **Hard** |
| [[Order Product Line]] `unit` | **Permissive** — any string; FE warns on mismatch with the customer catalog |
| [[Sourcing Allocation]] `buy_unit` | **Permissive** — any string; FE warns on mismatch with the supplier catalog |

Hard validation raises `ValidationError` on the master row's create/update. Permissive fields have no backend check — the FE shows a **non-blocking mismatch warning** instead (ADR-117 §4), so history and third-party imports never break.

## Seeding

- **Tenant template:** common Thai logistics units seeded for every new tenant (tenant-template pattern).
- **Auto-registration (migration):** all distinct unit strings already present in `m_product` / `m_supplier_product` / `m_customer_product` were registered per tenant, so existing catalogs were valid on day one. This imports the existing drift too — cleanup is a one-time human pass of deactivations.

## Management

`GET /units` (active filter) · `POST /units` · `PUT /units/<id>` (label / `is_active`). No delete.

## Related

- [[ADR-117 — Unit Registry (Verified Units, Not UoM)]] — the deciding ADR, incl. explicit non-goals (no conversions, no quantity math, no dimensions, no synonym merging)
- [[ADR-116 — Product Price Catalogs for Auto-Fill (Supplier and Customer)]] — the catalogs whose `unit` fields are hard-validated
- [[Product]] — base sell/buy fallback fields · [[Customer Product]] · [[Sourcing Allocation]] · [[Order Product Line]]
