# CLAUDE.md — Assessment Instructions for Module 5

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Run the full flow; confirm an order results in exactly one payment and one notification.
2. Inject a duplicate and confirm no double effect — inspect where idempotency is enforced.
3. Inject a poison message; confirm it lands in the DLQ and the consumer keeps moving.
4. Check partition-key choice against the ordering guarantees the design claims.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | End-to-end flow correct | One order → one payment → one notification |
| Architecture | Services decoupled via events only | No synchronous backchannels hiding coupling |
| Reliability | Duplicates, poison, lag handled | Idempotency + DLQ + lag recovery demonstrated |
| Observability | Lag and DLQ are visible | Consumer lag and DLQ depth observable |
| Security | Event validation | Schemas enforced; malformed events rejected |
| Documentation | Contracts + policy documented | Schema-evolution and delivery semantics clear |

## Challenge questions
- Is "exactly-once" real? What does Kafka actually give you, and where does the illusion break?
- How do you make a payment consumer idempotent across retries and rebalances?
- What does the partition key control, and what happens to ordering when you add partitions?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
