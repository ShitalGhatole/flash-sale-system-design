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

- Before the sale begins, users can join a virtual waiting room.
- The system manages incoming traffic and controls how many users can proceed to the purchase flow.
- Users receive a position or admission status.

### Step 3: Flash sale begins

- At the scheduled time, eligible users are admitted into the purchasing flow.
- The frontend enables ticket selection.
- Users can select their desired ticket quantity.

### Step 4: User initiates a purchase

- User selects the number of tickets and clicks the Buy button.
- Frontend sends a purchase request to the backend.
- The request includes the event ID, requested ticket quantity and an idempotency key.

### Step 5: Inventory reservation

- Backend validates the purchase request.
- Redis atomically checks available inventory and attempts to reserve the requested quantity.
- If sufficient inventory exists, the reservation succeeds.
- Otherwise, the request is rejected because tickets are unavailable.

### Step 6: Order processing

- Successful reservations generate order-related events.
- Events are published to Kafka for asynchronous processing.
- Background workers consume these events and persist order information in PostgreSQL.

### Step 7: Purchase status

- Frontend receives or retrieves the purchase status.
- The user sees whether their reservation is pending, confirmed or rejected.
- Successful purchases proceed to the confirmation/payment flow.

### Step 8: Final confirmation

- Once the required processing is complete, the user receives an order confirmation.
- The system updates the order status and makes the confirmation available to the user.

### Step 9: Sale completion

- Once all 10,000 tickets have been successfully reserved, further purchase requests are rejected.
- The frontend displays a sold-out status.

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
