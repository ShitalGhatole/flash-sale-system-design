```mermaid
  ---
config:
  layout: dagre
---
flowchart LR
    U["Users / Customers"]

    CDN["CDN<br/>Static Assets"]

    subgraph EDGE["1. Traffic Management"]
        LB["Load Balancer / API Gateway"]
        RL["Rate Limiter"]
        LB --> RL
    end

    subgraph APP["2. Application Layer · Node.js"]
        API["Backend API"]
        WAIT["Waiting Room Service"]
        ADMIT["Admission Controller"]
    end

    subgraph QUEUE["3. Queue Management"]
        REDIS_Q[("Redis · Waiting Queue")]
        TOKEN["Admission Tokens"]
    end

    subgraph INVENTORY["4. Inventory Management"]
        REDIS_I[("Redis · Inventory")]
        LUA["Lua · Atomic Reservation"]
    end

    subgraph EVENTS["5. Asynchronous Processing"]
        KAFKA[("Apache Kafka")]
        WORKER["Order Workers"]
    end

    subgraph DATA["6. Persistent Storage"]
        PG[("PostgreSQL")]
    end

    U --> CDN
    CDN --> U

    U --> LB
    RL --> API

    API --> WAIT
    WAIT <--> REDIS_Q
    WAIT --> ADMIT
    ADMIT --> TOKEN
    TOKEN --> API

    API --> LUA
    LUA <--> REDIS_I
    LUA --> KAFKA
    KAFKA --> WORKER
    WORKER --> PG
    PG --> API

    API --> U
```
