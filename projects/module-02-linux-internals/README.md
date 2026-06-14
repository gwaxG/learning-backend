# Module 2 — Three Servers, Benchmarked

## What am I building?
Three implementations of the same simple TCP/HTTP server — threaded, async (epoll),
and multiprocess — plus a benchmark harness.

## Why does this project matter?
The concurrency model you pick determines tail latency, memory footprint, and how a
service behaves under overload. Containers are themselves built from the Linux
primitives this module exercises (cgroups, namespaces), so this is also the "why
containers work" module.

## Which production problem does it simulate?
Choosing and tuning a concurrency model under real load, and reasoning about how
container CPU/memory limits affect it.

## Which concepts are exercised?
Processes vs threads, scheduling & context switching, virtual memory & page cache,
sockets & `epoll`, cgroups & namespaces.

## What should the final deliverable look like?
- Three working servers and a reproducible benchmark.
- Throughput/latency curves for all three under increasing concurrency.
- A `strace`/`perf`/`lsof` analysis explaining the differences and the failure point of each.

## What should be committed?
```
projects/module-02-linux-internals/
  servers/             threaded/ async/ multiprocess/
  bench/               load script + raw results
  docs/report.md       curves, analysis, container-limits notes
  README.md
```
