# Node.js - Senior Developer Learning Path

This learning path is for experienced engineers. You know how to design systems, write clean code, and ship production software. TypeScript will feel familiar quickly. The focus here is on Node.js-specific runtime behavior, performance characteristics, and production concerns that differ from other platforms.

Read the [Introduction](./intro.md) first.

---

### 1. TypeScript + Node in 30 Minutes

You have used typed languages before. Here is what you need to know to be productive in TypeScript immediately.

**Key concepts to learn:**

- Rapid setup: `tsconfig.json` with `strict: true`, `target: "ES2022"`, `module: "NodeNext"`, `moduleResolution: "NodeNext"`. Install `typescript`, `ts-node` or `tsx`, and `@types/node`.
- Key differences from other typed languages: structural typing (not nominal), type inference is aggressive (let the compiler work), union types are idiomatic (not an anti-pattern), `null` and `undefined` are distinct types.
- Node-specific types: `Buffer` (binary data), `Readable`/`Writable`/`Transform` streams, `EventEmitter`, `NodeJS.Timer`.
- tsconfig options that matter: `strict` (non-negotiable), `esModuleInterop` (cleaner imports), `skipLibCheck` (faster compilation), `resolveJsonModule` (import JSON files), `outDir` and `rootDir` for build output.
- Type the things that matter, do not over-type: function signatures, API boundaries, shared interfaces. Do not manually annotate every variable when TypeScript can infer it.

**Resources:**

- TypeScript for Java/C# Programmers -- https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html
- TypeScript Handbook -- https://www.typescriptlang.org/docs/handbook/

---

### 2. Node.js Internals

Understanding the runtime is what separates someone who writes Node.js code from someone who writes performant, debuggable Node.js code.

**Key concepts to learn:**

- V8 engine: JIT (Just-In-Time) compilation (code starts interpreted, hot paths are compiled to machine code), hidden classes (V8 optimizes property access by creating internal classes for object shapes -- inconsistent object shapes cause deoptimization), inline caching (V8 caches property lookup results at call sites).
- libuv: the cross-platform library that provides Node's event loop and async I/O. It manages a thread pool (default size 4, configurable via `UV_THREADPOOL_SIZE`) for operations that cannot be done asynchronously at the OS level (DNS lookups, file system operations). Network I/O uses OS-level async primitives (epoll on Linux, kqueue on macOS).
- Event loop deep dive: understand each phase (timers, pending callbacks, poll, check, close), the microtask queue (`Promise.then`, `queueMicrotask`) which drains between every phase, and starvation risks (a flood of microtasks prevents the event loop from advancing to the next phase).
- `process.nextTick` vs `setImmediate` vs `queueMicrotask`: `process.nextTick` fires before any I/O and before microtasks (it has its own queue), `queueMicrotask` fires after the current task but before I/O (microtask queue), `setImmediate` fires in the check phase (after I/O). `process.nextTick` can starve I/O if used recursively.

**Resources:**

- Node.js Event Loop Documentation -- https://nodejs.org/en/guides/event-loop-timers-and-nexttick
- "Node.js Design Patterns" by Casciaro and Mammino, Chapter 1-3 -- Deep coverage of the reactor pattern, event loop, and async patterns.

---

### 3. Performance Profiling

You need to know how to find performance problems, not just suspect them.

**Key concepts to learn:**

- `--inspect` and Chrome DevTools: start Node.js with `--inspect` or `--inspect-brk`, open `chrome://inspect`, and you get a full debugger, CPU profiler, and memory inspector. This is your primary tool.
- CPU profiling: record a CPU profile to see where time is being spent. Look for wide bars (long-running synchronous operations) and unexpected function calls. Flame charts visualize call stacks over time.
- Heap snapshots: capture the state of memory at a point in time. Compare two snapshots to find what is growing. Look for objects that should have been garbage collected but are retained.
- `clinic.js`: a suite of tools. `clinic doctor` gives a high-level health check (event loop delay, active handles, CPU usage, memory). `clinic flame` generates flame graphs. `clinic bubbleprof` visualizes async operations and latency.
- Identifying event loop blocking: if the event loop is delayed, I/O is delayed, and your application becomes slow even under moderate load. Use `monitorEventLoopDelay()` from `perf_hooks` to detect this in production.
- `perf_hooks`: the built-in performance measurement API. `performance.mark()`, `performance.measure()`, and `PerformanceObserver` for custom instrumentation.

**Resources:**

