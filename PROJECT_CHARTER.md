# Project Charter — Telecom Customer Analytics Lakehouse

## 1. Project Objective

Build an end-to-end telecom analytics lakehouse using Databricks and modern data engineering practices.

The project will demonstrate batch ingestion, incremental processing, streaming, data quality, lakehouse architecture, orchestration, optimization, testing and production-oriented engineering practices.

## 2. Business Domain

Telecommunications.

The platform will support four business products:
- Customer 360
- Revenue Analytics
- Usage Analytics
- Network Analytics

## 3. Data Sources

All data will be synthetic.

| Source | Format |
|---|---|
| Customer / CRM | CSV |
| Subscription | JSON |
| Usage / CDR | Parquet |
| Billing | CSV / JSON |
| Network Events | Kafka JSON |

Illustrative design targets:
- 100,000 customers
- 150,000 subscriptions
- 5 million daily usage records
- 500,000 billing records
- 2 million network events
- 1–3 GB/day synthetic data target

These are design targets, not measured results.

## 4. Architecture

Medallion architecture:

- Bronze: raw ingested data
- Silver: cleansed, standardized and validated data
- Gold: business-ready analytical datasets

## 5. Technology Stack

- Databricks Free Edition
- PySpark
- Spark SQL
- Delta Lake
- Auto Loader, where supported
- Structured Streaming
- Kafka
- Unity Catalog, subject to edition capabilities
- Databricks Workflows / Lakeflow, subject to edition capabilities
- GitHub
- PyTest

AWS S3 may be considered where supported and appropriate. No paid cloud resources will be provisioned without prior cost explanation and explicit approval.

## 6. Engineering Standards

- Modular and reusable code
- Idempotent data processing
- Schema enforcement and controlled schema evolution
- Data quality validation
- Error handling and logging
- Incremental processing
- Performance-aware Spark transformations
- Testing and documentation
- Secure handling of credentials and configuration

## 7. Mentorship Methodology

Every lesson must cover:
1. What we are building.
2. Why it is required.
3. Why Databricks is appropriate compared with traditional tools.
4. Core concepts and terminology.
5. A realistic telecom example.
6. Step-by-step implementation.
7. Line-by-line code explanation.
8. Validation and expected results.
9. Production considerations.
10. Interview preparation.

Implementation must be reviewed before advancing. Never assume code ran successfully without evidence.

## 8. Scope Protection

The project domain, architecture, primary stack, roadmap and mentorship methodology must not be changed silently.

Any significant change must be explained, justified and approved before implementation.

## 9. Cost and Environment Policy

Databricks Free Edition is the initial environment.

Explain limitations and costs before proposing paid services. Do not provision paid resources without explicit user approval.

## 10. Documentation Policy

Maintain these documents throughout the project:
- PROJECT_CHARTER.md
- PROGRESS_LOG.md
- ARCHITECTURE_DECISIONS.md

Update the progress log at meaningful milestones and record important architectural decisions.
