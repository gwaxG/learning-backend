# CLAUDE.md — Assessment Instructions for Module 11

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Run the pipeline end-to-end; confirm events become queryable rows.
2. Inject a malformed record and confirm the quality gate quarantines/rejects it.
3. Add a column and confirm existing readers still work (schema evolution).
4. Probe the batch-vs-streaming decisions for soundness.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Data arrives intact and queryable | Counts/values match source |
| Architecture | Stages cleanly separated | Ingest / storage / table / query boundaries clear |
| Reliability | Bad data handled | Quality gate + quarantine demonstrated |
| Observability | Pipeline health visible | Lag, failures, quarantine counts observable |
| Security | Data access controlled | No open buckets; PII handling considered |
| Documentation | Contracts + design documented | Schema-evolution and quality strategy clear |

## Challenge questions
- ETL vs ELT — what changed to make ELT viable, and what's the tradeoff?
- Why a table format (Iceberg/Delta) instead of raw Parquet in a bucket?
- Where does a data contract belong — producer, broker, or consumer — and why?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
