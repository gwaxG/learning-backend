# CLAUDE.md — Assessment Instructions for Module 2

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Run each server; confirm correctness before performance.
2. Reproduce or sanity-check the benchmark; look for methodology flaws (warmup, coordinated omission, single-core pinning).
3. Verify the `strace`/`perf` interpretation is correct, not hand-waved.
4. Probe the link to cgroups/namespaces and container limits.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | All three servers work | Identical behavior, correct responses |
| Architecture | Clean separation of model-specific code | Shared handler, model-specific runners |
| Reliability | Overload behavior characterized | Each model's saturation point identified |
| Observability | Measurement is sound | p50/p95/p99 reported; methodology defensible |
| Security | N/A (note any unsafe defaults) | No glaring issues (e.g. unbounded fork) |
| Documentation | Reproducible report | Another engineer can rerun and reach the same conclusion |

## Challenge questions
- What does `epoll` give you over `select`/`poll`, and why does it matter at high FD counts?
- Why does the multiprocess model sometimes beat async, and when does it lose?
- How does a container CPU limit (cgroup quota) change these results?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
