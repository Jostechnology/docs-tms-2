# ADR-072 — Bulk Import Framework

#decision #module/import #status/active

## Status

Active. New module. Defines how operators load existing fleet, staff, customer, and parts data into TMS from xlsx files, and how the same pipeline is reused later for ad-hoc bulk corrections. Fourteen adapters at launch:

| # | entity_key | Notes |
|---|---|---|
| 1 | `vehicle_type` | Base — no FK |
| 2 | `subcontractor` | Base — name treated as unique by the importer even though no DB constraint |
| 3 | `subcontractor_location` | FK → Subcontractor by name. Per [[ADR-057]] |
| 4 | `vehicle` | FK → VehicleType, Subcontractor |
| 5 | `vehicle_document` | FK → Vehicle. **Side effect** — see "VehicleDocument exception" below |
| 6 | `driver` | "Employee" in operator vocabulary; model is `Driver` per [[ADR-013]] |
| 7 | `driver_license` | FK → Driver (employee_code), LicenseType (code) |
| 8 | `customer` | identified by customer_code per [[ADR-047]] |
| 9 | `customer_location` | FK → Customer by customer_code |
| 10 | `spare_part_category` | Required as FK target for SparePart; self-FK for nesting |
| 11 | `spare_part` | FK → SparePartCategory by code |
| 12 | `tire` | **Documented exception** — see "Tire exception" below |
| 13 | `maintenance_order` | Header. FK → Vehicle, Garage |
| 14 | `maintenance_order_item` | Line. FK → MaintenanceOrder by ma_order_code |

## Context

The TMS rebuild has no bulk-load path. Every entity that exists today was either ported from the legacy database or hand-entered through CRUD screens. Onboarding a new tenant — or rebuilding a tenant's master data after a schema change — currently means typing hundreds of rows, which is the exact failure mode TMS itself exists to remove from logistics ops. The pilot tenant has ~40 vehicles, ~60 drivers, ~200 customers and ~600 customer locations; a competent tenant in the target market will be 5-10× larger.

The first instinct is to write a custom CSV loader per entity. With eleven entities at launch that is eleven different upload screens, eleven different validation paths, eleven different error formats, and eleven different "where do I find the template" support tickets. It also drifts: when `Vehicle` gains a column, the loader's parser, the example file in source control, the validation rules, and the FE error UI are four separate edits that someone will forget.

The second instinct is to lean on a third-party library (django-import-export shape). The TMS API is Flask + SQLAlchemy + Marshmallow with a strict Controller → Service → Repository layering, not Django; no off-the-shelf import library fits without warping the architecture, and the validation rules we actually need — Thai-language error messages, code-to-id FK resolution, append-only audit fields — are project-specific anyway.

The constraint that drives the design: errors must accumulate and be reported in Thai, plural per row, with the offending entity's human identifier (license plate, customer code, employee code), and the file must not commit if any row fails. This is non-negotiable from the user's spec, and it rules out the "validate per row, save what passes" pattern entirely.

## Decision

**Bulk import is a single generic framework — one engine, one endpoint shape, one FE page — with a small per-entity Adapter that declares its columns, FK resolutions, and uniqueness rules. The framework runs in two phases (preview, commit) and commits all-or-nothing inside a single transaction.**

### Module surface

New permission module `IMPORT` with actions `view` and `create`. Distinct from each entity's own `.create` — granting `VEHICLE.create` allows single-row entry through the Vehicle CRUD UI; granting `IMPORT.create` allows bulk upload. This split lets a tenant give a junior data-entry user single-row access without granting them the bigger blast radius of a 500-row upload.

### Three endpoints per entity

For each registered entity `<entity>` (one of `vehicle_type`, `vehicle`, `vehicle_document`, `employee`, `employee_license`, `customer`, `customer_location`, `subcontractor`, `spare_part`, `maintenance_history`, `tire_history`):

- `GET  /api/import/<entity>/template` → xlsx with the header row, column-order canonical, and 1-2 illustrative example rows. Generated server-side from the adapter spec so it can never drift from validation.
- `POST /api/import/<entity>/preview` → upload xlsx, returns `{ row_count, errors: [...] }`, no DB write. Used by FE to render the error table before the user clicks commit.
- `POST /api/import/<entity>/commit` → re-validates the same file (the engine never trusts a prior preview), then on a clean validation pass inserts all rows inside a single `db.session` transaction. Any error → rollback, return errors in the same shape as preview.