- Node.js Debugging Guide -- https://nodejs.org/en/guides/debugging-getting-started
- clinic.js -- https://clinicjs.org/

---

### 4. Memory Management

Memory leaks in Node.js are common and pernicious. They happen slowly and crash the application hours or days later.

**Key concepts to learn:**

- V8 memory model: **new space** (small, frequently collected, where new objects are allocated) and **old space** (larger, less frequently collected, where objects that survive multiple new space collections are promoted).
- Garbage collection: **Scavenge** (fast, collects new space, uses a copying algorithm), **Mark-Sweep** (marks reachable objects, sweeps unreachable ones in old space), **Mark-Compact** (like Mark-Sweep but also compacts memory to reduce fragmentation). GC pauses your application -- large old space collections can cause noticeable latency spikes.
- Common memory leak patterns:
  - Event listener leaks: adding listeners without removing them. Each listener retains a reference to its closure's scope.
  - Closure leaks: a closure retaining a reference to a large object that is no longer needed.
  - Global variable accumulation: accidentally storing data in module-level or global scope that grows over time (caches without eviction, growing arrays).
  - Forgotten timers: `setInterval` callbacks that are never cleared.
- Heap snapshot comparison: take a snapshot, perform some operations, take another snapshot. Diff them. Objects that appear in the second but not the first (and should not exist) are leaking.
- `--max-old-space-size`: set the maximum old space size. Default is roughly 1.5-2 GB depending on the platform. Set this based on your container's memory limit (leave room for stack, buffers, and native code).

**Resources:**

- V8 Memory Management -- https://v8.dev/blog/trash-talk
- Node.js Memory Leak Debugging -- https://nodejs.org/en/guides/diagnostics/memory/using-heap-snapshot

---

### 5. Cluster Mode and Worker Threads

Node.js is single-threaded, but your server probably has multiple cores.

**Key concepts to learn:**

- `cluster` module: the master process forks worker processes (one per core). Each worker is a full Node.js instance with its own event loop and memory. The master distributes incoming connections across workers. Workers do not share memory. If one crashes, the master can restart it.
- `worker_threads`: threads within a single process. Workers share memory (via `SharedArrayBuffer`) and communicate via message passing. Use this for CPU-intensive work (parsing large files, image processing, heavy computation) that would block the event loop.
- When to use which: `cluster` for horizontal scaling of your HTTP server across cores. `worker_threads` for offloading CPU-intensive tasks from the main thread. They solve different problems.
- PM2: a process manager that handles clustering, monitoring, log management, and graceful restarts. Easier than managing clusters manually. Use it in production if you are not using container orchestration.
- Graceful restart strategies: when deploying, restart workers one at a time (rolling restart). Each worker finishes its in-flight requests before shutting down. This achieves zero-downtime deploys at the process level.

**Resources:**

- Node.js Cluster Documentation -- https://nodejs.org/api/cluster.html
- Node.js Worker Threads Documentation -- https://nodejs.org/api/worker_threads.html

---

### 6. Advanced TypeScript Patterns

TypeScript's type system is Turing-complete. These patterns are useful for building robust library-level and framework-level code.

**Key concepts to learn:**

- Conditional types: `T extends U ? X : Y`. Used to create types that depend on other types.
- Mapped types: transform properties of an existing type. `{ [K in keyof T]: ... }`.
- Template literal types: `type Route = \`/api/${string}\``. String manipulation at the type level.
- Type-level programming: combining conditional types, mapped types, and inference to compute types. Useful for typing middleware chains, route parameters, and query builders.
- Branded types (nominal typing): TypeScript uses structural typing, but sometimes you want `UserId` and `PostId` to be incompatible even though both are `string`. Branded types use an intersection with a phantom property to achieve this: `type UserId = string & { __brand: 'UserId' }`.
- Builder patterns with types: each method on a builder returns a more specific type, so TypeScript knows which methods are available based on the builder's state.
- Inferring types from runtime values: `as const` assertions, `typeof` on runtime objects, and `satisfies` operator for validating types without widening.

**Resources:**

- TypeScript: Type Manipulation -- https://www.typescriptlang.org/docs/handbook/2/types-from-types.html
- Total TypeScript -- https://www.totaltypescript.com/

---

### 7. Microservice Architecture

Your project will evolve into multiple services. Here is how inter-service communication works in the Node.js ecosystem.

**Key concepts to learn:**

