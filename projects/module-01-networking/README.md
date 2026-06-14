# Module 1 — Trace a Request End to End

## What am I building?
A real request path — Browser → Load Balancer → Nginx (reverse proxy) → FastAPI →
PostgreSQL — that you instrument and capture at the packet level.

## Why does this project matter?
A large share of "backend" incidents are network incidents: TLS misconfig, MTU/packet
loss, connection-pool exhaustion behind a proxy, HoL blocking. Engineers who can read a
packet capture localize these in minutes instead of hours.

## Which production problem does it simulate?
Diagnosing latency and connectivity problems across hops you don't fully control
(LB, proxy, TLS termination).

## Which concepts are exercised?
TCP handshake & teardown, TLS 1.3 handshake, HTTP/1.1 vs HTTP/2, reverse-proxy and
load-balancer behavior, per-hop latency budgeting.

## What should the final deliverable look like?
- The full path running locally via Docker Compose.
- tcpdump/Wireshark captures of (a) a TLS handshake and (b) an HTTP request.
- A per-hop latency budget and a short TLS-debugging writeup.

## What should be committed?
```
projects/module-01-networking/
  compose/             lb + nginx + fastapi + postgres
  captures/            .pcap files + annotated notes
  docs/analysis.md     traffic-flow analysis, latency budget, TLS debug writeup
  README.md
```
