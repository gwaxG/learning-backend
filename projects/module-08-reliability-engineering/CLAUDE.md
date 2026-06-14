# CLAUDE.md — Assessment Instructions for Module 8

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Check the SLI is measurable from real telemetry, not aspirational.
2. Verify the error-budget math and that burn-rate alerts would actually fire correctly.
3. Review load-test methodology (open vs closed model, coordinated omission).
4. Confirm chaos experiments have a hypothesis and a real conclusion, not just "it survived."

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | SLO math and alerts are right | Error budget computed correctly; alerts fire as designed |
| Architecture | Resilience patterns placed well | Timeouts/retries/breakers at the right boundaries |
| Reliability | System meets or honestly misses target | Breaking point identified; behavior documented |
| Observability | SLIs measurable from telemetry | SLI derivable from existing metrics |
| Security | Load tests don't expose unsafe paths | No auth bypass introduced for testing left in |
| Documentation | Reliability plan complete | Error-budget policy and capacity stated |

## Challenge questions
- What's the difference between an SLI, SLO, and SLA, and who is each for?
- Why retries with jitter, and how can naive retries cause a cascading failure?
- Your error budget is exhausted mid-quarter — what changes, organizationally?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
