# Iteration & Execution Plan

## Phase 1: Ingestion & TDD Foundation
**Focus:** Data integrity and establishing the Red-Green-Refactor cycle.
* Configure `junit-jupiter` and `maven-surefire-plugin` across all `pom.xml` files.
* Write failing JUnit assertions for data trimming, boolean normalization, and deduplication logic.
* Commit failing tests first to establish clear TDD timestamps in Git history.
* Implement string manipulation and parsing logic to pass tests.

## Phase 2: Domain API Integration
**Focus:** Synchronous network boundaries.
* Stand up Javalin endpoints for the `IngestionServiceApp`.
* Implement HTTP clients in `hub-service` and `transit-service` to consume upstream endpoints.
* Verify JSON serialization and correct HTTP status code handling across the mesh.

## Phase 3: Message Broker Migration
**Focus:** Asynchronous decoupling and resilience.
* Provision the local ActiveMQ broker via `docker-compose up -d`.
* Refactor `delay-stage-service` to act as a JMS Producer on state-change endpoints.
* Refactor `transit-service` into a JMS Consumer, actively listening to `package-status-topic`.

## Phase 4: Observability (Stretch)
**Focus:** System monitoring.
* Implement `alertbot` as a secondary consumer on the topic.
* Define evaluation thresholds and simulate outbound notification payloads.
* Finalize Wiki documentation.