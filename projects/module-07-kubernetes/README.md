# Module 7 — Multi-Environment Kubernetes Platform

## What am I building?
A full stack — API + Worker + Redis + Postgres — deployed to Kubernetes across
environments, packaged with Helm and delivered via GitOps (ArgoCD).

## Why does this project matter?
Kubernetes is the substrate for modern platforms. Operating stateful and stateless
workloads, and debugging them at the control-plane level, is a core platform skill.

## Which production problem does it simulate?
Running and recovering a real application on k8s — crashloops, pending pods, failed
PVCs, bad rollouts — across dev/staging/prod.

## Which concepts are exercised?
Pods/Deployments/StatefulSets/Services/Ingress, the reconciliation loop, scheduler &
kubelet, probes, CNI/CSI, Helm, ArgoCD/GitOps.

## What should the final deliverable look like?
- The stack running on a local cluster (kind/minikube) with Helm charts.
- GitOps delivery via ArgoCD with at least two environments.
- A debugging runbook covering induced failures.

## What should be committed?
```
projects/module-07-kubernetes/
  charts/              Helm charts for api/worker/redis/postgres
  argocd/              app-of-apps + env overlays
  docs/runbook.md      failure scenarios + debug steps
  README.md
```
