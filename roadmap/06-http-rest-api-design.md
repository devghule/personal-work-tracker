[← Node.js Internals](05-node-js-internals.md) · [← Roadmap index](README.md) · [NestJS →](07-nestjs.md)

# 6. HTTP & REST Api Design

*Phase 2 · Backend Core · Topic 6 of 23  ·  **Priority:** Must know*

> **About:** You built 79 endpoints in ReportPilot and REST APIs at OneKampas. Expect design questions: status codes, idempotency, pagination, versioning.  
> **Focus:** Methods and status codes · Idempotency · Pagination, filtering · Versioning, error format · Rate limiting, CORS

### 6.1 What is REST?

REST is an architectural style where you model data as resources with URLs, use standard HTTP methods to act on them, and keep each request stateless. For example GET /students/42 reads, PATCH /students/42 updates, DELETE /students/42 deletes.

### 6.2 Explain the main HTTP methods.

GET reads data and has no side effects. POST creates or triggers an action. PUT replaces a whole resource. PATCH updates part of it. DELETE removes it. GET, PUT and DELETE are idempotent; POST is not.

### 6.3 What does idempotent mean, and why does it matter?

Calling it once or many times has the same effect. It matters because networks fail and clients retry. If a retried POST creates a duplicate payment or write, that's a bug. My Agent Recovery Platform was built around exactly this: a lost tool response can cause an unsafe retry, so the policy checks real state before re-running a non-idempotent write.

### 6.4 How do you make a POST endpoint safe to retry?

Use an idempotency key: the client sends a unique key, the server stores it with the result, and if the same key comes again it returns the stored result instead of executing again. Unique database constraints add another safety net.

### 6.5 PUT vs PATCH?

PUT sends the full resource and replaces it; missing fields may be cleared. PATCH sends only the fields to change. In NestJS I usually have a CreateDto and an UpdateDto built with PartialType for PATCH.

### 6.6 Which status codes should you know?

200 OK, 201 Created, 204 No Content. 400 Bad Request (validation), 401 Unauthorized (not logged in), 403 Forbidden (logged in but not allowed), 404 Not Found, 409 Conflict (duplicate), 422 Unprocessable, 429 Too Many Requests. 500 server error, 502/503/504 for gateway or availability problems.

### 6.7 401 vs 403?

401 means we don't know who you are: missing or invalid token. 403 means we know who you are, but you don't have permission, like a student trying to access an admin route or another tenant's data.

### 6.8 How do you design pagination?

Offset pagination (page and limit) is simple and supports jumping to a page, but gets slow on deep pages and can skip or repeat rows when data changes. Cursor pagination uses the last seen ID or timestamp, so it's stable and fast for feeds and large tables. Always cap the limit.

### 6.9 How do you version an API?

Most common is in the URL, like /v1/students, which is clear and cache-friendly. Header-based versioning is cleaner but less visible. The main rule is never break existing clients: add fields freely, but removing or renaming needs a new version. NestJS supports versioning built in.

### 6.10 What should a good error response look like?

A consistent shape: status code, a machine-readable error code, a human message and, for validation, field-level details. Never leak stack traces or SQL errors to clients. In NestJS, a global exception filter enforces this format.

### 6.11 How do you implement rate limiting?

Count requests per key (user, API key, IP or tenant) in a time window, usually in Redis so it works across instances. Algorithms include fixed window, sliding window and token bucket. Return 429 with a Retry-After header. In ReportPilot I had tiered limits: 10 AI requests per minute and 120 requests per minute globally, because AI calls cost money.

### 6.12 What is CORS?

A browser security rule that blocks a page from calling an API on a different origin unless the API allows it with headers like Access-Control-Allow-Origin. For non-simple requests, the browser sends a preflight OPTIONS request first. It's enforced by browsers, not servers, so Postman isn't affected.

### 6.13 What are common HTTP headers you work with?

Authorization for bearer tokens, Content-Type, Accept, Cache-Control, ETag and If-None-Match for caching, X-Request-Id for tracing, Retry-After for rate limits, and CORS headers.

### 6.14 How do you handle filtering and sorting in REST?

Use query parameters like ?status=active&sort=-createdAt&page=2. Validate and whitelist the allowed fields so users can't sort or filter on arbitrary columns, which can cause slow queries or data leaks.

### 6.15 How do you handle long-running operations in an API?

Don't keep the request open. Return 202 Accepted with a job ID, process in the background via a queue, and let the client poll a status endpoint or receive a webhook or push notification. My notification pipeline moved delivery off the request path in the same way.

### 6.16 REST vs GraphQL?

REST has multiple endpoints with fixed responses, is simple and easy to cache. GraphQL has one endpoint where the client asks for exactly the fields it needs, which avoids over-fetching but makes caching and rate limiting harder. For CRUD-heavy business apps, REST is usually enough.

### 6.17 What is a webhook?

A webhook is an HTTP callback: when an event happens, a service sends a POST to your URL. You should verify the signature, respond quickly, process asynchronously, and handle duplicates, since providers retry.

### 6.18 How do you document APIs?

With OpenAPI/Swagger. In NestJS, @nestjs/swagger generates docs from decorators and DTOs. I also keep Postman collections for manual testing and sharing with frontend developers.

### 6.19 What is a health check endpoint?

An endpoint like /health that tells load balancers or orchestrators whether the app is alive and ready, often checking database and Redis connectivity. In ReportPilot I added health checks plus a scheduler heartbeat to confirm scheduled jobs were still running.

### 6.20 How do you secure a public REST API?

HTTPS everywhere, authentication (JWT or API keys), authorization on every resource, input validation, rate limiting, CORS restrictions, security headers with Helmet, no sensitive data in URLs, and audit logging for important actions.

---

[← Node.js Internals](05-node-js-internals.md) · [← Roadmap index](README.md) · [NestJS →](07-nestjs.md)
