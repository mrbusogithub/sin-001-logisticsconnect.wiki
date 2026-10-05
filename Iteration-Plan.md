# Iteration & Execution Plan

This page defines how LogisticsConnect will be implemented.

The project uses an incremental delivery approach. Each iteration must produce a working, tested increment before the next architectural capability is introduced.

---

# Development Workflow

Each feature follows this general workflow:

```text
Requirement
    │
    ▼
Define Contract
    │
    ▼
Write Tests
    │
    ▼
Implement
    │
    ▼
Refactor
    │
    ▼
Run Unit Tests
    │
    ▼
Run Integration Tests
    │
    ▼
Document
    │
    ▼
Commit
```

The project follows TDD where practical, particularly for business rules and data transformation logic.

---

# Iteration 1 — Data Ingestion & Sanitisation

## Goal

Convert the legacy CSV dataset into clean and deterministic hub data and expose it through REST.

---

## Issue I1-01 — Establish Ingestion Test Infrastructure

### User Story

> As a developer, I want the ingestion service to have a reliable automated test setup so that data-cleaning behaviour can be developed safely and regressions can be detected automatically.

### Development Tasks

* Configure JUnit 5.
* Verify Maven test execution.
* Establish test package structure.
* Add a baseline test.
* Confirm tests run from the command line.

### DAT

* JUnit 5 is configured.
* Maven Surefire executes tests.
* Test sources follow standard Maven structure.
* `mvn test` executes successfully.
* At least one baseline test passes.

### UAT

A developer can clone the repository and execute:

```bash
mvn test
```

without requiring IDE-specific configuration.

---

# Issue I1-02 — Parse Legacy CSV Records

### User Story

> As a logistics system, I want legacy CSV records parsed into application objects so that downstream services do not depend directly on raw CSV data.

### DAT

* CSV rows are parsed into the expected domain representation.
* Valid records are accepted.
* Malformed records are handled according to documented behaviour.
* Parsing tests cover normal and invalid input.

### UAT

Given a valid legacy CSV record, the ingestion service produces the expected hub representation.

---

# Issue I1-03 — Normalise Whitespace and Casing

### User Story

> As a logistics system, I want inconsistent whitespace and textual formatting normalised so that equivalent values are represented consistently.

### DAT

* Leading/trailing whitespace is handled.
* Applicable textual fields follow documented casing rules.
* Empty values are handled consistently.
* Tests cover normal, empty and irregular input.

### UAT

Equivalent representations of the same textual value produce the same canonical representation.

---

# Issue I1-04 — Normalise Boolean and Missing Values

### User Story

> As a logistics system, I want boolean and missing values handled consistently so that downstream services receive predictable data.

### DAT

* Accepted boolean representations are documented.
* Invalid boolean values are handled according to the chosen rule.
* Missing values have explicit behaviour.
* Automated tests cover valid, invalid and missing values.

### UAT

Given equivalent valid representations, the resulting domain object contains the same logical value.

---

# Issue I1-05 — Implement Deterministic Deduplication

### User Story

> As a logistics system, I want duplicate hub records detected and resolved deterministically so that downstream services receive one consistent representation of each real-world hub.

### DAT

* The canonical identity of a hub is documented.
* Duplicate records can be detected.
* Conflicting records are handled using a documented rule.
* The result is deterministic.
* Tests cover identical duplicates.
* Tests cover conflicting duplicates.
* Tests verify that processing order does not unexpectedly change the result.

### UAT

When equivalent duplicate records are supplied, the system produces one canonical hub representation according to the documented rule.

---

# Issue I1-06 — Expose Cleaned Hubs Through REST

### User Story

> As a downstream service, I want to retrieve cleaned hub data through a REST endpoint so that I do not need to read the legacy CSV directly.

### DAT

* `GET /hubs` exists.
* The endpoint returns the cleaned hub data.
* Response structure is documented.
* HTTP behaviour is tested.
* Invalid/internal failure behaviour is considered.

### UAT

A client can call:

```http
GET /hubs
```

and receive the expected cleaned hub representation.

---

# Issue I1-07 — Iteration 1 Integration Verification

### User Story

> As a developer, I want to verify the complete ingestion flow so that parsing, transformation and REST exposure work together.

### DAT

* Test data is loaded.
* CSV parsing works.
* Transformation works.
* Deduplication works.
* REST endpoint returns the expected result.
* Automated integration test passes.

### UAT

From a clean checkout, the ingestion service can be started and `/hubs` returns valid cleaned data.

---

# Iteration 2 — REST Service Integration

