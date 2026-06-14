# Module 3 — Multi-Tenant SaaS Data Layer

## What am I building?
Three data-access patterns on real engines: a Redis leaderboard, a cache-aside layer
in front of Postgres, and an analytics store — within a multi-tenant SaaS data model.

## Why does this project matter?
Data-layer decisions (isolation level, index strategy, tenancy model, replication) are
the hardest to reverse and the most common cause of production incidents at scale.

## Which production problem does it simulate?
Serving multiple tenants from shared infrastructure without cross-tenant leakage,
runaway locks, or replication-lag-induced stale reads.

## Which concepts are exercised?
ACID & isolation levels, MVCC, query planning & indexing, locks/deadlocks, WAL &
vacuum, replication & failover, partitioning vs sharding, Redis/DynamoDB/Cassandra models.

## What should the final deliverable look like?
- Working leaderboard, cache-aside, and analytics paths with benchmarks vs alternatives.
- Reproduced failures: a deadlock, a long-running transaction's impact, and replication lag.
- A multi-tenant database architecture writeup (tenancy model + isolation rationale).

## What should be committed?
```
projects/module-03-databases/
  leaderboard/  cache/  analytics/
  migrations/          schema + tenancy model
  bench/               benchmark scripts + results
  docs/architecture.md tenancy model, isolation choices, failure analyses
  README.md
```
