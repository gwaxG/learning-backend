# Module 6 — Acceptance Criteria

- [ ] The app is deployed (or fully IaC-defined and validated) on EC2, ECS, EKS, and Lambda.
- [ ] Networking is defined: VPC, subnets, security groups; the data store is reachable only privately.
- [ ] IAM follows least privilege; no wildcard `*:*` roles for the app.
- [ ] No secrets are hardcoded; Secrets Manager / SSM (or sandbox equivalent) is used.
- [ ] A comparison table covers cost (monthly estimate), complexity, performance, and ops burden for all four.
- [ ] A recommendation is made for a stated workload profile, with justification.
- [ ] At least one Well-Architected pillar is explicitly addressed per deployment.
- [ ] README explains how to deploy/tear down and how cost was estimated.
