# Module 0 — Acceptance Criteria

These are concrete and verifiable. All must hold.

- [ ] The whole stack starts with one command (`docker compose up`) and reaches healthy.
- [ ] `GET /healthz` returns 200 whenever the process is alive (liveness).
- [ ] `GET /readyz` returns 200 only when Postgres **and** Redis are reachable (readiness).
- [ ] Killing Postgres flips `/readyz` to 503 while `/healthz` stays 200.
- [ ] One CRUD resource is persisted in PostgreSQL; one endpoint exercises Redis.
- [ ] Every request emits a single JSON log line with method, path, status, latency_ms, and `trace_id`.
- [ ] `GET /metrics` exposes request count (by route + status), a request-latency histogram, and a DB-pool in-use gauge in Prometheus format.
- [ ] A request produces a log line and a trace sharing the same `trace_id` (log↔trace correlation works).
- [ ] OpenTelemetry traces are exported via OTLP to the collector.
- [ ] Prometheus is scraping `/metrics`; a provisioned Grafana dashboard renders RED (Rate, Errors, Duration) from generated traffic.
- [ ] Unit tests cover pure logic with no I/O; integration tests talk to real containerized Postgres + Redis; `pytest` passes.
- [ ] No secrets are hardcoded; configuration comes from env / `.env`.
- [ ] `README.md` explains how to run, test, and debug; `docs/module-0.md` contains the observability data-flow and incident-response writeups.
