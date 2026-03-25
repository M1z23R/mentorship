# Go - Senior Developer Learning Path

This guide is for experienced engineers who have built and operated production systems. You'll pick up Go syntax quickly - the focus here is on Go's runtime behavior, performance characteristics, production concerns, and the patterns that distinguish production-grade Go from "it works" Go.

Make sure you've read `intro.md` first.

---

### 1. Go in 30 Minutes

You don't need a language tutorial. Here's what will feel different from what you're used to:

- **No classes, no inheritance** - Structs + methods + interfaces. Composition via embedding.
- **Errors are values** - `(result, error)` return pattern. No exceptions, no try/catch.
- **Implicit interface satisfaction** - No `implements` keyword. If the methods match, the interface is satisfied.
- **Goroutines + channels** - `go func()` spawns a lightweight thread. `chan T` for typed communication.
- **`defer`** - Schedules cleanup calls (like `finally` but attached to the enclosing function).
- **No generics until 1.18** - And the community is still conservative about using them.
- **`context.Context`** - First parameter everywhere. Carries deadlines, cancellation, and request-scoped values.
- **Capitalization = visibility** - `Exported` vs `unexported`. No keywords.
- **One binary, no runtime dependencies** - `go build` produces a statically linked binary. Deploy anywhere.

Skim [Effective Go](https://go.dev/doc/effective_go) once. Then learn by building.

**Resources:**
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/) - Quick reference when you need syntax

---

### 2. Go Runtime Internals

Understanding the runtime helps you write performant code and debug production issues.

**Key concepts:**
- **The Go scheduler** - M:N threading model. G (goroutines), M (OS threads), P (processors/logical CPUs). `GOMAXPROCS` controls how many Ps are active (defaults to number of CPU cores). Goroutines are cooperatively scheduled at certain points (channel operations, function calls, GC).
- **Garbage collector** - Tri-color mark and sweep, concurrent (runs alongside your code). GC pauses are typically sub-millisecond. Tuning via `GOGC` (controls GC frequency - higher value = less frequent GC, more memory). `GOMEMLIMIT` (Go 1.19+) sets a soft memory limit.
- **Stack management** - Goroutines start with a small stack (a few KB) that grows dynamically. This is why you can have millions of goroutines without running out of memory. The runtime copies stacks when they need to grow.
- **Preemption** - Since Go 1.14, goroutines can be preempted asynchronously (before this, a tight loop without function calls could starve other goroutines).

