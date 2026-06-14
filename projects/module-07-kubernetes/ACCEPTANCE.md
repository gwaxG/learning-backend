# Module 7 — Acceptance Criteria

- [ ] API, Worker, Redis, and Postgres all run on a Kubernetes cluster.
- [ ] Postgres uses a StatefulSet with a PersistentVolumeClaim; data survives a pod restart.
- [ ] Liveness and readiness probes are configured correctly for the API.
- [ ] The stack is packaged as Helm chart(s) with environment-specific values.
- [ ] At least two environments (e.g. dev + staging) are delivered via ArgoCD/GitOps.
- [ ] An Ingress exposes the API; routing works.
- [ ] The runbook documents and reproduces: a crashloop, a pending pod, and a failed/rolled-back deploy.
- [ ] Resource requests/limits are set and justified.
- [ ] README explains how to bootstrap the cluster, install, and operate the stack.
