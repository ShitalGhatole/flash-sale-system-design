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

### Step 1: User visits the concert page
- User opens the concert details page.
- Frontend fetches event information, ticket prices and general availability.
- The system displays the upcoming sale date and time.

### Step 2: User enters the waiting room
- Users join a virtual waiting room before the sale begins.
- The system manages incoming traffic and prevents the purchase API from being overwhelmed.
- Users receive a waiting status.

### Step 3: Flash sale begins
- Users already in the waiting room receive randomly assigned queue positions.
- Users arriving after the sale begins join the back of the queue (FIFO).
- The admission controller gradually allows users into the purchase flow.
- Admitted users receive a time-limited admission token.

### Step 4: User selects tickets
- The frontend verifies the admission token.
- The user selects the desired ticket quantity.

### Step 5: User initiates a purchase
- User clicks Buy.
- Frontend sends a purchase request containing the event ID, requested ticket quantity and an idempotency key.
- The admission token is included for backend verification.

### Step 6: Inventory reservation
- Backend validates the purchase request and admission token.
- Redis atomically checks available inventory and attempts to reserve the requested quantity.
- If sufficient inventory exists, the reservation succeeds.
- Otherwise, the request is rejected.

### Step 7: Order processing
- Successful reservations generate order-related events.
- Events are published to Kafka for asynchronous processing.
- Background workers consume these events and persist order information in PostgreSQL.

### Step 8: Purchase status
- Frontend retrieves the purchase status.
- The user sees whether their reservation is pending, confirmed or rejected.

### Step 9: Final confirmation
- Once payment and order processing are complete, the user receives an order confirmation.

### Step 10: Sale completion
- Once all 10,000 tickets have been reserved, further purchase requests are rejected.
- The frontend displays a sold-out status.


## 4. Waiting Room Architecture

### Queue Management
- Users join the waiting room before the sale begins.
- At sale start, existing users receive randomized queue positions.
- Late arrivals are appended to the end of the queue using FIFO ordering.

### Admission Control
- An admission controller releases users gradually.
- Admission rates are controlled based on backend processing capacity.
- Admitted users receive time-limited admission tokens.
- The backend validates these tokens before accepting purchase requests.

### Responsibilities
- Queue Manager: Maintains queue membership and ordering.
- Admission Controller: Controls the rate of admission.
- Admission Token: Verifies permission to enter the purchase flow.



## 5. High-Level Architecture
- Check the flow-chart.md file for HLD.

## 7. Technology Selection

Technologies are selected based on architectural requirements rather than familiarity.

| Technology | Responsibility | Why it is used |
|---|---|---|
| Node.js | Backend runtime | Handles API requests and coordinates the system components. |
| Fastify | Backend framework | Provides a lightweight HTTP API with low overhead. |
| Redis | Waiting queue and live inventory | Provides fast in-memory operations for queue management and inventory access. |
| Redis Lua | Atomic inventory reservation | Executes inventory validation and reservation as one indivisible operation, preventing concurrent requests from overselling tickets. |
| Apache Kafka | Event streaming | Decouples reservation processing from asynchronous order and payment workflows. |
| PostgreSQL | Persistent storage | Stores durable reservation, order and payment records with transactional guarantees. |
| Transactional Outbox | Reliable event publishing | Ensures reservation records and their corresponding events are committed together before publishing to Kafka. |
| Docker Compose | Local development | Runs the required services locally without needing paid infrastructure. |
| Vitest | Testing | Tests reservation logic, concurrent requests, idempotency and failure scenarios. |

### Technology Responsibilities

- **Node.js + Fastify:** Handles incoming API requests, validates admission tokens and coordinates reservation and order workflows.
- **Redis + Lua:** Manages the waiting queue and performs atomic inventory reservations.
- **PostgreSQL:** Acts as the durable source of truth for reservation, order and payment records.
- **Kafka:** Carries events between services so background processing does not block purchase requests.
- **Transactional Outbox:** Bridges PostgreSQL and Kafka reliably, allowing events to be retried if publishing fails.

### Deployment Approach

The initial implementation uses Docker Compose to run Node.js, Redis, Kafka and PostgreSQL locally. The architecture can later scale horizontally without requiring a multi-region deployment for this assignment.

