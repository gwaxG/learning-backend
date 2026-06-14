# Module 2 — Acceptance Criteria

- [ ] Threaded, async, and multiprocess servers all run and serve the same endpoint.
- [ ] A single benchmark harness produces comparable results for all three.
- [ ] Throughput and latency (p50/p95/p99) are reported across at least 3 concurrency levels.
- [ ] `strace` output is captured and interpreted for at least one server (syscall pattern explained).
- [ ] The report explains why each model wins/loses and where each saturates.
- [ ] The report connects the results to cgroups/namespaces and container CPU limits.
- [ ] README explains how to build, run, and reproduce the benchmark.
