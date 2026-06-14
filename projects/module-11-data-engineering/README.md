# Module 11 — API to Analytics Pipeline

## What am I building?
A pipeline that moves data from the API into an analytics layer:
API → Kafka → object storage → Iceberg tables → analytical queries, with data
contracts and quality checks.

## Why does this project matter?
Backend systems are upstream of every analytics and ML need. Understanding how
operational data becomes trustworthy analytical data is core to platform work.

## Which production problem does it simulate?
Building a reliable ingestion-to-lakehouse path where schema drift and bad data must be
caught before they corrupt downstream analytics.

## Which concepts are exercised?
ETL vs ELT, batch vs streaming, lakehouse architecture, data contracts, data quality,
orchestration (Airflow/Dagster), table formats (Iceberg/Delta), query engines (DuckDB/Spark).

## What should the final deliverable look like?
- A working path from API events to queryable Iceberg tables.
- Enforced data contracts and at least one quality gate that rejects/quarantines bad data.
- A sample analytical query over the lakehouse.

## What should be committed?
```
projects/module-11-data-engineering/
  ingest/              API → Kafka → object storage
  tables/              Iceberg table definitions + jobs
  contracts/           data contracts + quality checks
  docs/architecture.md pipeline design, contracts, quality strategy
  README.md
```
