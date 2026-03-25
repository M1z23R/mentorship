# Go - Junior Developer Learning Path

This guide is for developers who are relatively new to programming. It assumes little to no prior experience and explains concepts from the ground up. Each topic builds on the previous ones, so work through them in order.

Make sure you've read `intro.md` first.

---

### 1. Programming Fundamentals in Go

Before building anything, you need to understand the building blocks. Go is a great first language because it's simple and explicit - what you see is what you get.

**Key concepts:**
- **Variables and constants** - Declaring with `var`, short declaration with `:=`, constants with `const`. Go figures out the type for you most of the time (type inference).
- **Basic types** - `int`, `float64`, `string`, `bool`. Go is strict about types - you can't mix an `int` and a `float64` without explicitly converting.
- **Operators** - Arithmetic (`+`, `-`, `*`, `/`, `%`), comparison (`==`, `!=`, `<`, `>`), logical (`&&`, `||`, `!`).
- **Control flow** - `if/else` (no parentheses needed), `switch` (much cleaner than long if/else chains). Go only has `for` loops - there's no `while` or `do/while`. A `for` loop without a condition runs forever (like `while true`).
- **Functions** - Declaring functions, parameters, return values. Go functions can return multiple values, which is how error handling works.

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("cannot divide by zero")
    }
    return a / b, nil
}
```

**Resources:**
- [A Tour of Go](https://go.dev/tour/) - Work through sections 1-5 (Basics, Flow Control, More Types)
- [Go by Example](https://gobyexample.com/) - Start from the beginning, follow along

---

### 2. Data Structures

Programs work with collections of data. Go gives you a few core data structures that cover most needs.

**Key concepts:**
- **Arrays** - Fixed-size collections. You'll rarely use these directly in Go.
- **Slices** - Dynamic-size collections built on top of arrays. This is what you'll actually use. Learn `append`, `len`, `cap`, slicing syntax (`s[1:3]`).
- **Maps** - Key-value pairs (like dictionaries or hash maps in other languages). `map[string]int` maps strings to integers.
- **Structs** - Custom types that group related data together. This is how you model real-world things like users, resources, configurations.
- **Iterating** - The `range` keyword lets you loop over slices, maps, and strings.

```go
type User struct {
    ID    int
    Name  string
    Email string
}

users := []User{
    {ID: 1, Name: "Alice", Email: "alice@example.com"},
    {ID: 2, Name: "Bob", Email: "bob@example.com"},
}

for _, user := range users {
    fmt.Println(user.Name)
}
```

**Resources:**
- [Go by Example: Slices](https://gobyexample.com/slices)
- [Go by Example: Maps](https://gobyexample.com/maps)

---

### 3. Pointers

Pointers are one of the concepts that trips up beginners, but in Go they're simpler than in languages like C.

A pointer is a variable that holds the memory address of another variable. Why care? Two reasons:
1. **Avoid copying large data** - Passing a struct by value copies all of it. Passing a pointer just copies the address.
2. **Allow mutation** - If you want a function to modify the original data (not a copy), pass a pointer.

**Key concepts:**
- `&` gives you the address of a variable (creates a pointer)
- `*` follows a pointer to the value (dereferences it)
- Pointer receivers vs value receivers on methods

```go
func updateName(u *User, name string) {
    u.Name = name // modifies the original User, not a copy
}

user := User{Name: "Alice"}
updateName(&user, "Bob")
// user.Name is now "Bob"
```

Go makes pointers safer than C - there's no pointer arithmetic, and the garbage collector handles memory for you.

**Resources:**
- [Go by Example: Pointers](https://gobyexample.com/pointers)
- [A Tour of Go: Pointers](https://go.dev/tour/moretypes/1)

---

### 4. Packages and Modules

As your code grows, you need to organize it. Go uses packages and modules for this.

**Key concepts:**
- **Packages** - Every Go file belongs to a package (declared at the top: `package auth`). A package is a directory of Go files. Related code goes in the same package.
- **Modules** - A module is a collection of packages, defined by `go.mod`. Think of it as your project.
- **Importing** - Use `import` to bring in other packages. Standard library packages (like `fmt`, `net/http`) and external packages (like `github.com/go-chi/chi`).
- **Exported vs unexported** - Capitalized names are public (`User`), lowercase names are private (`user`). This applies to functions, types, variables, and struct fields.

```go
// internal/auth/service.go
package auth

type Service struct {
    repo Repository // unexported - only this package can access
}

