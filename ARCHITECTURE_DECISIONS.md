# Architecture Decisions Register

This document records important project decisions, their rationale and alternatives considered.

## ADR-001: Telecom Analytics Domain

**Status:** Accepted

**Decision:** Build a Telecom Customer Analytics Lakehouse.

**Reason:** Demonstrates realistic data engineering use cases involving customers, subscriptions, usage, billing and network events.

## ADR-002: Medallion Architecture

**Status:** Accepted

**Decision:** Use Bronze, Silver and Gold layers.

**Reason:** Separates raw ingestion, data cleansing and business-ready analytical datasets.

## ADR-003: Synthetic Data

**Status:** Accepted

**Decision:** Generate synthetic datasets rather than use employer or customer data.

**Reason:** Protects confidentiality and allows repeatable development and testing.

## ADR-004: Databricks Free Edition

**Status:** Accepted

**Decision:** Start development in Databricks Free Edition.

**Reason:** Learn the platform without committing to paid infrastructure.

**Trade-off:** Some capabilities, integrations and compute options may be restricted. Verify feature availability before relying on a capability.

## ADR-005: Primary Technology Stack

**Status:** Accepted

**Decision:** Use Databricks, PySpark, Spark SQL, Delta Lake, Kafka, Structured Streaming, GitHub and PyTest.

**Reason:** Covers modern batch and streaming data engineering workflows.

**Trade-off:** Features will be included only when technically appropriate and supported by the environment.

## ADR-006: Project Continuity

**Status:** Accepted

**Decision:** Maintain a project charter, progress log and architecture decision register in GitHub.

**Reason:** Provides a durable source of truth across learning sessions and conversations.

## Change Management

Any proposed change to an accepted decision must include:
1. Current decision.
2. Proposed change.
3. Reason for the change.
4. Alternatives and trade-offs.
5. Impact on the roadmap.
6. User approval before implementation.
