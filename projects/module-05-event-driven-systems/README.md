# Module 5 — Event-Driven E-Commerce

## What am I building?
Order, Payment, and Notification services that communicate exclusively through Kafka,
with correct delivery semantics, idempotency, dead-letter handling, and schema evolution.

## Why does this project matter?
Async messaging is how systems decouple and scale — and how they silently corrupt data
(double charges, lost orders) when delivery semantics and idempotency are done wrong.

## Which production problem does it simulate?
A purchase flow spanning multiple services where messages can be duplicated, delayed,
reordered, or poisoned.

## Which concepts are exercised?
Kafka topics/partitions/consumer groups/offsets, at-least-once vs exactly-once,
idempotency keys, retries/backoff, DLQs, poison messages, consumer lag, schema evolution.

## What should the final deliverable look like?
- Three services exchanging events over Kafka for a full order→payment→notification flow.
- Demonstrated handling of duplicate messages (no double charge), poison messages (DLQ), and lag.
- A documented event-contract and schema-evolution policy.

## What should be committed?
```
projects/module-05-event-driven-systems/
  services/            order/ payment/ notification/
  contracts/           event schemas (Avro/Protobuf/JSON) + registry config
  chaos/               duplicate/poison/lag injection
  docs/architecture.md delivery semantics, idempotency, DLQ, schema-evolution policy
  README.md
```
