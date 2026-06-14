# Module 13 — Internal Developer Platform

## What am I building?
A self-service platform where a single `service.yaml` manifest generates everything a new
service needs: repository, CI/CD, infrastructure, monitoring, and deployment.

## Why does this project matter?
Platforms multiply every other engineer's output. A golden path turns days of setup into
minutes and encodes the org's best practices as defaults.

## Which production problem does it simulate?
Reducing developer cognitive load and standardizing production-readiness across many
teams without becoming a bottleneck.

## Which concepts are exercised?
Internal developer platforms, golden paths, GitOps, ArgoCD, Backstage, self-service
infrastructure, templating/scaffolding.

## What should the final deliverable look like?
- A `service.yaml` schema and a generator that scaffolds a working service from it.
- Generated artifacts include CI/CD, IaC, monitoring, and a GitOps deployment.
- A new service goes from manifest to deployed via the golden path.

## What should be committed?
```
projects/module-13-platform-engineering/
  schema/              service.yaml schema + validation
  generator/           scaffolding logic + templates
  examples/            a generated sample service
  docs/golden-path.md  what the platform guarantees + how to extend it
  README.md
```
