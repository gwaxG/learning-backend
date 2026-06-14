# CLAUDE.md — Assessment Instructions for Module 3

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Verify correctness of each data path under concurrency, not just single-threaded.
2. Read the `EXPLAIN ANALYZE` outputs — confirm the learner reads plans, not just runtimes.
3. Reproduce the deadlock and the lag scenario; confirm the explanation matches the evidence.
4. Stress the tenancy model for isolation leaks.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | All three paths correct under load | Concurrent operations stay consistent |
| Architecture | Tenancy & data boundaries are clean | Isolation model explicit and enforced |
| Reliability | Failures reproduced & handled | Deadlock + lag explained with mitigation |
| Observability | Query plans & metrics examined | Plans read correctly; slow paths identified |
| Security | Tenant isolation | No cross-tenant access possible |
| Documentation | Architecture writeup complete | Isolation choice justified with tradeoffs |

## Challenge questions
- `READ COMMITTED` vs `REPEATABLE READ` in Postgres — what anomaly does each allow?
- When do you partition vs shard, and what breaks when you shard?
- Why can autovacuum fall behind, and what's the production consequence?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
