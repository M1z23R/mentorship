# Node.js - Introduction

This document is for **everyone** in the mentoring program, regardless of experience level. It covers the foundational concepts and context you need before diving into your level-specific learning path.

---

## 1. What is Node.js

Node.js is a **runtime**, not a framework. This distinction matters. A runtime is the environment that executes your code. A framework is a set of tools and conventions built on top of a runtime.

Node.js is built on Chrome's V8 JavaScript engine -- the same engine that runs JavaScript in the Chrome browser. What Node.js does is take that engine and wrap it with APIs for file system access, networking, and other system-level operations, allowing you to run JavaScript outside the browser.

Created by Ryan Dahl in 2009, the key insight was: JavaScript already had an event-driven, non-blocking model (because browsers need it), so why not use that same model for server-side programming?

Node.js is **single-threaded** but **highly concurrent**. It handles many connections simultaneously not by spawning threads for each one, but through non-blocking I/O and an event loop. This is fundamentally different from traditional multi-threaded server models and is essential to understand.

---

## 2. Philosophy

Node.js is built around several core ideas:

**Non-blocking I/O.** When Node.js performs an I/O operation (reading a file, querying a database, making an HTTP request), it does not wait for the result. Instead, it registers a callback and moves on to the next task. When the result is ready, the callback is invoked. This is why Node.js can handle thousands of concurrent connections on a single thread.

**Event-driven architecture.** Rather than following a linear execution path, Node.js reacts to events. An incoming HTTP request is an event. A completed database query is an event. A file being read is an event. Your code defines how to respond to these events.

**Single-threaded event loop.** There is one main thread running your JavaScript code. All I/O is delegated to the operating system or a thread pool (managed by libuv), and results are fed back through the event loop. This simplifies concurrency (no locks, no race conditions on shared memory) but means you must never block the main thread.

**"Everything is async by default."** Most Node.js APIs are asynchronous. This is not optional; it is the way Node.js is designed. You will write asynchronous code constantly.

**Small modules that do one thing well.** The npm ecosystem follows the Unix philosophy. Rather than monolithic libraries, you compose your application from small, focused packages. This has trade-offs (dependency management can get complex), but it is the culture of the ecosystem.

**JavaScript everywhere.** The same language on the frontend and the backend. Shared types, shared validation logic, shared understanding across the stack.

---

## 3. The Event Loop

The event loop is the mechanism that allows Node.js to perform non-blocking I/O despite being single-threaded. Understanding it is critical for performance and debugging.

### Phases

The event loop runs in a cycle through these phases, in order:

1. **Timers** -- Executes callbacks scheduled by `setTimeout` and `setInterval` whose threshold has elapsed.

2. **Pending callbacks** -- Executes I/O callbacks deferred to the next loop iteration (certain system-level callbacks like TCP errors).

3. **Poll** -- Retrieves new I/O events and executes their callbacks. This is where most of your application's work happens (incoming connections, data received, file reads completed). If there are no timers scheduled, the loop may block here waiting for new events.

4. **Check** -- Executes `setImmediate` callbacks. These always run after the poll phase completes.

5. **Close callbacks** -- Executes close event callbacks (e.g., `socket.on('close', ...)`).

### Microtasks vs Macrotasks

Between each phase of the event loop, Node.js processes two special queues:

- **Microtasks** include `Promise.then`/`catch`/`finally` callbacks and `queueMicrotask`. These are processed **between every phase** and have higher priority.
- **Macrotasks** include `setTimeout`, `setInterval`, `setImmediate`, and I/O callbacks. These are processed during their respective phases.

This means a resolved Promise callback will execute before a `setTimeout(..., 0)` callback, even if the `setTimeout` was registered first.

### Why This Matters

- **Blocking the event loop** (e.g., a CPU-intensive synchronous computation) freezes your entire application. Every connected client waits.
- **Starving the event loop** with too many microtasks (e.g., a recursive Promise chain) prevents I/O callbacks from being processed.
- **Understanding execution order** is essential for debugging race conditions, unexpected ordering of operations, and performance bottlenecks.

---

## 4. TypeScript Requirement

All code in this program must be written in **TypeScript**. This is not optional.

### Why TypeScript

- **Type safety.** Catches entire categories of bugs at compile time rather than at runtime in production.
- **Better IDE support.** Autocompletion, inline documentation, refactoring tools all work dramatically better with type information.
- **Self-documenting code.** Types serve as documentation that the compiler enforces. Function signatures tell you exactly what goes in and what comes out.
- **Scales with team size.** As projects grow, types prevent the kind of miscommunication bugs that happen when multiple developers work on the same codebase.

### Setup

- **`tsconfig.json`** -- The TypeScript configuration file at the root of your project. Key settings include `strict: true` (enables all strict type checks), `target` (which JavaScript version to compile to), `module` (module system to use), and `outDir` (where compiled JavaScript goes).
- **`ts-node` or `tsx`** -- Run TypeScript files directly during development without a manual compilation step.
- **Compilation for production** -- In production, you compile TypeScript to JavaScript (`tsc`) and run the compiled output. You do not run `ts-node` in production.

### Key TypeScript Features to Know

- **Types and interfaces** -- Defining the shape of your data.
- **Generics** -- Writing reusable code that works with multiple types.
- **Enums** -- Defining a set of named constants.
- **Type guards** -- Narrowing types at runtime (`typeof`, `instanceof`, custom type guards).
- **Union and intersection types** -- Combining types to model complex data.

