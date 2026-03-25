# Mentoring Program

Structured learning paths and hands-on projects for backend developers at different experience levels. Covers two technology tracks: **Go** and **Node.js (TypeScript)**.

## Structure

Each track includes an introduction, level-specific learning paths, and a multi-part project that progressively builds a production-grade REST API.

### Go (`golang/`)

| File | Description |
|------|-------------|
| `intro.md` | Go fundamentals, philosophy, tooling setup, key idioms, and project structure |
| `junior.md` | Learning path for developers new to programming — covers basics through testing |
| `mid.md` | Learning path for experienced developers new to Go — idiomatic patterns, concurrency, clean architecture, Docker |
| `senior.md` | Learning path for senior engineers — runtime internals, profiling, memory management, observability, production deployment |
| `project.md` | **Asset Management API** — 9-part project building a REST API with auth, OAuth, file uploads, S3 migration, microservices, payments, subscriptions, and multi-tenancy |

### Node.js (`nodejs/`)

| File | Description |
|------|-------------|
| `intro.md` | Node.js fundamentals, event loop, TypeScript requirement, async patterns, and project structure |
| `junior.md` | Learning path for developers new to programming — JS/TS basics through testing with Express |
| `mid.md` | Learning path for experienced developers new to Node.js — TypeScript deep dive, Express/Nest.js patterns, clean architecture, Docker |
| `mid-nestjs.md` | Nest.js-specific learning path — modules, DI, guards, pipes, interceptors, exception filters |
| `senior.md` | Learning path for senior engineers — Node.js internals, profiling, memory management, worker threads, observability, production deployment |
| `project.md` | **Resource Management API** (Express) — 9-part project with the same progressive complexity as the Go track |
| `project-nestjs.md` | **Content Publishing Platform API** (Nest.js) — alternative 9-part project with articles, comments, versioning, workspaces, and payments |

## How It Works

1. **Read the intro** for your chosen track to understand the language/runtime fundamentals.
2. **Follow the learning path** matching your experience level (junior, mid, or senior).
3. **Build the project** part by part — each part introduces new requirements and intentional complications that simulate real-world scope changes.
4. **Work with your mentor** who reviews code and guides you through architectural decisions. The level of mentorship scales with experience — close guidance for juniors, code review focus for seniors.

## Tech Stack

- **Go track:** chi or gin (routing), pgx (database), golang-migrate (migrations), PostgreSQL
- **Node.js track:** Express or Nest.js (framework), Prisma or TypeORM (ORM), PostgreSQL, TypeScript (strict mode)
