## Advanced Software Architecture – Industry 4.0 Control System

### Goal
Design and evaluate a fault-tolerant software architecture for an Industry 4.0 production system, with a focus on **availability**, **modifiability**, and **scalability**.

### Solution & Process
- Designed an initial architecture based on **Microservices** and **Layered Architecture** to satisfy the main quality drivers.
- Refined the architecture using the **Attribute-Driven Design (ADD)** approach, introducing availability tactics such as **heartbeats** and **redundant spare (shadow scheduler)**.
- Performed **formal verification** of the architecture, identifying limitations in failover behavior.
- Improved the final design by introducing **Redis** for **leader election and scheduler synchronization**, enabling faster and more reliable failover.
- Evaluated architectural trade-offs and documented the impact of patterns and tactics on system qualities.

### Contribution
- Contributed to the definition and refinement of the overall system architecture.
- Acted as the main developer for the **formal verification models in UPPAAL**, including modeling, property definition, and analysis of results.
- Acted as the main developer for the **empirical experiment**, including experiment design and implementation.

### Architectural Patterns
- Microservices  
- Layered Architecture  
- Event-Driven Architecture  
- Publish–Subscribe  

### Key Tactics
- Heartbeats  
- Redundant Spare / Shadow  
- Orchestration  
- Deferred Binding  
- Decoupling  
- Increased Cohesion  

### Technologies
Kafka, MQTT, Redis, Java, Python, PostgreSQL, Docker, React
