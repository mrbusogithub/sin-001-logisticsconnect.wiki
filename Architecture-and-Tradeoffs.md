# Architecture and Trade-offs

Building a distributed logistics system requires balancing data integrity, network latency, and system resilience. Below is a breakdown of the key architectural decisions made during development.

## 1. Data Deduplication Strategy
**The Problem:** The legacy `hubs-global.csv` file contained conflicting, duplicated records for identical physical hubs.
**The Approach:** The system will use a deterministic deduplication strategy based on a documented canonical identity and conflict-resolution rule. The final rule will be selected after inspecting the dataset and covered by automated tests.

## 2. Synchronous REST vs. Asynchronous MQ
**The Evolution:** ETA calculations initially relied on synchronous HTTP polling to the `delay-stage-service`. This was refactored to an asynchronous ActiveMQ topic (`package-status-topic`).
**The Trade-off:** Synchronous REST creates tight coupling and a single point of failure. The message-based design introduces eventual consistency and removes the synchronous runtime dependency between Transit Service and Delay Stage Service. This can improve availability of the consuming service when the producer is temporarily unavailable, but introduces additional failure modes such as delayed, duplicated or malformed messages; the `transit-service` can now calculate ETAs using cached topic states even if the delay service goes offline.

**REST is appropriate when:**
- immediate request/response is required;
- caller needs a current response;
- operation is query-oriented.

**Messaging is appropriate when:**
- producers and consumers should be decoupled;
- immediate response isn't required;
- multiple consumers may react to the same event;
- temporary consumer availability should not necessarily block the producer.

## 3. Microservice Granularity
**The Decision:** Splitting the system into five independent Maven modules.
**The Trade-off:** While increasing operational overhead for local deployments, this enforces strict domain isolation. Services communicate exclusively via defined network contracts, preventing monolithic entanglement.