func NewService(repo Repository) *Service { // exported - other packages can call this
    return &Service{repo: repo}
}
```

**Resources:**
- [Go Modules Reference](https://go.dev/ref/mod)
- [How to Write Go Code](https://go.dev/doc/code) - Official guide on project organization

---

### 5. Understanding HTTP

Before building an API, you need to understand what HTTP is.

**HTTP (HyperText Transfer Protocol)** is how computers communicate on the web. It follows a request/response pattern: a client sends a request, a server processes it, and sends back a response.

**Key concepts:**
- **Methods** - What you want to do:
  - `GET` - Retrieve data ("give me user #5")
  - `POST` - Create data ("here's a new user")
  - `PUT` - Update data ("replace user #5 with this")
  - `DELETE` - Remove data ("delete user #5")
- **Status codes** - How it went:
  - `200 OK` - Success
  - `201 Created` - Successfully created something
  - `400 Bad Request` - Client sent something wrong
  - `401 Unauthorized` - Not authenticated (who are you?)
  - `403 Forbidden` - Authenticated but not allowed (you can't do that)
  - `404 Not Found` - Resource doesn't exist
  - `500 Internal Server Error` - Server broke
- **Headers** - Metadata about the request/response (content type, auth tokens, etc.)
- **JSON** - The standard data format for APIs. Looks like: `{"name": "Alice", "email": "alice@example.com"}`
- **REST** - A set of conventions for building APIs. Resources are nouns (`/users`, `/assets`), methods are verbs. Use plural nouns for collections, IDs for individual items (`/users/5`).

**Resources:**
- [MDN: An Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [RESTful API Design Guide](https://restfulapi.net/)

---

### 6. Building Your First API

Now you'll put it together. Go's standard library has a built-in HTTP server (`net/http`), but for a real API you'll want a router. We recommend `chi` because it's lightweight and follows standard library patterns.

**Key concepts:**
- Setting up a basic HTTP server with `net/http`
- Installing and using `chi` as a router
- Defining routes (GET `/users`, POST `/users`, etc.)
- Writing handler functions that read requests and write responses
- Reading URL parameters and query parameters
- Parsing JSON request bodies
- Sending JSON responses with proper status codes

```go
r := chi.NewRouter()

r.Get("/assets", listAssets)
r.Post("/assets", createAsset)
r.Get("/assets/{id}", getAsset)
r.Delete("/assets/{id}", deleteAsset)

http.ListenAndServe(":8080", r)
```

**Resources:**
- [go-chi/chi documentation](https://github.com/go-chi/chi)
- [Go by Example: HTTP Server](https://gobyexample.com/http-servers)

---

### 7. Working with JSON

APIs communicate using JSON. Go has built-in support via `encoding/json`.

**Key concepts:**
- **Struct tags** - Tell Go how to convert between struct fields and JSON keys:
  ```go
  type Asset struct {
      ID   int    `json:"id"`
      Name string `json:"name"`
  }
  ```
- **Marshaling** - Converting a Go struct to JSON (`json.Marshal`)
- **Unmarshaling** - Converting JSON to a Go struct (`json.Unmarshal`, `json.NewDecoder`)
- **Handling nested objects** - Structs within structs
- **Omitting empty fields** - `json:"name,omitempty"`

**Resources:**
- [Go by Example: JSON](https://gobyexample.com/json)
- [Go Blog: JSON and Go](https://go.dev/blog/json)

---

### 8. SQL Fundamentals

A database stores your application's data. SQL (Structured Query Language) is how you talk to relational databases like PostgreSQL.

**Key concepts:**
- **Tables** - Like spreadsheets. Each table stores one type of thing (users, assets).
- **Rows and columns** - A row is one record, a column is one field.
- **Primary keys** - A unique identifier for each row (usually `id`).
- **Foreign keys** - A column that references another table's primary key (how tables relate to each other).
- **Basic SQL statements:**
  ```sql
  SELECT * FROM users WHERE id = 1;
  INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
  UPDATE users SET name = 'Bob' WHERE id = 1;
  DELETE FROM users WHERE id = 1;
  ```
- **JOINs** - Combining data from multiple tables.
- **Pagination** - `LIMIT` and `OFFSET` to get data in chunks.

**Resources:**
- [SQLBolt](https://sqlbolt.com/) - Interactive SQL tutorial
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)

---

### 9. PostgreSQL with Go

Now connect your API to a real database. We recommend `pgx` as the PostgreSQL driver - it's the most popular and performant option.

**Key concepts:**
- Installing and connecting to PostgreSQL locally
- Using `pgx` to connect from Go
- Connection strings and connection pooling (`pgxpool`)
- Executing queries (`pool.Query`, `pool.QueryRow`, `pool.Exec`)
- Scanning results into Go structs
- Parameterized queries (preventing SQL injection: `WHERE id = $1`, never string concatenation)

```go
pool, err := pgxpool.New(ctx, "postgres://localhost:5432/myapp")

