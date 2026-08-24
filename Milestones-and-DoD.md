# Milestones & Definition of Done (DoD)

| Milestone | Deliverable Scope | Definition of Done (DoD) |
| :--- | :--- | :--- |
| **M1: Legacy Ingestion** | `ingestion-service` (7050) | - Parses `hubs-global.csv`, trims padding, normalizes casing/dates/booleans, and handles missing values.<br>- Clear deduplication strategy implemented.<br>- Cleaned records exposed via `GET /hubs`.<br>- 100% unit test coverage for utility classes. |
| **M2: REST Service Mesh** | `hub-service` (7051), `delay-stage-service` (7052), `transit-service` (7053) | - `hub-service` consumes clean records from ingestion.<br>- `delay-stage-service` exposes `POST /delay-stage/{hubId}` for metrics (0-8).<br>- `transit-service` executes synchronous REST calls to return a calculated ETA payload.<br>- All endpoints return standard HTTP status codes. |
| **M3: MQ Decoupling** | ActiveMQ (`common/`) | - Broker running on port `61616`.<br>- `delay-stage-service` publishes JSON to `package-status-topic` on state changes.<br>- `transit-service` subscribes to topic and updates ETAs asynchronously (REST polling removed).<br>- Message flow validated via ActiveMQ web console. |
| **M4: Automated Alerting** | `alertbot` (7054) | - Service successfully subscribes to `package-status-topic`.<br>- Simulated webhook/log alert triggers when delay stage exceeds defined threshold (e.g., > 5). |