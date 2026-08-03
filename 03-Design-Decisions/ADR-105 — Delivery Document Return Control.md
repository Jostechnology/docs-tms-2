# ADR-105 — Delivery Document Return Control

#decision #module/work-order #module/billing #status/active

## Status

Active (2026-06-21). Lands on the `iso` branch first. **Amends** [[ADR-087 — TMS Scope and Non-Goals|ADR-087]] — pulls *physical delivery-document return tracking* in-scope (ADR-087 had post-delivery document handling marked OUT). Follows the narrow-amendment precedent of [[ADR-100 — Stop Lifecycle Timestamps and Detention Cost|ADR-100]], [[ADR-103 — Returnable Containers and Post-Plan Load Visualization|ADR-103]], and [[ADR-104 — Package Scanning, Load Manifest, and Geofence Departure Alert|ADR-104]].

Distinct from two existing things it is easy to confuse with:
- **ePOD** ([[ADR-060 — Stop Checkin with Ambiguous Location Tolerance|ADR-060]], `WorkOrderStopEvidence`) — *digital* proof (photos/signatures) the driver captures. This ADR is about the **physical paper** the driver carries and must bring back signed.
- **Billing documents** ([[ADR-050 — Three Billing Documents Share One Payment Ledger|ADR-050]], `CustomerInvoice`) — the *financial* AR ledger. This ADR tracks **paper custody**, not money. Standalone in v1 — no FK into the billing layer (see Non-Goals).

## Context

The driver leaves the yard with more than goods — they carry **paper** that has to come back signed. In Thai B2B logistics this typically means:

- ใบส่งของ / DO (delivery note)
- ใบกำกับภาษี (tax invoice)
- ใบวางบิล (billing-placement slip)
- ใบเสร็จ / receipt

The customer keeps one copy, **signs and returns** another. Until that signed copy comes back, the office often **cannot place the bill or collect AR**. Today nobody tracks which documents went out on which trip, their numbers, or whether the signed copy returned — it lives in operators' heads and on a clipboard. The operator-facing need (the original requirement, "จัดการบิล / เอกสารการจัดส่งสินค้า") is exactly two questions:

1. **What documents did the driver take to the customer** (type + number)? — req 12.1.1
2. **Did each one come back, or is it still stuck at the customer** (รับกลับ / ค้างอยู่ที่ลูกค้า)? — req 12.1.2

This is the operations→AR bridge: physical-document custody with a return-reconciliation step.

### Why this is TMS-side of the ADR-087 line

[[ADR-087 — TMS Scope and Non-Goals|ADR-087]] draws the boundary at the dock door and routes "post-delivery document handling" to a downstream system. But document **return** is not archival/retention paperwork — it is a direct input to *"did we get paid for this trip"*, which is the TMS product DNA ("who drove what, where, on whose behalf — and did we make money on it?"). The paper physically rides with the WorkOrder and is reconciled against the trip. So, exactly as ADR-100/103/104 each pulled one narrow justified slice in, this ADR amends ADR-087 to own **document custody-and-return**, and nothing more. Document *generation* (rendering the PDF) stays with [[ADR-098 — Multi-Tenant Document Generation|ADR-098]]; AR *collection* stays with billing. We track only "went out → came back / pending".

## Decision

### 1. Amend ADR-087 — document return tracking is IN

Physical delivery-document return control is in TMS scope in this narrow form:

- **Custody + return only.** We record that a document (type + number) went out on a WorkOrder stop and whether/when it returned. We do **not** generate it, store its PDF body, post it to AR, or model retention/archival.
- **Stop-attributed.** A document belongs to a specific delivery (a `WorkOrderStop` → its `OrderLocation` → customer), so "pending at *which* customer" is answerable.
- **Standalone.** No FK into `Order` / `CustomerInvoice` in v1. Linking outstanding paper to AR-collection blocking is a later refinement, not a rewrite (the stop chain already reaches the order).

Everything else about post-delivery paper (storage, retention, downstream archival) remains OUT.

### 2. DeliveryDocument entity (`m_delivery_document`)

One row per physical document carried on one stop.

| Field | Type | Note |
|---|---|---|
| `delivery_document_id` | PK | |
| `work_order_stop_id` | FK → `m_work_order_stop`, `CASCADE` | the delivery this paper backs; cascade — paper is meaningless without its stop |
| `document_type` | enum | `delivery_note \| tax_invoice \| billing_note \| receipt \| other` |
| `document_number` | str | the paper's printed number; required |
| `description` | str, nullable | free note, esp. for `other` |
| `return_status` | enum | `pending \| returned` — default `pending` (went out, not yet back) |
| `returned_at` | datetime, nullable | server-stamped when an admin marks it returned |
| `returned_by` | str, nullable | `g.username` of the admin who reconciled it |
| `notes` | text, nullable | reconciliation remark (e.g. "customer lost copy, reissued") |

`GroupScopedMixin` + `AuditMixin`. The `work_order_id` is reachable through the stop; we do **not** duplicate it as a column (single source of truth, matches the WorkOrderStop pattern). `return_status` is derived-consistent with `returned_at` (status `returned` ⇔ `returned_at` set) — the service enforces this, not the DB.

