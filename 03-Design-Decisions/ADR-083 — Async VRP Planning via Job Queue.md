# ADR-083 — Async VRP Planning via Job Queue

#decision #module/vrp #module/work-order #status/active

## Status

Accepted. Changes the `POST /api/vrp/plan` contract from synchronous to async (submit + poll). Supersedes the synchronous request/response described in [[VRP — Overview]] §Staged Plan.

## Context

`POST /api/vrp/plan` was synchronous: the request thread ran the whole planning pipeline and returned the staged plan in the same response. That pipeline is not a single solver call — it buckets order locations by `vehicle_type_id` and runs **one external solver job per bucket**, two-pass (in-house, then sub-contract gap-fill), then assembles the staged plan. Each solver job can run up to the solver's 60s compute cap, and our client waits on it (`VRP_PLAN_MAX_WAIT_SECONDS`). So total wall-clock scales with the number of vehicle-type buckets — easily minutes.

Production hit a hard wall: the FE got **504 Gateway Timeout** on `POST /api/vrp/plan`. The 504 was emitted by the reverse proxy in front of gunicorn (not in the app repo), whose upstream read timeout (nginx default ~60s) fired long before gunicorn's own 360s worker timeout. Holding a synchronous HTTP connection open for a multi-minute solve is fundamentally fragile: every proxy / LB / Cloudflare hop has its own idle cap (Cloudflare hard-caps ~100s and can't be raised), and each in-flight plan ties up one of only four sync gunicorn workers for its whole duration.

The external VRP solver is already an async **RQ (Redis Queue)** service — submit returns a `job_id`, then you poll `GET /jobs/{id}`. Our `vrp_client` already speaks it; we were just consuming it synchronously inside the request. The fix is to push our *own* operation (the full multi-bucket `plan()`) onto a queue and let the FE poll.

## Decision

### 1. `POST /api/vrp/plan` becomes async

The endpoint validates cheaply (date present), enqueues `run_plan_job` onto the `vrp_plan` RQ queue, and returns **202** immediately:

```jsonc
{ "data": { "job_id": "...", "status": "queued", "status_url": "/api/vrp/plan/jobs/<id>" }, "success": true }
```

### 2. New poll endpoint `GET /api/vrp/plan/jobs/<job_id>`

```jsonc
{ "data": { "job_id", "status": "queued" | "started" } }                 // running
{ "data": { "job_id", "status": "finished", "result": <staged_plan> } }  // done
{ "data": { "job_id", "status": "failed",   "error": <message> } }       // business or hard error
```
404 if the job id is unknown/expired **or** belongs to another tenant (see §5).

### 3. Worker model — RQ SimpleWorker in a sidecar container

A new `tms-2-worker` container (same image) runs `flask vrp-worker`, consuming the `vrp_plan` queue. It uses **SimpleWorker (no fork)** so the SQLAlchemy engine/pool created at import is never shared across a fork boundary — the classic cause of "MySQL server has gone away" in forking RQ workers. One job at a time per worker is acceptable at VRP's planning volume; scale by adding replicas. Mirrors the existing `tms-2-dispatcher` sidecar pattern.

The RQ Redis connection is **separate from `cache_service`**: RQ stores pickled binary, so it must not use the `decode_responses=True` client.

### 4. Tenant context restoration

The worker runs outside any Flask request, so `g.username` / `g.group_id` / `g.role_id` — which the `GroupScopedMixin` auto-filter and `AuditMixin` depend on — are not set. The controller captures them off the caller's token at enqueue time and passes them into `run_plan_job`, which re-establishes them on a fresh app context before running the pipeline. Expected `AppException`s are caught and returned as a `{ok: False, error, status_code}` envelope so the poller surfaces them cleanly instead of as a raw RQ traceback.

### 5. Tenant-bound results

The job's `group_id` is stored in `job.meta` at enqueue. The poll endpoint 404s if `job.meta.group_id != g.group_id`, so a guessed/leaked job id can never expose another tenant's plan.

### 6. TTLs

`RESULT_TTL = 3600s` (finished plan stays pollable 1h), `FAILURE_TTL = 86400s`, worker `JOB_TIMEOUT = 1800s` (must exceed the worst-case sum of per-bucket solver waits — at `VRP_PLAN_MAX_WAIT_SECONDS = 200s` that covers ~9 buckets). All overridable via env.

The three timeouts must stay ordered: `per-bucket wait (200s) < worker JOB_TIMEOUT (1800s) ≤ FE poll ceiling`. Large orders pushed the per-bucket wait from 90s → 200s; the other two were raised in lockstep.

### 7. FE encapsulation

`postVrpPlan()` keeps its exact signature — submit + poll loop (2s interval, 35-min ceiling) is hidden inside the service. No planner-component change; the existing in-progress spinner now simply spans the poll. The ceiling must exceed the worker `JOB_TIMEOUT` so the FE never abandons a plan the worker is still finishing (which would surface a false "timed out" on a job that actually succeeds and lands in Redis).

## Consequences

**Positive**
- No proxy/LB/Cloudflare timeout can kill a plan — submit and each poll are sub-second. The gateway-timeout band-aid (raising `proxy_read_timeout`) is now only a stopgap until the worker ships.
- HTTP workers are never tied up by a long solve; planning scales independently via worker replicas.
- Plan results survive an API restart (they live in Redis), and failures carry a readable error for 24h.

**Negative / Costs**
- New infra: a `tms-2-worker` container and the `rq` dependency. Redis was already present.
- Breaking contract: `POST /api/vrp/plan` now returns a job handle, not the plan. BE + FE must deploy together; the worker must be running or jobs sit `queued` forever.
- An in-flight job is lost if the worker is killed mid-solve (SimpleWorker, no requeue) — acceptable for a retryable planning aid; revisit with `--max-jobs`/requeue if it bites.

## Known limitations / future work

- **Long blocking modal.** The planner UI holds an in-progress spinner for the whole solve — now up to ~35 min for a large multi-bucket plan. `postVrpPlan` hides submit+poll behind one awaited call, so the modal can't be left. This is correct but poor UX once big plans are routine. The better shape is to surface the `job_id` to the planner, let them navigate away, and notify on completion (poll in the background or push) instead of blocking. Deferred — the synchronous-feeling flow is fine while large plans are the exception, not the rule.

## Related

- [[VRP — Overview]] — the multi-bucket pipeline this wraps
- [[ADR-082 — Weight Volume Units, Capacity Resolution, and VRP Solver Scaling]] — the per-bucket solver scaling; companion VRP-flow ADR
- [[ADR-039 — VRP Pickup Split via OrderLocation Children]] — post-commit split, unaffected