`/template`, `/preview` and `/commit` are blueprints under `app/controllers/import_controller.py`. The route dispatches to a single engine; per-entity logic is in the adapter.

### Adapter contract

One adapter per entity under `app/import_/adapters/`. Each declares:

```python
class VehicleImportAdapter(ImportAdapter):
    entity        = Vehicle
    entity_label  = "รถ"
    columns = {
        "license_plate":     ColumnSpec(required=True, unique_in_db=True, unique_in_file=True),
        "vehicle_type_code": ColumnSpec(required=True, fk_resolve=(VehicleType, "code")),
        "purchase_date":     ColumnSpec(required=False, type="date"),
        ...
    }
    examples = [{...}, {...}]
```

`ColumnSpec` knows how to: check required, parse types (date, int, decimal, bool, str), resolve a code to a FK id by lookup against the target model, enforce uniqueness inside the file (no two rows in this upload have the same value), and enforce uniqueness against the database (no row with this value already exists). The adapter has no business logic; it is a declarative spec.

Build behaviour beyond column spec — for example, *Driver.full_name derived from first+last* — lives in an optional `build_instance(row) -> ModelInstance` hook on the adapter, not in the engine. The engine handles the generic 90%; the adapter handles the entity-specific tail.

For entities with **transactional side effects** (multiple rows touched, dependent records created), adapters override `commit_rows(validated_rows)` instead of `build_instance`. The engine calls `commit_rows` inside its open transaction; the override may use `db.session.add` + `db.session.flush()` but must never call `commit()` — the engine owns the transaction boundary.

### VehicleDocument exception

Per [[ADR-042]] every VehicleDocument insert auto-creates a CostRule. The `vehicle_document` adapter overrides `commit_rows` to reuse `vehicle_document_service._create_cost_rule_for_doc(doc)` inside the engine's transaction. This:

- Keeps the ADR-072 all-or-nothing guarantee intact (no per-row commit in the service path during import).
- Keeps CostRule shape in lock-step with the live service (no logic duplication).
- Sets `cost_rule_id` back on the document after the rule's PK is flushed, mirroring the service exactly.

Failure during cost-rule creation rolls back every document in the file along with the rules already added — single transaction, single fate.

### Tire exception

Per [[ADR-037]] tires are SpareParts and per [[ADR-053]] every Tire is born `NEW` at a SparePart goods receipt. The `tire` import adapter is a **documented exception**: it inserts Tire rows directly. The adapter stamps **`origin = imported`** ([[ADR-110]]) — that is the authoritative marker of migration origin. `source_spare_part_detail_id` also stays NULL, but NULL is a legacy/best-effort cue only ([[ADR-110]] retired it as a discriminator, since `ondelete=SET NULL` can null a genuine goods-receipt tire); `origin` is the source of truth.

This exception exists for one reason: fresh-tenant fleet migration. A new tenant on-boarding TMS already has tires on vehicles — fabricating goods-receipt history just to satisfy the canonical path would create noise in the cost ledger and would not match the operator's reality.

Constraints on the exception:
- **Imported tires load as unmounted stock only.** The importer opens no `TirePosition` and sets no cost-cycle economics, so a `status = mounted` row would be a *phantom mount* — mounted in name but invisible to trip-cost amortization ([[ADR-058]]) and the vehicle layout. The adapter therefore **rejects `status = mounted`** (rule 6 / `extra_row_errors`); operators load tires as `new`/`dismounted`/`retreaded` and mount them afterward via the maintenance UI, or onboard already-mounted tires per-vehicle via [[ADR-110]] provisioning (which does create positions + economics).
- It does NOT create paired SparePartDetail rows. Importer accepts the gap.
- Reports separate migrated tires by `origin = imported` (was `source_spare_part_detail_id IS NULL`); intentional and useful.

