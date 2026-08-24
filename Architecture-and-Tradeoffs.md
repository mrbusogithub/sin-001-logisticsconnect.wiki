# Architecture and Trade-offs

Building a distributed logistics system requires balancing data integrity, network latency, and system resilience. Below is a breakdown of the key architectural decisions made during development.

## 1. Data Deduplication Strategy
**The Problem:** The legacy `hubs-global.csv` file contained conflicting, duplicated records for identical physical hubs.
**The Approach:** Duplicates are resolved via a deterministic rule set prioritizing the most restrictive/safest operational state (e.g., if conflicting active states exist, the hub defaults to inactive until manually verified) to prevent misrouting. 
**The Trade-off:** In-memory deduplication increases startup latency for the `ingestion-service`. However, it guarantees downstream services are never exposed to dirty data, eliminating the need for defensive programming across the mesh.

## 2. Synchronous REST vs. Asynchronous MQ
**The Evolution:** ETA calculations initially relied on synchronous HTTP polling to the `delay-stage-service`. This was refactored to an asynchronous ActiveMQ topic (`package-status-topic`).
**The Trade-off:** Synchronous REST creates tight coupling and a single point of failure. The Message Queue introduces eventual consistency but massively improves system resilience; the `transit-service` can now calculate ETAs using cached topic states even if the delay service goes offline.

## 3. Microservice Granularity
**The Decision:** Splitting the system into five independent Maven modules.
**The Trade-off:** While increasing operational overhead for local deployments, this enforces strict domain isolation. Services communicate exclusively via defined network contracts, preventing monolithic entanglement.