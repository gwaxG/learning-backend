# Module 4 — Acceptance Criteria

- [ ] Single-node shortener creates and resolves short codes correctly; collisions handled.
- [ ] The ID/short-code generation strategy is documented and collision-safe at scale.
- [ ] Distributed version replicates data across at least 3 nodes.
- [ ] The consistency model is stated explicitly (e.g. read-your-writes? eventual? linearizable on write?).
- [ ] A node crash is injected; the system's behavior (availability, data) is observed and documented.
- [ ] A network partition is injected; behavior on both sides is documented.
- [ ] Split-brain risk is addressed (quorum, fencing, or single-writer) and demonstrated.
- [ ] Reads remain available during the failure scenarios the design claims to tolerate.
- [ ] README explains topology, how to run, and how to reproduce each failure.
