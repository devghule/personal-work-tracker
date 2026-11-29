[← DSA & Problem Solving](04-dsa-problem-solving.md) · [← Roadmap index](README.md) · [HTTP & REST Api Design →](06-http-rest-api-design.md)

# 5. Node.js Internals

*Phase 2 · Backend Core · Topic 5 of 23  ·  **Priority:** Must know*

> **About:** You list Node.js as your core runtime. Expect 'how does Node handle concurrency', blocking code, streams and scaling.  
> **Focus:** Single thread + libuv · Event loop phases · Blocking vs non-blocking · Streams, buffers · Cluster, worker threads, scaling

### 5.1 Node.js is single-threaded. How does it handle many requests?

Your JavaScript runs on one thread, but I/O like database calls, network and file reads is non-blocking. Node hands that work to the OS or libuv's thread pool and keeps serving other requests. When the I/O finishes, the callback is queued and run by the event loop. So it handles high I/O concurrency without a thread per request.

### 5.2 What is libuv?

libuv is the C library under Node that provides the event loop, async I/O and a thread pool (4 threads by default). File system work, DNS lookups, crypto and zlib use the thread pool; network sockets use the OS's async mechanisms directly.

### 5.3 What are the phases of the Node event loop?

Timers (setTimeout/setInterval), pending callbacks, poll (waits for and runs I/O callbacks), check (setImmediate), and close callbacks. Between each phase, Node runs process.nextTick callbacks and then promise microtasks.

### 5.4 process.nextTick vs setImmediate vs setTimeout(0)?

nextTick runs immediately after the current operation, before promises and before the loop continues. setImmediate runs in the check phase after I/O polling. setTimeout 0 runs in the timers phase. Overusing nextTick can starve the event loop.

### 5.5 What does it mean to block the event loop? Example?

Running heavy synchronous work like a big JSON.parse, a long loop, sync crypto or readFileSync stops every other request until it finishes. Fixes are to make it async, split work into chunks, move it to a worker thread, or push it to a queue for a background worker, like I did with notifications on RabbitMQ.

### 5.6 When would you use worker threads?

For CPU-heavy tasks such as image processing, large calculations or running a local embedding model, so the main thread stays responsive. For I/O-heavy work you don't need them, because async I/O already handles it.

### 5.7 Cluster module vs worker threads?

Cluster starts multiple Node processes that share a port, to use all CPU cores for handling requests. Worker threads run inside one process and can share memory. In production, PM2, Docker replicas or Kubernetes usually handle the multi-process part.

### 5.8 What are streams and why use them?

Streams process data piece by piece instead of loading it all into memory. There are readable, writable, duplex and transform streams. They're ideal for large file uploads, CSV exports or proxying responses. pipeline() connects them and handles errors and backpressure.

### 5.9 What is backpressure?

It's when a writable destination is slower than the readable source. If you ignore it, data piles up in memory. Streams handle it by pausing the source when write() returns false and resuming on 'drain'; pipe and pipeline do this for you.

### 5.10 What is a Buffer?

A Buffer is a fixed-size chunk of raw binary memory outside the V8 heap. It's used for files, network packets and encoding conversions like base64. In ReportPilot, encryption works on buffers before converting to strings for storage.

### 5.11 What is the EventEmitter?

It's Node's built-in publish/subscribe class. You register listeners with on and trigger them with emit. Many core modules such as streams and HTTP servers extend it. Always remove listeners you no longer need to avoid leaks.

### 5.12 How do you handle errors globally in Node?

Handle errors where they happen, and use a central error handler in the framework. As a last resort, listen to unhandledRejection and uncaughtException to log, then exit and let a process manager restart, because the app may be in a bad state.

### 5.13 How do you manage configuration and secrets?

Use environment variables loaded via something like @nestjs/config, validated at startup so the app fails fast if a value is missing. Never commit secrets; in production use a secret manager or CI secrets. In ReportPilot, the token encryption key came from the environment.

### 5.14 What is the difference between require caching and fresh loads?

Node caches a module after the first require, so later requires return the same instance. That's why a module-level object acts like a singleton across the app.

### 5.15 How would you improve Node API performance?

First measure to find the slow part. Then common wins: cache hot reads in Redis, add database indexes, avoid N+1 queries, run independent calls in parallel, paginate, compress responses and move slow work to background queues. At OneKampas, Redis caching on high-traffic APIs cut response times by about 40%.

### 5.16 What is graceful shutdown?

On SIGTERM, stop accepting new requests, let in-flight requests finish, close DB and queue connections, then exit. NestJS supports this with enableShutdownHooks and lifecycle hooks like onModuleDestroy. It prevents dropped requests during deploys.

### 5.17 How do you debug a memory leak or high CPU in Node?

Watch memory and CPU metrics first. Use --inspect with Chrome DevTools to take heap snapshots and compare them, or a CPU profile to see hot functions. Common culprits are unbounded caches, listeners never removed and large objects held in closures.

### 5.18 What is the role of package-lock.json?

It locks the exact versions of every dependency, including nested ones, so every install and CI run gets the same tree. In CI I use npm ci, which installs strictly from the lock file.

### 5.19 How does Node handle CPU-heavy embedding generation in your RAG project?

I used quantized ONNX embedding models, which are smaller and faster than full-precision ones, so inference was light enough. For heavier loads the right move is a worker thread or a separate embedding service so request handling isn't blocked.

> [!TIP]
> Be honest about where it ran and how you measured latency. Interviewers dig into this.

### 5.20 What's the difference between Node.js and a browser runtime?

Both use V8, but Node has no DOM or window. Instead it has access to the file system, network sockets, processes and modules like fs, http and crypto. The event loop also has Node-specific phases and APIs like setImmediate and process.nextTick.

---

[← DSA & Problem Solving](04-dsa-problem-solving.md) · [← Roadmap index](README.md) · [HTTP & REST Api Design →](06-http-rest-api-design.md)
