<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LogisticsConnect System Documentation</h1><p>Welcome to the <strong>LogisticsConnect</strong> wiki.</p><p>This documentation describes the design, implementation, testing strategy, and delivery plan for transforming a legacy logistics data export into a <strong>decoupled, service-oriented and event-driven system</strong>.</p><p>The project is developed incrementally across four iterations:</p><ol><li><p><strong>Iteration 1 — Data Ingestion &amp; Sanitisation</strong></p></li><li><p><strong>Iteration 2 — REST Service Integration</strong></p></li><li><p><strong>Iteration 3 — Event-Driven Integration with ActiveMQ</strong></p></li><li><p><strong>Iteration 4 — AlertBot &amp; Final Integration</strong></p></li></ol><p>The project prioritises <strong>clean data, explicit service contracts, automated testing, reliable integration, and maintainable service boundaries</strong>.</p><hr><h2>Navigation Directory</h2><h3>Strategy &amp; Planning</h3><ul><li><p><a href="https://chatgpt.com/c/Milestones-and-DoD">Project Strategy &amp; Milestones</a> — Delivery roadmap, iteration scope, acceptance criteria, and Definitions of Done (DoD).</p></li><li><p><a href="https://chatgpt.com/c/Iteration-Plan">Iteration &amp; Execution Plan</a> — TDD workflow, development phases, testing strategy, dependencies, and implementation tasks.</p></li></ul><h3>Architecture &amp; Technical Specs</h3><ul><li><p><a href="https://chatgpt.com/c/Architecture-and-Tradeoffs">System Architecture &amp; Trade-offs</a> — Service boundaries, synchronous REST vs asynchronous messaging, data ownership, and architectural decisions.</p></li><li><p><a href="https://chatgpt.com/c/Service-Contracts">Service Contracts</a> — REST endpoints, request/response formats, message contracts, validation rules, and integration expectations.</p></li><li><p><a href="https://chatgpt.com/c/Testing-Strategy">Testing Strategy</a> — Unit, integration, contract, failure-path, and end-to-end testing.</p></li><li><p><a href="https://chatgpt.com/c/Definition-of-Ready-and-Done">Definition of Ready &amp; Definition of Done</a> — Conditions required before starting and completing work.</p></li></ul><hr><h1>Quick System Overview</h1><h3>Technology Stack</h3>
Area | Technology
-- | --
Language | Java 21
REST API | Javalin
Messaging | Apache ActiveMQ / JMS
Containerisation | Docker
Testing | JUnit 5
Build | Maven
Source Control | Git / GitHub
Architecture | Independent services with REST and asynchronous messaging

</body></html><!--EndFragment-->
</body>
</html># LogisticsConnect System Documentation

Welcome to the **LogisticsConnect** wiki.

This documentation describes the design, implementation, testing strategy, and delivery plan for transforming a legacy logistics data export into a **decoupled, service-oriented and event-driven system**.

The project is developed incrementally across four iterations:

1. **Iteration 1 — Data Ingestion & Sanitisation**
2. **Iteration 2 — REST Service Integration**
3. **Iteration 3 — Event-Driven Integration with ActiveMQ**
4. **Iteration 4 — AlertBot & Final Integration**

The project prioritises **clean data, explicit service contracts, automated testing, reliable integration, and maintainable service boundaries**.

---

## Navigation Directory

### Strategy & Planning