**Resources:**
- [The Go Scheduler (Ardan Labs)](https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part1.html) - Three-part series
- [Go GC Guide](https://tip.golang.org/doc/gc-guide)

---

### 3. Performance Profiling

Go has excellent built-in profiling tools. Know them before you need them.

**Key concepts:**
- **`pprof`** - Go's built-in profiler. CPU profiles, memory (heap) profiles, goroutine profiles, block profiles, mutex profiles. Add `net/http/pprof` to expose profiling endpoints:
  ```go
  import _ "net/http/pprof"
  // Then: go tool pprof http://localhost:8080/debug/pprof/heap
  ```
- **Benchmarks** - Write benchmarks with `testing.B`:
  ```go
  func BenchmarkCreateAsset(b *testing.B) {
      for i := 0; i < b.N; i++ {
          createAsset(testAsset)
      }
  }
  ```
  Run with `go test -bench=. -benchmem` to see allocations.
- **`go tool trace`** - Visualizes goroutine execution, GC pauses, syscalls, and scheduling over time. More detailed than pprof for understanding concurrency behavior.
- **Flame graphs** - Visualize where CPU time is spent. `go tool pprof -http=:8081 profile.pb.gz` opens an interactive web UI with flame graphs.
- **Common pitfalls** - Unnecessary allocations (slices growing, string concatenation in loops), interface boxing (interface values allocate), excessive reflection.

**Resources:**
- [Go Blog: Profiling Go Programs](https://go.dev/blog/pprof)
- [Go Blog: Diagnostics](https://go.dev/doc/diagnostics)

---

### 4. Memory Management

Go is garbage collected, but allocation patterns still matter for performance.

**Key concepts:**
- **Stack vs heap** - The compiler decides where to allocate. If a value escapes the function (returned, stored in a pointer, captured by a goroutine), it goes to the heap. Stack allocations are free; heap allocations cost GC time.
- **Escape analysis** - See what escapes with `go build -gcflags="-m"`. This tells you exactly what the compiler puts on the heap and why.
- **Reducing allocations:**
  - Pre-allocate slices when you know the size: `make([]T, 0, expectedSize)`
  - Reuse buffers with `sync.Pool`
  - Use `strings.Builder` instead of `+` for string concatenation
  - Avoid unnecessary pointer indirection
- **`sync.Pool`** - Object pool for frequently allocated/deallocated objects. Objects are recycled between GC cycles. Good for byte buffers, temporary structs in hot paths.
- **Memory ballast** - Allocate a large unused byte slice at startup to reduce GC frequency (the GC triggers based on heap growth relative to the last GC). Less relevant with `GOMEMLIMIT` (Go 1.19+), which is the preferred approach now.

**Resources:**
- [Go Blog: A Guide to the Go Garbage Collector](https://tip.golang.org/doc/gc-guide)
- [High Performance Go Workshop (Dave Cheney)](https://dave.cheney.net/high-performance-go-workshop/gophercon-2019.html)

---

### 5. Advanced Concurrency Patterns

You understand goroutines and channels from the intro. Here's how to use them in production.

**Key concepts:**
- **Fan-out/fan-in** - Distribute work across multiple goroutines, collect results into one channel.
- **Pipelines** - Chain stages where each stage is a goroutine reading from one channel and writing to another.
- **Worker pools** - Fixed number of goroutines processing jobs from a shared channel. Control concurrency without unbounded goroutine spawning.
- **Semaphore pattern** - Use a buffered channel to limit concurrency:
  ```go
  sem := make(chan struct{}, maxConcurrent)
  for _, item := range items {
      sem <- struct{}{} // acquire
      go func(item Item) {
          defer func() { <-sem }() // release
          process(item)
      }(item)
  }
  ```
- **`errgroup`** - `golang.org/x/sync/errgroup` manages a group of goroutines and returns the first error. Cancels remaining goroutines on error.
  ```go
  g, ctx := errgroup.WithContext(ctx)
  g.Go(func() error { return fetchUsers(ctx) })
  g.Go(func() error { return fetchAssets(ctx) })
  if err := g.Wait(); err != nil { ... }
  ```
- **Deadlock detection** - Go's runtime detects some deadlocks at runtime ("all goroutines are asleep - deadlock!"). For subtler deadlocks, use `go test -race` and careful design.
- **`sync/atomic`** - Lock-free operations for simple counters and flags. Faster than mutexes for trivial shared state.

**Resources:**
- [Go Blog: Go Concurrency Patterns: Pipelines](https://go.dev/blog/pipelines)
- [Go Blog: Advanced Go Concurrency Patterns](https://go.dev/blog/io2013-talk-concurrency)

---

### 6. Context Propagation and Cancellation

Context is the backbone of request lifecycle management in Go.

**Key concepts:**
- **Cancellation trees** - A parent context's cancellation propagates to all children. Cancel the root, and every database query, HTTP call, and goroutine in the request tree gets the signal.
- **Timeout hierarchies** - Set an overall request timeout, then tighter timeouts for individual operations within it. The tightest timeout wins.
- **Context values** - Request-scoped data like request ID, authenticated user, trace ID. Use typed keys to avoid collisions. Don't store business logic data in context.
  ```go
  type contextKey string
  const userKey contextKey = "user"

  func WithUser(ctx context.Context, u *User) context.Context {
      return context.WithValue(ctx, userKey, u)
  }
  func UserFromContext(ctx context.Context) (*User, bool) {
      u, ok := ctx.Value(userKey).(*User)
      return u, ok
  }
  ```
- **Context in database queries** - Always pass context to database operations. If the request is cancelled, the query should be too.
- **Context-aware goroutines** - Long-running goroutines should watch `ctx.Done()` and exit cleanly.

**Resources:**
- [Go Blog: Contexts and structs](https://go.dev/blog/context-and-structs)
- [Go Package: context](https://pkg.go.dev/context)

---

### 7. Graceful Shutdown

Production services need to shut down without dropping in-flight requests or corrupting data.

**Key concepts:**
- **Signal handling** - Listen for `SIGTERM` (container orchestrators send this) and `SIGINT` (Ctrl+C):
  ```go
  ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, syscall.SIGINT)
  defer stop()
  ```
- **`http.Server.Shutdown`** - Stops accepting new connections and waits for in-flight requests to complete (up to a deadline).
- **Shutdown ordering** - Stop accepting new work, finish in-flight work, close external connections (database, cache, message queues), then exit.
  ```go
  // 1. Stop HTTP server
  shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
  defer cancel()
  server.Shutdown(shutdownCtx)

  // 2. Close database pool
  pool.Close()

  // 3. Close other resources
  ```
- **Health check endpoints** - `/health` (is the service alive?) and `/ready` (is the service ready to accept traffic?). During shutdown, `/ready` should return 503 before the server stops.

**Resources:**
- [Go by Example: Signals](https://gobyexample.com/signals)
- [Kubernetes: Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)

---

### 8. Advanced Error Handling

Beyond the basics - error handling as a design concern.

**Key concepts:**
- **Error types as domain concepts** - Define error types that represent your domain:
  ```go
  type NotFoundError struct { Resource string; ID int }
  type ConflictError struct { Message string }
  type ValidationError struct { Errors map[string]string }
  ```
- **Error codes for API responses** - Map domain errors to HTTP status codes in one place (the HTTP layer), not scattered throughout business logic.
- **Structured error logging** - Log errors with context (what operation, what input, what user). Make errors grep-able.
- **Error handling in concurrent code** - Use `errgroup` to collect errors from goroutines. Don't let goroutine errors go unobserved.
- **Stack traces** - The standard `errors` package doesn't include stack traces. Consider `pkg/errors` or custom wrapping if you need them for debugging. Weigh the cost (allocations) vs the benefit.

**Resources:**
- [Go Blog: Error Handling and Go](https://go.dev/blog/error-handling-and-go)
- [Go Blog: Errors are Values](https://go.dev/blog/errors-are-values)

---

### 9. Security

Security should be built in from the start, not bolted on.

**Key concepts:**
- **Input validation** - Validate and sanitize all input at the API boundary. Don't trust anything from the client.
- **SQL injection** - Always use parameterized queries (`$1`, `$2`). Never concatenate user input into SQL strings. If you're using `pgx` or `sqlc`, you're safe by default.
- **Authentication best practices** - bcrypt for password hashing (with appropriate cost factor), short-lived JWTs, refresh token rotation, secure token storage.
- **Rate limiting** - `golang.org/x/time/rate` for in-process rate limiting. Consider distributed rate limiting with Redis for multi-instance deployments.
- **CORS** - Configure explicitly. Don't use `*` in production.
- **HTTPS/TLS** - Terminate TLS at the load balancer or use Go's `tls.Config` for direct TLS.
- **Secrets management** - Environment variables for simple cases, a secrets manager (Vault, AWS Secrets Manager) for production. Never commit secrets.
- **Dependency auditing** - `govulncheck` scans your dependencies for known vulnerabilities.

**Resources:**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [govulncheck](https://go.dev/blog/govulncheck)

---

### 10. Observability

You can't debug what you can't see. Build observability in from the start.

**Key concepts:**
- **The three pillars** - Logs (what happened), metrics (how much/how fast), traces (the journey of a request).
- **Structured logging** - Use `slog` with JSON output. Include request ID, user ID, operation name, duration, and error (if any) in every log.
- **Metrics** - Prometheus client (`prometheus/client_golang`). Key metrics: request count, request duration (histogram), error rate, active goroutines, database connection pool stats.
- **Distributed tracing** - OpenTelemetry for Go. Trace requests across service boundaries. Propagate trace context via HTTP headers.
- **Health endpoints** - `/health` (liveness), `/ready` (readiness). Wire them into your orchestrator.
- **Alerting** - Define SLOs. Alert on symptoms (error rate > 1%, p99 latency > 500ms), not causes.

**Resources:**
- [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)
- [Prometheus Go client](https://github.com/prometheus/client_golang)

---

### 11. Database Optimization

You know databases. Here's the Go-specific and PostgreSQL-specific lens.

**Key concepts:**
- **`EXPLAIN ANALYZE`** - Always check query plans for slow queries. Understand sequential scans vs index scans, nested loops vs hash joins.
- **Indexing strategies** - B-tree (default, good for equality and range), GIN (full-text search, JSONB), partial indexes (index a subset of rows), covering indexes (include non-key columns to avoid table lookups).
- **Connection pool tuning** - `pgxpool` settings: `MaxConns` (match your expected concurrency, not higher), `MinConns` (keep warm connections), `MaxConnIdleTime`, `MaxConnLifetime` (rotate connections to handle DNS changes, failover).
- **Batch operations** - `pgx.Batch` for sending multiple queries in one round-trip. `COPY` protocol for bulk inserts.
- **Transactions** - Understand isolation levels (Read Committed is PostgreSQL's default and usually sufficient). Be aware of serialization failures and retry logic.
- **Read replicas** - Route read-heavy queries to replicas. Manage connection pools per replica.

**Resources:**
- [Use The Index, Luke](https://use-the-index-luke.com/) - SQL indexing guide
- [pgx Batch documentation](https://pkg.go.dev/github.com/jackc/pgx/v5#Batch)

---

### 12. Caching Strategies

Caching is about trade-offs. Know when it helps and when it makes things worse.

**Key concepts:**
- **Redis integration** - Use `go-redis/redis` or `redis/rueidis`. Connection pooling is handled by the library.
- **Cache-aside pattern** - Check cache first, on miss query the database and populate cache. Simple, but beware thundering herd (use singleflight or distributed locks).
- **Cache invalidation** - The hard part. TTL-based (simple, eventually consistent), event-based (invalidate on write), or versioned keys.
- **In-memory caching** - For small, frequently accessed, rarely changing data. Use `sync.Map` or a library like `ristretto` (concurrent, with eviction policies).
- **`singleflight`** - `golang.org/x/sync/singleflight` deduplicates concurrent requests for the same key. If 100 goroutines request the same cache key simultaneously, only one hits the database.
- **When caching hurts** - Low hit rates, high cardinality data, data that changes frequently, when stale data is unacceptable. Measure before caching.

**Resources:**
- [go-redis documentation](https://github.com/redis/go-redis)
- [ristretto - A High Performance Go Cache](https://github.com/dgraph-io/ristretto)

---

### 13. CI/CD for Go

Go's toolchain makes CI straightforward.

**Key concepts:**
- **Makefile patterns** - Standard targets: `build`, `test`, `lint`, `migrate`, `run`. Capture common commands so new developers can get started quickly.
- **`golangci-lint` in CI** - Run the full linter suite in CI. Configure via `.golangci.yml`. Enable linters that catch real bugs (govet, errcheck, staticcheck) and disable noisy ones.
- **Test caching** - Go caches test results. In CI, use `go test -count=1` to disable caching if you need fresh runs.
- **Reproducible binaries** - Use `CGO_ENABLED=0` for static binaries. Embed version info with `ldflags`:
  ```bash
  go build -ldflags="-X main.version=$(git describe --tags)" ./cmd/api
  ```
- **Docker multi-stage builds** - Build in a Go image, run in a minimal image (`alpine` or `scratch`).
- **Dependency scanning** - `govulncheck` in CI to catch known vulnerabilities.

**Resources:**
- [golangci-lint configuration](https://golangci-lint.run/usage/configuration/)
- [govulncheck](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)

---

### 14. Code Generation

Go favors explicit code over runtime magic. Code generation is the idiomatic alternative to reflection.

**Key concepts:**
- **`go generate`** - A convention for running code generation tools. Add `//go:generate` comments to your code, run `go generate ./...`.
- **`sqlc`** - Write SQL queries, get type-safe Go functions. No ORM, no reflection, just generated code that matches your schema.
- **`mockgen`** - Generate mock implementations of interfaces for testing. Better than hand-writing mocks for large interfaces.
- **When to generate vs reflect** - Generation produces readable, debuggable code with no runtime cost. Reflection is flexible but slower and harder to debug. Prefer generation for stable interfaces.
- **Stringer** - `golang.org/x/tools/cmd/stringer` generates `String()` methods for enum-like constants.

**Resources:**
- [Go Blog: Generating code](https://go.dev/blog/generate)
- [sqlc documentation](https://docs.sqlc.dev/)

---

### 15. Advanced Testing

Beyond unit tests - strategies for confidence in production.

**Key concepts:**
- **Fuzz testing (Go 1.18+)** - Let the runtime generate random inputs to find edge cases:
  ```go
  func FuzzParseInput(f *testing.F) {
      f.Add("valid input")
      f.Fuzz(func(t *testing.T, input string) {
          _, err := ParseInput(input)
          if err != nil {
              return // errors are fine, panics are not
          }
      })
  }
  ```
- **Benchmark-driven optimization** - Write benchmarks first, then optimize. `go test -bench=. -benchmem -count=5` for statistically meaningful results. Use `benchstat` to compare runs.
- **Integration test suites** - Use testcontainers to spin up PostgreSQL (and other dependencies) in Docker for tests. Tests run against real infrastructure.
- **Testing concurrent code** - `go test -race` detects data races. Write stress tests that exercise concurrent paths.
- **Golden file testing** - For complex output (JSON responses, generated code), compare against a known-good "golden" file. Update with a flag: `-update`.

**Resources:**
- [Go Blog: Fuzzing is Beta Ready](https://go.dev/blog/fuzz-beta)
- [testcontainers-go](https://github.com/testcontainers/testcontainers-go)

---

### 16. Production Deployment

The last mile - getting your code running reliably in production.

**Key concepts:**
- **Container orchestration** - Understand Kubernetes basics if that's your deployment target. Liveness probes, readiness probes, resource limits, rolling updates.
- **Configuration** - Same binary everywhere, different config per environment via env vars. Validate config at startup, fail loudly.
- **Database migrations in production** - Run migrations as a separate step (init container or pre-deploy hook), not on application startup. Handle backward compatibility (deploy new code that works with both old and new schema, then migrate, then clean up).
- **Blue-green / canary deployments** - Deploy new version alongside old, shift traffic gradually. Monitor error rates and latency during rollout.
- **Feature flags** - Decouple deployment from release. Ship code behind a flag, enable it when ready. Can be as simple as a config value.

**Resources:**
- [The Twelve-Factor App](https://12factor.net/)
- [Kubernetes: Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

---

## How to Approach the Project

Work independently through the project (`project.md`). Your mentor's role is code reviewer, focused on:

- **Idiomatic Go** - Are you writing Go, or are you writing Java/Python in Go syntax?
- **Production-readiness** - Proper error handling, observability, graceful shutdown, security.
- **Simplicity** - Go rewards simplicity. If your solution feels complex, it's probably wrong.

Challenge yourself: write code that's ready to deploy. Think about what would break at 3 AM. Think about what the next developer needs to understand when they read your code six months from now.
