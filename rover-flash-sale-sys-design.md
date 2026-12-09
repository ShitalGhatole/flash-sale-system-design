# Flash-Sale Inventory System

## 1. Problem Statement

Design a flash-sale inventory system capable of selling 10,000 concert tickets within 3 seconds.

The system must handle a massive number of concurrent purchase requests while guaranteeing:

- No overselling of available tickets.
- No full-table database locking for every purchase request.
- Reliable order processing without losing successful reservations.
- Consistent inventory across concurrent requests.
- Graceful handling of failures, retries and duplicate requests.

## 2. System Requirements

### Functional Requirements

- Display concert details and ticket availability.
- Allow users to enter a flash-sale waiting room.
- Allow users to request a specific number of tickets.
- Reserve tickets atomically.
- Process and persist orders.
- Notify users about purchase status.

### Non-Functional Requirements

- Handle high traffic and concurrent requests.
- Guarantee inventory correctness.
- Minimize database write contention.
- Support reliable asynchronous processing.
- Maintain availability during traffic spikes.

## 3. User Journey

*To be documented step by step.*

## 4. High-Level Architecture

*To be defined after evaluating the responsibilities of each component.*

## 5. Technology Selection

*Technologies will be selected based on architectural requirements, not familiarity.*

## 6. Inventory Reservation and Concurrency Control

*To be developed while exploring race conditions, atomic operations and Redis Lua scripting.*

## 7. Asynchronous Order Processing

*To be developed while exploring Kafka and event-driven architecture.*

## 8. Database Design and Consistency

*To be developed while exploring PostgreSQL transactions and data integrity.*

## 9. Failure Handling and Recovery

*To cover retries, idempotency, partial failures and inventory reconciliation.*

## 10. Scalability and Performance

*To cover traffic management, bottlenecks and performance considerations.*

## 11. Trade-offs and Design Decisions

*To document the reasoning behind architectural choices.*
