```mermaid
  flowchart LR
      U["Users / Customers"]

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
          REDIS_Q[("Redis · Waiting Queue")]
          TOKEN["Admission Tokens"]
      end

      subgraph INVENTORY["4. Inventory Management"]
          LUA["Lua · Atomic Reservation"]
          REDIS_I[("Redis · Inventory")]
          LUA <--> REDIS_I
      end

      subgraph EVENTS["5. Asynchronous Processing"]
          KAFKA[("Apache Kafka")]
          WORKER["Order Workers"]
          KAFKA --> WORKER
      end

      subgraph DATA["6. Persistent Storage"]
          PG[("PostgreSQL")]
      end

      U --> LB
      RL --> API
      WAIT <--> REDIS_Q
      ADMIT --> TOKEN
      TOKEN --> API
      API --> LUA
      LUA --> KAFKA
      WORKER --> PG
      PG --> API
      API --> U
```
