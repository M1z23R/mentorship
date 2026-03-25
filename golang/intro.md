# Go - Introduction

This guide is for everyone, regardless of experience level. Before diving into the level-specific learning paths, read through this to understand what Go is, how it thinks, and how to set up your environment.

---

## What is Go?

Go (often called Golang) is a statically typed, compiled programming language created at Google in 2009 by Robert Griesemer, Rob Pike, and Ken Thompson. It was born out of frustration with the existing tools for building large-scale software at Google - slow builds, uncontrolled dependencies, hard-to-read code, and the difficulty of writing concurrent programs.

Go was designed to be simple, fast to compile, and easy to read. It deliberately leaves out features that other languages consider essential (like inheritance, exceptions, and - until version 1.18 - generics) because the designers believed those features often create more complexity than they solve.

**Resources:**
- [A Tour of Go](https://go.dev/tour/) - Official interactive tutorial
- [Go by Example](https://gobyexample.com/) - Practical annotated examples
- [Effective Go](https://go.dev/doc/effective_go) - Official guide to writing idiomatic Go

---

## Philosophy

Go's design philosophy can be summarized in a few principles:

**Simplicity and readability first.** Go code should be easy to read, even if that means it's slightly more verbose to write. There's usually one obvious way to do something, and the language actively discourages cleverness.

**Explicit over implicit.** Errors are returned as values, not thrown as exceptions. Types are checked at compile time. If something can fail, the function signature tells you. There's no magic happening behind the scenes.

**Less is more.** Go has a small language specification. There are no classes, no inheritance, no method overloading, no default parameters, and no ternary operator. This isn't a limitation - it's a design choice. Every feature that was left out was left out intentionally.

**Composition over inheritance.** Instead of class hierarchies, Go uses struct embedding and interfaces to build complex behavior from simple pieces. You compose types together rather than inheriting from parent types.

**If it compiles, it's probably close to working.** Go's strict type system, mandatory error handling, and disallowing unused imports/variables means that a lot of common bugs are caught at compile time.

---

## Tooling Setup

### Installation

Download and install Go from [go.dev/dl](https://go.dev/dl/). Verify your installation:

```bash
go version
```

### Go Modules

Go modules are the standard way to manage dependencies. Every Go project starts with:

```bash
go mod init github.com/yourname/projectname
```

This creates a `go.mod` file that tracks your dependencies.

### Essential Commands

| Command | Purpose |
|---------|---------|
| `go mod init` | Initialize a new module |
| `go mod tidy` | Add missing and remove unused dependencies |
| `go build` | Compile the project |
| `go run .` | Compile and run in one step |
| `go test ./...` | Run all tests |
| `go fmt ./...` | Format all code (non-negotiable - always format your code) |
| `go vet ./...` | Report suspicious constructs (potential bugs) |

### Linting

Install `golangci-lint` for comprehensive code analysis. It bundles dozens of linters into one tool:

```bash
# Install
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Run
golangci-lint run ./...
```

---

## Key Idioms

### Error Handling

Go doesn't have try/catch. Functions that can fail return an error as their last return value:

```go
file, err := os.Open("data.json")
if err != nil {
    return fmt.Errorf("opening data file: %w", err)
}
```

This is the most common pattern in Go. You'll write `if err != nil` hundreds of times. Embrace it - explicit error handling makes code more predictable and debuggable.

### Zero Values

Every type in Go has a default value (its "zero value"). Numbers are `0`, strings are `""`, booleans are `false`, pointers and slices are `nil`. This means you never have uninitialized variables - they always have a predictable starting state.

### Interfaces

Interfaces in Go are satisfied implicitly. You don't declare that a type "implements" an interface - if it has the right methods, it satisfies the interface automatically:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

// Any type with a Read method automatically satisfies Reader.
// No "implements" keyword needed.
```

This makes Go interfaces incredibly flexible and allows for loose coupling between packages.

### Exported vs Unexported

Go uses capitalization instead of keywords like `public`/`private`:

- `UserService` - exported (public), accessible from other packages
- `userService` - unexported (private), only accessible within the same package

### Composition via Embedding

Instead of inheritance, Go uses embedding to compose types:

```go
type Animal struct {
    Name string
}

type Dog struct {
    Animal  // Dog "inherits" Animal's fields and methods
    Breed string
}
```

---

## Concurrency Overview

Go was built with concurrency as a first-class citizen. Two key primitives:

**Goroutines** are lightweight threads managed by the Go runtime (not the OS). You can spawn thousands of them with minimal overhead:

```go
go doSomething() // runs concurrently
```

**Channels** are the primary way goroutines communicate. Instead of sharing memory and using locks, goroutines send data through channels:

```go
ch := make(chan string)
go func() {
    ch <- "hello" // send
}()
msg := <-ch // receive
```

The Go proverb captures it well: **"Don't communicate by sharing memory; share memory by communicating."**

We won't go deep into concurrency here - you'll explore it in depth in your level-specific guide. For now, understand that Go makes concurrent programming safer and more accessible than most languages.

---

## Project Structure

Go has a well-established convention for organizing projects. Here's the standard layout for a REST API:

```
myproject/
  cmd/
    api/
      main.go           # Application entry point
  internal/
    auth/
      handler.go        # HTTP handlers
      service.go        # Business logic
      repository.go     # Database access
      models.go         # Types and structs
    resource/
      handler.go
      service.go
      repository.go
      models.go
    middleware/
      auth.go
      logging.go
    config/
      config.go         # Configuration loading
  migrations/
    000001_init.up.sql
    000001_init.down.sql
  docs/
    swagger.yaml
  go.mod
  go.sum
  Makefile
```

### What Each Directory Does

**`cmd/`** - Application entry points. Each subdirectory under `cmd/` is a separate binary. For a REST API, you'd typically have `cmd/api/main.go`. This file should be thin - it sets up configuration, initializes dependencies, and starts the server.

**`internal/`** - This is where your application code lives. The `internal` directory is special in Go: code inside it **cannot be imported by other projects**. This is enforced by the compiler. It protects your implementation details and lets you refactor freely. Organize by feature (auth, resource, etc.) not by layer (controllers, services, etc.).

**`pkg/`** - Public library code that other projects could import. Use sparingly. Most of your code belongs in `internal/`. Only put something in `pkg/` if it's genuinely reusable across projects.

**`config/`** - Configuration structs and loading logic. Usually reads from environment variables or config files.

**`migrations/`** - SQL migration files. Each migration has an "up" (apply) and "down" (rollback) file.

**`docs/`** - API documentation, typically OpenAPI/Swagger specs.

**Resources:**
- [Standard Go Project Layout](https://github.com/golang-standards/project-layout) - Community convention reference
- [Organizing a Go Module](https://go.dev/doc/modules/layout) - Official guidance
