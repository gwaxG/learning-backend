# Module 5 — Acceptance Criteria

- [ ] The full order → payment → notification flow completes over Kafka with one command to run.
- [ ] Delivery semantics are stated explicitly (at-least-once assumed) and the code is built for it.
- [ ] A duplicate message is injected and does NOT cause a double effect (idempotency works).
- [ ] Idempotency keys (or equivalent) are persisted and enforced.
- [ ] A poison message is routed to a dead-letter queue without blocking the consumer.
- [ ] Consumer lag is observable and a backlog scenario is demonstrated/recovered.
- [ ] Event contracts are versioned; a backward-compatible schema change is demonstrated.
- [ ] Partitioning key choice is justified (ordering guarantees explained).
- [ ] README explains topology, contracts, and how to reproduce each failure.