## Goal

Introduce the Hub, Delay Stage and Transit services and establish documented synchronous REST communication.

---

# Issue I2-01 — Define REST Contracts

### User Story

> As a service developer, I want explicit REST contracts so that independently developed services can communicate without depending on internal implementation details.

### DAT

* Endpoints are documented.
* Request structures are documented.
* Response structures are documented.
* HTTP status behaviour is documented.
* Validation rules are documented.

### UAT

A developer can understand how to call each service without reading its implementation.

---

# Issue I2-02 — Implement Hub Service

### User Story

> As a logistics client, I want a Hub Service so that hub-related functionality is separated from legacy data ingestion.

### DAT

* Hub Service starts independently.
* It consumes the agreed ingestion interface.
* Required endpoint(s) are implemented.
* Unit tests exist.
* Integration behaviour is tested.

### UAT

A client can retrieve the expected hub information through the Hub Service.

---

# Issue I2-03 — Implement Delay Stage Service

### User Story

> As a logistics client, I want to submit a valid delay stage for a hub so that the system can track operational delays.

### DAT

* Delay Stage endpoint exists.
* Valid stages are accepted.
* Invalid stages are rejected.
* HTTP responses are documented.
* Boundary values are tested.

### UAT

A valid request such as:

```http
POST /delay-stage/H-501
Content-Type: application/json

{
  "stage": 3
}
```

is accepted.

An invalid stage is rejected with the documented error response.

---

# Issue I2-04 — Implement Transit Service REST Integration

### User Story

> As a transit service, I want to retrieve the required logistics information through REST so that I can calculate or expose the expected transit state/ETA.

### DAT

* Transit Service starts independently.
* Required REST integration is implemented.
* Responses are validated.
* Failure responses are handled.
* Automated tests exist.

### UAT

Transit Service can obtain the required information from upstream services and return the expected state/ETA.

---

# Issue I2-05 — Iteration 2 Integration Testing

### User Story

> As a developer, I want the REST service mesh tested as a complete flow so that integration failures are detected before introducing asynchronous messaging.

### DAT

* Services can run independently.
* REST requests flow between services.
* Integration tests cover successful communication.
* Failure scenarios are tested.
* Maven tests pass.

### UAT

The complete REST-based flow can be demonstrated from a clean environment.

---

# Iteration 3 — ActiveMQ Event-Driven Integration

## Goal

Introduce asynchronous messaging and remove unnecessary synchronous runtime dependencies.

---

# Issue I3-01 — Define Package Status Message Contract

### User Story

> As a service developer, I want a stable message contract so that producers and consumers can evolve independently.

### Message

```json
{
  "hubId": "H-501",
  "stage": 5,
  "timestamp": "2026-07-18T10:15:00Z"
}
```

### DAT

* Required fields are documented.
* Field types are documented.
* Validation rules are documented.
* Serialisation/deserialisation is tested.

### UAT

A consumer can process a valid event without knowing the producer's implementation.

---

# Issue I3-02 — Provision ActiveMQ

### User Story

> As a service developer, I want a reproducible message broker environment so that event-driven integration can be tested consistently.

### DAT

* ActiveMQ starts reproducibly.
* Required ports are documented.
* Required topic is documented.
* Services can connect using configuration.

### UAT

A developer can start the broker and verify the required topic is available.

---

# Issue I3-03 — Publish Delay Stage Events

### User Story

> As a logistics system, I want Delay Stage Service to publish state-change events so that downstream services can react without synchronous polling.

### DAT

* JMS producer is implemented.
* Valid state changes produce events.
* Invalid stages do not produce invalid events.
* JSON structure matches the contract.
* Producer tests exist.

### UAT

Changing a valid delay stage results in a corresponding message appearing on the configured ActiveMQ topic.

---

# Issue I3-04 — Consume Delay Events in Transit

### User Story

> As a transit service, I want to consume delay events asynchronously so that my state can be updated without directly calling Delay Stage Service.

### DAT

* JMS consumer is implemented.
* Valid events are consumed.
* Transit state is updated.
* Invalid messages are handled safely.
* Consumer tests exist.

### UAT

Publishing a valid delay-stage event causes Transit Service to update its state without a direct REST request to Delay Stage Service.

---

# Issue I3-05 — Remove Unnecessary Synchronous Dependency

### User Story

> As a system architect, I want Transit Service to use the event stream for delay-state updates so that the runtime architecture is decoupled.

### DAT

