# System Design Fundamentals

## Introduction
System design is the process of defining the architecture, components, and interactions of a system to meet specific requirements. This guide provides a structured approach to understanding the fundamental concepts, principles, and best practices of system design.

📘 **System Design Fundamentals**

🔹 [1. Foundations of System Design](./1-‐-Foundations-of-System-Design)
* Scalability – Vertical vs Horizontal scaling
* Availability – High availability, failover, redundancy
* Reliability – Fault tolerance, retries, idempotency
* Performance – Latency vs throughput
* Maintainability – Modularity, clear boundaries
* Consistency, CAP theorem – Trade-offs between Consistency, Availability, and Partition tolerance

🔹 [2. Key Components & Patterns](./2-‐-Key-Components-&-Patterns)
* Load Balancer
* Web/API Servers
* Application Services
* Databases (Relational & NoSQL)
* Caching (Redis/Memcached)
* Message Queues (Kafka/RabbitMQ/Azure Service Bus)
* CDNs
* Storage (Blob, S3, etc.)
* Authentication & Authorization
* Monitoring & Logging

🔹 [3. Common Architectural Patterns](./3-‐-Common-Architectural-Patterns)
* Monolith vs Microservices
* Event-driven architecture
* RESTful APIs / gRPC
* CQRS & Event Sourcing
* Saga / Orchestration
* Circuit Breaker / Retry Patterns

🔹 [4. Database Design Basics](./4-‐-Database-Design-Basics)
* Normalization / denormalization
* Indexing and query optimization
* Sharding, replication
* Transactions and isolation levels

🔹 [5. Caching Strategy](./5-‐-Caching-Strategy)
* TTL, eviction policies
* Cache aside / Read-through / Write-through
* Cache invalidation

🔹 [6. Scaling Techniques](./6-‐-Scaling-Techniques)
* Load balancing (round robin, least connections)
* Horizontal scaling via stateless services
* Database replication/sharding
* CDN for static content
* Asynchronous processing (queues, workers)

🔹 [7. Security Fundamentals](./7-‐-Security-Fundamentals)
* HTTPS
* Authentication (OAuth2, JWT)
* Authorization (RBAC, ABAC)
* Data encryption at rest & in transit
* Rate limiting, throttling
* Input validation, SQL injection prevention

🔹 [8. Design Process](./8-‐-Design-Process)
* Clarify requirements
* Define system boundaries and components
* Data flow and high-level architecture
* Database design
* Detailed components
* Scalability & bottlenecks
* Availability & fault tolerance
* Security concerns
* Trade-offs & alternatives
* Justify decisions