- Service decomposition: when and how to split a monolith. Split along domain boundaries, not technical layers. A "user service" and "payment service" make sense. A "database service" and "validation service" do not.
- Inter-service communication:
  - **Synchronous (HTTP):** simple, familiar, but creates tight coupling and cascading failures.
  - **Asynchronous (message queues):** decoupled, resilient, but adds complexity (eventual consistency, message ordering, idempotency).
- Message brokers: **RabbitMQ** (feature-rich, routing, dead letter queues, acknowledgments), **Redis Pub/Sub** (lightweight, no persistence, good for ephemeral events), **BullMQ** (Redis-based job queue, retries, delayed jobs, rate limiting -- a common choice for Node.js background jobs).
- Event-driven architecture: services emit events when something happens. Other services react to those events. The emitter does not know or care who is listening.
- Saga pattern: managing distributed transactions. When an operation spans multiple services, a saga coordinates the steps and compensating actions if a step fails. Choreography (each service listens and reacts) vs orchestration (a central coordinator manages the flow).
- API gateway pattern: a single entry point that routes requests to the appropriate service, handles cross-cutting concerns (auth, rate limiting, logging), and aggregates responses.

**Resources:**

- "Building Microservices" by Sam Newman (book) -- The definitive guide on microservice architecture.
- BullMQ Documentation -- https://docs.bullmq.io/

---

### 8. Security Hardening

You know security matters. Here are the Node.js-specific concerns.

**Key concepts to learn:**

- OWASP top 10 for Node.js: injection, broken authentication, sensitive data exposure, XML external entities (less common in Node but possible), broken access control, security misconfiguration, XSS, insecure deserialization, vulnerable dependencies, insufficient logging.
- `helmet` middleware: sets security-related HTTP headers (Content-Security-Policy, X-Content-Type-Options, X-Frame-Options, etc.). One line of code, meaningful security improvement.
- Rate limiting: `express-rate-limit` or Nest's `@nestjs/throttler`. Protect against brute force and abuse. Configure per-endpoint limits for sensitive operations (login, signup, password reset).
- Input sanitization: beyond validation. Strip HTML, escape special characters, prevent NoSQL injection if applicable.
- SQL injection prevention: ORMs use parameterized queries by default. The risk comes from raw queries. Never interpolate user input into SQL strings.
- CORS configuration: understand what CORS does (browser-enforced same-origin policy) and configure it deliberately. Do not use `cors({ origin: '*' })` in production.
- Dependency auditing: `npm audit` scans your dependency tree for known vulnerabilities. Run it in CI. Keep dependencies updated.
- Secrets management: never store secrets in code or `.env` files in production. Use environment variables injected by your deployment platform, or a secrets manager (AWS Secrets Manager, HashiCorp Vault).

**Resources:**

- OWASP Node.js Security Cheat Sheet -- https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html
- helmet Documentation -- https://helmetjs.github.io/

---

### 9. Observability

If you cannot observe it, you cannot operate it. Build observability in from the start, not as an afterthought.

**Key concepts to learn:**

- Structured logging: use `pino` (performance-focused, JSON output) or `winston` (more configurable). Every log entry should be a JSON object with at least: timestamp, level, message, correlation ID, and relevant context.
- Metrics with Prometheus: use `prom-client` to expose metrics (request count, request duration histogram, active connections, event loop lag, memory usage). Expose a `/metrics` endpoint for Prometheus to scrape.
- Distributed tracing with OpenTelemetry: propagate trace context across service boundaries. Each request gets a trace ID. Each operation within a service gets a span. Traces show the full journey of a request across all services, including timing.
- Health check and readiness endpoints: `/health` (is the process running?) and `/ready` (is it ready to accept traffic? Are database connections established?). Load balancers and orchestrators use these.
- Alerting strategies: alert on symptoms (high error rate, high latency), not causes (high CPU, high memory). Alerts should be actionable. If receiving an alert does not require immediate action, it should be a dashboard metric, not an alert.
- Build observable services from the start: add logging middleware, metrics middleware, and health endpoints to every service on day one. Retrofitting observability is painful.

**Resources:**

- OpenTelemetry for Node.js -- https://opentelemetry.io/docs/languages/js/
- prom-client Documentation -- https://github.com/siimon/prom-client

---

### 10. Database Optimization

PostgreSQL is powerful. Knowing how to use that power through an ORM requires understanding what is happening underneath.

**Key concepts to learn:**