### Note: 
- Kafka is not what prevents overselling. Redis Lua does that. Kafka handles reliable asynchronous processing after the reservation.

## 8. Inventory Reservation and Concurrency Control

### 8.1 The Race Condition

Assume only 2 tickets remain and three users send purchase requests concurrently:

| User | Requested Tickets |
|---|---:|
| User A | 2 |
| User B | 2 |
| User C | 1 |

Without atomic operations, multiple requests could read the same available inventory before any of them updates it.

For example:
- User A reads 2 available tickets.
- User B also reads 2 available tickets.
- Both requests pass the availability check.
- Both decrement the inventory, resulting in overselling.

This is a race condition.

### 8.2 Atomic Reservation Using Redis Lua

Redis Lua scripts execute atomically. Redis does not interleave other commands while the script is executing.

The reservation script performs the following operations as one atomic unit:

1. Check whether the idempotency key has already been processed.
2. Validate the requested ticket quantity.
3. Read the available inventory.
4. Check whether sufficient tickets are available.
5. Decrement the inventory.
6. Create a temporary reservation hold with an expiry.
7. Store the result against the idempotency key.

If sufficient inventory is unavailable, the request is rejected without changing the inventory.

### 8.3 Reservation Flow

1. The backend validates the user's admission token and purchase request.
2. The backend executes the Redis Lua reservation script.
3. Redis atomically checks and reserves the requested quantity.
4. If successful, Redis returns a reservation ID and hold expiry.
5. The backend persists the reservation and an outbox event in PostgreSQL.
6. The outbox publisher eventually publishes the event to Kafka.
7. If the reservation fails, the user receives an appropriate response.

### 8.4 Idempotency

Users may retry requests because of network failures or timeouts. Without protection, the same purchase could reserve tickets multiple times.

To prevent this:
- Each purchase request includes a unique idempotency key.
- Redis stores the result associated with that key.
- Repeated requests with the same key return the original result instead of reserving tickets again.
- The backend also enforces uniqueness for the idempotency key in persistent storage.

### 8.5 Temporary Reservation Holds

A successful reservation creates a temporary hold.

- The initial hold duration is 5 minutes.
- The user must complete payment before the hold expires.
- Successful payment changes the reservation to confirmed.
- Failed or expired reservations release their tickets.
- Inventory release must be atomic and idempotent to prevent returning the same tickets more than once.

### 8.6 Inventory Consistency

- Redis manages live inventory and performs fast reservation operations.
- PostgreSQL stores durable reservation and order records.
- The backend records successful reservations and their outbox events in a PostgreSQL transaction.
- A reconciliation worker detects discrepancies between Redis inventory and durable reservation records.
- Inventory corrections must account for active reservations and must not overwrite ongoing purchases.

### 8.7 Core Guarantee

The Redis Lua script ensures that concurrent reservation requests cannot reserve more tickets than the available inventory.

For an initial inventory of 10,000 tickets:

**Successful reservations must never cause available inventory to become negative or total reserved inventory to exceed 10,000.**

## 9. Asynchronous Order Processing

### 9.1 Why Asynchronous Processing?

During a flash sale, thousands of users may reserve tickets within a very short period.

Processing order creation, payment initiation and notifications synchronously would increase API response times and put unnecessary pressure on the backend.

We use Apache Kafka to decouple reservation handling from downstream processing.

### 9.2 Event Publishing Flow

1. Redis successfully reserves the requested tickets.
2. The backend creates a reservation record in PostgreSQL.
3. In the same PostgreSQL transaction, an event is written to the transactional outbox.
4. An outbox publisher reads unpublished events and publishes them to Kafka.
5. Kafka makes the events available to background workers.
6. Workers consume the events and initiate order processing.
9. The order and payment statuses are updated in PostgreSQL.

### 9.3 Transactional Outbox Pattern

Publishing directly to Kafka after writing to PostgreSQL can create a consistency problem.

For example, the database write may succeed while Kafka publishing fails.

To avoid losing events:
- Reservation and outbox records are written in the same PostgreSQL transaction.
- The publisher retries events that have not been published.
- An event is marked as published only after Kafka acknowledges it.
- Duplicate events may occur, so consumers must be idempotent.

### 9.4 Background Workers

Workers consume reservation events from Kafka and handle downstream processing.

