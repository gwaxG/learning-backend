# Module 0 — Production-Ready Starter Service

## What am I building?
A FastAPI service backed by PostgreSQL and Redis, run via Docker Compose alongside
Prometheus, Grafana, and an OpenTelemetry Collector. The domain is intentionally
trivial (one CRUD resource + one Redis-backed endpoint); the point is the operational
scaffolding.

## Why does this project matter in real backend/cloud engineering?
Every production service carries a set of operational contracts — health/readiness,
structured logs, metrics, traces — that the orchestrator and on-call engineers depend
on. This project builds those contracts once, correctly, and becomes the spine that
every later module extends.

## Which production problem does it simulate?
A service that must be safely orchestrated (started, drained, restarted), observed, and
debugged in a multi-instance deployment — where `grep` and `print` no longer work.

## Which concepts from the module are exercised?
- Liveness vs readiness semantics under dependency failure.
- Prometheus metric types and the RED method.
- Distributed tracing and log↔trace correlation via `trace_id`.
- Connection pooling as a finite, contended resource.

## What should the final deliverable look like?
- `docker compose up` brings up api + postgres + redis + prometheus + grafana +
  otel-collector, all healthy.
- One CRUD resource (e.g. `items`) persisted in Postgres; one endpoint using Redis.
- `GET /healthz` (liveness) and `GET /readyz` (readiness, checks Postgres + Redis).
- JSON structured logs including method, path, status, latency_ms, and `trace_id`.
- `GET /metrics` exposing request count (route+status), latency histogram, DB pool gauge.
- Traces exported via OTLP to the collector and correlated with logs.
- A Grafana dashboard, provisioned as code, showing RED from real traffic.
- Unit tests (pure logic) and integration tests (against containerized Postgres + Redis).

## What should be committed to the repository?
```
projects/module-00-assessment-environment/
  app/                 FastAPI application (api / domain / infra / config)
  tests/               unit + integration
  monitoring/          prometheus.yml, otel-collector.yaml, grafana dashboards
  Dockerfile
  docker-compose.yml
  README.md            how to run, test, and debug
  docs/module-0.md     architecture data-flow + incident exercise writeup
```

See `ACCEPTANCE.md` for the pass/fail bar and `CLAUDE.md` for how this is assessed.
