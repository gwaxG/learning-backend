# CLAUDE.md — Assessment Instructions for the Final Capstone

> Read `ACCEPTANCE.md` first. This is the integration of all modules — grade hard.
> Do not treat the capstone as complete until the learner says `continue` (or declares the program finished).

## How to assess
1. Deploy from scratch using only IaC + CI/CD and the docs — no tribal knowledge.
2. Drive a request through the full path (gateway → service → Kafka → worker → data) and follow it via traces.
3. Run the load tests; confirm SLOs hold and alerts fire when they shouldn't be met.
4. Execute a DR scenario (restore from backup) and confirm recovery within the stated objective.
5. Conduct a security review pass and a cost sanity-check.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | End-to-end platform works | Full request path functions; tests pass in CI |
| Architecture | Clean, justified decomposition | Boundaries clear; IaC-defined; no click-ops |
| Reliability | SLOs, alerts, DR | SLOs hold under load; DR exercised; alerts wired to runbooks |
| Observability | Full telemetry, correlated | A failed request is debuggable across all hops |
| Security | Authz, secrets, exposure, deps | Review complete; no critical findings open |
| Documentation | Architecture + runbooks + playbooks + cost + DR | A new engineer can deploy and operate from docs alone |

## Staff-level challenge questions
- Where is the single largest blast-radius failure, and what bounds it?
- If traffic 10×'s overnight, what breaks first and what's the mitigation?
- Walk the recovery from total loss of the primary region.

## On completion
Record final outcome in `docs/progress.md` and mark the program complete in
`docs/project-context.md`. Congratulate the learner only after all criteria pass.
