# Stop Evidence

#concept #module/work-order #status/active

> Operational proof attached to a [[Work Order Stop]]. Photos, signatures, documents captured at time of delivery.

## Definition

Stop Evidence records what happened at a stop — proof of delivery photos, customer signatures, damage documentation, driver notes. Multiple evidence records per stop. Separate from [[Work Order Stop]] to avoid bloating the join table with binary/media data.

## Key Fields

| Field | Type | Description |
|---|---|---|
| `stop_evidence_id` | string | Unique identifier |
| `work_order_stop_id` | string | Parent [[Work Order Stop]] |
| `type` | enum | `photo` / `signature` / `document` / `note` |
| `url` | string | Storage URL for media files |
| `captured_at` | datetime (nullable) | Device-reported capture time. Ops display only — never use for compliance. NULL if mobile client didn't send one. |
| `uploaded_at` | datetime | Server-set on receipt. **Authoritative** for compliance, time-window enforcement, dispute resolution. |
| `uploaded_by` | string | Driver/user who uploaded |
| `notes` | string | Context or description |

## Decision (locked 2026-05-13) — Timestamp authority

Mobile devices have system clocks the driver can change. A back-dated `captured_at` is a real risk for delivery disputes and time-window compliance.

**Rules:**

- `uploaded_at` is **always server-set** (`bangkok_now()` at the moment the upload reaches the API). This is the legal/compliance/dispute timestamp.
- `captured_at` is **optional** — the mobile app may send it in the upload request. NULL when the client doesn't send one (older app version, web upload, etc.). Used only for ops display ("when did the driver actually take this photo").
- **Display rule:** show `captured_at` if present, else fall back to `uploaded_at`.
- **Compliance rule:** any query against time windows, SLAs, or disputes uses `uploaded_at` exclusively. Never `captured_at`.

Considered and rejected: signed timestamps from a network time source — overkill for the dispute volume; pulls in NTP / signing infra; doesn't survive offline capture (the main reason to keep device time at all).

## Types

| Type | Use case |
|---|---|
| `photo` | Proof of delivery, condition of goods, site conditions |
| `signature` | Customer signature on receipt |
| `document` | Delivery note scan, customs doc, waybill |
| `note` | Driver text note (no media) |

## Relation to Work Order Stop

```
WorkOrderStop 1 ──→ N StopEvidence
```

Evidence is appended throughout the stop execution. All evidence for a stop is preserved even after stop is completed or migrated.

## Billing Relevance

On disputed invoices, StopEvidence provides proof that a stop was executed. Links to `work_order_stop_id`, which links back through [[Order Location]] → [[Order Line]] → [[Order]] for full traceability.

## Related

- [[Work Order Stop]] — parent
- [[Work Order]] — grandparent
