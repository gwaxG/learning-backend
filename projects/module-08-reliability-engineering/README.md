# Module 8 — Reliability Plan for a SaaS Platform

## What am I building?
A reliability program around the existing service: defined SLIs/SLOs, an error-budget
policy, load tests, failure injection, and a capacity analysis targeting 99.9% availability.

## Why does this project matter?
Reliability is an explicit, budgeted engineering goal — not a hope. SLOs and error
budgets convert "is it reliable enough?" into a measurable, negotiable decision.

## Which production problem does it simulate?
Owning the availability target for a service: deciding what to measure, how much
unreliability is acceptable, and proving the system meets it under load and failure.

## Which concepts are exercised?
SLI/SLO/SLA, error budgets & burn-rate alerts, capacity planning, resilience patterns
(timeouts, retries with jitter, circuit breakers, bulkheads), chaos engineering.

## What should the final deliverable look like?
- Defined SLIs/SLOs and an error-budget policy for a 99.9% target.
- Load-test results establishing capacity and the breaking point.
- Failure-injection experiments with observed impact and recovery.

## What should be committed?
```
projects/module-08-reliability-engineering/
  slos/                SLI/SLO definitions + burn-rate alert rules
  load-tests/          scripts + results
  chaos/               failure-injection experiments
  docs/reliability-plan.md   SLOs, error budget, capacity, chaos findings
  README.md
```
