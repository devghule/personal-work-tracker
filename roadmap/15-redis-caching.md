[← Next.js & Full-Stack Integration](14-next-js-full-stack-integration.md) · [← Roadmap index](README.md) · [RabbitMQ & Event-Driven Design →](16-rabbitmq-event-driven-design.md)

# 15. Redis & Caching

*Phase 4 · Scale & Reliability · Topic 15 of 23  ·  **Priority:** High*

> **About:** Your resume claims ~40% faster APIs with Redis and ~30% fewer LLM calls via cached responses. Be ready to explain exactly how, plus invalidation.  
> **Focus:** Data types · Cache-aside pattern · TTL and invalidation · Eviction, stampede · Rate limiting and locks

### 15.1 What is Redis and why is it fast?

Redis is an in-memory key-value store. It's fast because data lives in RAM, operations are simple, and it uses a single-threaded event loop with no locking overhead. Typical uses are caching, sessions, rate limiting, counters, queues and pub/sub.

### 15.2 What data types does Redis support?

Strings, hashes (like a small object), lists, sets, sorted sets (with scores, great for leaderboards), streams, plus bitmaps and HyperLogLog. Choosing the right type keeps operations simple and atomic.

### 15.3 Explain the cache-aside pattern.

On a read, check Redis first. On a hit, return it. On a miss, read from the database, store the result in Redis with a TTL, then return it. On writes, update the database and delete or update the cache key. It's the pattern I used on our high-traffic APIs.

### 15.4 How did Redis cut your response times by about 40%?

I found high-traffic read endpoints that returned the same data often, like listings and dashboard data, and cached their results in Redis with sensible TTLs and tenant-specific keys. Repeated requests skipped the database queries and aggregation. I compared response times before and after on those endpoints.

> [!TIP]
> Be ready for: 'How did you measure it?' and 'How did you keep the cache fresh?' Answer with TTLs plus deleting keys on writes.

### 15.5 How do you handle cache invalidation?

Use a TTL as a safety net, and actively delete or update keys when the underlying data changes. Design keys so related entries are easy to find, like tenant:123:jobs:list. For data that can be slightly stale, a short TTL alone is often enough.

### 15.6 How did you cache LLM responses?

For common questions, I first tried FAQ matching. If no match, I normalized the query and looked up a Redis cache keyed by tenant and query. Only on a miss did we call the LLM, then cache the answer with a TTL. Together this cut LLM calls by about 30%. The key had to include the tenant so one institution never got another's answer.

### 15.7 What is a cache stampede and how do you prevent it?

When a popular key expires, many requests miss at once and all hit the database. Prevent it with a lock so only one request rebuilds the value, adding random jitter to TTLs, or refreshing popular keys before they expire.

### 15.8 What are eviction policies?

When Redis hits its memory limit, the policy decides what to remove. allkeys-lru removes least recently used keys, volatile-lru only removes keys with a TTL, and noeviction returns errors. For a pure cache, allkeys-lru is common.

### 15.9 How do you implement rate limiting with Redis?

Fixed window: INCR a key like rate:user:123:minute and set EXPIRE on first use; if the count exceeds the limit, return 429. Sliding window: use a sorted set of timestamps and remove old ones. Because Redis is shared, the limit works across all app instances.

### 15.10 How would you implement per-tenant AI budgets?

Keep a counter per institution for tokens or cost in the current period, in Redis for speed and also persisted for reporting. Before an LLM call, check the remaining budget; if it's exhausted, fall back to a cheaper model, a cached or FAQ answer, or a friendly limit message. After the call, add the actual tokens used.

### 15.11 What is a distributed lock in Redis?

Use SET key value NX PX ttl: it only sets if the key doesn't exist, so only one instance gets the lock, and the TTL frees it if the holder crashes. Release it only if you still own it, by checking the value. Useful so a scheduled job doesn't run on two servers at once.

### 15.12 RDB vs AOF persistence?

RDB takes point-in-time snapshots; compact and fast to restore but you can lose recent writes. AOF logs every write; more durable but larger files. Many setups use both. For a pure cache, persistence matters less.

### 15.13 Is Redis single-threaded? Is that a problem?

Command execution is single-threaded, which makes each command atomic. Since operations are in memory and fast, it handles very high throughput. The risk is slow commands like KEYS * on a big database, which block everything; use SCAN instead.

### 15.14 What is Redis pub/sub and how is it different from a queue?

Pub/sub delivers messages to subscribers who are connected right now; if nobody listens, the message is lost. A queue like RabbitMQ stores messages until a consumer processes and acknowledges them. For reliable work like notifications, use a real queue.

### 15.15 What should you not cache?

Highly personal or sensitive data without care, data that must always be exactly current like balances, and data that's rarely read. Also avoid caching errors for long periods.

### 15.16 How do you choose a TTL?

Based on how often the data changes and how harmful stale data is. Reference data can live for hours; listings maybe minutes; anything user-critical seconds or not cached. Then watch hit rates and adjust.

### 15.17 What is the hit ratio, and how do you improve it?

The share of reads served from cache. Improve it by caching the right endpoints, normalizing keys so equivalent requests share a key, like lowercasing and trimming a question, and using longer TTLs where it's safe.

### 15.18 Write-through vs write-behind caching?

Write-through writes to the cache and database together, so the cache is always fresh but writes are slower. Write-behind writes to cache first and saves to the database later; fast but risky if the cache fails. Cache-aside is the most common for web APIs.

### 15.19 How do you store sessions in Redis?

Store the session data under a random session ID key with a TTL equal to the session lifetime. Every app instance reads the same Redis, so users stay logged in regardless of which server handles the request.

### 15.20 What happens to your app if Redis goes down?

A cache should be an optimization, not a single point of failure. Wrap cache calls so failures fall back to the database, use short timeouts, and alert. Features that depend on Redis, like rate limits, need a decision: fail open or fail closed.

---

[← Next.js & Full-Stack Integration](14-next-js-full-stack-integration.md) · [← Roadmap index](README.md) · [RabbitMQ & Event-Driven Design →](16-rabbitmq-event-driven-design.md)
