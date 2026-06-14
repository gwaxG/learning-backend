# Module 6 — One App, Four Deployments

## What am I building?
The starter service deployed four ways on AWS — EC2, ECS, EKS, and Lambda — with a
comparison of cost, complexity, performance, and operational burden.

## Why does this project matter?
"Where should this run?" is a recurring Staff-level decision. Doing the same deployment
four ways makes the tradeoffs concrete instead of theoretical.

## Which production problem does it simulate?
Selecting a compute platform and provisioning supporting infra (network, data, secrets)
with least-privilege IAM.

## Which concepts are exercised?
VPC & networking, IAM least privilege, EC2/ECS/EKS/Lambda, RDS/DynamoDB/S3/ElastiCache,
CloudFront/Route53, Secrets Manager, Well-Architected pillars.

## What should the final deliverable look like?
- The same app reachable on all four platforms (IaC where practical).
- A comparison table: cost (monthly est.), complexity, perf, ops burden.
- A justified recommendation for a given workload profile.

## What should be committed?
```
projects/module-06-cloud-engineering/
  ec2/  ecs/  eks/  lambda/     deployment definitions (IaC preferred)
  network/                       VPC + IAM
  docs/comparison.md             cost/complexity/perf/ops + recommendation
  README.md
```
> Note: prefer LocalStack / cost-capped sandboxes; never commit credentials.
