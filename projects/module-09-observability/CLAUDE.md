# CLAUDE.md — Assessment Instructions for Module 9

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Generate traffic and follow one request as a trace across services; confirm spans connect.
2. Pivot from a log line to its trace via `trace_id`.
3. Reproduce each of the three incidents and verify the dashboards/traces actually surface the cause.
4. Check for cardinality landmines (unbounded labels) and a stated sampling strategy.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Telemetry emitted by all components | Logs/metrics/traces present and accurate |
| Architecture | Instrumentation is consistent | Shared conventions; collector pipeline clean |
| Reliability | Telemetry survives load | No dropped spans under the test load, or sampling explained |
| Observability | Incidents solvable from signals | Each root cause found from telemetry alone |
| Security | No sensitive data in telemetry | No PII/secrets in logs/traces; endpoints protected |
| Documentation | Incident writeups complete | Reproducible; root-cause signal named |

## Challenge questions
- Logs vs metrics vs traces — which answers "where did the 1.2s go?" and why?
- What is high-cardinality and how does it blow up a TSDB?
- How would tail-based sampling change what you can debug?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
