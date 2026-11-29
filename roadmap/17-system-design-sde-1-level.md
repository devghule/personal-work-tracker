[← RabbitMQ & Event-Driven Design](16-rabbitmq-event-driven-design.md) · [← Roadmap index](README.md) · [Testing, Docker, Git & CI/CD →](18-testing-docker-git-ci-cd.md)

# 17. System Design (SDE-1 Level)

*Phase 4 · Scale & Reliability · Topic 17 of 23  ·  **Priority:** High*

> **About:** For 1–2 years, expect a light design round: design a URL shortener, notification system or rate limiter, and 'how would you scale your project?'  
> **Focus:** A repeatable framework · Scaling: horizontal, LB, caching · DB scaling: replicas, sharding · Async with queues · Design: notifications, rate limiter, URL shortener

### 17.1 How do you approach a system design question?

First clarify requirements: features, users and scale. Then estimate rough numbers. Draw the high-level design: clients, load balancer, API servers, database, cache, queue. Define key APIs and the data model. Then deep-dive into one or two parts, and finish with bottlenecks and trade-offs.

> [!TIP]
> Say the trade-offs out loud. At SDE-1 level, a clear, simple design beats an over-engineered one.

### 17.2 Vertical vs horizontal scaling?

Vertical means a bigger machine; simple but limited and a single point of failure. Horizontal means more machines behind a load balancer; needs stateless servers but scales much further. Keeping APIs stateless, with sessions in Redis or JWTs, enables horizontal scaling.

### 17.3 What does a load balancer do?

It spreads requests across servers using strategies like round robin or least connections, removes unhealthy servers using health checks, and often terminates TLS. Examples are Nginx, AWS ALB and Kubernetes services.

### 17.4 How do you scale a database?

In order: add indexes and fix queries, add caching, add read replicas for read-heavy loads, use connection pooling, then partition or shard data. Sharding is the last step because it adds a lot of complexity.

### 17.5 Design a notification system.

The API publishes notification events to a queue. Workers per channel (push via FCM, email, SMS) consume and send. Store user preferences and device tokens. Add retries with backoff, a DLQ, idempotency by notification ID, rate limits so users aren't spammed, and status tracking. This is close to what I built with RabbitMQ and FCM.

### 17.6 Design a rate limiter.

Decide the key (user, IP, API key, tenant) and the limits. Store counters in Redis so all servers share them. Use a token bucket or sliding window. Return 429 with Retry-After. Put it in middleware or the API gateway. For AI endpoints, I'd also limit by tokens or cost, not just request count.

### 17.7 Design a URL shortener.

POST a long URL, generate a short code with base62 of an auto-increment ID or a random string with collision check, and store code to URL in a database. GET /code looks it up, preferably from Redis cache, and returns a 301 or 302 redirect. It's read-heavy, so caching and replicas matter. Add analytics asynchronously via a queue.

### 17.8 How would you scale your RAG assistant to many institutions?

Keep the API stateless and scale horizontally. Isolate data per tenant in the vector store with tenant filters or separate collections. Cache frequent answers, route simple intents to FAQ or cheaper models, enforce per-tenant budgets and rate limits, and move heavy jobs like re-embedding documents to background workers.

### 17.9 What is a CDN?

A network of edge servers that cache static content like images, JS and CSS close to users. It lowers latency and reduces load on your servers.

### 17.10 Monolith vs microservices?

A monolith is one deployable app: simpler to build, test and debug, ideal for small teams. Microservices split features into separately deployed services: independent scaling and deploys, but much more complexity in networking, data consistency and monitoring. A modular monolith, like a well-structured NestJS app, is a good starting point.

### 17.11 What is an API gateway?

A single entry point in front of services that handles routing, authentication, rate limiting and logging, so each service doesn't repeat that work.

### 17.12 How do you design for failures?

Timeouts on every external call, retries with backoff only for safe operations, circuit breakers to stop calling failing services, fallbacks like a cheaper LLM model or cached answer, queues for async work, and health checks. My fallback model routing is an example.

### 17.13 What is a circuit breaker?

After a number of failures to a dependency, the breaker 'opens' and fails fast for a while instead of waiting on timeouts. Then it lets a few test requests through; if they succeed, it closes again. It protects your system from a slow dependency.

### 17.14 How do you design a multi-tenant SaaS?

Options: a shared database with a tenantId column, a separate schema per tenant, or a separate database per tenant. Shared is cheapest and simplest but needs strict query scoping; separate databases give the strongest isolation at higher cost. We used shared collections with tenant scoping, plus per-tenant budgets and rate limits.

### 17.15 How would you design a scheduled report system like ReportPilot?

Store schedules with the user's timezone. A scheduler regularly finds due jobs and enqueues them, with a lock so only one instance does it. Workers fetch data from the Meta API, write to Google Sheets, retry with backoff on failure and record status. A heartbeat and metrics confirm the scheduler is alive.

### 17.16 What is observability?

Being able to understand what the system is doing from its outputs: logs, metrics and traces. Structured logs with request IDs, metrics like latency, error rate and queue depth, and tracing across services. In ReportPilot I had API metrics, audit logs and a scheduler heartbeat.

### 17.17 What is consistent hashing?

A way to spread keys across servers so that adding or removing a server only moves a small portion of keys, instead of almost all. It's used in distributed caches and sharded databases.

### 17.18 How do you estimate scale quickly?

Start from daily active users and actions per user, divide by about 100,000 seconds per day to get average requests per second, then multiply by 2–5 for peak. Estimate storage as records per day times record size times retention. Rough numbers are fine.

### 17.19 Strong vs eventual consistency?

Strong consistency means every read sees the latest write; needed for payments or inventory. Eventual consistency means reads may be briefly stale but converge; fine for feeds, notifications and analytics. It usually buys better availability and performance.

### 17.20 Design a file upload service.

Don't send large files through the API server. The API gives the client a pre-signed URL for object storage like S3, the client uploads directly, and an event triggers background processing like virus scanning or thumbnails. Store metadata in the database.

---

[← RabbitMQ & Event-Driven Design](16-rabbitmq-event-driven-design.md) · [← Roadmap index](README.md) · [Testing, Docker, Git & CI/CD →](18-testing-docker-git-ci-cd.md)
