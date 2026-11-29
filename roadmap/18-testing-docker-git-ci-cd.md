[← System Design (SDE-1 Level)](17-system-design-sde-1-level.md) · [← Roadmap index](README.md) · [LLMs, RAG & Vector Search →](19-llms-rag-vector-search.md)

# 18. Testing, Docker, Git & CI/CD

*Phase 4 · Scale & Reliability · Topic 18 of 23  ·  **Priority:** Medium-High*

> **About:** You claim 130 tests in ReportPilot and 580+ tests on real PostgreSQL in CI. Expect 'how do you test?', mocking, and Docker basics.  
> **Focus:** Unit vs integration vs e2e · Jest mocking · Testing against a real DB · Docker images, compose · Git workflow, GitHub Actions

### 18.1 Unit vs integration vs end-to-end tests?

Unit tests check one function or class with dependencies mocked; fast and many. Integration tests check pieces working together, like a service with a real database. End-to-end tests hit the API like a real client. The testing pyramid says many unit tests, fewer integration tests, and a few e2e tests.

### 18.2 Why did you test against a real PostgreSQL in CI?

Mocks can't catch real database behaviour: constraints, transactions, unique violations and concurrency. My Agent Recovery Platform's whole point was preventing duplicate writes, so I needed tests that prove it on a real database. GitHub Actions starts a Postgres service container for the test run.

### 18.3 How do you mock in Jest?

jest.fn() for a mock function, jest.spyOn to watch or replace a method, and jest.mock to replace a module. In NestJS tests, I provide mocks with useValue in the testing module. Then assert with toHaveBeenCalledWith and set returns with mockResolvedValue.

### 18.4 How do you test code that calls an LLM?

Don't call the real LLM in unit tests: it's slow, costly and non-deterministic. Mock the provider client and test your logic around it: prompt building, parsing, schema validation, fallbacks and what happens on malformed output. Separately, keep an evaluation set of real questions to measure quality, like the test set I used for answer relevance.

### 18.5 What makes a good test?

It's fast, independent, repeatable, and tests behaviour rather than implementation details. Clear naming like 'returns 409 when email already exists'. Follow arrange, act, assert, and cover edge cases and failure paths, not only the happy path.

### 18.6 What is TDD?

Test-driven development: write a failing test, write the minimum code to pass, then refactor. It forces clear requirements and good design. I use it most for tricky logic, like retry policies or rate limits.

### 18.7 What is code coverage, and is 100% the goal?

Coverage is the percentage of code run by tests. It's useful to find untested areas, but 100% isn't the goal: you can cover lines without asserting anything useful. Focus on critical paths and business logic.

### 18.8 What is Docker?

Docker packages an app with its runtime and dependencies into an image, and runs it as an isolated container. It removes 'works on my machine' problems because every environment runs the same image.

### 18.9 Image vs container?

An image is a read-only template built from a Dockerfile. A container is a running instance of an image. You can run many containers from one image.

### 18.10 Walk me through a Dockerfile for a Node app.

Start FROM a slim Node image, set WORKDIR, COPY package files first and run npm ci, so that layer is cached. Then copy the source and build. Use a multi-stage build so the final image only has production dependencies and compiled code. Run as a non-root user and set the CMD.

### 18.11 What is Docker Compose?

A tool to define and run multiple containers with one YAML file, such as the API, PostgreSQL, Redis and RabbitMQ. One docker compose up starts the whole local environment with networking between services.

### 18.12 What is CI/CD?

Continuous integration means every push is automatically built and tested. Continuous delivery or deployment means passing builds are automatically prepared for release or deployed. It catches bugs early and makes releases routine.

### 18.13 Describe your GitHub Actions pipeline.

On push and pull requests: check out code, set up Node, install with npm ci using a cache, run lint and type check, start a Postgres service, run migrations, then run the test suite. Failing steps block the merge. Secrets come from GitHub Actions secrets.

### 18.14 git merge vs git rebase?

Merge combines branches with a merge commit and keeps history as it happened. Rebase replays your commits on top of another branch for a straight history. Never rebase shared branches others are working on.

### 18.15 What branching strategy have you used?

Feature branches off main, small pull requests with review, CI must pass, then merge. Releases are tagged. This is close to GitHub Flow, which suits continuous delivery.

### 18.16 How do you resolve a merge conflict?

Pull the latest target branch, open the conflicting files, decide which changes to keep by understanding both sides, remove conflict markers, run tests, and commit. If unsure about the other change, ask its author.

### 18.17 git reset vs git revert?

reset moves the branch pointer back and can discard commits; fine locally, dangerous on shared branches. revert creates a new commit that undoes an earlier one, so it's safe for shared history.

### 18.18 How do you handle environment-specific configuration in deployments?

Same image for every environment, with configuration injected through environment variables or a secrets manager. Validate config on startup. Never bake secrets into images.

### 18.19 What is a zero-downtime deployment?

Deploying without users noticing. Rolling deploys replace instances gradually, and blue-green runs the new version alongside the old one and switches traffic. You need health checks, graceful shutdown and backward-compatible database migrations.

### 18.20 How do you make database migrations safe in production?

Make changes backward compatible: add columns as nullable first, deploy code that writes to both, backfill, then remove old columns in a later release. Avoid long locks on big tables, and test migrations in CI.

---

[← System Design (SDE-1 Level)](17-system-design-sde-1-level.md) · [← Roadmap index](README.md) · [LLMs, RAG & Vector Search →](19-llms-rag-vector-search.md)
