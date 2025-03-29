# System Design Fundamentals

## Introduction
System design is the process of defining the architecture, components, and interactions of a system to meet specific requirements. This guide provides a structured approach to understanding the fundamental concepts, principles, and best practices of system design.

📘 **System Design Fundamentals**

🔹 [1. Foundations of System Design](./1-‐-Foundations-of-System-Design)
* [Scalability – Vertical vs Horizontal scaling](#scalability--vertical-vs-horizontal-scaling)
* [Availability – High availability, failover, redundancy](#availability--high-availability-failover-redundancy)
* [Reliability – Fault tolerance, retries, idempotency](#reliability--fault-tolerance-retries-idempotency)
* [Performance – Latency vs throughput](#performance--latency-vs-throughput)
* [Maintainability – Modularity, clear boundaries](#maintainability--modularity-clear-boundaries)
* [Consistency, CAP theorem – Trade-offs between Consistency, Availability, and Partition tolerance](#consistency-cap-theorem--trade-offs-between-consistency-availability-and-partition-tolerance)

🔹 2. Key Components & Patterns
* [Load Balancer](#load-balancer)
* [Web/API Servers](#webapi-servers)
* [Application Services](#application-services)
* [Databases (Relational & NoSQL)](#databases-relational--nosql)
* [Caching (Redis/Memcached)](#caching-redismemcached)
* [Message Queues (Kafka/RabbitMQ/Azure Service Bus)](#message-queues-kafkarabbitmqazure-service-bus)
* [CDNs](#cdns)
* [Storage (Blob, S3, etc.)](#storage-blob-s3-etc)
* [Authentication & Authorization](#authentication--authorization)
* [Monitoring & Logging](#monitoring--logging)

🔹 3. Common Architectural Patterns
* [Monolith vs Microservices](#monolith-vs-microservices)
* [Event-driven architecture](#event-driven-architecture)
* [RESTful APIs / gRPC](#restful-apis--grpc)
* [CQRS & Event Sourcing](#cqrs--event-sourcing)
* [Saga / Orchestration](#saga--orchestration)
* [Circuit Breaker / Retry Patterns](#circuit-breaker--retry-patterns)

🔹 4. Database Design Basics
* [Normalization / denormalization](#normalization--denormalization)
* [Indexing and query optimization](#indexing-and-query-optimization)
* [Sharding, replication](#sharding-replication)
* [Transactions and isolation levels](#transactions-and-isolation-levels)

🔹 5. Caching Strategy
* [TTL, eviction policies](#ttl-eviction-policies)
* [Cache aside / Read-through / Write-through](#cache-aside--read-through--write-through)
* [Cache invalidation](#cache-invalidation)

🔹 6. Scaling Techniques
* [Load balancing (round robin, least connections)](#load-balancing-round-robin-least-connections)
* [Horizontal scaling via stateless services](#horizontal-scaling-via-stateless-services)
* [Database replication/sharding](#database-replicationsharding)
* [CDN for static content](#cdn-for-static-content)
* [Asynchronous processing (queues, workers)](#asynchronous-processing-queues-workers)

🔹 7. Security Fundamentals
* [HTTPS](#https)
* [Authentication (OAuth2, JWT)](#authentication-oauth2-jwt)
* [Authorization (RBAC, ABAC)](#authorization-rbac-abac)
* [Data encryption at rest & in transit](#data-encryption-at-rest--in-transit)
* [Rate limiting, throttling](#rate-limiting-throttling)
* [Input validation, SQL injection prevention](#input-validation-sql-injection-prevention)

🔹 8. Design Process (How to Approach a Design Problem)
* [Clarify requirements](#clarify-requirements)
* [Define system boundaries and components](#define-system-boundaries-and-components)
* [Data flow and high-level architecture](#data-flow-and-high-level-architecture)
* [Database design](#database-design)
* [Detailed components](#detailed-components)
* [Scalability & bottlenecks](#scalability--bottlenecks)
* [Availability & fault tolerance](#availability--fault-tolerance)
* [Security concerns](#security-concerns)
* [Trade-offs & alternatives](#trade-offs--alternatives)
* [Justify decisions](#justify-decisions)