# System Architecture & Trade-offs

This page documents the architectural decisions behind LogisticsConnect and the reasoning for the chosen integration patterns.

---

# 1. Architectural Goal

The goal is to transform legacy logistics data into an architecture composed of independently deployable services.

The system evolves incrementally:

```text
Legacy Data
    ↓
Data Ingestion
    ↓
REST Service Integration
    ↓
Event-Driven Integration
    ↓
Multiple Independent Consumers
```

---

# 2. Service Boundaries

The system is divided into the following services:

| Service             | Responsibility                         |
| ------------------- | -------------------------------------- |
| Ingestion Service   | Legacy CSV processing and sanitisation |
| Hub Service         | Hub-related functionality              |
| Delay Stage Service | Delay-stage state management           |
| Transit Service     | Transit state / ETA processing         |
| AlertBot            | Operational alerting                   |

Each service should have a clear responsibility.

A service should not directly access another service's internal classes or persistence implementation.

---

# 3. Independent Maven Services

The repository uses independent Maven projects rather than one large Maven application.

### Advantages

* Clear service boundaries.
* Independent build lifecycle.
* Independent dependency management.
* Closer representation of independently deployable services.
* Easier demonstration of service isolation.

### Trade-off

There is additional configuration compared with a Maven multi-module project.

For this proof project, the explicit service separation is considered more valuable than reducing Maven configuration.

---

# 4. REST vs Message Queue

## REST

REST is appropriate when:

* a caller requires an immediate response;
* the operation is request/response based;
* the caller needs to know whether an operation succeeded;
* the dependency is part of the immediate interaction.

---

## ActiveMQ / JMS

Asynchronous messaging is appropriate when:

* a service publishes a state change;
* multiple consumers may react to the same event;
* the producer should not require consumers to be available at the exact same time;
* consumers can process the event independently.

---

# 5. Why Use Both?

The architecture does not treat REST and messaging as competing technologies.

They solve different problems.

```text
REST
Request ─────────► Service
       ◄────────── Response


Messaging

Producer ───────► Broker ───────► Consumer
                         └───────► Consumer
```

REST is used for synchronous request/response operations.

Messaging is used for asynchronous state-change events.

---

# 6. Eventual Consistency

Introducing asynchronous messaging means downstream services may not observe a state change immediately.

Therefore the architecture accepts **eventual consistency** for event-driven state.

The benefit is reduced synchronous runtime coupling.

The trade-off is that the system must consider:

* delayed messages;
* duplicate messages;
* malformed messages;
* consumer failures;
* broker failures;
* ordering considerations.

---

# 7. Deduplication Strategy

Duplicate hub records must be handled deterministically.

The system should define:

1. What makes two records represent the same hub.
2. How equivalent records are detected.
3. How conflicting records are resolved.
4. What happens when required identifying fields are missing.

The specific conflict-resolution rule should be selected after inspecting the actual legacy data rather than being arbitrarily hard-coded beforehand.

The chosen rule must be:

* deterministic;
* documented;
* tested;
* explainable.

---

# 8. Message Idempotency

Messaging systems can deliver duplicate events.

Therefore consumers should consider whether processing the same event twice produces an incorrect state.

Possible strategies include:

* event identifiers;
* storing the latest processed event;
* comparing timestamps;
* state-based idempotency;
* ignoring an event if it does not represent a newer state.

The project should choose and document a strategy appropriate to the actual event contract.

---

# 9. Failure Handling

The architecture explicitly considers failures at integration boundaries.

Examples:

```text
REST Service unavailable
        ↓
Client must handle failure


ActiveMQ unavailable
        ↓
Producer/consumer must handle failure


Malformed message
        ↓
Consumer rejects/records message safely


Duplicate event
        ↓
Consumer applies idempotency strategy
```

Failure handling is part of the design rather than an afterthought.

---

# 10. Configuration

Environment-specific values should not be embedded unnecessarily in business logic.

Examples include:

* service ports;
* ActiveMQ host;
* ActiveMQ port;
* topic name;
* thresholds.

Configuration should be externalised where practical so that the same application can run in development, testing and containerised environments.

---

# 11. Docker

Docker is used to make infrastructure and service execution more reproducible.

ActiveMQ should be reproducible through the repository's Docker configuration.

Application services should remain configurable so they can run:

* locally;
* in tests;
* in Docker.

---

# 12. Cloud Readiness

Cloud infrastructure is not the primary scope of the Systems Integration proof project.

However, the architecture should avoid unnecessary cloud-hostile assumptions.

The services should therefore favour:

* external configuration;
* stateless service processes where practical;
* clear service boundaries;
* container-friendly execution;
* documented network dependencies.

This allows the project to be extended later for Cloud Computing without prematurely introducing AWS-specific infrastructure into the Systems Integration implementation.

---

# 13. Architecture Decision Summary

| Decision                    | Reason                                               |
| --------------------------- | ---------------------------------------------------- |
| Independent services        | Clear service ownership and deployability            |
| REST                        | Immediate request/response integration               |
| ActiveMQ/JMS                | Asynchronous event-driven communication              |
| Topic                       | Allows multiple consumers to react to the same event |
| Deterministic deduplication | Prevent inconsistent downstream data                 |
| Automated testing           | Protect transformation and integration behaviour     |
| Docker                      | Reproducible infrastructure                          |
| External configuration      | Environment independence                             |

---