- `EXPLAIN ANALYZE`: run it on your queries to see the execution plan. Look for sequential scans on large tables (missing index), nested loop joins on large datasets (consider hash joins), and high actual vs estimated rows (stale statistics -- run `ANALYZE`).
- Indexing strategies: **B-tree** (default, good for equality and range queries), **GIN** (Generalized Inverted Index, good for full-text search and JSONB), **partial indexes** (index a subset of rows, e.g., `CREATE INDEX ON orders (user_id) WHERE status = 'active'`).
- Connection pool tuning: your ORM's connection pool size should be less than PostgreSQL's `max_connections`. A common formula: `pool_size = (core_count * 2) + effective_spindle_count`. For SSDs, start with `(cores * 2) + 1`. Too many connections cause context switching overhead on the database.
- Read replicas: route read-heavy queries to replicas, writes to the primary. The ORM or a connection proxy handles this. Be aware of replication lag.
- Query optimization through the ORM: understand what SQL your ORM generates. Use `select` to limit columns, `where` to limit rows, `include`/`join` deliberately (not eagerly by default).
- N+1 problem detection: fetching a list of entities and then making one query per entity to load a relation. The ORM should load relations in a single query (eager loading or batch loading). Watch your query logs.
- Batch operations: inserting 1000 rows one at a time is 1000 queries. Use bulk insert (`INSERT INTO ... VALUES (...), (...), (...)` or the ORM's `createMany`).

**Resources:**

- PostgreSQL Performance Tips -- https://www.postgresql.org/docs/current/performance-tips.html
- Use The Index, Luke -- https://use-the-index-luke.com/

---

### 11. Caching Strategies

Caching is a powerful optimization that introduces its own class of problems. Use it deliberately.

**Key concepts to learn:**

- Redis integration: `ioredis` is the recommended Redis client for Node.js. Supports clustering, sentinels, Lua scripting, and pipelines.
- Cache-aside pattern: the application checks the cache first. On a cache miss, it queries the database, stores the result in the cache, and returns it. Subsequent requests hit the cache. This is the most common and simplest pattern.
- Cache invalidation: the hardest problem in caching. Strategies: TTL (time-to-live, simple but allows stale data), write-through (update cache on every write, consistent but adds write latency), event-based invalidation (invalidate on relevant events, most complex but most precise).
- In-memory caching: `node-cache` or an LRU cache for data that is expensive to compute but small enough to fit in process memory. Faster than Redis (no network hop) but not shared across instances.
- HTTP caching headers: `Cache-Control`, `ETag`, `Last-Modified`. Let clients and CDNs cache responses. Reduces server load without any server-side caching infrastructure.
- When caching causes more problems than it solves: stale data bugs that are hard to reproduce, cache stampede (many concurrent requests on a cache miss), increased complexity, memory pressure. If the database query takes 5ms and is called 10 times per second, you probably do not need a cache.

**Resources:**

- ioredis Documentation -- https://github.com/redis/ioredis
- Redis Caching Patterns -- https://redis.io/docs/latest/develop/use/client-side-caching/

---

### 12. CI/CD for Node.js

You know CI/CD. Here are the Node.js-specific considerations.

**Key concepts to learn:**

- Build pipeline design: install dependencies, lint, type-check (`tsc --noEmit`), run tests (unit then integration), build (compile TypeScript), security scan, publish artifact (Docker image).
- TypeScript compilation strategies: `tsc` for type checking, `esbuild` or `swc` for fast bundling (10-100x faster than `tsc` for compilation, but no type checking -- use both).
- Test parallelization: Jest runs test files in parallel by default. Integration tests that share a database need isolation (separate schemas, transaction rollback, or dedicated containers).
- Docker layer caching: order Dockerfile instructions from least-frequently-changed to most-frequently-changed. `COPY package*.json` and `RUN npm ci` before `COPY . .` so dependency installation is cached when only source code changes.
- Dependency caching: cache `node_modules` or the npm/pnpm cache directory in CI. Saves minutes on every build.
- Security scanning in CI: `npm audit` for dependency vulnerabilities, `snyk` or `trivy` for container image scanning, `eslint-plugin-security` for code-level issues.
- Deployment strategies: blue-green (two identical environments, switch traffic), canary (route a percentage of traffic to the new version), rolling (update instances one at a time).

**Resources:**

- GitHub Actions: Node.js Workflow -- https://docs.github.com/en/actions/guides/building-and-testing-nodejs
- esbuild Documentation -- https://esbuild.github.io/

---

### 13. Advanced Testing

Beyond unit and integration tests. Testing for production-readiness.

**Key concepts to learn:**

- Contract testing (Pact): verify that a service's API contract matches what its consumers expect. Prevents breaking changes from reaching production. The consumer defines expectations, the provider verifies against them.
- Load testing (k6, Artillery): simulate concurrent users hitting your API. Identify at what load your application degrades, where the bottleneck is (CPU, memory, database connections, event loop), and what breaks first. Run this against production-like infrastructure, not your laptop.
- Mutation testing (Stryker): mutates your source code (changes `>` to `<`, removes function calls, etc.) and runs your tests. If the tests still pass, they are not catching the behavior they claim to test. A quality check for your test suite.
- Testing event-driven systems: message queues and event emitters are harder to test than request/response. Use in-memory message brokers in tests, assert on published events, test event handlers in isolation.
- Testing with real infrastructure (testcontainers): spin up Docker containers (PostgreSQL, Redis, RabbitMQ) in your tests. Slow but catches integration issues that mocks hide. Use for integration and e2e tests, not unit tests.
- Snapshot testing: capture the output of a function or component and compare it to a stored snapshot. Useful for detecting unexpected changes in API responses or serialization. Overused, it becomes brittle -- use it deliberately.

**Resources:**

- Pact Documentation -- https://docs.pact.io/
- k6 Documentation -- https://k6.io/docs/

---

### 14. Graceful Shutdown

In production, your application will be stopped regularly (deployments, scaling, maintenance). How it stops matters.

**Key concepts to learn:**

- Signal handling: listen for `SIGTERM` (sent by orchestrators for graceful shutdown) and `SIGINT` (Ctrl+C). When received, start the shutdown sequence.
- Draining HTTP connections: stop accepting new connections. Wait for in-flight requests to complete (with a timeout). Then close the server.
- Closing database pools: close all database connections cleanly. This returns connections to the pool and ensures no queries are mid-execution.
- Completing in-flight jobs: if your application processes background jobs (from a queue), stop accepting new jobs and finish the current ones before shutting down.
- Shutdown ordering: stop accepting traffic first, then wait for in-flight work, then close external connections (database, Redis, message broker). The reverse of startup order.
- Health check coordination with load balancers: when shutdown begins, the health check endpoint should start returning unhealthy. The load balancer stops routing traffic to this instance. After a grace period (to allow in-flight health checks to propagate), begin the shutdown sequence.

**Resources:**

- Node.js Process Signal Events -- https://nodejs.org/api/process.html#signal-events
- Kubernetes: Container Lifecycle Hooks -- https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/

---

### 15. Production Deployment

Bringing everything together. What does production-ready look like for a Node.js application?

**Key concepts to learn:**

- Container orchestration awareness: understand how Kubernetes (or your orchestrator) manages your containers. Health probes, resource limits, replica counts, rolling updates. You do not need to be a Kubernetes expert, but you need to understand how your application fits into the orchestration model.
- Environment configuration: configuration injected via environment variables. No `.env` files in production. Validate all required configuration at startup -- fail fast if something is missing.
- Zero-downtime deployments: rolling updates (replace instances one at a time), readiness probes (do not route traffic until the new instance is ready), graceful shutdown (drain old instances before stopping them).
- Database migration strategies in production: run migrations before deploying new code (not as part of application startup). Ensure migrations are backwards-compatible so the old code continues to work while migrations are running. Use the expand-and-contract pattern for breaking changes.
- Feature flags: decouple deployment from release. Deploy code behind a flag, enable it for a percentage of users, monitor, and gradually roll out. This reduces deployment risk and enables rapid iteration.
- Monitoring and alerting: Prometheus metrics for performance, structured logs for debugging, distributed traces for request flow, alerts for anomalies. Define SLIs (Service Level Indicators) and SLOs (Service Level Objectives) for your service.

**Resources:**

- 12-Factor App -- https://12factor.net/
- "Site Reliability Engineering" by Google (book) -- The reference for production operations. Available free online at https://sre.google/sre-book/table-of-contents/

---

## How to Approach the Project

Work independently. Your mentor is a code reviewer focused on production-readiness and Node.js-specific patterns.

Think about:
- What would break under load?
- What would make debugging hard at 3 AM?
- What would make the next developer's life easier?
- What happens when the network is unreliable?
- What happens when the database is slow?
- What happens when this service is restarted mid-operation?

Your code should answer these questions before your mentor asks them.
