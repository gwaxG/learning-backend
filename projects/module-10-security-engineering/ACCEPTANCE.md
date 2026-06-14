# Module 10 — Acceptance Criteria

- [ ] At least 4 distinct vulnerability classes are identified and exploited (e.g. injection, broken authz, secrets exposure, vulnerable dependency).
- [ ] Each finding has a reproducible exploit, a severity rating, and a concrete fix.
- [ ] Authentication and authorization are implemented correctly in the hardened version (authz checked per resource, not just authn).
- [ ] No secrets are hardcoded; secrets come from a manager/KMS; rotation path documented.
- [ ] All inputs are validated/escaped; the injection path is demonstrably closed.
- [ ] Dependencies are pinned and scanned; an SBOM or scan report is committed.
- [ ] The container runs as non-root with a minimal image.
- [ ] A threat model documents trust boundaries and the main risks.
- [ ] README explains the lab setup and how to verify each fix.
