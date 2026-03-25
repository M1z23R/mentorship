# Node.js - Mid-Level Developer Learning Path

This learning path is for developers with a few years of programming experience in other languages. You know how to code, you understand software concepts, but Node.js and TypeScript are new to you. The focus is on Node.js idioms, TypeScript proficiency, and architectural patterns.

Read the [Introduction](./intro.md) first.

---

### 1. TypeScript Deep Dive

You already know what types are. This section covers the TypeScript-specific features that make it powerful beyond basic type annotations.

**Key concepts to learn:**

- Advanced types: union types (`string | number`), intersection types (`A & B`), literal types (`type Direction = "north" | "south"`).
- Generics: parameterized types that let you write reusable, type-safe code. Functions, classes, and interfaces can all be generic.
- Utility types: built-in type transformations. `Partial<T>` (all properties optional), `Pick<T, K>` (subset of properties), `Omit<T, K>` (exclude properties), `Record<K, V>` (dictionary type), `Required<T>`, `Readonly<T>`.
- Type guards: narrowing types at runtime. `typeof`, `instanceof`, `in` operator, and custom type guard functions (`function isUser(obj: unknown): obj is User`).
- Discriminated unions: a pattern where a union of types shares a common literal property (a "discriminant") that TypeScript uses to narrow the type.
- Decorators: special declarations that modify classes and their members. Used extensively in Nest.js. Understand `@Controller()`, `@Injectable()`, `@Get()`, etc.
- Declaration files (`.d.ts`): type definitions for JavaScript libraries. Usually provided by `@types/*` packages.
- Strict mode: enable all strict checks in `tsconfig.json`. `strict: true` turns on `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, and more. Always use it.

**Resources:**

- TypeScript Handbook: Advanced Types -- https://www.typescriptlang.org/docs/handbook/2/types-from-types.html
- TypeScript Deep Dive by Basarat -- https://basarat.gitbook.io/typescript/
- Total TypeScript: Beginners Tutorial -- https://www.totaltypescript.com/tutorials/beginners-typescript

---

### 2. Express Patterns

Express is minimal by design. That means you need to establish your own patterns. Here is what good Express code looks like.

**Key concepts to learn:**

- Middleware chains in depth: middleware executes in order. Each middleware calls `next()` to pass control to the next one, or sends a response to end the chain. Understand the difference between application-level, router-level, and error-handling middleware.
- Error handling middleware: the four-argument `(err, req, res, next)` signature. Always define this last. Centralize error formatting and logging here.
- Route organization with Router: use `express.Router()` to group related routes. Each feature folder exports its own router, and the main app imports and mounts them.
- Request validation: validate incoming data at the boundary of your application. Use **Zod** (schema declaration with automatic TypeScript type inference) or **Joi** (mature, expressive schema language). Never trust client input.
- Response formatting patterns: establish a consistent response shape across your API. For example, always return `{ data: ... }` for success and `{ error: { message: ..., code: ... } }` for errors.
- Feature-folder structure in practice: each feature folder contains its own routes, controller, service, and types. The controller handles HTTP concerns (parsing request, sending response). The service contains business logic. This separation matters for testability.

**Resources:**

- Express Best Practices: Security and Performance -- https://expressjs.com/en/advanced/best-practice-security.html
- Zod Documentation -- https://zod.dev/

---

### 3. Nest.js Fundamentals

Nest.js provides structure, conventions, and powerful built-in features. If you have used Spring (Java), ASP.NET, or similar frameworks, the patterns will feel familiar.

**Key concepts to learn:**

- Modules: the organizational unit. Every feature is a module. Modules declare their controllers, services, imports, and exports.
- Controllers: handle incoming HTTP requests and return responses. Decorated with `@Controller()` and route decorators (`@Get()`, `@Post()`, etc.).
- Services: contain business logic. Decorated with `@Injectable()`.
- Providers: anything that can be injected. Services are the most common provider, but you can also inject repositories, configuration, or custom classes.
- Dependency injection: Nest's DI container manages the lifecycle and resolution of providers. You declare dependencies in the constructor, and Nest handles instantiation and injection.
- Pipes: transform or validate incoming data. Built-in `ValidationPipe` works with `class-validator` decorators.
- Guards: determine whether a request should be handled (authentication, authorization).
- Interceptors: add extra logic before/after method execution (logging, response transformation, caching).
- When to choose Nest over Express: when the project is large enough that enforced structure, DI, and built-in patterns save time over configuring everything manually.

**Resources:**

- Nest.js Official Documentation -- https://docs.nestjs.com/
- Nest.js Fundamentals Course (official) -- https://courses.nestjs.com/

---

### 4. Clean Architecture

Separation of concerns is not just about "neat code." It directly impacts how testable, maintainable, and adaptable your application is.

**Key concepts to learn:**

- The layers:
  - **Controllers** (HTTP layer): parse the request, call the service, format the response. No business logic here.
  - **Services** (business logic layer): contain the rules and operations of your application. Do not know about HTTP, request objects, or response objects.
  - **Repositories** (data access layer): interact with the database. Contain queries and ORM-specific code. The service layer calls repository methods without knowing the database details.
- Why this matters for testing: you can test a service by mocking the repository. You can test a controller by mocking the service. Each layer is independently testable.
- Why this matters for maintainability: changing the database (e.g., from TypeORM to Prisma) only affects the repository layer. Changing the HTTP framework only affects the controller layer.
- Dependency inversion: high-level modules (services) should not depend on low-level modules (repositories). Both should depend on abstractions (interfaces). The service depends on a `UserRepository` interface, and the actual implementation (e.g., `PrismaUserRepository`) is injected.

**Resources:**

- Clean Architecture by Robert C. Martin (book) -- The foundational text on layered architecture and dependency rules.
- Node.js Clean Architecture Example -- https://github.com/jbuget/nodejs-clean-architecture-app

---

### 5. Dependency Injection in Practice

Dependency injection is a technique where an object receives its dependencies from the outside rather than creating them internally. This is fundamental to testable, flexible code.

**Key concepts to learn:**

- Manual DI in Express: there is no DI container in Express. You do it yourself via constructor injection. Create your service with its dependencies in a composition root (e.g., a factory function or startup file) and pass them through.
- Nest's built-in DI container: Nest manages this for you. Decorate a class with `@Injectable()`, list it in a module's providers, and Nest resolves the dependency graph automatically.
- Creating and injecting services: in Express, explicitly instantiate and pass. In Nest, declare in the constructor and let the framework resolve.
- Scope: **singleton** (one instance for the entire app, the default in Nest), **request-scoped** (new instance per request, useful when a service needs request-specific data), **transient** (new instance every time it is injected). Singleton is the right choice most of the time.

**Resources:**

- Nest.js Custom Providers -- https://docs.nestjs.com/fundamentals/custom-providers
- Martin Fowler: Inversion of Control Containers -- https://martinfowler.com/articles/injection.html

---

### 6. Database Patterns

You know databases. Here is how they work in the Node.js ecosystem with TypeORM and Prisma.

**Key concepts to learn:**

- TypeORM advanced: entity relations (OneToMany, ManyToOne, ManyToMany with decorators), QueryBuilder for complex queries, transactions (wrapping multiple operations so they all succeed or all fail), subscribers (hooks that react to entity lifecycle events).
- Prisma advanced: relation definitions in the schema file, nested writes and reads, transactions (`$transaction`), raw queries for edge cases (`$queryRaw`), Prisma middleware (intercept and modify queries).
- Repository pattern: encapsulate data access logic behind an interface. The service calls `userRepository.findByEmail(email)` rather than writing ORM code directly. This makes it possible to swap ORMs or test without a database.
- Connection management: configure your database connection pool size based on your application's concurrency needs. Too few connections causes queuing. Too many overwhelms the database. Understand the defaults and how to tune them.
- Connection pooling: the database driver maintains a pool of open connections. Queries borrow a connection, use it, and return it. This avoids the overhead of establishing a new connection for every query.

**Resources:**

- Prisma Concepts: Relations -- https://www.prisma.io/docs/concepts/components/prisma-schema/relations
- TypeORM Relations -- https://typeorm.io/relations

---

### 7. Migration Strategies

Writing migrations that work is easy. Writing migrations that are safe for production is a different matter.

**Key concepts to learn:**

- Writing safe migrations: prefer additive changes (adding columns, tables) over destructive changes (dropping, renaming). Additive changes are backwards-compatible -- the old code still works while the new code is being deployed.
- Handling data migrations: sometimes you need to not only change the schema but also transform existing data. These should be in the same migration or a dedicated data migration script.
- Migration testing: test your migrations against a copy of production data (or a representative dataset) before running them in production.
- Working with ORM migration tools: Prisma generates migrations from schema changes (`prisma migrate dev`). TypeORM can auto-generate migrations by comparing entities to the current database state.

**Resources:**

- Prisma Migrate in Production -- https://www.prisma.io/docs/guides/deployment/deploy-database-changes-with-prisma-migrate
- Expand and Contract Pattern -- https://openpracticelibrary.com/practice/expand-and-contract-pattern/

---

### 8. Testing Strategies

You know how to write tests. Here is how testing works in the Node.js ecosystem and what to focus on.

**Key concepts to learn:**

- Unit testing services: mock the dependencies (repository, external services) and test the business logic in isolation. Use Jest's mocking capabilities (`jest.fn()`, `jest.mock()`).
- Integration testing with a real database: spin up a PostgreSQL instance (using Docker or testcontainers) and run your tests against it. This catches ORM configuration issues, migration problems, and query bugs that mocks would hide.
- E2E testing: use `supertest` to make HTTP requests to your running application. Test the full stack from HTTP request to database and back.
- Test organization: colocate tests with the code they test (e.g., `auth/auth.service.spec.ts` next to `auth/auth.service.ts`) or use a parallel `__tests__` directory. Be consistent.
- Fixtures and factories: create helper functions that generate test data. `createTestUser()` is better than duplicating user objects across every test file.
- Code coverage: aim for meaningful coverage, not 100%. Focus on testing business logic and edge cases. Do not waste time testing trivial getters and setters.

**Resources:**

- Jest Documentation -- https://jestjs.io/docs/getting-started
- testcontainers for Node.js -- https://github.com/testcontainers/testcontainers-node

---

### 9. Validation and Data Transformation

Validate everything that enters your application. Trust nothing from the client.

**Key concepts to learn:**

- Zod: a TypeScript-first schema validation library. Define a schema, validate data against it, and get a TypeScript type inferred from the schema automatically. One schema, two purposes (runtime validation + compile-time types).
- class-validator + class-transformer: the Nest.js approach. Decorate DTO (Data Transfer Object) classes with validation decorators (`@IsString()`, `@IsEmail()`, `@MinLength(8)`). The `ValidationPipe` runs these automatically.
- Validate at the boundary: validate incoming requests in middleware (Express) or pipes (Nest). Do not scatter validation logic throughout your services.
- Sanitizing input: strip unexpected fields, trim strings, normalize data before it enters your business logic.
- DTO pattern: create dedicated classes/types for each request. A `CreateUserDto` has different requirements than an `UpdateUserDto`. Do not reuse your database entity as your request type.

**Resources:**

- Zod Documentation -- https://zod.dev/
- Nest.js Validation -- https://docs.nestjs.com/techniques/validation

---

### 10. Error Handling Patterns

Error handling in Node.js requires deliberate design. Unhandled errors crash the process.

**Key concepts to learn:**

- Domain-specific error classes: create error classes for your domain. `ResourceNotFoundError`, `InsufficientCreditsError`, `DuplicateEmailError`. Include an HTTP status code, an error code (machine-readable), and a message (human-readable).
- Error codes: use string codes like `RESOURCE_NOT_FOUND` or `VALIDATION_FAILED` in addition to HTTP status codes. Clients can programmatically react to error codes. Status codes are too coarse.
- Exception filters (Nest): Nest's built-in mechanism for catching and transforming exceptions. Create custom exception filters for your domain errors.
- Global error handler (Express): a single error-handling middleware that catches all errors, logs them appropriately, and sends a formatted response.
- Operational vs programmer errors: operational errors are expected (invalid input, resource not found, database connection lost). Programmer errors are bugs (undefined is not a function, null reference). Operational errors should be handled gracefully. Programmer errors should crash the process (so the process manager restarts it cleanly).
- Error logging: log enough context to debug the issue. Include the request ID, the user ID, the operation being performed, and the error stack trace. Do not log sensitive data.

**Resources:**

- Node.js Error Handling Best Practices -- https://www.joyent.com/node-js/production/design/errors
- Nest.js Exception Filters -- https://docs.nestjs.com/exception-filters

---

### 11. API Documentation

Your API is only as useful as its documentation. Keep documentation in sync with code.

**Key concepts to learn:**

- OpenAPI/Swagger specification: a standard for describing REST APIs. Defines endpoints, request/response schemas, authentication methods, and more in a machine-readable format.
- `@nestjs/swagger`: generates OpenAPI documentation from your Nest.js decorators and DTOs. Add `@ApiProperty()` decorators to your DTOs, and the documentation is generated automatically.
- `swagger-jsdoc` for Express: generates OpenAPI specs from JSDoc comments in your route files. Combine with `swagger-ui-express` to serve interactive documentation.
- Keeping docs in sync: the best documentation is generated from your code. Manually written docs drift. Decorator-based or annotation-based docs stay accurate because they are part of the code itself.

**Resources:**

- Nest.js OpenAPI Documentation -- https://docs.nestjs.com/openapi/introduction
- swagger-jsdoc -- https://github.com/Surnet/swagger-jsdoc

---

### 12. Logging

`console.log` is not a logging strategy. Structured logging is essential for debugging production issues.

**Key concepts to learn:**

- `winston` or `pino`: production-grade logging libraries. Pino is faster (JSON output, low overhead). Winston is more configurable (multiple transports, formats). Both are good choices.
- Structured logging: log entries are JSON objects, not strings. `{ "level": "error", "message": "Failed to create resource", "userId": 123, "error": "duplicate key" }` is searchable and parseable. `"Error: something went wrong"` is not.
- Log levels: `error` (something broke), `warn` (something unexpected but handled), `info` (significant events like user login, resource created), `debug` (detailed information for development). Set the level per environment.
- Correlation IDs: assign a unique ID to each incoming request and include it in every log entry for that request. When debugging an issue, you can filter logs by correlation ID to see everything that happened during that request.
- Logging middleware: a middleware that logs every incoming request (method, path, status code, response time) and attaches the correlation ID.
- What to log and what not to log: log actions, decisions, and errors. Never log passwords, tokens, credit card numbers, or other secrets.

**Resources:**

- Pino Documentation -- https://getpino.io/
- Winston Documentation -- https://github.com/winstonjs/winston

---

### 13. Docker

Containerization is a standard practice for Node.js applications. Understand it well enough to work locally and deploy confidently.

**Key concepts to learn:**

- Writing a Dockerfile for Node.js: use multi-stage builds. Stage 1: install dependencies and compile TypeScript. Stage 2: copy only the compiled JavaScript and production dependencies into a slim image. This reduces image size significantly.
- `node_modules` optimization: `npm ci --omit=dev` in the production stage to exclude dev dependencies. Copy `package.json` and `package-lock.json` before copying source code so Docker caches the dependency layer (dependencies change less often than source code).
- docker-compose for local development: define your application, PostgreSQL, and Redis (if used) as services. One `docker-compose up` starts everything. Use volumes to mount your source code for hot reloading.
- `.dockerignore`: exclude `node_modules`, `.git`, `.env`, `dist`, and other files that should not be in the image. Similar to `.gitignore` but for Docker builds.

**Resources:**

- Docker: Node.js Best Practices -- https://docs.docker.com/guides/nodejs/containerize/
- docker-compose Documentation -- https://docs.docker.com/compose/

---

## How to Approach the Project

Work fairly independently. Focus on writing clean, well-structured TypeScript. Your mentor will review your code for Node.js idioms, async patterns, and architecture.

Pay attention to:
- Error handling -- every async operation should have error handling.
- Proper typing -- no `any`, no type assertions unless absolutely necessary.
- Feature-folder cohesion -- each folder should be self-contained.
- Separation of concerns -- controllers handle HTTP, services handle logic, repositories handle data.

Your mentor is not going to hold your hand through setup. They are going to push you on design decisions, edge cases, and production-readiness.
