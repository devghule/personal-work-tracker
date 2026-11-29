[← TypeScript](02-typescript.md) · [← Roadmap index](README.md) · [DSA & Problem Solving →](04-dsa-problem-solving.md)

# 3. OOP, SOLID & CS Fundamentals

*Phase 1 · Foundations · Topic 3 of 23  ·  **Priority:** Must know*

> **About:** Indian service and product companies often run a 'core CS' round for 0–2 years experience: OOP, SOLID, OS and networking basics.  
> **Focus:** 4 pillars of OOP · SOLID with NestJS examples · Process vs thread, deadlock · What happens when you type a URL · TCP vs UDP, DNS, HTTPS

### 3.1 What are the four pillars of OOP?

Encapsulation hides internal state behind methods. Abstraction exposes only what's needed. Inheritance lets a class reuse another's behaviour. Polymorphism lets different classes be used through the same interface. In NestJS, a service encapsulates business logic and controllers only call its public methods.

### 3.2 Composition vs inheritance?

Inheritance is an 'is-a' relationship and couples the child tightly to the parent. Composition is 'has-a': you build behaviour by combining objects. I prefer composition. NestJS dependency injection is composition, since a service receives the repositories and clients it needs.

### 3.3 Explain SOLID briefly.

Single responsibility: one reason to change. Open/closed: extend without editing existing code. Liskov: subclasses must be usable wherever the parent is. Interface segregation: small, focused interfaces. Dependency inversion: depend on abstractions, not concrete classes.

### 3.4 Give a real example of the Open/Closed or Dependency Inversion principle from your work.

In my Agent Recovery Platform, the reasoner talks to an LLM provider interface. Anthropic, Gemini and OpenRouter each implement it. Adding a new provider means adding a class, not changing the reasoner. That's both open/closed and dependency inversion.

### 3.5 What is an abstract class vs an interface?

An interface only defines a contract. An abstract class can define a contract and also share some implemented code, and it can't be instantiated. In TypeScript, interfaces disappear at runtime, while abstract classes exist, which is why NestJS can use abstract classes as injection tokens.

### 3.6 Name some design patterns you've used.

Singleton (Nest providers are singletons by default), Strategy (choosing an LLM provider or retrieval method at runtime), Factory (creating the right provider client), Repository (data access via Prisma), Observer or pub/sub (RabbitMQ events), and Decorator (Nest decorators, guards).

### 3.7 Process vs thread?

A process is a running program with its own memory space. Threads live inside a process and share its memory, so they're lighter but need synchronization. Node runs your JS on one main thread, and scaling across cores means multiple processes.

### 3.8 What is a deadlock?

Two or more tasks each hold a resource and wait for one the other holds, so nobody moves. The conditions are mutual exclusion, hold and wait, no preemption and circular wait. In databases, you avoid it by locking rows in a consistent order and keeping transactions short.

### 3.9 Concurrency vs parallelism?

Concurrency means handling many tasks by interleaving them, like Node's event loop. Parallelism means literally running at the same time on multiple cores. Node is concurrent by default and becomes parallel with workers or multiple processes.

### 3.10 What is a race condition? Example?

When the result depends on the timing of operations. Example: two requests read a balance of 100, both subtract 10 and write 90, losing one update. Fixes are atomic operations, database transactions with locks, unique constraints, or idempotency keys.

### 3.11 What happens when you type a URL in the browser?

The browser resolves the domain with DNS to get an IP. It opens a TCP connection and does a TLS handshake for HTTPS. It sends an HTTP request; the server, often behind a load balancer, processes it and returns a response. The browser then parses the HTML, loads CSS and JS and renders the page.

### 3.12 TCP vs UDP?

TCP is connection-based, reliable and ordered, with retransmission; used for HTTP, databases and email. UDP is connectionless and faster but has no delivery guarantee; used for video calls, gaming and DNS.

### 3.13 How does HTTPS work?

HTTPS is HTTP over TLS. During the handshake the server shows a certificate signed by a trusted authority, and both sides agree on a shared session key using asymmetric crypto. After that, traffic is encrypted with fast symmetric encryption.

### 3.14 Symmetric vs asymmetric encryption?

Symmetric uses one shared key for encrypt and decrypt, like AES; it's fast. Asymmetric uses a public/private key pair, like RSA; it's slower and used for key exchange and signatures. I used AES to encrypt OAuth tokens at rest in ReportPilot.

### 3.15 Hashing vs encryption?

Encryption is reversible with a key. Hashing is one-way. Passwords should be hashed with a slow, salted algorithm like bcrypt or argon2, never encrypted. Tokens you need to reuse later, like OAuth refresh tokens, must be encrypted, because you have to read them back.

### 3.16 What is DNS?

DNS translates domain names into IP addresses. The resolver checks caches, then asks root, TLD and authoritative servers. Records include A (IPv4), CNAME (alias), MX (mail) and TXT (verification).

### 3.17 What are ACID properties?

Atomicity: all or nothing. Consistency: data moves from one valid state to another. Isolation: concurrent transactions don't interfere. Durability: committed data survives crashes.

### 3.18 What is normalization?

Organizing tables to remove duplicate data and update anomalies. 1NF means atomic values, 2NF removes partial dependencies, 3NF removes transitive dependencies. In practice I normalize for writes and sometimes denormalize for read performance.

### 3.19 What is the CAP theorem?

In a distributed system with a network partition, you must choose between consistency and availability. Banking systems lean toward consistency, while social feeds lean toward availability. Without partitions, the trade-off is mostly latency vs consistency.

### 3.20 What is virtual memory and paging, in simple terms?

Virtual memory gives each process its own large address space, mapped to physical RAM in fixed-size pages. Pages not in use can be moved to disk. It isolates processes and lets programs use more memory than physically available, at a speed cost.

---

[← TypeScript](02-typescript.md) · [← Roadmap index](README.md) · [DSA & Problem Solving →](04-dsa-problem-solving.md)
