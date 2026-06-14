# CLAUDE.md — Assessment Instructions for Module 12

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. For each design, check the requirements drive the architecture (not the reverse).
2. Sanity-check the capacity math; numbers should be order-of-magnitude defensible.
3. Verify the dominant constraint is correctly identified and the design responds to it.
4. Press on the tradeoff and failure sections — these separate senior from Staff.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Design meets stated requirements | Requirements traceable to components |
| Architecture | Decomposition fits the problem | Dominant constraint shapes the design |
| Reliability | Failure analysis present | Blast radius and mitigations stated |
| Observability | How it's operated is considered | Key metrics/SLOs named per system |
| Security | Trust boundaries noted | Auth, data protection addressed at design level |
| Documentation | Clear, diagrammed, defensible | Another engineer can critique it from the doc |

## Challenge questions (pick per system)
- WhatsApp: how do you deliver messages with ordering to billions of online/offline users?
- Stripe: how do you guarantee a payment is charged exactly once?
- Netflix: where does the CDN end and the control plane begin?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
