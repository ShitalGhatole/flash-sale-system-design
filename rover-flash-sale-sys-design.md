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