var user User
err = pool.QueryRow(ctx,
    "SELECT id, name, email FROM users WHERE id = $1", userID,
).Scan(&user.ID, &user.Name, &user.Email)
```

As an alternative, `sqlx` is a library that extends Go's `database/sql` with convenience methods like scanning directly into structs. It reduces boilerplate compared to raw `pgx`.

**Resources:**
- [pgx documentation](https://github.com/jackc/pgx)
- [sqlx documentation](https://github.com/jmoiron/sqlx)

---

### 10. Database Migrations

When your application evolves, your database schema needs to change too. Migrations are version-controlled changes to your database schema. You never manually modify a production database.

**Key concepts:**
- Why migrations exist (reproducibility, team collaboration, rollbacks)
- Using `golang-migrate` - the most popular Go migration tool
- Writing "up" migrations (apply changes) and "down" migrations (undo changes)
- Running migrations from the command line
- Migration file naming convention (`000001_create_users.up.sql`, `000001_create_users.down.sql`)

```sql
-- 000001_create_users.up.sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) DEFAULT 'user',
    created_at TIMESTAMP DEFAULT NOW()
);

-- 000001_create_users.down.sql
DROP TABLE IF EXISTS users;
```

**Resources:**
- [golang-migrate documentation](https://github.com/golang-migrate/migrate)
- [PostgreSQL CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)

---

### 11. Environment Configuration

Never hardcode database passwords, API keys, or server ports in your code. Configuration should come from environment variables.

**Key concepts:**
- What environment variables are and why they matter
- Creating a `.env` file for local development
- Loading environment variables in Go (using a library like `envconfig` or `godotenv`)
- Creating a config struct that holds all your settings
- Adding a `.env.example` file to your repo (with placeholder values) so other developers know what config is needed
- Adding `.env` to `.gitignore` (never commit secrets)

```go
type Config struct {
    Port        int    `envconfig:"PORT" default:"8080"`
    DatabaseURL string `envconfig:"DATABASE_URL" required:"true"`
    JWTSecret   string `envconfig:"JWT_SECRET" required:"true"`
}
```

**Resources:**
- [envconfig](https://github.com/kelseyhightower/envconfig)
- [The Twelve-Factor App: Config](https://12factor.net/config)

---

### 12. Error Handling

Go treats errors as values, not exceptions. This is one of Go's most distinctive features and one of the first things to internalize.

**Key concepts:**
- **Errors are values** - Functions return errors, you check them explicitly. There's no try/catch.
- **Custom errors** - Create your own error types for domain-specific errors:
  ```go
  var ErrNotFound = errors.New("resource not found")
  var ErrUnauthorized = errors.New("unauthorized")
  ```
- **Wrapping errors** - Add context as errors propagate up:
  ```go
  return fmt.Errorf("fetching user %d: %w", id, err)
  ```
- **Checking errors** - `errors.Is(err, ErrNotFound)` checks if an error (or any wrapped error) matches.
- **When to panic** - Almost never. Only for truly unrecoverable situations (like a programmer error). In a web server, you should recover from panics gracefully.

**Resources:**
- [Go Blog: Error Handling](https://go.dev/blog/error-handling-and-go)
- [Go by Example: Errors](https://gobyexample.com/errors)

---

### 13. Middleware

Middleware sits between the incoming request and your handler. It can inspect, modify, or reject requests before they reach your endpoint. Think of it as a series of checkpoints a request passes through.

**Key concepts:**
- What middleware is and the "chain" concept
- Writing a logging middleware (log every request's method, path, and duration)
- CORS middleware (allowing your API to be called from a browser on a different domain)
- How middleware works in `chi` (wrapping handlers)

```go
func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

r := chi.NewRouter()
r.Use(LoggingMiddleware) // applies to all routes
```

**Resources:**
- [chi Middleware documentation](https://github.com/go-chi/chi#middleware)
- [Go by Example: HTTP Middleware](https://gobyexample.com/http-middleware) (conceptual - adapt to chi)

---

### 14. Authentication

Authentication answers the question: "Who are you?"

**Key concepts:**
- **Password hashing** - Never store passwords in plain text. Use `bcrypt` to hash them. Bcrypt is intentionally slow, making brute-force attacks impractical.
- **JWT (JSON Web Tokens)** - After a user logs in, you give them a token. They send this token with every subsequent request. The token contains encoded information (user ID, role) and is signed so it can't be tampered with.
- **Signup flow** - Receive email + password, validate input, hash password, store in database, return JWT.
- **Signin flow** - Receive email + password, look up user, compare password hash, return JWT.
- **Auth middleware** - Extract JWT from request header, verify it, attach user info to the request context.

```go
// Signup: hash the password
hash, err := bcrypt.GenerateFromPassword([]byte(password), bcrypt.DefaultCost)

