# CLAUDE.md — Assessment Instructions for Module 10

> Read `ACCEPTANCE.md` first. Do not advance until the learner says `continue`.
> Scope: authorized educational security testing only. Confirm the vulnerable app is isolated.

## How to assess
1. Reproduce a sample of the exploits against the vulnerable version.
2. Confirm each fix in the hardened version actually closes the path (don't trust the report).
3. Check authz specifically — verify object-level access control, not just login.
4. Inspect secrets handling, dependency pinning/scanning, and container user.

## Rubric (all must pass)
| Category | What Claude checks | Pass condition |
|---|---|---|
| Correctness | Exploits reproduce; fixes work | Each finding is real and the fix closes it |
| Architecture | Security boundaries clear | Authn/authz/validation layered correctly |
| Reliability | Fixes don't break functionality | Hardened app still passes functional tests |
| Observability | Security events are logged | Auth failures / suspicious input are logged |
| Security | Secrets, authz, validation, deps | No hardcoded secrets; per-object authz; inputs validated; deps scanned |
| Documentation | Findings + threat model | Severities justified; threat model coherent |

## Challenge questions
- Difference between authentication and authorization — give a real breach caused by confusing them.
- Where do JWTs go wrong in practice (alg confusion, no expiry, secret in client)?
- What is supply-chain risk and how do SBOM + signing reduce it?

## On completion
Update `docs/progress.md` and `docs/project-context.md`. Proceed only on `continue`.
