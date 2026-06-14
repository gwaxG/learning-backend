# CLAUDE.md — Assessment Instructions for Module 0

> Claude: read this and `ACCEPTANCE.md` **before** reviewing the learner's code.
> Do not advance past this module until the learner explicitly says `continue`.

## How to assess
1. Confirm the stack starts with one command and all six services become healthy.
2. Exercise the failure path: kill Postgres and verify `/readyz` → 503 while `/healthz` stays 200. If both fail, the health model is wrong — fail Reliability.
3. Generate traffic and verify: a JSON log line and a trace share one `trace_id`; Grafana renders RED.
4. Inspect `/metrics` for correct metric types (counter for requests, histogram for latency, gauge for pool).
5. Read the tests — integration tests must hit real containers, not mocks.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | CRUD + Redis endpoint work; tests pass | All required flows work and `pytest` is green |
| Architecture | Clean split of api / domain / infra / config | Boundaries are explicit, no I/O in domain logic |
| Reliability | Liveness vs readiness correct under dep failure | Killing a dep flips `/readyz` only |
| Observability | Logs, metrics, traces usable and correlated | A failed request is debuggable from telemetry; `trace_id` links log↔trace |
| Security | Secrets, exposure, validation | No hardcoded secrets; `/metrics` exposure acknowledged; inputs validated |
| Documentation | Run/test/debug + data-flow writeup | README + `docs/module-0.md` complete |

## Challenge questions to ask the learner
- Give a concrete outage caused by conflating liveness and readiness.
- With 4 gunicorn workers × 20 pods, how do you get correct Prometheus histograms?
- Should a transient DB blip make the service unready? Argue both sides and the blast radius.

## On completion
Record the outcome in `docs/progress.md` and update `docs/project-context.md`
(Current Module / Completed Modules). Only proceed when the learner says `continue`.
