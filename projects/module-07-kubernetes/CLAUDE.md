# CLAUDE.md — Assessment Instructions for Module 7

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Bring up the cluster and install via Helm/ArgoCD; confirm reconciliation works.
2. Restart the Postgres pod and confirm data persists (PVC correct).
3. Verify probes: induce a readiness failure and confirm traffic is withheld, not the pod killed.
4. Walk the runbook scenarios and confirm the debug steps actually localize each fault.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Full stack runs on k8s | All components reachable and functional |
| Architecture | Stateful vs stateless handled right | StatefulSet+PVC for DB; Deployments for stateless |
| Reliability | Probes, limits, rollouts | Probes correct; limits set; rollback works |
| Observability | Pod/cluster state debuggable | Runbook localizes crashloop/pending/PVC issues |
| Security | Secrets, RBAC basics | Secrets not in plain manifests; no cluster-admin for apps |
| Documentation | Runbook complete | Another engineer can recover the stack |

## Challenge questions
- Step by step, what happens when a readiness probe starts failing?
- Why a StatefulSet for Postgres and not a Deployment?
- A pod is `Pending` — list the causes in order of likelihood and how you'd confirm each.

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
