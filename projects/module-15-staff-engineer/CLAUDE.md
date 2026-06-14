# CLAUDE.md — Assessment Instructions for Module 15

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Read each document as a skeptical reviewer: is the problem framed before the solution?
2. Check that alternatives are steel-manned, not dismissed.
3. Stress the migration plan: what happens at each phase if it fails? Is rollback real?
4. In the review, confirm the learner challenges assumptions with specifics, not vibes.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Reasoning is sound | Conclusions follow from the analysis |
| Architecture | Decisions are well-scoped | Right altitude; not too vague or too detailed |
| Reliability | Migration risk handled | Phasing + rollback + success metrics present |
| Observability | Success is measurable | Each decision/migration has measurable outcomes |
| Security | Risk surfaced | Security/compliance implications considered |
| Documentation | Persuasive and clear | A stakeholder could align or dissent from the doc alone |

## Challenge questions
- When do you write an RFC vs just an ADR vs nothing?
- How do you migrate a live datastore with zero downtime? Walk the phases.
- Build vs buy: what hidden costs do engineers routinely underestimate?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