Their responsibilities include:
- Creating and updating order records.
- Initiating payment workflows.
- Updating reservation and payment statuses.
- Handling retries for temporary failures.
- Sending order confirmation after successful payment.

### 9.5 Event Reliability and Idempotency

Kafka provides durable event storage and supports consumer offset management.

However, duplicate delivery or processing is still possible.

To handle this:
- Every event has a unique event ID.
- Consumers check whether an event has already been processed.
- Database updates use transactions and appropriate uniqueness constraints.
- Failed messages are retried.
- Messages that repeatedly fail can be moved to a Dead Letter Queue (DLQ) for investigation.

### 9.6 Processing Guarantee

The system uses at-least-once event delivery with idempotent consumers.

This means events may be delivered more than once, but duplicate processing must not create duplicate orders, payments or inventory reservations.

Important distinction: Kafka does not guarantee that an order or payment happens exactly once. We achieve safe processing through idempotency and database constraints.

## 10. Database Design and Consistency

### 10.1 Database Responsibilities

The system uses Redis and PostgreSQL for different responsibilities:

- **Redis:** Maintains live inventory, waiting queues and temporary reservation holds.
- **PostgreSQL:** Stores durable reservation, order, payment and event records.

PostgreSQL is the durable source of truth for business records, while Redis supports fast inventory operations.

### 10.2 Database Tables

| Table | Important Fields | Purpose |
|---|---|---|
| Events | event_id, name, total_tickets | Stores concert and ticket information. |
| Reservations | reservation_id, event_id, user_id, quantity, status, expires_at, idempotency_key | Tracks ticket reservations and their lifecycle. |
| Orders | order_id, reservation_id, user_id, total_amount, status | Stores customer orders. |
| Payments | payment_id, order_id, gateway_reference, amount, status | Tracks payment transactions. |
| Outbox Events | event_id, aggregate_id, event_type, payload, published_at | Stores events waiting to be published to Kafka. |
| Processed Events | event_id, processed_at | Prevents duplicate event processing. |

### 10.3 Reservation Persistence Flow

To avoid losing a successful Redis reservation if the application crashes:

1. The backend creates a durable reservation intent in PostgreSQL using the idempotency key.
2. Redis Lua attempts the atomic inventory reservation.
3. If successful, the backend updates the reservation status in PostgreSQL.
4. The reservation update and outbox event are committed in the same database transaction.
5. The outbox publisher sends the event to Kafka.
6. If the Redis reservation fails, the intent is marked as rejected.

If the application crashes after Redis succeeds but before PostgreSQL is updated, the pending reservation intent allows a recovery worker to investigate and reconcile the operation.

### 10.4 Database Transactions and Constraints

- Use PostgreSQL transactions when creating or updating related reservation, order and outbox records.
- Add a unique constraint on the idempotency key to prevent duplicate reservations.
- Add unique constraints on gateway payment references and event IDs where appropriate.
- Use foreign keys to maintain relationships between reservations, orders and payments.
- Use conditional status updates to prevent invalid state transitions.

### 10.5 Reservation and Order Lifecycle

A reservation follows this general lifecycle:

`PENDING → RESERVED → CONFIRMED`

If payment fails or the reservation expires:

`RESERVED → EXPIRED`

A rejected reservation follows:

`PENDING → REJECTED`

Order and payment statuses are tracked separately so that a reservation is not treated as a confirmed purchase before payment succeeds.

### 10.6 Consistency Strategy

- Redis Lua protects live inventory from concurrent overselling.
- PostgreSQL transactions protect durable business records.
- The transactional outbox ensures events are not lost after database commits.
- Idempotency protects against duplicate requests and event processing.
- Recovery workers reconcile incomplete operations between Redis and PostgreSQL.
- the recovery worker must distinguish a Redis reservation that succeeded from one that failed.

## 11. Failure Handling and Recovery

The system must handle partial failures without losing successful reservations, overselling tickets or creating duplicate orders.

### 11.1 Redis Reservation Succeeds, PostgreSQL Write Fails

**Scenario:** Redis successfully reserves tickets, but the application crashes or the PostgreSQL write fails before the reservation is persisted.

