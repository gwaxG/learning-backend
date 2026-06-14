# Module 14 — Production RAG Platform

## What am I building?
A retrieval-augmented generation platform: FastAPI + Postgres + a vector database +
an evaluation framework + monitoring, built and operated like a production service.

## Why does this project matter?
AI infrastructure is backend engineering with new failure modes — latency, cost,
non-determinism, and quality regressions — that demand evaluation and observability as
first-class concerns.

## Which production problem does it simulate?
Serving an LLM-backed feature reliably and measurably: retrieving relevant context,
controlling cost/latency, and catching quality regressions before users do.

## Which concepts are exercised?
LLM serving & inference, RAG, vector databases & retrieval quality, agent architectures,
MCP, AI observability, evaluation systems.

## What should the final deliverable look like?
- A working RAG API: ingest documents, retrieve, generate grounded answers.
- An evaluation harness scoring retrieval and answer quality on a fixed dataset.
- Monitoring for latency, cost/token usage, and quality metrics.

## What should be committed?
```
projects/module-14-ai-infrastructure/
  api/                 FastAPI RAG service
  ingest/              chunking + embedding + vector store
  eval/                eval dataset + scoring harness
  monitoring/          latency/cost/quality dashboards
  docs/architecture.md retrieval design, eval methodology, cost model
  README.md
```
> Use the latest Claude models for generation (see the `claude-api` reference before coding the LLM calls).
