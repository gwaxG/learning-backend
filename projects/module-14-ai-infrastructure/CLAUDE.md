# CLAUDE.md — Assessment Instructions for Module 14

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.
> Before reviewing LLM-call code, consult the `claude-api` reference for current model ids/params.

## How to assess
1. Ingest a document and confirm retrieval returns relevant chunks.
2. Ask a question whose answer is in the corpus and one whose answer is not — check grounding and refusal.
3. Run the eval harness twice; confirm scores are stable and a regression would be detected.
4. Verify latency/cost metrics are real and LLM failures are handled gracefully.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Retrieval + generation work | Grounded answers with sources; no answer when context absent |
| Architecture | Ingest/retrieve/generate/eval separated | Clean boundaries; swappable vector store/model |
| Reliability | LLM/vector failures handled | Timeouts, rate limits, empty retrieval handled |
| Observability | Latency, cost, quality visible | Metrics exposed and dashboarded |
| Security | Keys & data | Keys as secrets; no prompt-injection-trivial paths; PII considered |
| Documentation | Eval methodology + cost model | Reproducible evals; cost model documented |

## Challenge questions
- How do you detect a quality regression before users do?
- What are the cost and latency drivers, and how do you control them (caching, model choice, chunking)?
- How would prompt injection compromise this system, and how do you mitigate it?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
