# Node.js Project - Resource Management API

This project is designed to teach Node.js and TypeScript through building a real-world REST API. Requirements change intentionally between parts to simulate real-life situations where clients modify requirements as the project evolves.

---

## Rules

- Use TypeScript with strict mode enabled.
- Use PostgreSQL as your database.
- Use feature-folder structure (e.g., `src/auth/`, `src/resource/`) for Express, or modules for Nest.js.
- No server-side rendering, no templating engines.
- Write tests as you go.
- Each part builds on the previous one. Do not plan ahead and do not skip parts.
- If your goal is to learn Node.js, choose the ORM or library you are more comfortable with.
- If your goal is to also learn a specific ORM, choose the one you are less comfortable with.

---

## Part 1 - Core API

Build a resource management API with authentication, authorization, and basic CRUD operations.

### Authentication

- **Signin:** email and password.
- **Signup:** email and password. Hash the password with bcrypt before storing it.

### Authorization

Two roles: **user** and **admin**.

**User role:**
- Can read resources: get one by ID, get many with pagination.
- Can create a resource.
- Cannot view other users' resources.
- Cannot delete resources.

**Admin role:**
- Everything a user can do.
- Can delete resources.
- Can view any user's resources.
- Can promote users to admins.

### Resource

- Create a resource.
- Get a single resource by ID.
- Get many resources with pagination.
- Delete a resource (admin only).

### Mentor Notes

Evaluate: project structure (feature folders), TypeScript usage (proper typing, no `any`), error handling patterns, middleware design, SQL/ORM query quality, pagination implementation (offset-based is fine for now).

---

## Part 2 - Google OAuth

Add support for Google signin and signup alongside the existing email/password authentication.

- Email is the source of truth. If a user signed up with email and password and later signs in with Google using the same email, link the accounts.
- Support both authentication methods going forward. A user who linked their account can sign in with either method.

### Mentor Notes

Evaluate: OAuth flow implementation, account linking logic, handling edge cases (what if the Google email does not match any existing account? what if a Google-only user tries to sign in with a password they never set?).

---

## Part 3 - File Uploads

The resource entity should now include the following fields:

- `name` (string)
- `files` (multiple files per resource)
- `owner` (relation to user)

Update the resource creation endpoint to accept multiple files using `multer`.

- Store files locally in an `uploads/` directory.
- Ensure the directory exists at startup (create it if it does not).
- When a resource is deleted, remove its associated files from disk.

### Mentor Notes

Evaluate: multer configuration, file cleanup on deletion (what happens if deletion fails midway through removing files?), database schema changes, migration quality (does it handle existing data?).

---

## Part 4 - Cloud Storage Migration

Replace local file storage with AWS S3.

Create a migration script that:

1. Uploads each locally stored file to S3.
2. Updates the resource entity to reference the S3 location.
3. Deletes the local file after successful upload.

Additional requirements:

- Make the system backwards compatible while the migration is in progress. Assume it will take a month or more for the entire migration to complete.
- The API should seamlessly serve files regardless of where they are stored (locally or in S3).

### Mentor Notes

Evaluate: migration script safety (idempotency -- can it be run multiple times without breaking things? error handling -- what happens if S3 upload succeeds but database update fails? partial failure -- what if it crashes halfway through?), abstraction layer for storage (interface or strategy pattern for local vs S3), backwards compatibility approach (how does the code decide where to find a file?).

---

## Part 5 - Email Microservice and 2FA

Create a **separate microservice** for sending emails.

Implement two-factor authentication using email verification:

- When a user signs up, send a confirmation email.
- The user must verify their email address before the account becomes fully active.
- The email service is a separate Node.js application that communicates with the main API.

### Mentor Notes

Evaluate: service boundaries (what belongs in the email service vs the main API?), inter-service communication design (synchronous HTTP? message queue? what are the trade-offs?), email verification flow (token generation, token expiry, preventing replay attacks), error handling across services (what if the email service is down when a user signs up?).

---

## Part 6 - Credit-Based Payments

Implement a credit-based payment system using PayPal or Stripe.

- Each resource creation costs a defined amount of credits.
- Users can purchase credit packs (predefined bundles of credits).
- If a user has insufficient credits, resource creation fails with a clear error message.
- Track all credit transactions: purchases (credits added) and spending (credits deducted).

### Mentor Notes

Evaluate: payment integration (webhook handling -- are events processed idempotently? what about duplicate webhook deliveries?), transaction safety (what if payment succeeds but the credit update fails? what if the application crashes between payment confirmation and credit update?), credit balance consistency (can a race condition cause a user to spend credits they do not have?).

---

## Part 7 - Subscription Plans

Add subscription-based payments alongside the existing credit system.

Define subscription tiers (e.g., Basic, Pro, Enterprise), each including:

- A set number of resource creations per billing period.
- Different feature access levels.

Requirements:

- Users can subscribe via Stripe or PayPal.
- Track usage against subscription limits.
- Handle plan upgrades and downgrades.

### Mentor Notes

Evaluate: subscription lifecycle management (creation, renewal, cancellation, expiration), usage tracking (how are limits enforced? what resets the counter?), billing period resets (what happens at the boundary?), edge cases (what happens when a subscription expires mid-billing period? what if a user downgrades and has already exceeded the lower tier's limits? what happens to unused credits when switching to a subscription?).

---

## Part 8 - Super Admin Role

Introduce a new **Super Admin** role.

- Create a seed script that creates a Super Admin user if none exists.
- Super Admin capabilities:
  - Cannot create resources (read and delete only).
  - Full user management: add, remove, promote and demote users and admins.
  - View system-wide statistics (total users, total resources, total revenue, etc.).
- Super Admin cannot be created through normal signup. The only way to create one is through the seed script.

### Mentor Notes

Evaluate: seed implementation (idempotent? safe to run multiple times?), role hierarchy enforcement (does the code properly check that Super Admin restrictions are enforced -- e.g., cannot create resources?), preventing privilege escalation (can an admin promote themselves to Super Admin? can a Super Admin be demoted? what prevents unauthorized role changes?).

---

## Part 9 - Organizations (Teams)

Implement a teams feature for organization-based multi-tenancy.

- Admins are team owners. An admin can own at most one team.
- An admin can only be part of the team they own.
- Users can be members of multiple teams.
- Resource creation is now scoped to a team.

**Team-scoped access:**

- Admins only have control over their own team: they can manage members, view resources, and perform admin actions within their team only.
- Users see only resources within teams they belong to.
- Super Admin has full control across all teams.

### Mentor Notes

Evaluate: multi-tenancy approach (how is team scoping implemented? is it enforced at the query level or the application level?), query scoping (is there any scenario where data leaks between teams?), team lifecycle (what happens when an admin is demoted -- who owns the team? what happens when a team owner is deleted?), access control complexity (how does the authorization middleware handle team context? does every query include the team scope?).
