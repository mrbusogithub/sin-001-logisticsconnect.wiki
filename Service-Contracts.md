# Service Contracts

This page defines the external contracts between LogisticsConnect services.

The purpose is to ensure that services communicate through stable interfaces rather than internal implementation details.

---

# 1. Ingestion Service

## Responsibility

Read and sanitise the legacy CSV dataset.

## Endpoint

```http
GET /hubs
```

## Purpose

Return the cleaned and canonical hub dataset.

## Response

The response contains the cleaned hub records according to the domain model implemented by the service.

The exact JSON structure must remain consistent with the implementation and tests.

---

# 2. Hub Service

## Responsibility

Provide hub-related functionality to downstream clients/services.

The Hub Service communicates through REST.

Its endpoint structures and HTTP status codes must be documented as the implementation is completed.

---

# 3. Delay Stage Service

## Endpoint

```http
POST /delay-stage/{hubId}
```

## Request

```json
{
  "stage": 3
}
```

## Validation

The configured delay-stage range must be enforced.

For the current project requirements:

```text
Valid:
0–8

Invalid:
< 0
> 8
```

Invalid values must not result in invalid domain state or invalid events.

---

# 4. Package Status Event

## Producer

Delay Stage Service

## Broker

Apache ActiveMQ

## Topic

```text
package-status-topic
```

## Consumer

Transit Service

AlertBot may also consume the same event stream.

---

## Event Structure

```json
{
  "hubId": "H-501",
  "stage": 5,
  "timestamp": "2026-07-18T10:15:00Z"
}
```

---

# 5. Event Fields

| Field       | Type               | Required | Description                           |
| ----------- | ------------------ | -------- | ------------------------------------- |
| `hubId`     | String             | Yes      | Identifies the affected hub           |
| `stage`     | Integer            | Yes      | Delay stage                           |
| `timestamp` | ISO-8601 timestamp | Yes      | Time at which the event was generated |

---

# 6. Event Validation

Consumers must validate incoming messages.

Invalid examples include:

```json
{}
```

```json
{
  "hubId": "H-501"
}
```

```json
{
  "hubId": "H-501",
  "stage": 99,
  "timestamp": "2026-07-18T10:15:00Z"
}
```

Malformed JSON must not crash the consumer.

---

# 7. Duplicate Events

Message consumers must consider the possibility of receiving the same event more than once.

The selected idempotency strategy must be documented once implemented.

The strategy must prevent duplicate processing from producing incorrect state.

---

# 8. Service Ownership

| Data/Behaviour            | Owner               |
| ------------------------- | ------------------- |
| Legacy CSV interpretation | Ingestion Service   |
| Clean hub representation  | Ingestion Service   |
| Hub functionality         | Hub Service         |
| Delay-stage state         | Delay Stage Service |
| Transit state / ETA       | Transit Service     |
| Operational alerts        | AlertBot            |

A service should not directly manipulate another service's internal state.

---

# 9. Contract Testing

Where practical, tests should verify:

* required fields;
* field types;
* valid values;
* invalid values;
* serialisation;
* deserialisation;
* expected HTTP status codes;
* expected message structure.

---