# Flash-Sale Inventory System

A system design proposal for handling a high-concurrency concert ticket sale, targeting 10,000 tickets within 3 seconds while preventing overselling and maintaining inventory consistency.

## Documentation Guide

Follow the documents in order to understand the system, from its requirements to its architecture and implementation decisions.

### System Design

1. [Problem Statement](./flash-sale-design-docs/1.%20Problem%20Statement.md)
2. [System Requirements](./flash-sale-design-docs/2.%20System%20Requirements.md)
3. [User Journey](./flash-sale-design-docs/3.%20User%20Journey.md)
4. [Waiting Room Architecture](./flash-sale-design-docs/4.%20Waiting%20Room%20Architecture.md)
5. [High-Level Architecture](./flash-sale-design-docs/5.%20High-Level%20Architecture.md)
6. [Technology Selection](./flash-sale-design-docs/7.%20Technology%20Selection.md)
7. [Inventory Reservation and Concurrency Control](./flash-sale-design-docs/8.%20Inventory%20Reservation%20and%20Concurrency%20Control.md)
8. [Asynchronous Order Processing](./flash-sale-design-docs/9.%20Asynchronous%20Order%20Processing.md)
9. [Database Design and Consistency](./flash-sale-design-docs/10.%20Database%20Design%20and%20Consistency.md)
10. [Failure Handling and Recovery](./flash-sale-design-docs/11.%20Failure%20Handling%20and%20Recovery.md)
11. [Scalability and Performance](./flash-sale-design-docs/12.%20Scalability%20and%20Performance.md)
12. [Trade-offs and Design Decisions](./flash-sale-design-docs/13.%20Trade-offs%20and%20Design%20Decisions.md)

### API Design

- [API Design Document](./apis/14.%20Api%20design.md)
- [Proposed API Endpoints](./apis/proposed%20api%20endpoints.md)

## Architecture Overview

The proposed architecture uses Node.js, Redis, Redis Lua, Apache Kafka and PostgreSQL to manage traffic, reserve inventory atomically and process orders asynchronously.

Refer to the High-Level Architecture document for the system flow.

## Scope

This repository contains the system design, architecture diagrams and proposed API contracts. It focuses on architectural decisions, consistency, concurrency control and failure recovery rather than a complete production implementation.