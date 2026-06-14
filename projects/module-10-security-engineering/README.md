# Module 10 — Attack and Harden an API

## What am I building?
A security assessment: exploit a deliberately vulnerable version of the API, then fix
each vulnerability and produce a hardened, documented deployment.

## Why does this project matter?
Staff engineers own the threat model. Knowing how systems are attacked is the only way
to design ones that resist attack.

## Which production problem does it simulate?
A security review of an API platform: finding, exploiting, and remediating real classes
of vulnerability, plus securing secrets, auth, containers, and the supply chain.

## Which concepts are exercised?
OWASP Top 10, authn vs authz, OAuth2/OIDC/JWT, IAM, secrets & KMS, container security,
supply-chain security (SBOM, signing, dependency scanning).

## What should the final deliverable look like?
- A findings report: each vulnerability, its exploit, severity, and fix.
- A hardened deployment with auth, validated input, managed secrets, and scanned deps.
- Evidence the exploited paths are now closed.

## What should be committed?
```
projects/module-10-security-engineering/
  vulnerable/          starting vulnerable service (clearly labeled, isolated)
  hardened/            fixed service
  docs/findings.md     findings, exploits, fixes, severities
  docs/threat-model.md trust boundaries + threat model
  README.md
```
> Authorized educational use only. Keep the vulnerable app isolated and never deploy it publicly.
