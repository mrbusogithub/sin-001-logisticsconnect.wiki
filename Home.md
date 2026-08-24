# LogisticsConnect System Documentation

Welcome to the **LogisticsConnect** wiki. This documentation details the architectural evolution, data sanitization strategy, and execution plan for transforming a legacy logistics export into a decoupled, event-driven microservices system.

---

## Navigation Directory

### Strategy & Planning
* [Project Strategy & Milestones](Milestones-and-DoD) — Delivery roadmap, acceptance criteria, and Definitions of Done (DoD).
* [Iteration & Execution Plan](Iteration-Plan) — TDD commit workflows, sprint phases, and phase-by-phase task breakdown.

### Architecture & Technical Specs
* [System Architecture & Trade-offs](Architecture-and-Tradeoffs) — Monolith vs. Microservices, deduplication rules, and REST vs. Message Queue evaluation.

---

## Quick System Overview

* **Language & Framework:** Java 21, Javalin REST, Apache ActiveMQ, Docker, JUnit 5.
* **Core Philosophy:** Strict Test-Driven Development (TDD) with asynchronous event-driven decoupling.

```text
[ Legacy CSV ] ──> (Ingestion:7050) ──> (Hub:7051)
                                           │
(Delay:7052) ──[ ActiveMQ Topic ]──────> (Transit:7053) ──> ETA Output
                     │
                     └─────────────────> (AlertBot:7054)