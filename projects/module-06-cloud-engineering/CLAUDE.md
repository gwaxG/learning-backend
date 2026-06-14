# CLAUDE.md — Assessment Instructions for Module 6

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Verify each deployment is reachable or its IaC validates/plans cleanly.
2. Scrutinize IAM for over-permissioning and the network for public data exposure.
3. Sanity-check the cost estimates and the recommendation's reasoning.
4. Confirm no credentials or secrets are committed.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | App runs on all four platforms | Same behavior across deployments |
| Architecture | Network & infra cleanly defined | VPC/IAM/data tiers separated; IaC preferred |
| Reliability | Failure/scaling behavior considered | Health checks + scaling story per platform |
| Observability | Logs/metrics reach a backend | CloudWatch (or equiv) wired per platform |
| Security | IAM least privilege, private data, secrets | No wildcards, no public DB, no committed secrets |
| Documentation | Comparison + recommendation | Defensible table and choice |

## Challenge questions
- A pod in EKS can't reach RDS — walk through the layers you'd check.
- When is Lambda the wrong choice for this workload, and why?
- What's the real cost driver for each platform at 10× traffic?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
