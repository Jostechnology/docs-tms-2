# ADR-080 — Central Log Identity: service = Project, component = Process

#decision #module/observability #status/proposed

## Status

Proposed — backfill to align TMS-2 with the platform-wide telemetry identity rule. The owning decision lives in the **logging vault** as `ADR-017 — Identity: service is the Project, component is the Process`, with the provisioning side in the provision vault's `Phase 6 — Backstage & Observability Wiring`. This ADR records what **TMS-2 specifically** must change. Not yet applied (deferred — other branch work in flight).

## Context

A cross-repo trace of "view a project's logs/metrics in Backstage" found the `service` label means two different things on the two pipelines:

- **Metrics** carry `service = <project>` — injected by the provision broker (`/sd/*`).
- **Logs** carry `service = <process>` — whatever the app stamps into its JSON.

They never join, so a Backstage entity (one per repo) filtering `{service="<project>"}` matches the metrics but shows **zero logs**.

TMS-2 today (`saas-main`):

- `app/config.py:10` → `SERVICE_NAME = os.getenv("SERVICE_NAME", "tms-api")`.
- `app/app.py:8,10` → binds `service = SERVICE_NAME` into every structlog line (`configure_logging(...)` + `_LOG_IDENTITY`). So Loki gets `service="tms-api"` / `"tms-dispatcher"` — the **process**, not the project. There is **no `component`** field.
- `LOG_PRODUCT/CLIENT/MODEL/ENV` exist but the deploy workflow **hardcodes** them (`.github/workflows/dev.yml:119`, `main.yml:119` → `LOG_PRODUCT=tms`, `LOG_CLIENT=jostechnology`, …) rather than reading `${{ vars.* }}`, so provision-injected identity is not consumed.

The platform decision: `service` = the deployable project (`repo-config.yml` `name`, provision-injected as `LOG_SERVICE`); `component` = the process (`api` / `dispatcher` / `web`). Provision already emits the matching metric label and a `LOG_SERVICE` GitHub Actions variable; the Fluent Bit sidecar already promotes `$service` + `$component` to Loki labels.

## Decision

**TMS-2 sources its log `service` from `LOG_SERVICE` (the project), and demotes its former `SERVICE_NAME` to `component` (the process).**

### App code

| File | Change |
|---|---|
| `app/config.py` | Add `LOG_SERVICE = os.getenv("LOG_SERVICE", SERVICE_NAME)` — fallback to `SERVICE_NAME` keeps logs valid before injection lands. `SERVICE_NAME` stays = the component. |
| `app/logging_setup.py` (`configure_logging`) | Add a `component` parameter; bind `service=<LOG_SERVICE>` and `component=<SERVICE_NAME>` into contextvars alongside product/client/model/env. |
| `app/app.py:7-10` | Import `LOG_SERVICE`; call `configure_logging(service=LOG_SERVICE, component=SERVICE_NAME, …)`; set `_LOG_IDENTITY = dict(service=LOG_SERVICE, component=SERVICE_NAME, product=…, …)` so the per-request rebind (`app.py:99`) carries both. |

### Deployment

| File | Change |
|---|---|
| `docker-compose.yml` (api **and** dispatcher) | Add `- LOG_SERVICE=${LOG_SERVICE}`. Keep `SERVICE_NAME=tms-api` / `tms-dispatcher` (now the component). |
| `.github/workflows/dev.yml` + `main.yml` (the `.env` heredoc) | Write `LOG_SERVICE=${{ vars.LOG_SERVICE }}`. Switch the hardcoded `LOG_PRODUCT/CLIENT/MODEL/ENV` to `${{ vars.LOG_* }}` so identity comes from provision, not hand-typed literals. |

### Cleanup — stale second log path

The deploy workflows still `scp`/`sed` a `fluent-bit.conf`, `parsers.conf`, and `docker-compose-fluentbit.yml` carrying `LOGTAIL_TOKEN` (`dev.yml:82,90-96,124-127`) — but **those files no longer exist on `saas-main`**. Leftover from a BetterStack/Logtail setup. The live path is the compose `fluentd` driver → `localhost:24224` → the central `logging-workers` Fluent Bit → Loki. Remove the dead Logtail steps so there is exactly one log path.

## Consequences

- **Good:** Logs and metrics finally join on `service = <project>`. The Backstage entity page shows both. api + dispatcher appear under one project view, distinguished by `component`.
- **Good:** Non-breaking rollout — the `LOG_SERVICE` fallback to `SERVICE_NAME` means nothing changes until provision sets the variable; until then metrics work and logs are merely empty per repo, never wrong.
- **Tradeoff:** Historical TMS-2 logs stay under the old `service="tms-api"` label; only logs after the change carry the project name. Dashboards looking back across the cutover see a label discontinuity.
- **Tradeoff:** `LOG_SERVICE` **must equal the exact provision project name** for this repo (the `repo-config.yml` `name`, e.g. `tms-2-api`) — the same string Prometheus uses for the metric `service`. A mismatch silently re-breaks the join. Confirm the project name before setting the variable.

## Related

- logging vault: `ADR-017 — Identity: service is the Project, component is the Process` (owning decision)
- logging vault: `ADR-015 — HTTP Service Discovery from the Provisioning Broker` (metrics-side `service`)
- provision vault: `Phase 6 — Backstage & Observability Wiring` (provision-side injection)
- [[ADR-065 — SaaS Subscription Portal Port Architecture]] — multi-deployment context (`model`/`client` semantics)