**Deferred enhancement — bulk mounted-fleet migration.** Migrating a large fleet's *mounted* tires one vehicle at a time through [[ADR-110]] provisioning is tedious. A future revision may add optional `vehicle_plate` + `position_index` (+ `remaining_life_km`, `cost`) columns to the tire adapter and open `TirePosition` rows with [[ADR-110]] opening-balance economics during import — i.e. the bulk sibling of per-vehicle provisioning, still stamping `origin = imported`. Not built here; the current contract is unmounted-stock-only.

### Insert-only policy

Imports never update existing records. If a row's unique key (license_plate, customer_code, employee_code, etc.) already exists in the DB, that row errors with `"duplicate_in_db"`. Reason: an upsert path silently overwrites production data on a typo, and the value of "convenience update" is small relative to the value of "never quietly clobber a customer's address." Operators who need bulk updates use a SQL migration, not the import UI. Re-importing the same file twice is therefore idempotent only in the sense that the second run rejects every row — the file never partially "applies."

### Validation rules

Every row is checked against the full rule set; errors accumulate. The engine never short-circuits on first failure for a given row, so the operator sees every problem in one pass instead of fixing one and re-uploading to discover the next.

Rule set:

1. **Required fields present** — missing required → error `"missing_field"` with the column header.
2. **Type valid** — bad date / non-numeric / unparseable bool → error `"invalid_type"` with expected type.
3. **FK resolves** — `vehicle_type_code` exists in `VehicleType.code` → resolve to id; else error `"fk_not_found"` with the unresolved code and target entity.
4. **Unique in file** — same `license_plate` on two rows → both rows error `"duplicate_in_file"`, each citing the other row number.
5. **Unique in DB** — `license_plate` already in `Vehicle` → error `"duplicate_in_db"`.
6. **Adapter-specific** — anything the entity needs beyond the generic set (e.g., `EmployeeLicense.expires_at > issued_at`; `tire` rejecting `status = mounted`). Implemented via the adapter's `extra_row_errors(coerced_row) -> [th_message]` hook, which the engine runs per row after coercion so its messages accumulate with the generic set.

### Error envelope

Errors are reported per row, plural, in Thai. The envelope is identical for preview and commit:

```json
{
  "row_count": 47,
  "errors": [
    {
      "row": 5,
      "entity_label": "รถ",
      "identifier": "license_plate=ABC-1234",
      "messages": [
        "ทะเบียนรถซ้ำกับแถวที่ 3",
        "ไม่พบประเภทรถรหัส 'TRUCK-X' ในระบบ",
        "วันที่ซื้อรูปแบบไม่ถูกต้อง"
      ]
    }
  ]
}
```

- `row` is the 1-indexed xlsx row (header is row 1, first data row is row 2).
- `entity_label` is the Thai label declared by the adapter — what the FE shows in the error table heading.
- `identifier` is the row's most-recognisable value, picked by the adapter (a `Vehicle` cites `license_plate`; a `Customer` cites `customer_code`). Falls back to `"row N"` if the identifier field is itself missing or invalid.
- `messages` is plural by design — never collapse multiple errors on the same row into a single message.

Thai error templates live in one place: `app/import_/errors_th.py`. Codes (`"missing_field"`, `"fk_not_found"`, etc.) are the keys; templates are formatted with the offending value. Centralising the templates keeps tone consistent and makes it possible to swap the language later without touching the engine.

### Commit semantics

Commit re-runs the full validator pass. If validation passes, the engine builds model instances, calls `db.session.add_all(...)`, then a single `db.session.commit()`. Any exception → `db.session.rollback()` → errors returned. There is no partial commit. The transaction boundary is the single endpoint call; nothing crosses entity boundaries (the operator imports VehicleType *then* Vehicle as two separate uploads).

### File layout

One entity per xlsx file. Cross-entity FKs are resolved by **code**, not by id — the operator who uploads `Vehicle.xlsx` puts `TRUCK-10T` in the `vehicle_type_code` column; the adapter looks it up against `VehicleType.code`. Dependency order matters: VehicleType before Vehicle, Customer before CustomerLocation, Subcontractor before SubcontractorLocation, SparePartCategory before SparePart, Vehicle + Garage before MaintenanceOrder, MaintenanceOrder before MaintenanceOrderItem.

A multi-sheet workbook with cross-sheet FK resolution was considered and rejected: it complicates the error envelope (errors now need a sheet identifier), it makes "fix one sheet, re-upload" awkward (the operator must edit and re-upload the whole workbook), and it provides no real value to the operator who is going to upload these things separately anyway.

