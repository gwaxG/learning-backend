# Module 1 — Acceptance Criteria

- [ ] The full path (LB → Nginx → FastAPI → Postgres) starts with one command.
- [ ] A packet capture of a TLS handshake is committed and annotated (ClientHello, ServerHello, cert, ALPN).
- [ ] A packet capture of an HTTP request shows the TCP handshake and request/response.
- [ ] `docs/analysis.md` names every hop and assigns a latency contribution to each.
- [ ] At least one TLS failure is reproduced and explained (e.g. cert mismatch, protocol/cipher mismatch).
- [ ] The difference between L4 and L7 load balancing is demonstrated or explained with evidence from the setup.
- [ ] HTTP/2 multiplexing vs HTTP/1.1 head-of-line blocking is observed or clearly explained.
- [ ] README explains how to reproduce captures and run the analysis.
