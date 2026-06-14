# Module 3 — Acceptance Criteria

- [ ] Redis leaderboard returns correct top-N and rank under concurrent updates.
- [ ] Cache-aside layer demonstrates hit/miss behavior and correct invalidation.
- [ ] Analytics store answers at least one aggregate query with an examined query plan (`EXPLAIN ANALYZE`).
- [ ] At least one index is added and its effect shown via the planner before/after.
- [ ] A deadlock is reproduced and the resolution/avoidance strategy documented.
- [ ] Replication lag (or a long transaction's effect on vacuum) is reproduced and explained.
- [ ] The multi-tenant model is documented with an explicit isolation choice (shared-row / shared-schema / DB-per-tenant) and its tradeoffs.
- [ ] No cross-tenant data access is possible in the chosen model (demonstrated).
- [ ] README explains how to run, benchmark, and reproduce failures.
