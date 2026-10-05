# Testing Strategy

Testing is a first-class part of every LogisticsConnect iteration.

A feature is not considered complete merely because its implementation works manually.

---

# Testing Pyramid

```text
                 ┌───────────────┐
                 │  End-to-End   │
                 └───────┬───────┘
                         │
              ┌──────────┴──────────┐
              │    Integration      │
              └──────────┬──────────┘
                         │
              ┌──────────┴──────────┐
              │       Unit          │
              └─────────────────────┘
```

Most business logic should be covered at unit-test level, while integration tests verify that independently implemented components work together.

---

# 1. Unit Tests

Unit tests verify isolated business behaviour.

Examples:

* CSV parsing;
* whitespace normalisation;
* casing;
* boolean conversion;
* missing values;
* duplicate detection;
* conflict resolution;
* stage validation;
* message serialisation;
* message deserialisation;
* alert thresholds.

---

# 2. Integration Tests

Integration tests verify communication between components.

Examples:

```text
Ingestion → REST
```

```text
Hub → Delay Stage
```

```text
Delay Stage → ActiveMQ → Transit
```

```text
Delay Stage → ActiveMQ → AlertBot
```

---

# 3. Contract Tests

Contract tests verify that producers and consumers agree on the same interface.

REST contracts should verify:

* endpoint;
* HTTP method;
* request format;
* response format;
* validation;
* status codes.

JMS contracts should verify:

* topic;
* JSON structure;
* required fields;
* valid values;
* serialisation/deserialisation.

---

# 4. Boundary Testing

Tests should specifically cover boundary values.

For delay stage:

```text
-1    invalid
0     valid
8     valid
9     invalid
```

For alert thresholds:

```text
below threshold
exactly at threshold
above threshold
```

---

# 5. Failure-Path Testing

Integration failures should be tested where practical.

Examples:

* service unavailable;
* broker unavailable;
* malformed JSON;
* missing message fields;
* invalid stage;
* invalid timestamp;
* duplicate message.

---

# 6. Test Naming

Tests should clearly describe behaviour.

Examples:

```text
shouldRejectNegativeDelayStage()

shouldRejectDelayStageAboveMaximum()

shouldNormaliseWhitespace()

shouldDetectDuplicateHubRecords()

shouldHandleMalformedMessage()

shouldPublishEventWhenDelayStageChanges()
```

---

# 7. Test Execution

The standard Maven command is:

```bash
mvn test
```

Tests should also be executable without requiring an IDE.

---

# 8. Test Data

Tests should use controlled test data.

Where possible, test fixtures should represent:

* valid data;
* missing data;
* malformed data;
* duplicate data;
* conflicting data;
* boundary values.

---

# 9. Definition of Test Completion

A feature's tests are considered complete when:

* normal behaviour is tested;
* important boundary behaviour is tested;
* invalid input is tested;
* critical failure paths are considered;
* integration behaviour is tested where required;
* tests run successfully from Maven.

The project does **not** require an arbitrary 100% coverage target.

The priority is meaningful coverage of critical business and integration behaviour.