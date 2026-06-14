# Final Capstone — Acceptance Criteria

- [ ] The entire platform is provisioned via IaC (Terraform/OpenTofu) — no manual click-ops in the critical path.
- [ ] CI/CD builds, tests, and deploys the platform to Kubernetes.
- [ ] All services expose health/readiness, structured logs, metrics, and traces; signals correlate.
- [ ] A frontend reaches FastAPI services through an API gateway; async work flows through Kafka to workers.
- [ ] Data persists across Postgres, Redis, and object storage with documented backup.
- [ ] Load tests establish capacity and verify SLOs hold at target throughput.
- [ ] Alerts fire on SLO burn and are documented with corresponding runbooks.
- [ ] A disaster-recovery plan exists and at least one DR scenario is exercised (e.g. restore from backup).
- [ ] A security review covers authn/authz, secrets, network exposure, and dependencies.
- [ ] A cost estimate models the platform at a stated scale.
- [ ] Architecture documentation, runbooks, and incident-response playbooks are complete.
- [ ] A new engineer can deploy and operate the platform using the docs alone.
