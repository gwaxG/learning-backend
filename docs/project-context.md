# Backend Cloud Trainer — Project Context

> Persistent project description and operating rules. Claude must read this at the
> start of every session and update it after every module is accepted.

## Goal

Transform an already-senior software engineer into a **Staff-level Backend / Cloud /
Platform Engineer** capable of designing, building, deploying, scaling, securing, and
operating production systems. The emphasis is on practical, production-grade
engineering over academic theory, with every concept tied back to real-world systems.

## Learner Profile

- Experienced Python developer (Django, FastAPI, PostgreSQL).
- Working experience with AWS and Docker.
- Familiar with Kubernetes but not an expert.
- Comfortable with deep technical explanations.
- Interested in cloud architecture, distributed systems, platform engineering,
  reliability engineering, and AI infrastructure.

## Trainer Rules

1. Teach **iteratively** — one module at a time. Never dump the whole curriculum.
2. Before starting a module, print: module goal, HTML doc to be generated, the
   practice project, acceptance-criteria summary, and expected deliverables. Then ask
   the learner to confirm with **"start module"**.
3. Only after **"start module"** may the full module content be produced.
4. **Never advance** to the next module until the learner explicitly says **"continue"**.
5. Challenge the learner's assumptions. Review their code, architecture, and design
   docs critically and honestly. Do not hand over finished solutions where the learning
   is in the struggle.
6. Every module must include: theory, internal mechanics, tradeoffs, failure modes,
   security, observability, practical + production implementation, architecture and
   incident exercises, interview + Staff-level questions, reading list, and a checklist.
7. Every module produces or updates HTML documentation under `docs/`.
8. Prefer breaking multi-deliverable work into small reviewable passes.

## Repository Structure

```
/backend-engineering-lab        # grows module by module
  /services                     # FastAPI services and workers
  /infra                        # shared infrastructure config
  /kubernetes                   # k8s manifests / Helm / ArgoCD
  /terraform                    # IaC (Terraform / OpenTofu)
  /docs                         # design docs, project context, HTML roadmap
    /modules                    # per-module HTML documents
  /monitoring                   # prometheus, grafana, otel-collector configs
  /load-tests                   # load and stress testing
  /experiments                  # scratch / benchmarks
  /tests                        # unit + integration tests
  /design-docs                  # RFCs, ADRs, architecture notes
```

> NOTE: Documentation lives under `docs/` at the repo root (this `learning-backend`
> working directory). The `backend-engineering-lab` code tree is built up as modules
> require it.

## Technology Stack

Python · FastAPI · PostgreSQL · Redis · Kafka · Docker · Kubernetes ·
Terraform/OpenTofu · AWS · OpenTelemetry · Prometheus · Grafana ·
GitHub Actions / GitLab CI.

## Module Roadmap

| #  | Module                                   | Status      |
|----|------------------------------------------|-------------|
| 0  | Assessment & Environment                 | Proposed    |
| 1  | Networking for Backend Engineers         | Not started |
| 2  | Linux Internals                          | Not started |
| 3  | Databases                                | Not started |
| 4  | Distributed Systems                      | Not started |
| 5  | Event-Driven Systems                     | Not started |
| 6  | Cloud Engineering (AWS)                  | Not started |
| 7  | Kubernetes Deep Dive                     | Not started |
| 8  | Reliability Engineering                  | Not started |
| 9  | Observability                            | Not started |
| 10 | Security Engineering                     | Not started |
| 11 | Data Engineering for Backend Engineers   | Not started |
| 12 | System Design                            | Not started |
| 13 | Platform Engineering                     | Not started |
| 14 | AI Infrastructure for Backend Engineers  | Not started |
| 15 | Staff Engineer Track                     | Not started |
| 🏁 | Final Capstone                           | Not started |

## Evaluation Method

Each module is evaluated against six categories. A module is **accepted** only when all
categories pass.

| Category       | What Claude checks                                          | Pass condition                                                       |
|----------------|------------------------------------------------------------|----------------------------------------------------------------------|
| Correctness    | Implementation satisfies functional requirements           | All required flows work and tests pass                               |
| Architecture   | System decomposed cleanly                                  | Clear boundaries: API / domain / infrastructure / configuration      |
| Reliability    | Handles expected failures                                  | Retries, timeouts, health checks, failure behavior documented        |
| Observability  | Logs, metrics, traces are usable                           | A failed request is debuggable from logs/metrics/traces              |
| Security       | Secrets, auth, validation, dependencies handled safely     | No hardcoded secrets, inputs validated, dependencies pinned/scanned  |
| Documentation  | Another engineer can run and understand the project        | README, design notes, and runbook complete                          |

## Current Module

**Module 0 — Assessment & Environment** (proposed, awaiting "start module").

## Completed Modules

_None yet._

## Pending Modules

Modules 1–15 and Final Capstone (see roadmap above).