**Recovery:**
- A reservation intent is created in PostgreSQL before the Redis reservation attempt.
- Redis stores the reservation result against its idempotency key.
- A recovery worker identifies reservation intents that remain incomplete.
- It checks Redis for the original reservation result.
- If the reservation succeeded, it retries the PostgreSQL update and creates the outbox event.
- If it failed, the intent is marked as rejected.
- If the result cannot be verified, the system does not blindly reserve or release tickets. It flags the operation for reconciliation.

### 11.2 Redis Failure

**Scenario:** Redis becomes unavailable during the flash sale.

**Recovery:**
- The backend temporarily rejects or queues new reservation requests.
- It does not fall back to non-atomic database operations.
- Redis is restored using its persistence and recovery configuration.
- Inventory is reconciled against durable reservation records before normal reservation traffic resumes.

### 11.3 Kafka Failure

**Scenario:** Kafka is unavailable or events cannot be published.

**Recovery:**
- Reservation and outbox records remain committed in PostgreSQL.
- The outbox publisher retries publishing unpublished events.
- Events are marked as published only after Kafka acknowledges them.
- Processing resumes when Kafka becomes available.

### 11.4 PostgreSQL Failure

**Scenario:** PostgreSQL becomes unavailable during reservation or order processing.

**Recovery:**
- New reservation requests are temporarily stopped if durable reservation persistence cannot be guaranteed.
- Existing Redis holds are retained until their expiry or recovery.
- The application retries failed database operations.
- Incomplete reservation intents are processed after PostgreSQL recovers.
- The system verifies reservation and order states before resuming normal processing.

### 11.5 Duplicate Requests and Events

**Scenario:** A client retries a purchase request or Kafka delivers an event more than once.

**Recovery:**
- Purchase requests use unique idempotency keys.
- Redis returns the original result for repeated reservation requests.
- Kafka consumers use unique event IDs and processed-event records.
- Database constraints prevent duplicate orders and payment records.
- Repeated processing must not decrement inventory or charge a customer twice.

### 11.6 Payment Failure or Timeout

**Scenario:** Payment fails, the customer abandons checkout or the reservation hold expires.

**Recovery:**
- The reservation expiry handler checks the current reservation and payment status.
- Inventory is released only when the reservation is eligible for expiry and payment is confirmed unsuccessful or absent.
- Inventory release is atomic and idempotent.
- If a late payment success arrives after the reservation has expired, the system must not confirm an unavailable ticket. It initiates a refund or manual resolution.

### 11.7 Inventory Reconciliation

A background reconciliation worker periodically compares Redis inventory with durable reservation records in PostgreSQL.

It:
- Identifies incomplete reservations and inventory discrepancies.
- Accounts for pending, active, confirmed, expired and rejected reservations.
- Logs discrepancies and raises alerts.
- Applies corrections only after validating the affected reservations.
- Uses atomic inventory operations to avoid introducing new race conditions.

Reconciliation must not blindly overwrite live inventory or release active reservations.

### 11.8 Recovery Principles

- Never accept purchases when inventory correctness cannot be guaranteed.
- Never release inventory based only on a client disconnect.
- Make retries and recovery operations idempotent.
- Preserve durable reservation records and unpublished events.
- Resume normal traffic only after inventory and reservation states are verified.

**Redis persistence must be configured, but it is not a substitute for PostgreSQL durability. The recovery process must also handle cases where Redis loses data or its reservation result is unavailable.**

## 12. Scalability and Performance

### 12.1 Traffic Management

- CDN serves static frontend assets such as JavaScript, CSS, images and fonts, reducing load on the backend.
- Load balancers distribute incoming API requests across multiple Node.js instances.
- Rate limiting protects backend services from excessive requests.
- The waiting room and admission controller regulate how many users enter the purchase flow.

### 12.2 Horizontal Application Scaling

- Node.js API instances are stateless wherever possible.
- Multiple instances can run behind the load balancer.
- Shared queue and inventory state is maintained in Redis rather than application memory.
- This allows application instances to scale independently without maintaining separate inventory states.

### 12.3 Redis Performance

- Redis handles fast inventory checks and reservations.
- Lua scripts execute reservation operations atomically.
- Waiting queue operations are separated from inventory operations.
- The inventory key for a popular event may become a hot key because all reservations target the same inventory.
- Redis throughput and latency must be measured under concurrent load before deciding whether additional Redis capacity is required.