> **Granularity note.** Documents attach **per stop**, not per WorkOrder. A trip with three drops can have three different customers each holding different outstanding paper; per-stop attribution is what makes req 12.1.2 ("pending at which customer") answerable. The WorkOrder-level and customer-level views are *rollup queries* over stop rows, not separate storage.

### 3. Return is an admin (`edit`) action — the "admin key"

The driver **carries** documents (they may be recorded at plan/dispatch time or appended later). Marking a document **returned** is an office reconciliation step gated by `DELIVERY_DOCUMENT.edit`. There is no auto-return and no driver-side return in v1 (mobile stamping deferred — see Non-Goals). Marking returned:

1. sets `return_status = returned`, stamps `returned_at = bangkok_now()`, `returned_by = g.username`;
2. is reversible by the same permission (un-return → back to `pending`, clears the stamps) for correcting mistakes;
3. invalidates the WorkOrder cache so the rollup count refreshes.

### 4. Permission module `DELIVERY_DOCUMENT`

New module under the **WORK** parent (`seeds/permissions.yml`), four methods `view / create / edit / delete`. `view` reads, `create` adds a carried document to a stop, `edit` marks/un-marks returned and edits fields, `delete` removes an erroneous row. Controller route group:

```
GET    /api/work_order_stops/<id>/delivery_documents        # list for a stop        (view)
GET    /api/work_orders/<id>/delivery_documents             # rollup for a trip      (view)
POST   /api/work_order_stops/<id>/delivery_documents        # add carried document   (create)
PUT    /api/delivery_documents/<id>                          # edit fields            (edit)
POST   /api/delivery_documents/<id>/return                   # mark returned          (edit)
POST   /api/delivery_documents/<id>/unreturn                 # revert to pending      (edit)
DELETE /api/delivery_documents/<id>                          # remove                 (delete)
GET    /api/delivery_documents/outstanding                   # all pending, paged     (view)
```

Standard three-layer build (controller → service → repository), Marshmallow `DeliveryDocumentSchema`. Migration handles the divergent `iso` heads via a tuple `down_revision`, same as `a103containers`.

### 5. UX

- **WorkOrderDetail** — a "เอกสารส่งมอบ" panel on the **selected stop** (mirrors the ADR-100 lifecycle / stop-rating panels): table of that stop's documents (type, number, status badge), a **+ add** modal, and a one-click **"รับกลับแล้ว"** (mark returned) action per row with the returned date shown once set. A small WorkOrder-level rollup chip ("เอกสารค้าง 2/5") summarizes outstanding paper for the trip.
- **Outstanding-documents list page** (standalone, under WORK menu) — paged table of every `pending` document across trips, searchable by customer / document number / WorkOrder, so the office can chase returns. This is the operator's daily "จัดการบิล" worklist and directly serves req 12.1.2.

## Consequences

- New first-class data: physical document custody and return are auditable (`returned_at` / `returned_by`) instead of tribal knowledge on a clipboard. The office gets a real outstanding-paper worklist.
- Migration adds one table (`m_delivery_document`); no changes to WorkOrder/Stop/Order. Low blast radius.
- The ADR-087 boundary moves by exactly one narrow slice (custody+return), with generation and AR-collection explicitly left where they are. Consistent with the 100/103/104 amendment pattern.
- Because documents are standalone (no AR FK), nothing here changes how Orders compute revenue or how billing issues invoices — symmetric with the billing-layer principle that documents are read-mostly snapshots.

## Non-Goals (deferred)

- **Mobile / driver-side return** — the driver confirming handed-back/returned from the app. v1 is admin-web reconciliation only ("admin key"); the model already carries `returned_by`, so adding a mobile actor later is additive.
- **Order / Invoice linkage + AR-collection blocking** — using outstanding paper to gate `CustomerInvoice` issue or collection. Deferred; the stop chain already reaches the order when we want it.
- **Document generation / PDF body** — rendering the delivery note / tax invoice. That is [[ADR-098 — Multi-Tenant Document Generation|ADR-098]]; this ADR stores only type + number + status.
- **Document templates, retention, archival** — out per ADR-087; only custody-and-return is in.
- **Partial / multi-copy return** — one document = one row with one status. If a document has multiple copies tracked separately, model them as separate rows; no per-copy sub-status in v1.

## Open Questions

- **When are documents recorded?** Two paths: (a) dispatch-time — office pre-registers the paper the driver will carry, then reconciles return; (b) post-hoc — recorded only when chasing a return. v1 supports both (a row can be created any time), but the *primary* workflow should be confirmed against how the office actually works.
- **Auto-default document_number?** Some documents (tax invoice) already have a system number elsewhere; v1 treats `document_number` as free operator entry. Whether to pull from `DocumentCodeList` / an existing invoice number is a later linkage question (ties to the AR-linkage non-goal).
- **Outstanding aging / SLA?** Should a document pending past N days raise a notification (consume [[ADR-091 — Notifications|ADR-091]])? Out of v1; the outstanding list is pull-only. Flag if the office wants push reminders.
