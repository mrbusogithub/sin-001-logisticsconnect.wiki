# Project Strategy & Milestones

This page defines the delivery roadmap for LogisticsConnect.

The project is divided into four iterations. Each iteration delivers a usable increment and has explicit scope, testing requirements, acceptance criteria and a Definition of Done.

---

# Milestone 1 — Data Ingestion & Sanitization

## Objective

Build a reliable ingestion service that converts the legacy logistics CSV dataset into clean, validated and deterministic hub data.

## Scope of Work

The ingestion service must:

1. Read the legacy CSV dataset.
2. Parse the required fields.
3. Handle whitespace consistently.
4. Apply appropriate casing/format normalization.
5. Handle boolean and missing values according to documented rules.
6. Validate required fields.
7. Detect duplicate hub records.
8. Apply a deterministic deduplication/conflict-resolution strategy.
9. Expose the cleaned data through a REST endpoint.
10. Provide automated tests for the transformation rules.
11. Provide integration verification for the `/hubs` endpoint.

The current dataset should be inspected before introducing transformation rules that are not actually required by the source data.

Date normalization is therefore **conditional**: it should only be implemented if date-like fields are present or introduced into the ingestion contract.

---

## Expected Output

```text
Legacy CSV
    │
    ▼
CSV Parser
    │
    ▼
Validation
    │
    ▼
Normalization
    │
    ▼
Deduplication
    │
    ▼
Clean Hub Model
    │
    ▼
GET /hubs
```

---

## Definition of Done

Milestone 1 is complete when:

### Data Processing

* [ ] CSV records can be parsed successfully.
* [ ] Required fields are validated.
* [ ] Whitespace is handled consistently.
* [ ] Casing rules are documented and implemented.
* [ ] Boolean values are handled consistently.
* [ ] Missing values have documented behaviour.
* [ ] Duplicate records are detected.
* [ ] Deduplication is deterministic.
* [ ] Conflict resolution is documented.
* [ ] The same input produces the same output regardless of processing order, unless ordering is explicitly part of the documented rule.

### REST

* [ ] `GET /hubs` is implemented.
* [ ] The endpoint returns the cleaned dataset.
* [ ] The response structure is documented.
* [ ] Appropriate HTTP behaviour is implemented for failure cases.

### Testing

* [ ] Unit tests cover the core parsing rules.
* [ ] Unit tests cover normalization.
* [ ] Unit tests cover missing/invalid values.
* [ ] Unit tests cover duplicate records.
* [ ] Unit tests cover conflict resolution.
* [ ] Integration testing verifies the REST endpoint.
* [ ] `mvn test` passes from a clean checkout.

### Documentation

* [ ] Ingestion rules are documented.
* [ ] Deduplication behaviour is documented.
* [ ] REST contract is documented.
* [ ] Known limitations are documented.

### Git

* [ ] Changes are committed in meaningful increments.
* [ ] Commit history reflects actual development.

---

# Milestone 2 — REST Service Integration

## Objective

Introduce the Hub, Delay Stage and Transit services and establish synchronous REST communication between the services where an immediate response is required.

---

## Scope of Work

The iteration must establish:

### Hub Service

* Consume the cleaned hub data.
* Expose hub-related functionality through REST.
* Validate incoming requests.

### Delay Stage Service

* Accept delay-stage information.
* Validate the delay stage.
* Support the agreed delay-stage range.
* Return appropriate HTTP responses for valid and invalid requests.

### Transit Service

* Consume the required information from upstream services.
* Calculate or expose the appropriate transit/ETA information.
* Use documented REST contracts.

### Integration

Services must communicate through explicit HTTP contracts rather than directly accessing another service's internal classes or data structures.

---

## Expected Flow

```text
Ingestion Service
        │
        ▼
   Hub Service
        │
        ├──────────────► Delay Stage Service
        │
        └──────────────► Transit Service
```

---

## Definition of Done

Milestone 2 is complete when:

### Hub Service

* [ ] Hub Service starts successfully.
* [ ] Hub Service consumes the agreed ingestion interface.
* [ ] Hub-related endpoints are implemented.
* [ ] Valid requests return expected responses.
* [ ] Invalid requests return appropriate HTTP responses.

### Delay Stage Service

* [ ] Delay stage endpoint is implemented.
* [ ] Valid stages are accepted.
* [ ] Invalid stages are rejected.
* [ ] Request and response formats are documented.
* [ ] Unit tests cover validation boundaries.

### Transit Service

* [ ] Transit Service starts successfully.
* [ ] Required REST integration is implemented.
* [ ] ETA/state behaviour is tested.
* [ ] Invalid upstream responses are handled appropriately.

### Integration Testing

* [ ] Services can be started independently.
* [ ] REST communication works between services.
* [ ] Service-unavailable scenarios are tested where relevant.
* [ ] Invalid HTTP responses are handled.
* [ ] Integration tests verify the complete REST flow.

### Documentation

* [ ] REST endpoints are documented.
* [ ] Request/response examples are documented.
* [ ] Error behaviour is documented.
* [ ] Service dependencies are documented.

### Git

* [ ] Each meaningful feature/change has an appropriate commit.
* [ ] Tests are committed with the functionality they protect.

---

# Milestone 3 — Event-Driven Integration with ActiveMQ

## Objective