* [[Project Strategy & Milestones](https://chatgpt.com/c/Milestones-and-DoD)](Milestones-and-DoD) — Delivery roadmap, iteration scope, acceptance criteria, and Definitions of Done (DoD).
* [[Iteration & Execution Plan](https://chatgpt.com/c/Iteration-Plan)](Iteration-Plan) — TDD workflow, development phases, testing strategy, dependencies, and implementation tasks.

### Architecture & Technical Specs

* [[System Architecture & Trade-offs](https://chatgpt.com/c/Architecture-and-Tradeoffs)](Architecture-and-Tradeoffs) — Service boundaries, synchronous REST vs asynchronous messaging, data ownership, and architectural decisions.
* [[Service Contracts](https://chatgpt.com/c/Service-Contracts)](Service-Contracts) — REST endpoints, request/response formats, message contracts, validation rules, and integration expectations.
* [[Testing Strategy](https://chatgpt.com/c/Testing-Strategy)](Testing-Strategy) — Unit, integration, contract, failure-path, and end-to-end testing.
* [[Definition of Ready & Definition of Done](https://chatgpt.com/c/Definition-of-Ready-and-Done)](Definition-of-Ready-and-Done) — Conditions required before starting and completing work.

---

# Quick System Overview

### Technology Stack

| Area             | Technology                                                |
| ---------------- | --------------------------------------------------------- |
| Language         | Java 21                                                   |
| REST API         | Javalin                                                   |
| Messaging        | Apache ActiveMQ / JMS                                     |
| Containerisation | Docker                                                    |
| Testing          | JUnit 5                                                   |
| Build            | Maven                                                     |
| Source Control   | Git / GitHub                                              |
| Architecture     | Independent services with REST and asynchronous messaging |

---

## System Objective

LogisticsConnect transforms legacy logistics data into a set of independently deployable services.

The system progressively evolves from a simple data-ingestion pipeline into an event-driven architecture.

```text
                        ┌──────────────────────┐
                        │    Legacy CSV Data   │
                        └──────────┬───────────┘
                                   │
                                   ▼
                        ┌──────────────────────┐
                        │ Ingestion Service    │
                        │      :7050           │
                        └──────────┬───────────┘
                                   │
                                   ▼
                        ┌──────────────────────┐
                        │ Hub Service          │
                        │      :7051           │
                        └──────────────────────┘


                        ┌──────────────────────┐
                        │ Delay Stage Service  │
                        │      :7052           │
                        └──────────┬───────────┘
                                   │
                                   │ JMS Event
                                   ▼
                        ┌──────────────────────┐
                        │     ActiveMQ         │
                        │ package-status-topic │
                        └──────────┬───────────┘
                                   │
                                   ▼
                        ┌──────────────────────┐
                        │ Transit Service     │
                        │      :7053           │
                        └──────────┬───────────┘
                                   │
                                   ▼
                              ETA Output

                                   │
                                   │ Event
                                   ▼
                        ┌──────────────────────┐
                        │ AlertBot             │
                        │      :7054           │
                        └──────────────────────┘
```

---

# Service Overview

| Service             | Responsibility                                                      | Interface           |
| ------------------- | ------------------------------------------------------------------- | ------------------- |
| Ingestion Service   | Reads, cleans, normalises and exposes legacy hub data               | REST                |
| Hub Service         | Provides hub-related application functionality                      | REST                |
| Delay Stage Service | Accepts and manages delay-stage information                         | REST + JMS Producer |
| Transit Service     | Consumes delay events and maintains transit state / ETA information | REST + JMS Consumer |
| AlertBot            | Consumes events and produces operational alerts                     | JMS Consumer        |

---

# Architecture Evolution

## Iteration 1 — Data Ingestion

The first iteration establishes a reliable data foundation.

```text
Legacy CSV
    │
    ▼
Ingestion Service
    │
    ├── Parse
    ├── Validate
    ├── Normalise
    ├── Deduplicate
    └── Expose through REST
```

The objective is to ensure that downstream services receive a clean and deterministic representation of the legacy data.

---

## Iteration 2 — REST Service Integration

The second iteration introduces synchronous communication between services.

```text
Ingestion
    │
    ▼
Hub Service
    │
    ├──────────────► Delay Stage Service
    │
    └──────────────► Transit Service
```

REST is used where a service requires an immediate response from another service.

---

## Iteration 3 — Event-Driven Integration

The third iteration introduces Apache ActiveMQ and asynchronous communication.

```text
Delay Stage Service
        │
        │ publishes event
        ▼
   ┌───────────┐
   │ ActiveMQ  │
   │   Topic   │
   └─────┬─────┘
         │
         ▼
Transit Service
```

The objective is to remove unnecessary synchronous runtime dependencies and allow downstream consumers to react to state changes asynchronously.

This introduces **eventual consistency** and also requires explicit handling of duplicate, malformed, delayed, or unavailable messages.

---

## Iteration 4 — AlertBot

The final iteration extends the event-driven architecture with an alert consumer.

```text
                 ┌──────────────► Transit Service
                 │
Delay Stage ──► ActiveMQ
                 │
                 └──────────────► AlertBot
                                      │
                                      ▼
                                Alert / Notification
```

AlertBot is treated as a stretch/target capability after the core ingestion, REST and messaging requirements are stable.

---

# Engineering Principles

The project follows these principles:

### 1. Test Before or Alongside Implementation

Business rules should be represented by automated tests before being considered complete.

### 2. Explicit Contracts

REST APIs and JMS messages must have documented structures and validation rules.

### 3. Deterministic Behaviour

Given the same input, the system should produce the same result.

This is particularly important for:

* normalisation;
* validation;
* duplicate detection;
* conflict resolution;
* event processing.

### 4. Service Isolation

Each service should have a clear responsibility and should not directly depend on another service's internal implementation.

### 5. Failure-Aware Integration

Integration code must consider:

* unavailable services;
* unavailable message brokers;
* malformed requests;
* malformed messages;
* invalid values;
* duplicate messages;
* missing fields;
* timeouts.

### 6. Configuration Over Hard-Coding

Ports, broker URLs and environment-specific configuration should be externally configurable where practical.

### 7. Incremental Delivery

Each iteration must leave the project in a working and testable state.

---

# Definition of Success

The project is considered successful when:

* the legacy dataset can be ingested reliably;
* invalid or inconsistent data is handled according to documented rules;
* duplicate records are resolved deterministically;
* REST service contracts are implemented and tested;
* services communicate using documented contracts;
* delay-stage events are published through ActiveMQ;
* Transit Service processes events asynchronously;
* failure scenarios are covered by automated tests;
* AlertBot can consume events and demonstrate alert behaviour;
* the complete system can be demonstrated from a clean checkout;
* the Git history demonstrates genuine incremental development.

---

# Current Delivery Status

| Iteration   | Capability                        | Status           |
| ----------- | --------------------------------- | ---------------- |
| Iteration 1 | Data ingestion and sanitisation   | Planned          |
| Iteration 2 | REST service integration          | Planned          |
| Iteration 3 | ActiveMQ event-driven integration | Planned          |
| Iteration 4 | AlertBot                          | Stretch / Target |

The status should be updated as work progresses.

---

# Repository Quality Expectations

The repository should demonstrate:

* meaningful Git commits;
* automated tests;
* documented decisions;
* clear service boundaries;
* reproducible builds;
* readable code;
* explicit API/message contracts;
* integration verification;
* failure-path testing.

Commits should represent **real development increments** rather than artificially splitting one change into multiple commits.

---

# Documentation Map

| Page                                                                     | Purpose                                            |
| ------------------------------------------------------------------------ | -------------------------------------------------- |
| [[Project Strategy & Milestones](https://chatgpt.com/c/Milestones-and-DoD)](Milestones-and-DoD)                      | Delivery roadmap and milestone acceptance criteria |
| [[Iteration & Execution Plan](https://chatgpt.com/c/Iteration-Plan)](Iteration-Plan)                             | Development workflow and issue breakdown           |
| [[System Architecture & Trade-offs](https://chatgpt.com/c/Architecture-and-Trade-offs)](Architecture-and-Trade-offs)          | Architecture decisions and trade-offs              |
| [[Service Contracts](https://chatgpt.com/c/Service-Contracts)](Service-Contracts)                                   | REST and JMS contracts                             |
| [[Testing Strategy](https://chatgpt.com/c/Testing-Strategy)](Testing-Strategy)                                     | Testing approach                                   |
| [[Definition of Ready & Definition of Done](https://chatgpt.com/c/Definition-of-Ready-and-Done)](Definition-of-Ready-and-Done) | Quality gates                                      |