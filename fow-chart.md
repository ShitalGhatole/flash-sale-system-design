```mermaid
---
config:
  layout: dagre
---

flowchart LR
    U["User"] --> CDN["CDN<br/>Static Assets"]
    U --> LB

    subgraph EDGE["1. Traffic Management"]
        LB["Load Balancer / API Gateway"]
        RL["Rate Limiter"]
        LB --> RL
    end

    subgraph APP["2. Application Layer · Node.js"]
        API["Backend API"]
        WAIT["Waiting Room Service"]
        ADMIT["Admission Controller"]
        API --> WAIT
        WAIT --> ADMIT
    end

    subgraph QUEUE["3. Queue Management"]
        RQ[("Redis · Waiting Queue")]
        TOKEN["Admission Tokens"]
    end

    subgraph INVENTORY["4. Inventory Management"]
        LUA["Redis Lua · Atomic Reservation"]
        RI[("Redis · Inventory")]
        HOLD["Temporary Inventory Hold<br/>5-minute expiry"]
        LUA <--> RI
        LUA --> HOLD
    end

    subgraph DATA["5. Persistent Storage"]
        PG[("PostgreSQL<br/>Reservations, Orders & Payments")]
        OUTBOX["Transactional Outbox"]
        PG --> OUTBOX
    end

    subgraph EVENTS["6. Asynchronous Processing"]
        PUB["Outbox Publisher"]
        K[("Kafka")]
        W["Order Worker"]
        OUTBOX --> PUB
        PUB --> K
        K --> W
    end

    subgraph PAYMENT["7. Payment Processing"]
        PO["Payment Service"]
        PGW["External Payment Gateway"]
        WEBHOOK["Payment Webhook"]
        PO --> PGW
        PGW --> WEBHOOK
    end

    subgraph REC["8. Reconciliation & Recovery"]
        RW["Reconciliation Worker"]
        CHECK{"Inventory consistent?"}
        ALERT["Log discrepancy & alert"]
        REPAIR["Validate and repair inventory"]
        RW --> CHECK
        CHECK -->|No| ALERT
        ALERT --> REPAIR
    end

    RL --> API
    API --> WAIT
    WAIT <--> RQ
    WAIT --> ADMIT
    ADMIT --> TOKEN
    TOKEN --> API

    API --> LUA
    API --> PG
    W --> PO
    WEBHOOK --> PG
    WEBHOOK --> API

    HOLD --> EXP["Reservation Expiry Handler"]
    EXP --> PG
    EXP --> RELEASE["Atomic Inventory Release"]
    RELEASE --> RI

    PG --> RW
    RI --> RW
    REPAIR --> RI

    PG --> CONF["Order Confirmation"]
    CONF --> API
    API --> U


```