Introduce Apache ActiveMQ and replace unnecessary synchronous runtime dependencies with asynchronous event-driven communication.

---

## Scope of Work

The iteration must:

1. Provision ActiveMQ.
2. Define the package-status event contract.
3. Implement a JMS producer in Delay Stage Service.
4. Publish an event when the relevant delay state changes.
5. Implement a JMS consumer in Transit Service.
6. Update Transit state asynchronously.
7. Remove unnecessary synchronous polling/runtime dependency between Delay Stage and Transit.
8. Handle malformed and invalid messages safely.
9. Consider duplicate event processing.
10. Test broker and messaging failure scenarios.

---

## Event Contract

The initial event structure is:

```json
{
  "hubId": "H-501",
  "stage": 5,
  "timestamp": "2026-07-18T10:15:00Z"
}
```

The exact contract is documented on the [Service Contracts](Service-Contracts) page.

---

## Expected Flow

```text
                  REST
                    │
                    ▼
          Delay Stage Service
                    │
                    │ JMS Event
                    ▼
              ┌───────────┐
              │ ActiveMQ  │
              │   Topic   │
              └─────┬─────┘
                    │
                    │ JMS Event
                    ▼
             Transit Service
                    │
                    ▼
                ETA/State
```

---

## Definition of Done

Milestone 3 is complete when:

### ActiveMQ

* [ ] ActiveMQ can be started reproducibly.
* [ ] Broker configuration is documented.
* [ ] The required topic is available.
* [ ] Services can connect using configuration rather than hard-coded environment assumptions.

### Producer

* [ ] Delay Stage Service publishes valid JMS events.
* [ ] Events are published only for valid state changes.
* [ ] Event payloads conform to the documented contract.
* [ ] Serialization is tested.

### Consumer

* [ ] Transit Service subscribes to the topic.
* [ ] Valid events are consumed.
* [ ] Transit state is updated asynchronously.
* [ ] Processing is not dependent on a synchronous request to Delay Stage Service.

### Failure Handling

* [ ] Broker-unavailable behaviour is considered and tested where practical.
* [ ] Malformed JSON is handled safely.
* [ ] Missing required fields are handled.
* [ ] Invalid stages are handled.
* [ ] Invalid timestamps are handled.
* [ ] Duplicate events are considered.
* [ ] The deduplication/idempotency approach is documented.

### Testing

* [ ] Producer unit tests exist.
* [ ] Consumer unit tests exist.
* [ ] Message contract tests exist.
* [ ] Integration tests verify producer → broker → consumer flow.
* [ ] Failure-path tests exist for malformed messages.
* [ ] End-to-end event flow is verified.

### Documentation

* [ ] JMS topic is documented.
* [ ] Message structure is documented.
* [ ] Producer responsibility is documented.
* [ ] Consumer responsibility is documented.
* [ ] Failure-handling decisions are documented.

---

# Milestone 4 — AlertBot & Final Integration

## Objective

Extend the event-driven architecture with AlertBot as an additional consumer of the package-status events.

This milestone is considered a **stretch/target capability** after the core requirements of Milestones 1–3 are stable.

---

## Scope of Work

AlertBot must:

1. Subscribe to the relevant ActiveMQ event.
2. Deserialize incoming events.
3. Evaluate the configured alert threshold.
4. Generate an alert when the threshold is exceeded.
5. Simulate the external notification mechanism if a real social/public API is not required.
6. Handle invalid messages safely.
7. Avoid producing alerts for events that do not meet the threshold.

---

## Expected Flow

```text
                     ┌──────────────► Transit Service
                     │
Delay Stage ───────► ActiveMQ
                     │
                     └──────────────► AlertBot
                                           │
                                           ▼
                                    Alert / Notification
```

---

## Definition of Done

Milestone 4 is complete when:

### AlertBot

* [ ] AlertBot starts successfully.
* [ ] AlertBot connects to ActiveMQ.
* [ ] AlertBot consumes the documented event.
* [ ] Alert threshold is explicitly defined.
* [ ] Events below the threshold do not generate alerts.
* [ ] Events at the threshold behave according to the documented rule.
* [ ] Events above the threshold generate an alert.
* [ ] Invalid events are handled safely.
* [ ] Notification behaviour can be demonstrated.

### Testing

* [ ] Unit tests cover threshold behaviour.
* [ ] Unit tests cover boundary values.
* [ ] Unit tests cover invalid messages.
* [ ] Integration testing verifies AlertBot receives events.
* [ ] End-to-end testing verifies the complete event flow.

### Final System Verification

* [ ] All required services can be started.
* [ ] The complete system can be demonstrated.
* [ ] Automated tests pass.
* [ ] REST contracts are documented.
* [ ] JMS contracts are documented.
* [ ] Known limitations are documented.

---

# Overall Project Definition of Done

The LogisticsConnect project is considered complete when:

* [ ] Milestones 1–3 are complete.
* [ ] Milestone 4 is completed if included in the final delivery scope.
* [ ] Automated tests cover critical business and integration behaviour.
* [ ] REST contracts are documented.
* [ ] JMS contracts are documented.
* [ ] Failure scenarios are considered.
* [ ] Services can be run from a clean checkout.
* [ ] Maven builds/tests execute successfully.
* [ ] Configuration is documented.
* [ ] Git history demonstrates genuine incremental development.
* [ ] The final architecture can be explained without relying on undocumented implementation details.