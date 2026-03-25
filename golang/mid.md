# Go - Mid-Level Developer Learning Path

This guide is for developers with a few years of programming experience who are new to Go. You know how to code, you've worked with at least one other language, and you understand basic concepts like HTTP, databases, and version control. This guide focuses on what makes Go different and how to write idiomatic Go.

Make sure you've read `intro.md` first.

---

### 1. Go Syntax Quick Reference

You'll pick up Go syntax quickly coming from another language. Here are the things that will feel different:

- **No classes** - Go has structs and methods attached to them. No inheritance, only composition via embedding.
- **Multiple return values** - Functions routinely return `(result, error)`.
- **No exceptions** - Error handling is explicit via return values.
- **Capitalization = visibility** - `Exported` (public) vs `unexported` (private).
- **`:=` for short declarations** - `name := "Alice"` declares and assigns. `var` for explicit declarations.
- **Only `for` loops** - No while, do/while. `for` covers all cases.
- **Slices over arrays** - Arrays are fixed-size and rarely used directly. Slices are dynamic.
- **Pointers exist** but are simpler than C - no pointer arithmetic, garbage collected.
- **`defer`** - Schedules a function call to run when the enclosing function returns. Used for cleanup (closing files, database connections).
- **Blank identifier `_`** - Discard values you don't need: `_, err := someFunc()`.