// Signin: compare password
err := bcrypt.CompareHashAndPassword([]byte(storedHash), []byte(password))
```

**Resources:**
- [golang-jwt/jwt](https://github.com/golang-jwt/jwt) - JWT library for Go
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

---

### 15. Authorization

Authorization answers the question: "What are you allowed to do?" This is different from authentication. You can be authenticated (logged in) but not authorized (not allowed to perform a specific action).

**Key concepts:**
- **Role-Based Access Control (RBAC)** - Users have roles (user, admin), roles have permissions. An admin can do things a regular user can't.
- **Ownership** - A user can only access their own resources. The API checks if the requesting user owns the resource.
- **Authorization middleware** - A middleware that checks the user's role before allowing access to certain endpoints.
- **Route-level vs handler-level checks** - Some checks apply to entire route groups (e.g., "must be admin"), others are specific to an endpoint (e.g., "must own this resource").

```go
// Middleware that requires admin role
func RequireAdmin(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        user := getUserFromContext(r.Context())
        if user.Role != "admin" {
            http.Error(w, "forbidden", http.StatusForbidden)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// Apply to admin-only routes
r.Group(func(r chi.Router) {
    r.Use(RequireAdmin)
    r.Delete("/assets/{id}", deleteAsset)
})
```

**Resources:**
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

---

### 16. File Handling

Working with files is a fundamental skill. In the context of an API, this means handling file uploads and managing files on disk.

**Key concepts:**
- **Reading and writing files** - `os.Open`, `os.Create`, `os.ReadFile`, `os.WriteFile`
- **The `io` package** - Streams of data. `io.Reader` and `io.Writer` are interfaces used everywhere in Go.
- **Multipart form data** - How browsers and clients send file uploads. Go's `net/http` has built-in support via `r.ParseMultipartForm` and `r.FormFile`.
- **Storing files locally** - Writing uploaded files to an `uploads/` directory. Creating directories with `os.MkdirAll`.
- **Cleaning up files** - When a resource is deleted, its associated files should be removed from disk (`os.Remove`).

```go
file, header, err := r.FormFile("upload")
if err != nil {
    // handle error
}
defer file.Close()

dst, err := os.Create(filepath.Join("uploads", header.Filename))
if err != nil {
    // handle error
}
defer dst.Close()

io.Copy(dst, file)
```

**Resources:**
- [Go by Example: Reading Files](https://gobyexample.com/reading-files)
- [Go by Example: Writing Files](https://gobyexample.com/writing-files)

---

### 17. Introduction to Testing

Testing ensures your code works as expected and keeps working when you make changes. Go has excellent built-in testing support.

**Key concepts:**
- **Test files** - Name them `*_test.go`. They live in the same package as the code they test.
- **Test functions** - Must start with `Test` and accept `*testing.T`:
  ```go
  func TestDivide(t *testing.T) {
      result, err := divide(10, 2)
      if err != nil {
          t.Fatalf("unexpected error: %v", err)
      }
      if result != 5 {
          t.Errorf("expected 5, got %f", result)
      }
  }
  ```
- **Table-driven tests** - Go's idiomatic pattern for testing multiple cases:
  ```go
  tests := []struct {
      name     string
      a, b     float64
      expected float64
      wantErr  bool
  }{
      {"basic division", 10, 2, 5, false},
      {"divide by zero", 10, 0, 0, true},
  }
  for _, tt := range tests {
      t.Run(tt.name, func(t *testing.T) {
          // test logic here
      })
  }
  ```
- **Running tests** - `go test ./...` runs all tests. `go test -v ./...` for verbose output. `go test -cover ./...` for coverage.

**Resources:**
- [Go by Example: Testing](https://gobyexample.com/testing-and-benchmarking)
- [Go Blog: Using Subtests and Sub-benchmarks](https://go.dev/blog/subtests)

---

## How to Approach the Project

Start with Part 1 of the project guide (`project.md`). Your mentor will walk you through the initial setup closely - how to initialize the project, set up the folder structure, connect to the database, and create your first endpoint.

Focus on understanding each concept before moving to the next part. It's okay to be slow and thorough - speed comes with understanding. Don't worry about writing "perfect" code. Your code will improve with every part of the project, and your mentor is there to guide you.

Ask questions. If something doesn't make sense, say so. The topics above are here as a reference - come back to them as you encounter each concept in the project.
