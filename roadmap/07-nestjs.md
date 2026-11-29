[← HTTP & REST Api Design](06-http-rest-api-design.md) · [← Roadmap index](README.md) · [Authentication & Security →](08-authentication-security.md)

# 7. NestJS

*Phase 2 · Backend Core · Topic 7 of 23  ·  **Priority:** Must know (your main framework)*

> **About:** NestJS is your strongest differentiator for Node roles. Know the request lifecycle and DI deeply; interviewers love 'guard vs interceptor vs middleware'.  
> **Focus:** Modules, controllers, providers · Dependency injection · Request lifecycle · Guards, pipes, interceptors, filters · DTO validation, config, testing

### 7.1 What is NestJS and why use it over plain Express?

NestJS is a TypeScript framework on top of Express or Fastify. It gives structure: modules, dependency injection, decorators, and built-in support for validation, testing, WebSockets and microservices. Express is flexible but every team invents its own structure; Nest makes large codebases consistent.

### 7.2 Explain modules, controllers and providers.

Controllers handle incoming requests and return responses. Providers, usually services, hold business logic and are injected where needed. Modules group related controllers and providers, and decide what to export to other modules. In ReportPilot I had 21 modules, like auth, reports, scheduler and AI.

### 7.3 What is dependency injection, and why is it useful?

Instead of a class creating its own dependencies, the framework creates and passes them in through the constructor. This makes code loosely coupled and easy to test, because in tests you can inject a mock repository or a fake LLM client.

### 7.4 What is the NestJS request lifecycle?

Middleware, then guards, then interceptors (before), then pipes, then the controller and service. On the way back, interceptors (after) run, and if anything throws, exception filters handle it.

> [!TIP]
> Memorize this order. It's asked very often.

### 7.5 Middleware vs guard vs interceptor vs pipe vs filter?

Middleware: runs first, like logging or request IDs. Guard: decides if the request may continue, used for auth and roles. Pipe: validates and transforms input. Interceptor: wraps the handler, for logging timing, transforming responses or caching. Filter: catches exceptions and formats the error response.

### 7.6 How did you implement JWT authentication in NestJS?

A login endpoint validates credentials and signs a JWT with the user ID, role and tenant ID. A guard, using Passport's JWT strategy, verifies the token on protected routes and attaches the user to the request. A roles guard with a custom @Roles decorator checks permissions.

### 7.7 How do you validate request data?

Create DTO classes with class-validator decorators like @IsEmail and @IsString, and enable a global ValidationPipe with whitelist and forbidNonWhitelisted so unknown fields are rejected. transform: true converts types, for example query strings to numbers.

### 7.8 What are provider scopes?

Default is singleton: one instance for the whole app, which is fastest. Request scope creates a new instance per request, useful for per-request tenant context but slower, since it cascades to everything that depends on it. Transient gives each consumer its own instance.

### 7.9 How do you create a custom decorator?

Use createParamDecorator to pull something from the request, for example @CurrentUser() that returns request.user. Or use SetMetadata for things like @Roles('admin'), which a guard reads with the Reflector.

### 7.10 How do modules share providers?

A module lists the provider in exports, and the consuming module imports that module. A @Global() module is available everywhere, but I use it sparingly, for things like config or a database module.

### 7.11 What is a circular dependency and how do you fix it?

When module A needs B and B needs A. forwardRef() is a quick fix, but the better solution is usually to move shared logic into a third module or use events so the modules don't depend on each other.

### 7.12 How do you handle configuration in NestJS?

@nestjs/config with a .env file in development and real environment variables in production. I validate the config at startup with a schema, so the app crashes immediately if a required secret is missing instead of failing later.

### 7.13 How do you schedule jobs in NestJS?

@nestjs/schedule with @Cron for simple jobs. For ReportPilot I built a timezone-aware scheduler, since users want reports at their local time, with retries on failure and a heartbeat to detect if the scheduler stopped. With multiple instances, you need a lock or a queue so a job doesn't run twice.

### 7.14 How do you write unit tests for a Nest service?

Use Test.createTestingModule, provide the service and replace its dependencies with mocks via useValue. Then call methods and assert results and mock calls with Jest. For e2e tests, boot the app and call endpoints with supertest.

### 7.15 How do you implement a global exception filter?

Create a class with @Catch() that implements ExceptionFilter, map known errors (like Prisma's unique violation to 409) and unknown ones to 500, log with a request ID, and return a consistent JSON shape. Register it with app.useGlobalFilters.

### 7.16 How would you implement multi-tenancy in NestJS?

Put the tenant ID in the JWT. A guard or middleware extracts it into the request context. Every query is scoped by tenantId, ideally enforced in a repository or base service so developers can't forget it. Add indexes that start with tenantId. That's how we kept institutions' data separate at OneKampas.

### 7.17 How do you add caching to a Nest endpoint?

Use CacheModule with a Redis store and the CacheInterceptor for simple GET caching, or call the cache manually in the service for more control. Manual is better when you need custom keys, per-tenant keys or invalidation on writes.

### 7.18 How do Nest microservices or messaging work?

Nest has transports for RabbitMQ, Kafka, Redis and more. You use @MessagePattern for request-response or @EventPattern for fire-and-forget events, and ClientProxy to send. For my notification pipeline the API published an event and a consumer sent it through Firebase.

### 7.19 What are lifecycle hooks?

onModuleInit and onApplicationBootstrap for startup work like connecting or warming caches, and onModuleDestroy, beforeApplicationShutdown and onApplicationShutdown for cleanup like closing connections. Call enableShutdownHooks to receive these on SIGTERM.

### 7.20 How did you structure a large Nest project like ReportPilot?

Feature-based modules (auth, meta-ads, sheets, reports, ai, scheduler, audit), each with controller, service, DTOs and tests. Cross-cutting concerns like logging, metrics, rate limiting and error handling live in a common module as interceptors, guards and filters. Prisma is wrapped in a database module.

---

[← HTTP & REST Api Design](06-http-rest-api-design.md) · [← Roadmap index](README.md) · [Authentication & Security →](08-authentication-security.md)