* Transit no longer depends on synchronous polling for current delay events.
* Event-driven state updates are the source of the relevant runtime update.
* Existing REST dependencies that are no longer required are removed.
* Tests are updated.

### UAT

Transit continues to receive delay-state updates when the Delay Stage Service is not directly available, provided the messaging infrastructure and previously published events are available.

---

# Issue I3-06 — Test Messaging Failure Scenarios

### User Story

> As a logistics system, I want invalid and duplicate messages handled safely so that one bad event does not destabilise downstream consumers.

### DAT

Tests cover:

* malformed JSON;
* missing fields;
* invalid stage;
* invalid timestamp;
* duplicate event;
* broker unavailable where practical.

The chosen duplicate/idempotency strategy is documented.

### UAT

A malformed message does not crash the consumer or corrupt valid application state.

---

# Issue I3-07 — Iteration 3 End-to-End Verification

### User Story

> As a developer, I want the complete event-driven flow verified so that the system can be demonstrated as an asynchronous architecture.

### DAT

* Delay Stage publishes.
* ActiveMQ receives.
* Transit consumes.
* Transit updates state.
* Integration test verifies the flow.
* Failure behaviour has been exercised.

### UAT

A delay-stage change can be demonstrated flowing through:

```text
Delay Stage
     ↓
ActiveMQ
     ↓
Transit
     ↓
Updated State / ETA
```

without synchronous polling between Delay Stage and Transit.

---

# Iteration 4 — AlertBot

## Goal

Add an additional event consumer capable of generating operational alerts.

---

# Issue I4-01 — Implement AlertBot Consumer

### User Story

> As an operations team, I want AlertBot to consume logistics events so that important operational changes can trigger notifications.

### DAT

* AlertBot connects to ActiveMQ.
* AlertBot consumes the documented event.
* Invalid events are handled safely.
* Automated tests exist.

### UAT

A valid event received by AlertBot is processed successfully.

---

# Issue I4-02 — Define Alert Threshold

### User Story

> As an operations team, I want a clearly defined alert threshold so that notifications are generated consistently.

### DAT

* Threshold is documented.
* Below-threshold behaviour is documented.
* Boundary behaviour is documented.
* Above-threshold behaviour is documented.
* Tests cover all three cases.

### UAT

The same event always produces the same alert decision.

---

# Issue I4-03 — Implement Simulated Notification

### User Story

> As an operations team, I want AlertBot to generate a notification when a critical delay is detected so that the alerting capability can be demonstrated.

### DAT

* Notification mechanism is implemented or simulated.
* Alert content includes relevant event information.
* Notification is produced only when the threshold is met.

### UAT

A qualifying event produces a visible simulated alert.

---

# Issue I4-04 — Test AlertBot

### DAT

Automated tests cover:

* valid event;
* invalid event;
* below threshold;
* threshold boundary;
* above threshold;
* duplicate event where relevant.

### UAT

AlertBot handles both normal and invalid events without crashing.

---

# Issue I4-05 — Final End-to-End Demonstration

### User Story

> As a project stakeholder, I want the complete LogisticsConnect architecture demonstrated so that the delivered integration capabilities can be evaluated.

### DAT

* All required services start.
* ActiveMQ starts.
* End-to-end flow works.
* Tests pass.
* Documentation is complete.
* Known limitations are documented.

### UAT

The final demonstration can show:

```text
Legacy Data
    ↓
Ingestion
    ↓
Hub
    ↓
Delay Stage
    ↓
ActiveMQ
    ├──────────────► Transit
    │
    └──────────────► AlertBot
```

---

# Commit Strategy

Commits should represent real development increments.

A typical sequence might be:

```text
test: establish ingestion test infrastructure
feat: parse legacy hub records
feat: normalise hub fields
feat: validate missing and boolean values
feat: implement deterministic hub deduplication
feat: expose cleaned hubs through REST
test: add ingestion integration coverage
```

For messaging:

```text
test: add package status message contract tests
feat: configure ActiveMQ connection
feat: publish package status events
feat: consume package status events
feat: remove synchronous transit polling
test: cover malformed and duplicate events
```

Do not create artificial commits solely to increase commit count.

---

# Quality Gate Between Iterations

The next iteration should only begin when the previous iteration is stable enough to provide a reliable dependency.

Before moving forward:

* [ ] Automated tests pass.
* [ ] Critical business rules are tested.
* [ ] Contracts are documented.
* [ ] Known defects are recorded.
* [ ] The service can be started reproducibly.
* [ ] The Git working tree is clean.
* [ ] The iteration's Definition of Done is satisfied.

---