### 12.4 Kafka Scalability

- Kafka separates reservation handling from downstream order processing.
- Events can be distributed across partitions.
- Multiple workers can consume events in parallel.
- Consumer lag is monitored to identify when order processing falls behind.
- Events for the same order or reservation should be processed in a consistent order where required.

### 12.5 PostgreSQL Performance

- Database indexes are added to frequently queried fields such as reservation IDs, order IDs and idempotency keys.
- Connection pooling prevents excessive database connections.
- Transactions are kept short to reduce contention.
- Background workers handle non-critical processing outside the purchase request path.

### 12.6 Admission Control and Backpressure

The admission controller regulates incoming purchase traffic based on backend capacity.

It monitors:
- API response times and error rates.
- Redis latency.
- Kafka consumer lag.
- PostgreSQL connection usage and query performance.

If backend services become overloaded, the admission rate is reduced. This prevents incoming traffic from overwhelming downstream components.

### 12.7 Performance Testing

The system should be load-tested with realistic concurrent purchase requests.

Important measurements include:
- Successful reservations per second.
- API response latency (p95 and p99).
- Redis operation latency.
- Kafka consumer lag.
- PostgreSQL transaction latency.
- Number of rejected and retried requests.

The primary correctness condition is that total successful reservations never exceed 12,000 tickets, regardless of concurrency.

### 12.8 Scaling Strategy

The initial design uses a simple deployment with single Redis, Kafka and PostgreSQL instances.

As traffic and availability requirements grow, the system can introduce:
- Multiple Node.js instances.
- Redis replication and clustering.
- Kafka broker and partition scaling.
- PostgreSQL read replicas and improved connection management.

These changes should be driven by measured bottlenecks rather than added prematurely.

## 13. Trade-offs and Design Decisions

### 13.1 Redis vs PostgreSQL for Inventory

**Decision:** Use Redis for live inventory reservations and PostgreSQL for durable business records.

**Reason:**
- Redis provides fast in-memory operations and atomic Lua scripting.
- PostgreSQL provides transactions, relational integrity and durable storage.
- This separates high-throughput reservation operations from persistent order processing.

**Trade-off:** Maintaining inventory across two systems introduces consistency and recovery complexity.

### 13.2 Redis Lua vs Database Row Locking

**Decision:** Use Redis Lua for atomic inventory reservation.

**Reason:**
- Checks and inventory updates execute as one atomic operation.
- Concurrent requests cannot interleave during script execution.
- Avoids making PostgreSQL handle every inventory reservation through row-level locking.

**Trade-off:** Redis becomes a critical component, requiring persistence, recovery and careful failover handling.

### 13.3 Kafka vs Synchronous Processing

**Decision:** Use Kafka for asynchronous order processing.

**Reason:**
- Decouples reservation handling from downstream workflows.
- Supports event retries and independent worker scaling.
- Prevents order processing from blocking the purchase API.

**Trade-off:** Introduces additional infrastructure and eventual consistency between services.

### 13.4 Waiting Room vs Direct API Access

**Decision:** Use a virtual waiting room with admission control.

**Reason:**
- Regulates incoming purchase traffic.
- Protects backend services during sudden traffic spikes.
- Allows users to enter the purchase flow gradually.

**Trade-off:** Adds queue management complexity and users may experience waiting times.

### 13.5 Transactional Outbox vs Direct Kafka Publishing

**Decision:** Use the transactional outbox pattern.

**Reason:**
- Stores business records and pending events in one PostgreSQL transaction.
- Allows failed event publishing to be retried.
- Reduces the risk of losing events between database commits and Kafka publishing.

**Trade-off:** Requires an additional publisher and cleanup of processed outbox records.

### 13.6 Single Instances vs Distributed Infrastructure

**Decision:** Start with single Redis, Kafka and PostgreSQL instances for the initial implementation.

**Reason:**
- Keeps local development simple and free.
- Reduces infrastructure complexity.
- Allows the core reservation and recovery logic to be tested first.

**Trade-off:** Single instances introduce availability limitations and are not sufficient for a highly available production deployment.

### 13.7 Final Design Principle

The architecture prioritizes inventory correctness over accepting every incoming request.

When the system cannot safely process a purchase, it should reject or temporarily defer the request rather than risk overselling tickets.
