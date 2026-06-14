# Module 9 — Complete Observability Stack

## What am I building?
Full instrumentation of the platform — FastAPI, Redis, Postgres, Kafka — emitting logs,
metrics, and traces into a Prometheus/Grafana/Loki/Tempo stack, plus dashboards and
incident investigations.

## Why does this project matter?
You cannot operate what you cannot see. Correlated telemetry is the difference between a
5-minute and a 5-hour incident.

## Which production problem does it simulate?
On-call debugging: a latency spike, a database bottleneck, and a queue backlog — each
diagnosed from telemetry alone.

## Which concepts are exercised?
The three pillars, OpenTelemetry (SDK/collector/OTLP), Prometheus, Grafana, Loki, Tempo,
cross-signal correlation, cardinality and sampling.

## What should the final deliverable look like?
- Every component instrumented; traces span service boundaries.
- Dashboards for RED + resource saturation.
- Three incident writeups, each solved using logs/metrics/traces.

## What should be committed?
```
projects/module-09-observability/
  otel/                collector config + instrumentation
  dashboards/          provisioned Grafana dashboards (as code)
  docs/incidents/      latency-spike.md, db-bottleneck.md, queue-backlog.md
  README.md
```
