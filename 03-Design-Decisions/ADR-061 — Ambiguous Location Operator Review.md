# ADR-061 — Ambiguous Location Operator Review

#decision #module/order-mgmt #module/customer #status/active

## Status

Accepted. Sits on top of [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] without changing the runtime gate. Adds a master-data hygiene surface so operators can review the field-evidence accumulating behind every ambiguous location and tighten pins by hand.

## Context

[[ADR-060]] introduced `CustomerLocation.is_ambiguous`, a wider checkin radius for ambiguous locations, and an append-only `WorkOrderStopCheckin` history. That solves the runtime problem — a stop with rough geo no longer blocks legitimate operations.

It does **not** solve the data-quality problem. An ambiguous location stays ambiguous forever unless someone intervenes. Operators see a steady stream of successful checkins coming in at fairly consistent coordinates, and have no surface that turns those checkins into a corrected master pin.

We considered auto-promoting (promote to exact on first successful ambiguous-loc checkin) and rejected it: a single GPS reading can be 50–500 m off the true gate, and once we tighten the radius based on that reading every subsequent driver who arrives at the actual gate fails. We can make the data *worse*, not better. So promotion has to be a deliberate operator action with the full evidence visible.

## Decision

A dedicated review page — **Ambiguous Location Review** — under the Customer module. One screen, side-panel layout: list of ambiguous locations on the left, map + edit panel on the right. Operator picks a row, sees the master pin and every checkin attempt that ever pointed at it, and chooses how to update.

### Data surface (BE)

Two new GET endpoints. Both reuse the existing `PUT /customer_locations/<id>` for the actual write.

| Endpoint | Purpose |
|---|---|
| `GET /customer_locations/ambiguous` | List rows where `is_ambiguous=true`, with aggregate stats per row: passing count, failed count, last attempt timestamp, master lat/lng, customer code/name. Used to populate the left-side list. |
| `GET /customer_locations/<id>/checkin_review` | All `WorkOrderStopCheckin` rows whose stop's `OrderLocation.customer_location_id` was this customer location. Joins `OrderLocation → WorkOrderStop → WorkOrderStopCheckin`. Used to populate the right-side map + history. |

Update goes through the existing `PUT /customer_locations/<id>` (which now also accepts `is_ambiguous`). No new write endpoint — the operator's repin is just a normal location edit, gated by the new permission.

### Operator actions on the right panel

Four ways to update the master pin, in increasing order of explicit intent:

1. **Drag the master marker.** The marker is draggable; `dragend` event captures the new lat/lng. Lowest-friction edit.
2. **Click a driver checkin pin → "Use this point as master".** When the operator sees a tight cluster of passing checkins, they can pick the median-looking one and snap the master to it.
3. **Manual lat/lng inputs.** Two text fields next to the map. For when the operator has external info (e.g. a what3words address from the customer).
4. **Toggle `is_ambiguous` off.** Independent of the lat/lng action — operator can re-pin and leave the flag, or flip the flag without re-pinning, or both.

All four converge on a single Save button that does a `PUT /customer_locations/<id>` with whichever fields changed. No partial state, no auto-save.

### What stays out of v1

- **Bulk operations.** No "select all rows in this district and apply…". Per-location only.
- **OrderLocation snapshot retro-update.** Per [[ADR-009]] order locations are snapshots. Updating `CustomerLocation` only affects future orders. The review page surfaces this in a small note when the operator saves; existing OLs are not touched.
- **Auto-suggest a centroid.** We do not compute "the median of passing checkins" and offer to apply it. Operator looks at the dots and decides — a centroid of two correct readings and one outlier is worse than picking one good reading.
- **Hiding non-ambiguous locations once they pass.** When the operator un-flags, the row drops off the list on next refresh. No other "completion" tracking.
- **Heatmap / clustering.** Pure dot-on-map for v1. If a hot location accumulates hundreds of checkins the page will get slow; revisit if that becomes a real problem.

### Permission

New permission node: `LOCATION_REVIEW.view` and `LOCATION_REVIEW.edit`. View shows the page; edit enables the Save button (and the drag handle on the master marker).

A separate node, not folded under `CUSTOMER.edit`, because the two responsibilities are different — editing the customer record (legal name, billing terms) is an admin job; reviewing field-pin evidence is more of an ops dispatcher job. Clean separation lets each role be granted only what it needs.

### Audit

Master-record edits already record `updated_by` / `updated_date` via `AuditMixin`. Repinning is therefore traceable on `m_customer_location` itself; no extra audit table is needed for v1. If we later want a dedicated "pin history", `t_wos_checkin` already serves as a richer signal — we don't need another append-only structure.

## Consequences

- **Good:** Closes the loop on ADR-060. Field GPS attempts now feed back into master-data quality, but only through deliberate operator review — no silent drift from a single bad reading.
- **Good:** Reuses every existing piece. No new write path for the master record, no new audit table, no new map page (existing Google Maps loader from the planner is reused).
- **Good:** Side-panel layout means the operator can scan the list and inspect map detail without page-hopping. Better fit for the "I have 40 locations to triage today" workflow.
- **Tradeoff:** The aggregate-stats query joins three tables (`m_customer_location → m_order_location → m_work_order_stop → t_wos_checkin`). At fleet scale this is fine; at very large scale it may need a denormalised cached count. Defer until the page slows.
- **Tradeoff:** OrderLocations stay as snapshots. An operator who fixes a pin will see existing in-flight WOs continue to use the rough copy. Documented in the page's help text so it isn't a surprise.
- **Tradeoff:** No bulk action means a fleet with hundreds of stale ambiguous rows has to triage them one at a time. Acceptable given how rarely this happens in steady-state — the bulk problem is only a migration-time problem.

## Related

- [[ADR-009 — OrderLocation as Snapshot of CustomerLocation]] — explains why master edits don't retro into existing orders
- [[ADR-060 — Stop Checkin with Ambiguous Location Tolerance]] — the upstream feature whose data this surface consumes
- [[Customer Location]] — the master record being edited
- [[Work Order Stop Checkin]] — the evidence shown on the map