---

## 5. Tooling

### Package Managers

- **npm** -- Ships with Node.js. The default. No extra installation needed.
- **yarn** -- Facebook's alternative. Faster installs via caching and parallel downloads. Uses `yarn.lock`.
- **pnpm** -- Uses a content-addressable store to save disk space and improve install speed. Strict about dependencies (a package can only access its declared dependencies, not transitive ones).

All three read `package.json`. Choose one and use it consistently within a project.

### Development Tools

- **`ts-node` / `tsx`** -- Execute TypeScript directly without a separate compilation step. `tsx` is newer and faster.
- **`nodemon`** -- Watches your source files and automatically restarts the server when changes are detected. Pairs with `ts-node` for a smooth development experience.
- **`dotenv`** -- Loads environment variables from a `.env` file into `process.env`. Keeps configuration out of your code.

### Code Quality

- **ESLint** -- Static analysis for finding problems in your code. Configurable rules. Use `@typescript-eslint` for TypeScript-specific rules.
- **Prettier** -- Opinionated code formatter. Handles formatting so you do not argue about it. Configure it once and forget about it.

---

## 6. Async Patterns Evolution

Asynchronous programming is fundamental to Node.js. The patterns have evolved significantly over the years. Understanding the evolution helps you read older code and appreciate why modern patterns exist.

### Callbacks (the old way)

```typescript
import fs from 'fs';

fs.readFile('/path/to/file', 'utf8', (err, data) => {
  if (err) {
    console.error('Failed to read file:', err);
    return;
  }
  console.log(data);
});
```

The problem: nesting callbacks leads to "callback hell" -- deeply indented, hard-to-read, hard-to-debug code. Error handling must be done manually in every callback.

### Promises (the improvement)

```typescript
import fs from 'fs/promises';

fs.readFile('/path/to/file', 'utf8')
  .then((data) => {
    console.log(data);
  })
  .catch((err) => {
    console.error('Failed to read file:', err);
  });
```

Promises flatten the nesting and provide a consistent error handling mechanism with `.catch`. They can be chained: `.then().then().then().catch()`.

### Async/Await (the modern way)

```typescript
import fs from 'fs/promises';

async function readMyFile(): Promise<void> {
  try {
    const data = await fs.readFile('/path/to/file', 'utf8');
    console.log(data);
  } catch (err) {
    console.error('Failed to read file:', err);
  }
}
```

`async/await` is syntactic sugar over Promises. It makes asynchronous code look and behave like synchronous code. `await` pauses execution of the async function until the Promise resolves. Error handling uses standard `try/catch`.

**This is what you will use most of the time.** But understand that under the hood, it is still Promises, which are still callbacks managed by the event loop.

---

## 7. Project Structure

How you organize your code matters significantly as a project grows. This program uses a **feature-folder** structure.

### Express with Feature Folders

```
src/
  auth/
    auth.controller.ts
    auth.service.ts
    auth.routes.ts
    auth.types.ts
  resource/
    resource.controller.ts
    resource.service.ts
    resource.routes.ts
    resource.types.ts
  middleware/
  config/
  app.ts
```

Each feature (auth, resource, etc.) is **self-contained** in its own folder. The controller, service, routes, and types that belong to that feature live together.

This is deliberately different from organizing by type, where you might have a `controllers/` folder containing every controller in the application, a `services/` folder with every service, and so on. That approach breaks down as the project grows because related code is scattered across the directory tree.

With feature folders:
- When you work on authentication, everything you need is in `src/auth/`.
- Adding a new feature means adding a new folder, not touching multiple existing folders.
- Deleting a feature means deleting one folder.
- Related code is easy to find.

### Nest.js

Nest.js already enforces this pattern through its **module system**. Each module encapsulates its controllers, services, and providers. You get feature-folder structure by default when you follow Nest's conventions.

---

## 8. Framework Landscape

This program works with two frameworks. You will use one or both depending on your path.

### Express

- Minimal and flexible. Gives you a request handler and middleware pipeline, and that is about it.
- You decide the structure, the patterns, the libraries.
- Great for learning fundamentals because nothing is hidden from you.
- The most widely used Node.js framework. Massive ecosystem of middleware.

### Nest.js

- Opinionated and batteries-included. Built with TypeScript from the ground up.
- Provides dependency injection, decorators, a module system, and clear conventions.
- Inspired by Angular's architecture.
- Better for larger projects where consistency and structure matter more than flexibility.
- Steeper initial learning curve, but less decision fatigue.

Neither is "better." Express teaches you the fundamentals because you build everything yourself. Nest.js makes you productive on larger projects because the decisions are already made. Understanding both makes you a more versatile developer.

---

## Resources

- **Node.js Official Documentation** -- https://nodejs.org/en/docs -- The authoritative reference. The "Guides" section is particularly useful for understanding core concepts.
- **TypeScript Handbook** -- https://www.typescriptlang.org/docs/handbook/ -- The official guide to TypeScript. Read it cover to cover at least once.
- **"Node.js Design Patterns" by Mario Casciaro and Luciano Mammino** -- The most comprehensive book on Node.js patterns and architecture. Covers everything from the event loop to scalability.
