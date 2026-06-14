# Module 4 — Distributed URL Shortener

## What am I building?
A URL shortener, first as a single node, then as a distributed, replicated service that
survives node crashes and network partitions.

## Why does this project matter?
The shortener is the cleanest lens on the core distributed-systems tradeoffs:
replication, consistency, ID generation, and partition behavior — without domain noise.

## Which production problem does it simulate?
Running a globally available, low-latency read service whose writes must remain
correct under failure.

## Which concepts are exercised?
CAP/PACELC, consistency models, consensus (Raft/Paxos), leader election, quorums,
idempotency, split-brain handling.

## What should the final deliverable look like?
- Single-node version with a clear API and ID strategy.
- Distributed version with replication and a documented consistency model.
- Failure injection: node crash, network partition, split brain — with observed behavior.

## What should be committed?
```
projects/module-04-distributed-systems/
  single-node/
  distributed/
  chaos/               crash/partition injection scripts
  docs/architecture.md consistency model, ID strategy, partition behavior, failure log
  README.md
```