Spend an hour with [Go by Example](https://gobyexample.com/) and the [Tour of Go](https://go.dev/tour/) to get the syntax under your fingers. Then learn the rest by building.

**Resources:**
- [Go by Example](https://gobyexample.com/) - Skim through, focus on what's unfamiliar
- [Effective Go](https://go.dev/doc/effective_go) - How to write Go like a Go programmer

---

### 2. Type System Deep Dive

Go's type system is simpler than most but has powerful patterns worth understanding.

**Key concepts:**
- **Interfaces** - Implicitly satisfied. Any type that has the right methods satisfies the interface, no `implements` keyword. Small interfaces (1-2 methods) are idiomatic. The most important interface: `error` (just one method: `Error() string`).
- **The empty interface `any`** - Equivalent to `interface{}`. Accepts any type. Use sparingly - you lose type safety.
- **Type assertions and type switches** - Extracting the concrete type from an interface:
  ```go
  if s, ok := val.(string); ok {
      // val is a string
  }

  switch v := val.(type) {
  case string:
      // v is a string
  case int:
      // v is an int
  }
  ```
- **Embedding** - Go's replacement for inheritance. Embed a struct to "inherit" its fields and methods. Embed an interface to forward method calls.
- **Generics (Go 1.18+)** - Type parameters for functions and types. Use when the logic is identical across types. Don't overuse them - if an interface works, prefer that.

```go
// Generic function - use when logic is type-agnostic
func Filter[T any](slice []T, predicate func(T) bool) []T {
    var result []T
    for _, v := range slice {
        if predicate(v) {
            result = append(result, v)
        }
    }
    return result
}
```

**Resources:**
- [Go Blog: The Laws of Reflection](https://go.dev/blog/laws-of-reflection) - Understanding interfaces deeply
- [Go Blog: An Introduction to Generics](https://go.dev/blog/intro-generics)

---

### 3. Error Handling Patterns

Go's error handling is verbose but intentional. Once you internalize the patterns, it becomes natural.

**Key concepts:**
- **Sentinel errors** - Package-level error variables for expected conditions:
  ```go
  var ErrNotFound = errors.New("not found")
  var ErrDuplicate = errors.New("duplicate entry")
  ```
- **Custom error types** - When you need to carry additional data:
  ```go
  type ValidationError struct {
      Field   string
      Message string
  }
  func (e *ValidationError) Error() string {
      return fmt.Sprintf("%s: %s", e.Field, e.Message)
  }
  ```
- **Wrapping** - Add context as errors bubble up: `fmt.Errorf("creating user: %w", err)`. The `%w` verb wraps the original error.
- **Checking** - `errors.Is(err, ErrNotFound)` checks through the entire wrap chain. `errors.As(err, &target)` extracts a specific error type.
- **API error responses** - Build a consistent error response format for your API:
  ```go
  type APIError struct {
      Code    int    `json:"code"`
      Message string `json:"message"`
  }
  ```

**Resources:**
- [Go Blog: Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors)
- [Don't Just Check Errors, Handle Them Gracefully (Dave Cheney)](https://dave.cheney.net/2016/04/27/dont-just-check-errors-handle-them-gracefully)

---

### 4. Concurrency

Go's concurrency model is one of its biggest strengths. It's based on CSP (Communicating Sequential Processes) and makes concurrent code much more approachable.

**Key concepts:**
- **Goroutines** - Lightweight threads. `go func()` spawns one. They're cheap - you can run thousands.
- **Channels** - Typed pipes for communication between goroutines:
  - Unbuffered: sender blocks until receiver is ready (synchronization)
  - Buffered: sender blocks only when the buffer is full
- **`select`** - Like a switch for channel operations. Wait on multiple channels, act on whichever is ready first.
- **`sync.WaitGroup`** - Wait for a group of goroutines to finish.
- **`sync.Mutex`** - Protect shared state from concurrent access. Use when channels don't fit.
- **`sync.Once`** - Run something exactly once (useful for initialization).
- **When NOT to use concurrency** - Don't add goroutines just because you can. If the work is sequential or I/O-bound and a single goroutine handles it fine, keep it simple. Concurrency adds complexity.

```go
// Worker pool pattern
func processItems(items []Item, workers int) []Result {
    jobs := make(chan Item, len(items))
    results := make(chan Result, len(items))

    for w := 0; w < workers; w++ {
        go func() {
            for item := range jobs {
                results <- process(item)
            }
        }()
    }

    for _, item := range items {
        jobs <- item
    }
    close(jobs)

    var out []Result
    for range items {
        out = append(out, <-results)
    }
    return out
}
```

**Resources:**
- [Go by Example: Goroutines](https://gobyexample.com/goroutines) (and the following concurrency examples)
- [Go Blog: Go Concurrency Patterns](https://go.dev/blog/pipelines)

---

### 5. The Context Package

Context is central to Go applications. It carries deadlines, cancellation signals, and request-scoped values across API boundaries and goroutines.

**Key concepts:**
- **`context.Background()`** - The root context. Use at the top level (main, init, tests).
- **`context.WithCancel`** - Returns a context and cancel function. Calling cancel signals all goroutines watching this context.
- **`context.WithTimeout`** - Automatically cancels after a duration. Essential for database queries and HTTP calls.
- **`context.WithValue`** - Attach request-scoped data (user ID, request ID). Use sparingly - it's untyped.
- **Passing context** - By convention, `ctx context.Context` is always the first parameter. Pass it through your entire call chain: handler -> service -> repository -> database query.

```go
func (s *AssetService) GetByID(ctx context.Context, id int) (*Asset, error) {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()

    return s.repo.FindByID(ctx, id)
}
```

**Resources:**
- [Go Blog: Go Concurrency Patterns: Context](https://go.dev/blog/context)
- [Go by Example: Context](https://gobyexample.com/context)

---

### 6. HTTP Framework Choice

For routing, the two main choices are `chi` and `gin`. Both work well. We recommend `chi` for learning because it follows `net/http` conventions.

**Key concepts:**
- **chi** - Lightweight, 100% compatible with `net/http`. Handlers are standard `http.HandlerFunc`. Middleware is standard. If you learn chi, you learn the standard library.
- **gin** - More features out of the box (binding, validation, rendering). Uses its own context type (`gin.Context`). Slightly more opinionated.
- **Route groups** - Group related routes with shared middleware:
  ```go
  r.Route("/api/v1", func(r chi.Router) {
      r.Use(AuthMiddleware)
      r.Route("/assets", func(r chi.Router) {
          r.Get("/", listAssets)
          r.Post("/", createAsset)
          r.Route("/{id}", func(r chi.Router) {
              r.Get("/", getAsset)
              r.Delete("/", deleteAsset)
          })
      })
  })
  ```
- **URL parameters** - `chi.URLParam(r, "id")` for path parameters.

**Resources:**
- [chi documentation](https://github.com/go-chi/chi)
- [gin documentation](https://github.com/gin-gonic/gin)

---

### 7. Middleware Patterns

You've used middleware before. In Go, middleware is just a function that wraps an `http.Handler`.

**Key concepts:**
- **Authentication middleware** - Extract and validate JWT, attach user to context.
- **Logging middleware** - Log request method, path, status code, duration.
- **Request ID middleware** - Generate a unique ID per request, attach to context, include in logs.
- **Rate limiting** - Limit requests per client/IP (use `golang.org/x/time/rate`).
- **Panic recovery** - Catch panics in handlers, return 500 instead of crashing the server.
- **CORS** - Configure cross-origin request handling (use `go-chi/cors` or write your own).
- **Composition** - Stack middleware in order. Order matters - auth before authorization, logging wraps everything.

```go
r := chi.NewRouter()
r.Use(middleware.RequestID)
r.Use(middleware.RealIP)
r.Use(LoggingMiddleware)
r.Use(middleware.Recoverer)
r.Use(cors.Handler(cors.Options{...}))
```

**Resources:**
- [chi middleware package](https://github.com/go-chi/chi/tree/master/middleware) - Built-in middleware examples
- [Writing HTTP Middleware in Go](https://justinas.org/writing-http-middleware-in-go)

---

### 8. Clean Architecture in Go

Separation of concerns keeps your codebase maintainable as it grows. Go's implicit interfaces make clean architecture natural.

**Key concepts:**
- **Layers:**
  - **Handlers** (HTTP layer) - Parse requests, call services, write responses. No business logic.
  - **Services** (business logic) - The core of your application. No HTTP awareness, no direct database calls.
  - **Repositories** (data access) - Database queries. Returns domain types, not database rows.
- **Dependency inversion** - Services depend on repository interfaces, not concrete implementations. This makes testing easy (swap real repo for a mock).
- **Package organization within `internal/`:**
  ```
  internal/
    auth/
      handler.go      # HTTP handlers
      service.go       # Business logic
      repository.go    # Database access + interface
      models.go        # Domain types
    asset/
      handler.go
      service.go
      repository.go
      models.go
  ```
- **Wiring it together** - In `main.go` or a setup function, create concrete implementations and inject them:
  ```go
  repo := asset.NewPostgresRepository(pool)
  service := asset.NewService(repo)
  handler := asset.NewHandler(service)
  ```

**Resources:**
- [Go Project Layout](https://github.com/golang-standards/project-layout)
- [Ben Johnson: Standard Package Layout](https://www.gobeyond.dev/standard-package-layout/)

---

### 9. Dependency Injection

Go doesn't need a DI framework. Constructor injection with interfaces is the standard pattern.

**Key concepts:**
- **Constructor injection** - Accept dependencies as interface parameters in constructors:
  ```go
  type AssetService struct {
      repo AssetRepository // interface, not concrete type
  }

  func NewAssetService(repo AssetRepository) *AssetService {
      return &AssetService{repo: repo}
  }
  ```
- **Why this matters for testing** - In tests, pass a mock repository. In production, pass the real one. The service doesn't know or care.
- **Keep it simple** - Wire dependencies manually in `main.go`. For small-to-medium projects, this is clear and explicit.
- **`wire`** - Google's compile-time DI tool. Generates wiring code. Consider it only if manual wiring gets unwieldy (many dependencies).

**Resources:**
- [Go Wiki: Code Review Comments](https://go.dev/wiki/CodeReviewComments) - Idiomatic Go patterns
- [Google Wire](https://github.com/google/wire) - Only if needed

---

### 10. Database Patterns

You've worked with databases before. Here's how Go approaches them.

**Key concepts:**
- **Repository pattern** - Each domain entity gets a repository interface and implementation. The interface lives next to the service that uses it.
- **`pgx` with connection pooling** - Use `pgxpool` for production. Configure `MaxConns`, `MinConns`, and `MaxConnIdleTime`.
- **Transactions** - Use `pool.BeginTx` for operations that must be atomic:
  ```go
  tx, err := pool.Begin(ctx)
  if err != nil {
      return err
  }
  defer tx.Rollback(ctx) // no-op if committed

  // ... operations ...

  return tx.Commit(ctx)
  ```
- **`sqlc`** - Generates type-safe Go code from SQL queries. You write SQL, it generates Go functions. Excellent for teams that prefer SQL over ORMs.
- **Query builders vs raw SQL** - Raw SQL with `pgx` is idiomatic Go. Use a query builder (like `squirrel`) if you need dynamic queries (complex filtering, optional conditions).
- **Testing database code** - Use a real test database, not mocks. Testcontainers can spin up a PostgreSQL container for tests.

**Resources:**
- [sqlc documentation](https://docs.sqlc.dev/)
- [pgxpool documentation](https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool)

---

### 11. Migration Strategies

Migrations need more care than "just create tables."

**Key concepts:**
- **Additive changes** - Prefer adding columns/tables over modifying or deleting. A new nullable column is backward-compatible; renaming a column is not.
- **Data migrations** - Sometimes you need to transform existing data. Write these as separate migration steps, after the schema change.
- **Backward compatibility** - If your API is running while you migrate, the old code needs to work with both the old and new schema. Plan for this.
- **Testing migrations** - Run migrations up and down in your test setup. Make sure "down" actually reverses "up."
- **`golang-migrate`** - Supports SQL files and Go functions. CLI for manual runs, library for programmatic use.

**Resources:**
- [golang-migrate documentation](https://github.com/golang-migrate/migrate)
- [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)

---

### 12. Testing Strategies

Go's testing tooling is built-in and powerful. Coming from other languages, you'll find it refreshingly simple.

**Key concepts:**
- **Table-driven tests** - The idiomatic Go pattern. Define test cases as a slice of structs, loop through them:
  ```go
  tests := []struct {
      name    string
      input   CreateAssetRequest
      wantErr bool
  }{
      {"valid asset", CreateAssetRequest{Name: "test"}, false},
      {"empty name", CreateAssetRequest{Name: ""}, true},
  }
  ```
- **`testify`** - Adds assertions (`assert.Equal`, `assert.NoError`) and mocks. Not required but reduces boilerplate.
- **`httptest`** - Test HTTP handlers without starting a real server:
  ```go
  req := httptest.NewRequest("GET", "/assets/1", nil)
  w := httptest.NewRecorder()
  handler.GetAsset(w, req)
  assert.Equal(t, 200, w.Code)
  ```
- **Integration testing** - Use a real PostgreSQL database for repository tests. Testcontainers or a dedicated test database.
- **Race detection** - `go test -race ./...` detects data races. Run this in CI.

**Resources:**
- [Go Blog: Using Subtests and Sub-benchmarks](https://go.dev/blog/subtests)
- [testify documentation](https://github.com/stretchr/testify)

---

### 13. Configuration Management

Real applications have different configurations for different environments.

**Key concepts:**
- **`viper`** - The most popular Go config library. Reads from env vars, config files (YAML, JSON, TOML), and flags. Watches for config file changes.
- **`envconfig`** - Simpler alternative. Maps env vars directly to struct fields. Good if you only use environment variables.
- **Validation at startup** - Validate all required config values when the application starts. Fail fast with clear error messages rather than crashing later with a nil pointer.
- **Environment-specific config** - Use env vars, not separate config files per environment. The binary should be the same everywhere; only the config changes.

**Resources:**
- [viper documentation](https://github.com/spf13/viper)
- [envconfig documentation](https://github.com/kelseyhightower/envconfig)

---

### 14. Logging

Structured logging makes your logs searchable and parseable by log aggregation tools.

**Key concepts:**
- **`slog`** (Go 1.21+) - The standard library's structured logger. Use this unless you have a reason not to.
  ```go
  slog.Info("asset created",
      "asset_id", asset.ID,
      "user_id", userID,
      "duration_ms", duration.Milliseconds(),
  )
  ```
- **Log levels** - `Debug`, `Info`, `Warn`, `Error`. Use them meaningfully. Not everything is an error.
- **Structured vs unstructured** - `"user created: alice"` (hard to parse) vs `{"event": "user_created", "name": "alice"}` (machine-parseable).
- **Contextual logging** - Attach request ID and user ID to every log entry within a request. Use middleware to inject a logger with these fields into the context.
- **What NOT to log** - Passwords, tokens, personal data. Ever.

**Resources:**
- [Go Blog: Structured Logging with slog](https://go.dev/blog/slog)
- [zerolog](https://github.com/rs/zerolog) - High-performance alternative if slog doesn't fit your needs

---

### 15. API Documentation

Good API documentation is essential for anyone consuming your API.

**Key concepts:**
- **OpenAPI/Swagger** - The standard for describing REST APIs. Define endpoints, request/response schemas, authentication.
- **`swaggo/swag`** - Generates OpenAPI specs from Go annotations in your code:
  ```go
  // @Summary Get an asset
  // @Tags assets
  // @Param id path int true "Asset ID"
  // @Success 200 {object} Asset
  // @Router /assets/{id} [get]
  func (h *Handler) GetAsset(w http.ResponseWriter, r *http.Request) {
  ```
- **Keep docs in sync** - Generated docs from code annotations stay in sync automatically. Manually maintained docs drift.

**Resources:**
- [swaggo/swag documentation](https://github.com/swaggo/swag)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

---

### 16. Docker

Containerizing your Go application for consistent development and deployment.

**Key concepts:**
- **Multi-stage builds** - Compile in one stage, copy the binary to a minimal image:
  ```dockerfile
  FROM golang:1.22-alpine AS builder
  WORKDIR /app
  COPY go.mod go.sum ./
  RUN go mod download
  COPY . .
  RUN CGO_ENABLED=0 go build -o server ./cmd/api

  FROM alpine:3.19
  COPY --from=builder /app/server /server
  EXPOSE 8080
  CMD ["/server"]
  ```
- **docker-compose** - Local development with your app + PostgreSQL:
  ```yaml
  services:
    api:
      build: .
      ports: ["8080:8080"]
      depends_on: [db]
      environment:
        DATABASE_URL: postgres://user:pass@db:5432/myapp
    db:
      image: postgres:16-alpine
      environment:
        POSTGRES_USER: user
        POSTGRES_PASSWORD: pass
        POSTGRES_DB: myapp
      ports: ["5432:5432"]
  ```
- **`.dockerignore`** - Exclude unnecessary files from the build context.

**Resources:**
- [Docker: Build your Go image](https://docs.docker.com/language/golang/build-images/)
- [Docker Compose documentation](https://docs.docker.com/compose/)

---

## How to Approach the Project

You should be able to work fairly independently through the project (`project.md`). Focus on writing idiomatic Go - your mentor will review your code for Go-specific patterns and conventions.

Pay attention to:
- Error handling (wrap with context, consistent API error format)
- Interface design (small, focused interfaces)
- Project structure (handler -> service -> repository)
- Keeping things simple (resist the urge to over-abstract)

Your mentor's role is to guide you toward idiomatic Go and point out patterns you might not discover on your own. Don't just make it work - make it work the Go way.
