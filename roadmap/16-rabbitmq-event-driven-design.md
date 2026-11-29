[← Redis & Caching](15-redis-caching.md) · [← Roadmap index](README.md) · [System Design (SDE-1 Level) →](17-system-design-sde-1-level.md)

# 16. RabbitMQ & Event-Driven Design

*Phase 4 · Scale & Reliability · Topic 16 of 23  ·  **Priority:** High*

> **About:** You built an event-driven notification pipeline. Interviewers will ask about delivery guarantees, retries, duplicates and dead-letter queues.  
> **Focus:** Why queues · Exchanges, queues, bindings · Ack, retries, DLQ · At-least-once and idempotent consumers · RabbitMQ vs Kafka

### 16.1 Why use a message queue?

To decouple services and move slow or unreliable work off the request path. The API publishes a message and responds immediately; workers process it at their own pace. It smooths traffic spikes, allows retries and lets services scale independently.

### 16.2 Describe your notification pipeline.

When something happened, like a new job posting or a status change, the API published an event to RabbitMQ and returned right away. A consumer picked it up, resolved the target users' device tokens and sent push notifications through Firebase Cloud Messaging. Failures were retried, and we verified it across about 2,000 test notifications.

### 16.3 Explain exchanges, queues and bindings.

Producers send messages to an exchange, not directly to a queue. Bindings are rules connecting exchanges to queues. Consumers read from queues. This lets one event go to several queues, like push, email and analytics.

### 16.4 What exchange types are there?

Direct routes by exact routing key. Topic routes by patterns like notification.*. Fanout sends to every bound queue. Headers routes by message headers. Topic is a flexible default for events.

### 16.5 What are acknowledgements?

The consumer tells RabbitMQ it finished processing with an ack, and only then is the message deleted. If the consumer crashes before acking, the message is redelivered. Ack after the work is done, not when you receive it.

### 16.6 What is a dead-letter queue?

A queue where messages go when they're rejected, expire or exceed retry attempts. It stops a bad message from blocking or looping forever, and lets you inspect and replay failures later.

### 16.7 How do you implement retries with backoff?

On failure, re-publish to a retry queue with a TTL that dead-letters back to the main queue after a delay, and track an attempt count in headers. After the max attempts, send it to the DLQ. Increasing delays avoid hammering a failing service.

### 16.8 At-most-once vs at-least-once vs exactly-once?

At-most-once can lose messages but never duplicates. At-least-once never loses but can duplicate, which is RabbitMQ with acks. True exactly-once is very hard; in practice you get at-least-once delivery with idempotent consumers, which behaves like exactly-once.

### 16.9 How do you make a consumer idempotent?

Give each message a unique ID and record processed IDs, say in Redis or a database table with a unique constraint. Skip messages already processed. Or design the operation so repeating it is harmless, like setting a status instead of incrementing.

### 16.10 What is prefetch?

Prefetch limits how many unacked messages a consumer holds at once. A low value spreads work fairly across consumers and stops one slow consumer from hoarding messages.

### 16.11 How do you make messages survive a broker restart?

Declare queues as durable and publish messages as persistent. Use publisher confirms so the producer knows the broker actually stored the message.

### 16.12 What happens if publishing fails after a database write?

You get inconsistency: data saved but no event sent. The outbox pattern fixes it: write the event into an outbox table in the same transaction, and a separate process publishes outbox rows and marks them sent.

### 16.13 RabbitMQ vs Kafka?

RabbitMQ is a message broker: messages are routed to queues and removed after acknowledgement. It's great for task queues and flexible routing. Kafka is a distributed log: messages are retained and consumers track offsets, so you can replay. It's built for high-throughput event streams and analytics.

### 16.14 How do you scale consumers?

Run more consumer instances on the same queue; RabbitMQ distributes messages round-robin. Combined with prefetch, work spreads evenly. Watch queue depth to know when to scale.

### 16.15 Does RabbitMQ guarantee message order?

Within a single queue with one consumer, mostly yes. With multiple consumers or retries, order can break. If order matters per entity, route all messages for that entity to the same queue or consumer.

### 16.16 What is FCM and how does push notification work?

Firebase Cloud Messaging delivers push messages to Android and iOS devices. The mobile app registers and gets a device token, which the backend stores per user. To notify, the backend sends a message to FCM with the token. Invalid tokens returned by FCM should be removed.

### 16.17 How do you monitor a queue system?

Watch queue depth, consumer count, message rates, unacked messages and DLQ size. Alert if depth keeps growing or the DLQ fills up. Log message IDs so you can trace one event end to end.

### 16.18 Event vs command message?

A command tells a specific service to do something, like SendEmail. An event says something happened, like ApplicationSubmitted, and any number of services can react. Events reduce coupling between services.

### 16.19 What is eventual consistency?

After a change, different parts of the system may briefly disagree but will become consistent soon. With queues, a user might see an application saved before the notification arrives. Most user-facing features accept this.

### 16.20 When would you not use a queue?

When the caller needs the result immediately to continue, when the work is quick and reliable, or when the extra infrastructure isn't worth it for a small app. Queues add complexity in debugging, ordering and monitoring.

---

[← Redis & Caching](15-redis-caching.md) · [← Roadmap index](README.md) · [System Design (SDE-1 Level) →](17-system-design-sde-1-level.md)
