# Module 9 — Acceptance Criteria

- [ ] FastAPI, Redis, Postgres, and Kafka all emit telemetry into the stack.
- [ ] A single request can be followed end-to-end as a trace spanning service boundaries.
- [ ] Logs carry the `trace_id` and can be pivoted to the matching trace.
- [ ] Dashboards (provisioned as code) show RED plus at least one saturation signal (pool/CPU/lag).
- [ ] Three incident writeups exist (latency spike, DB bottleneck, queue backlog), each induced and then diagnosed from telemetry.
- [ ] Each writeup names the signal that revealed the root cause.
- [ ] A sampling and/or cardinality decision is documented (cost awareness).
- [ ] README explains how to bring up the stack and reproduce each incident.
