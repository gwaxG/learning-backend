# CLAUDE.md — Assessment Instructions for Module 4

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Confirm single-node correctness and the ID strategy's collision behavior.
2. Verify replication actually propagates and the stated consistency model matches observed behavior.
3. Run the chaos scenarios; check the documented behavior matches reality (don't trust the writeup alone).
4. Probe whether the learner conflates availability with correctness.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Create/resolve correct; replication works | No lost or duplicated mappings |
| Architecture | Topology and roles are clear | Writer/replica/quorum roles explicit |
| Reliability | Crash & partition handled as claimed | Observed behavior matches the design's claims |
| Observability | Failure states are visible | Node/partition status observable during chaos |
| Security | Basic input validation | Malicious/oversized URLs rejected |
| Documentation | Consistency model documented | A reader can predict behavior under partition |

## Challenge questions
- Define C, A, P in one sentence each; why is "CA" a misnomer for networked systems?
- During a partition, which side accepts writes and why? What's the reconciliation strategy?
- How does Raft pick a leader, and what prevents two leaders?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
