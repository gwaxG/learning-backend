# CLAUDE.md — Assessment Instructions for Module 1

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.

## How to assess
1. Verify the full path runs and serves a request over TLS.
2. Open the captures: confirm the TLS handshake messages and the TCP handshake are real and correctly annotated.
3. Check the latency budget sums plausibly and identifies the dominant hop.
4. Probe understanding of proxy/LB behavior and HTTP/2 multiplexing.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Path works; captures are genuine | TLS + HTTP requests succeed and are captured |
| Architecture | Hops are clearly separated and configured | Each hop has a single clear responsibility |
| Reliability | A failure (TLS) is reproduced & explained | Root cause is correct and specific |
| Observability | Latency is attributed per hop | Budget is evidence-based, not guessed |
| Security | TLS config is sane | Modern protocol/ciphers; no broken cert chain in the "good" path |
| Documentation | Reproducible analysis | `docs/analysis.md` lets another engineer reproduce it |

## Challenge questions
- A `curl https://api...` is slow. List the hops and where you look first.
- What does TLS 1.3 remove from the 1.2 handshake, and why does it matter for latency?
- When does HTTP/2 NOT help, and what is HoL blocking at the TCP layer (and how does QUIC fix it)?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
