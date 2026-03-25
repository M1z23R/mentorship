# Node.js - Junior Developer Learning Path

This learning path is for developers who are relatively new to programming. It does not assume prior knowledge of programming concepts. Each topic builds on the previous one, so work through them in order.

Read the [Introduction](./intro.md) first.

---

### 1. JavaScript/TypeScript Fundamentals

Before you can build anything, you need to be comfortable with the language. TypeScript is a superset of JavaScript -- everything that works in JavaScript works in TypeScript, with the addition of a type system.

**Key concepts to learn:**

- Variables: `let` (reassignable), `const` (not reassignable). Never use `var` -- it has confusing scoping behavior that leads to bugs.
- Data types: `string`, `number`, `boolean`, `array`, `object`, `null`, `undefined`.
- Type annotations in TypeScript: `let name: string = "Alice"`, `const age: number = 30`.
- Operators: arithmetic (`+`, `-`, `*`, `/`, `%`), comparison (`===`, `!==`, `>`, `<`), logical (`&&`, `||`, `!`). Always use `===` instead of `==`.
- Control flow: `if/else`, `for`, `while`, `switch`.
- Functions: regular functions (`function add(a, b) {}`) and arrow functions (`const add = (a, b) => {}`). Arrow functions do not have their own `this` -- this matters later.
- Template literals: backtick strings that allow embedded expressions: `` `Hello, ${name}!` ``.

**Resources:**

- JavaScript.info -- https://javascript.info/ -- Covers JavaScript fundamentals thoroughly with interactive examples.
- TypeScript for New Programmers -- https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html -- The official TypeScript introduction for beginners.

---

### 2. Objects and Classes

Objects are how you structure and group related data and behavior in JavaScript/TypeScript.

**Key concepts to learn:**

- Object literals: `const user = { name: "Alice", age: 30 }`.
- Classes: blueprints for creating objects. Constructors, methods, properties.
- The `this` keyword: refers to the current instance of a class. Be aware that `this` behaves differently in regular functions vs arrow functions -- this is one of the most common sources of confusion in JavaScript.
- TypeScript access modifiers: `public` (accessible anywhere, the default), `private` (accessible only within the class), `protected` (accessible within the class and its subclasses).
- Interfaces vs types: both define the shape of an object. Interfaces can be extended and implemented by classes. Types are more flexible (can represent unions, intersections). In practice, use interfaces for object shapes and types for everything else.

**Resources:**

- MDN: Working with Objects -- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects
- TypeScript Handbook: Classes -- https://www.typescriptlang.org/docs/handbook/2/classes.html

---

### 3. Arrays and Array Methods

Arrays are one of the most used data structures. The built-in array methods are tools you will use constantly.

**Key concepts to learn:**

- Creating and accessing arrays.
- Essential methods:
  - `map` -- transform every element, returns a new array.
  - `filter` -- keep elements that match a condition, returns a new array.
  - `reduce` -- combine all elements into a single value.
  - `find` -- return the first element that matches a condition.
  - `forEach` -- execute a function for each element (no return value).
  - `some` -- returns `true` if at least one element matches.
  - `every` -- returns `true` if all elements match.
- Immutability concepts: prefer creating new arrays over modifying existing ones. Use `map`, `filter`, and the spread operator instead of `push`, `splice`, and direct index assignment.
- Destructuring: `const [first, second] = myArray` and `const { name, age } = user`.
- Spread operator: `const newArray = [...oldArray, newItem]` and `const newObj = { ...oldObj, name: "Bob" }`.

**Resources:**

- MDN: Array Methods -- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
- JavaScript.info: Array Methods -- https://javascript.info/array-methods

---

### 4. Async Programming

Node.js is built on asynchronous programming. This is the single most important concept to internalize.

**Key concepts to learn:**

- Callbacks: a function passed as an argument to another function, called when the operation completes. The problem: deeply nested callbacks become unreadable ("callback hell").
- Promises: an object representing a value that may not be available yet. Has three states: pending, fulfilled, rejected. Chain with `.then()`, handle errors with `.catch()`.
- `async/await`: the modern way to write async code. `async` marks a function as asynchronous. `await` pauses execution until a Promise resolves. Makes async code read like synchronous code.
- `Promise.all`: run multiple promises concurrently and wait for all of them to finish. Fails if any one fails.
- `Promise.race`: wait for the first promise to settle (resolve or reject).
- Error handling: use `try/catch` blocks with `async/await`. Always handle errors in async code -- unhandled promise rejections crash your application.