### FE shape

One module at `src/app/modules/Import/`. A single page:

- Entity selector (dropdown of the eleven entities, labels in Thai).
- "ดาวน์โหลดตัวอย่าง" button → calls `GET /api/import/<entity>/template`, opens xlsx.
- File upload → calls `POST /api/import/<entity>/preview`, renders the error table (row + identifier + bullet-listed Thai messages) when errors exist, or a "พร้อมบันทึก N รายการ" confirmation when clean.
- "บันทึก" button (disabled until preview is clean) → calls `POST /api/import/<entity>/commit`.

There is no schema-driven form: the upload UI is the same shape for every entity. The only per-entity FE concern is the entity selector option list and any per-entity copy in the Thai labels file. Pattern is the inverse of [[ADR-071 — Report Frontend Rendering Pattern]] — reports are bespoke because each report shows different data shapes; imports are generic because the operator workflow is identical regardless of which entity is being loaded.

## Consequences

- **Good:** Adding entity #12 is one Adapter file (~50 lines) + one entry in the dispatch table. No new endpoint, no new FE page, no new error UI.
- **Good:** Template format can never drift from validation — both come from the same Adapter spec. Operator support burden drops to zero on "what does the template look like."
- **Good:** All-or-nothing commit eliminates the "half my fleet is loaded, half failed, what's the state of the DB" support call.
- **Good:** Insert-only means the import endpoint can never silently overwrite production data. The blast radius of a bad upload is "operator has to delete inserted rows," not "operator has to restore from backup."
- **Good:** Thai error messages are centralised in one file; tone is consistent across entities and a localisation swap later is one file.
- **Tradeoff:** The generic engine is ~1 week of upfront work before the first entity ships. A hardcoded one-off Vehicle importer would be ~2 days. Accepted because the second entity alone closes the gap and entities 3-11 are nearly free.
- **Tradeoff:** Operators must upload entities in dependency order (VehicleType before Vehicle). The framework does not auto-order or cross-resolve. Mitigation: the FE entity selector lists entities in dependency order and shows a one-line hint per entity ("ต้องนำเข้า 'ประเภทรถ' ก่อน"). A future enhancement could batch dependent uploads into a single FE flow, but the BE contract does not change to support that.
- **Tradeoff:** Re-uploading the same file errors every row instead of being a no-op. Accepted — the alternative (silent skip on duplicate) hides operator mistakes.
- **Tradeoff:** Server-side template generation requires `openpyxl` as a new BE dependency (or whichever xlsx library the team standardises on). Same library serves both `/template` (write) and `/preview` + `/commit` (read).

## Related

- [[ADR-047 — Customer Code Replaces Customer Name]] — `customer_code` is the FK target for `CustomerLocation` and the identifier reported in import errors.
- [[ADR-057 — Subcontractor Multi-Yard via SubcontractorLocation]] — `subcontractor_location` is a separate adapter; multi-yard subcontractors upload locations after the parent.
- [[ADR-013 — Driver as Cost Entity, Not Employee]] — operator vocabulary "Employee" maps to the Driver model; the `driver` and `driver_license` adapters are labelled พนักงาน to match operator language.
- [[ADR-042 — Vehicle Document Auto-Creates CostRule]] — the source of the `vehicle_document` adapter's `commit_rows` override.
- [[ADR-037 — Tire as Spare Part with Operational Asset Extension]] and [[ADR-053]] — the canonical Tire lifecycle the `tire` adapter intentionally bypasses; see "Tire exception" above.
- [[ADR-110 — Vehicle-Supplied Tires Carry Zero Cost Basis]] — defines `Tire.origin` (the `imported` value the tire adapter stamps) and the per-vehicle provisioning path for mounted tires; the importer stays unmounted-stock-only.
- [[ADR-071 — Report Frontend Rendering Pattern]] — opposite design choice for the opposite problem; reports are bespoke per code, imports are generic across entities.
- [[CLAUDE.md]] (BE, `tms-2/.claude/CLAUDE.md`) — Controller → Service → Repository layering, AppException hierarchy, audit mixin all apply to the import module without exception.
