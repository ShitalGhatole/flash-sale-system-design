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

    subgraph EVENTS["5. Asynchronous Processing"]
        K["Kafka"]
        W["Order Worker"]
    end

    subgraph PAYMENT["6. Payment Processing"]
        PO["Payment Service"]
        PGW["External Payment Gateway"]
        STATUS{"Payment successful?"}
        PO --> PGW
        PGW --> STATUS
    end

    subgraph DATA["7. Persistent Storage"]
        PG[("PostgreSQL<br/>Orders & Payments")]
    end

    RL --> API
    API --> WAIT
    WAIT <--> RQ
    WAIT --> ADMIT
    ADMIT --> TOKEN
    TOKEN --> API

    API --> LUA
    HOLD --> K
    K --> W
    W --> PG
    W --> PO

    STATUS -->|Yes| PG
    STATUS -->|No / Failed| FAIL["Mark payment failed"]
    STATUS -->|Abandoned / Timeout| EXP["Reservation expiry handler"]

    FAIL --> EXP
    EXP --> RELEASE["Release reserved inventory"]
    RELEASE --> RI

    PG --> CONF["Order confirmation"]
    CONF --> API
    API --> U

```