**Resources:**

- JavaScript.info: Promises and async/await -- https://javascript.info/async
- MDN: Using Promises -- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises

---

### 5. Modules and Packages

Modules are how you organize code into separate files. Packages are modules published for others to use.

**Key concepts to learn:**

- CommonJS: the original Node.js module system. Uses `require()` to import and `module.exports` to export. You will see this in older code and some configuration files.
- ES Modules: the modern standard. Uses `import`/`export`. This is what you will use in TypeScript.
- npm basics: `npm init` (create a project), `npm install <package>` (add a dependency), `package.json` (your project's manifest), `dependencies` (packages your app needs to run) vs `devDependencies` (packages only needed for development, like TypeScript or testing tools), `scripts` (define commands like `"start": "ts-node src/app.ts"`).
- Creating your own modules: export functions, classes, or objects from one file and import them in another.

**Resources:**

- Node.js Modules Documentation -- https://nodejs.org/api/esm.html
- npm Documentation: Getting Started -- https://docs.npmjs.com/getting-started

---

### 6. Understanding HTTP

Before building a web API, you need to understand how web communication works.

**Key concepts to learn:**

- HTTP is a request/response protocol. A client sends a request, a server sends a response.
- HTTP methods: `GET` (retrieve data), `POST` (create data), `PUT` (replace data entirely), `PATCH` (update data partially), `DELETE` (remove data).
- Status codes: `200` (OK), `201` (Created), `400` (Bad Request -- client sent invalid data), `401` (Unauthorized -- not authenticated), `403` (Forbidden -- authenticated but not allowed), `404` (Not Found), `500` (Internal Server Error -- something went wrong on the server).
- Headers: metadata about the request or response. `Content-Type` tells the recipient what format the body is in.
- JSON: JavaScript Object Notation. The standard data format for REST APIs. Looks like a JavaScript object but is a string.
- REST: Representational State Transfer. A set of conventions for designing APIs around resources. A resource is a noun (users, posts, products), and HTTP methods are the verbs you perform on them.

**Resources:**

- MDN: HTTP Overview -- https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- RESTful API Design -- https://restfulapi.net/

---

### 7. Building Your First API with Express

Time to build something. Express is a minimal web framework that gives you routing and middleware.

**Key concepts to learn:**

- Installing Express: `npm install express` and `npm install -D @types/express` for TypeScript types.
- Creating a server: instantiate an Express app, tell it to listen on a port.
- Defining routes: `app.get('/users', handler)`, `app.post('/users', handler)`, etc.
- Route parameters: `/users/:id` -- access via `req.params.id`.
- Query parameters: `/users?page=1&limit=10` -- access via `req.query.page`.
- Request body: the data sent with POST/PUT requests. Requires `express.json()` middleware to parse.
- Sending JSON responses: `res.status(200).json({ data: users })`.
- Middleware: functions that execute between receiving the request and sending the response. Think of it like a conveyor belt in a factory. Each middleware station inspects the item (request), does something to it (logging, authentication, validation), and either passes it to the next station or rejects it. Middleware runs in the order you define it.

**Resources:**

- Express Getting Started Guide -- https://expressjs.com/en/starter/installing.html
- Express Routing Guide -- https://expressjs.com/en/guide/routing.html

---

### 8. Working with TypeScript in Express

Express was written in JavaScript. Making it work well with TypeScript requires some specific knowledge.

**Key concepts to learn:**

- Typing request and response objects: `Request` and `Response` types from `@types/express`.
- Creating interfaces for your data: define what a `User` looks like, what a `Resource` looks like. Use these types everywhere.
- Typing request bodies and parameters: Express generic types allow you to specify the shape of `req.body`, `req.params`, and `req.query`.
- Typing middleware: middleware functions have the signature `(req: Request, res: Response, next: NextFunction) => void`.
- Avoiding `any`: the whole point of TypeScript is type safety. Using `any` defeats the purpose. If you find yourself reaching for `any`, ask your mentor for help typing it properly.

**Resources:**

- TypeScript Express Tutorial -- https://blog.logrocket.com/how-to-set-up-node-typescript-express/
- DefinitelyTyped: Express Types -- https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/express

---

### 9. SQL Fundamentals

Before using an ORM, you should understand what is happening at the database level.

**Key concepts to learn:**

- Relational databases: data is stored in tables (like spreadsheets). Each table has rows (records) and columns (fields).
- Primary keys: a unique identifier for each row. Usually an auto-incrementing integer or a UUID.
- Foreign keys: a column that references the primary key of another table. This is how relationships are defined.
- Relationships: one-to-many (a user has many posts), many-to-many (a user belongs to many teams, a team has many users -- requires a join table).
- Basic SQL:
  - `SELECT * FROM users WHERE age > 18` -- read data.
  - `INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com')` -- create data.
  - `UPDATE users SET name = 'Bob' WHERE id = 1` -- update data.
  - `DELETE FROM users WHERE id = 1` -- delete data.
  - `JOIN` -- combine rows from multiple tables based on a related column.
  - `ORDER BY` -- sort results.
  - `LIMIT/OFFSET` -- pagination.

**Resources:**

- SQLBolt -- https://sqlbolt.com/ -- Interactive SQL tutorials that run in the browser.
- PostgreSQL Official Tutorial -- https://www.postgresql.org/docs/current/tutorial.html

---

### 10. PostgreSQL with Node.js

An ORM (Object-Relational Mapper) lets you interact with your database using TypeScript objects instead of raw SQL strings.

**Key concepts to learn:**

- ORM choice: **Prisma** is recommended for beginners. It has excellent documentation, a declarative schema file, auto-generated types, and an intuitive query API. TypeORM is the other common choice -- it uses decorators and is closer to traditional ORMs if you have experience with those.
- Defining models: describe your tables and their columns in the ORM's schema format.
- Connecting to the database: configure the connection string (host, port, database name, username, password).
- Basic CRUD operations: create a record, read records (with filtering), update a record, delete a record -- all through the ORM's API rather than raw SQL.

**Resources:**

- Prisma Getting Started -- https://www.prisma.io/docs/getting-started
- TypeORM Documentation -- https://typeorm.io/

---

### 11. Database Migrations

Migrations are version control for your database schema. Just as Git tracks changes to your code, migrations track changes to your database structure.

**Key concepts to learn:**

- Why migrations matter: without them, you cannot reproduce your database structure, collaborate with other developers, or deploy reliably.
- Creating migrations: each migration is a file that describes a change (add a table, add a column, change a type).
- Running migrations: apply pending migrations to bring the database up to date.
- Rolling back: undo a migration if something went wrong.
- How your ORM handles this: Prisma uses `prisma migrate dev` and `prisma migrate deploy`. TypeORM has its own migration CLI.

**Resources:**

- Prisma Migrate -- https://www.prisma.io/docs/concepts/components/prisma-migrate
- TypeORM Migrations -- https://typeorm.io/migrations

---

### 12. Environment Configuration

Your application needs configuration values (database URL, API keys, port number). These must not be hardcoded.

**Key concepts to learn:**

- Why hardcoding is bad: different environments (development, staging, production) need different values. Committing secrets to Git is a security risk.
- `.env` files: a file at the root of your project containing key-value pairs like `DATABASE_URL=postgresql://localhost:5432/mydb`.
- `dotenv` package: loads `.env` values into `process.env` so your code can access them.
- Creating a config module: a single place in your code that reads and validates all environment variables. Import this module instead of reading `process.env` directly throughout your code.
- `.env.example`: a committed file showing which environment variables are needed (with placeholder values). This documents what configuration your app requires without exposing actual secrets.

**Resources:**

- dotenv Documentation -- https://github.com/motdotla/dotenv
- 12-Factor App: Config -- https://12factor.net/config

---

### 13. Error Handling in Express

Proper error handling is the difference between an application that is debuggable and one that silently fails in mysterious ways.

**Key concepts to learn:**

- Express error handling middleware: a middleware with four parameters `(err, req, res, next)`. Express recognizes the four-argument signature and routes errors to it.
- Creating custom error classes: extend the built-in `Error` class to create specific error types like `NotFoundError`, `ValidationError`, `UnauthorizedError`. Include an HTTP status code and a descriptive message.
- Centralized error handler: a single error handling middleware at the end of your middleware chain that catches all errors, logs them, and sends an appropriate response.
- Async error wrapping: `async` route handlers that throw errors will not be caught by Express automatically. Use the `express-async-errors` package (which patches Express to handle this) or wrap each handler in a `try/catch` that calls `next(error)`.

**Resources:**

- Express Error Handling Guide -- https://expressjs.com/en/guide/error-handling.html
- express-async-errors -- https://github.com/davidbanham/express-async-errors

---

### 14. Authentication

Authentication answers the question: "Who are you?"

**Key concepts to learn:**

- What authentication is: verifying that a user is who they claim to be. Typically done via email and password.
- Password hashing with `bcrypt`: never store passwords in plain text. `bcrypt` produces a one-way hash. When a user logs in, you hash the provided password and compare it to the stored hash. The original password cannot be recovered from the hash.
- JWT (JSON Web Tokens): a token format used to represent claims between two parties. After successful login, the server issues a JWT. The client includes this token in subsequent requests (usually in the `Authorization` header). The server verifies the token's signature to confirm it was issued by the server and has not been tampered with.
  - Structure: header (algorithm), payload (user data, expiration), signature.
  - Access tokens: short-lived tokens used to access protected resources.
- Implementing signup: validate input, check if user exists, hash password, create user, return token.
- Implementing signin: find user by email, compare password hash, return token.
- Auth middleware: a middleware that extracts the token from the request, verifies it, and attaches the user information to the request object. Protected routes use this middleware.

**Resources:**

- JWT.io Introduction -- https://jwt.io/introduction
- bcrypt npm package -- https://github.com/kelektiv/node.bcrypt.js

---

### 15. Authorization

Authorization answers the question: "What are you allowed to do?" It comes after authentication.

**Key concepts to learn:**

- The difference: authentication verifies identity, authorization determines permissions. You must authenticate before you can authorize.
- Role-based access control (RBAC): assign roles to users (e.g., "user", "admin"). Each role has different permissions.
- Authorization middleware: a middleware that checks whether the authenticated user has the required role or ownership to perform the requested action. For example: only admins can delete resources, users can only view their own resources.
- Ownership checks: beyond roles, some actions are restricted to the owner of a resource. "Can this user edit this specific resource?" requires checking that the resource belongs to the user.

**Resources:**

- OWASP: Access Control -- https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- Express Middleware Patterns -- https://expressjs.com/en/guide/using-middleware.html

---

### 16. File Handling

Many applications need to handle file uploads from users.

**Key concepts to learn:**

- `multer`: an Express middleware for handling `multipart/form-data`, the encoding type used for file uploads. It processes the uploaded file and makes it available on `req.file` or `req.files`.
- Handling multipart/form-data: this is different from JSON. The request body contains both file data and text fields encoded in a special format. `multer` handles the parsing.
- Storing files locally: save uploaded files to a directory on the server. Configure `multer` with a destination and filename strategy.
- `fs` module: Node.js built-in module for file system operations. Use the `fs/promises` version for async operations. Key operations: `readFile`, `writeFile`, `unlink` (delete), `mkdir`.
- Cleanup on deletion: when a resource is deleted from the database, its associated files should also be deleted from disk. Handle errors during cleanup gracefully.

**Resources:**

- multer Documentation -- https://github.com/expressjs/multer
- Node.js fs Module -- https://nodejs.org/api/fs.html

---

### 17. Introduction to Testing

Testing gives you confidence that your code works and continues to work as you make changes.

**Key concepts to learn:**

- Why testing matters: manual testing does not scale. Automated tests catch regressions before they reach production. Tests also serve as documentation for how your code is supposed to behave.
- Jest setup with TypeScript: Jest is the most popular testing framework for Node.js. Use `ts-jest` to run TypeScript tests directly.
- Writing unit tests: test individual functions and methods in isolation. A unit test calls a function with known input and asserts the output matches expectations.
- Testing Express routes with `supertest`: `supertest` lets you make HTTP requests to your Express app in tests without starting a real server. Assert on status codes, response bodies, and headers.
- Basic mocking concepts: when testing a function that depends on a database or external service, you "mock" that dependency -- replace it with a fake that returns predetermined values. This isolates the code under test.

**Resources:**

- Jest Documentation -- https://jestjs.io/docs/getting-started
- supertest Documentation -- https://github.com/ladjs/supertest

---

## How to Approach the Project

Start with Part 1 of the project. Your mentor will walk you through the initial setup closely. Focus on understanding each concept before moving to the next part. Do not worry about writing "perfect" code -- learning is iterative. Ask your mentor lots of questions.

The goal is not to finish quickly. The goal is to understand what you are building and why each piece exists. If something does not make sense, stop and ask. That is what your mentor is for.
