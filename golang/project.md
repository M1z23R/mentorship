# Go Project - Asset Management API

This project is designed to teach Go through building a real-world REST API. It's structured in parts that intentionally shift requirements to simulate real-life situations where clients change priorities and scope evolves.

**Rules:**
- Use PostgreSQL as your database
- Follow the standard Go project layout (`cmd/`, `internal/`, etc.)
- Use `chi` or `gin` for routing, `pgx` for database access
- Write tests as you go
- Each part builds on the previous - don't plan ahead and don't skip any part
- All the complications are intentional

---

### Part 1 - Core API

Build an asset management API with the following requirements:

**Authentication**
- Signup (email + password, hash with bcrypt)
- Signin (return a JWT token)

**Authorization**
- User role:
  - Can create assets
  - Can read their own assets (get one, get many with pagination)
  - Cannot view other users' assets
  - Cannot delete assets
- Admin role:
  - Everything a user can do
  - Can view and delete any user's assets
  - Can promote users to admin

**Asset Resource**
- Create an asset (name, description, owner)
- Get a single asset (by ID)
- Get many assets (with pagination - limit/offset)
- Delete an asset (admin only)

*Mentor notes: Evaluate project structure (cmd/internal layout), error handling patterns, middleware design (auth, authorization), SQL query quality, pagination implementation, input validation.*

---

### Part 2 - Google OAuth

Add support for Google signin/signup.

- Email is the source of truth - if a user signed up with email/password and later signs in with Google using the same email, link the accounts
- Support both authentication methods going forward

*Mentor notes: Evaluate OAuth flow implementation, account linking logic, handling edge cases (what if Google returns a different email? what if the account is already linked?). Check for proper token validation.*

---

### Part 3 - File Uploads

The asset entity should now include:
- `name` (string)
- `files` (multiple files per asset)
- `owner` (relation to user)

Update the asset creation endpoint to accept multiple file uploads.
- Store files locally in an `uploads/` directory
- Make sure the directory is created if it doesn't exist
- When an asset is deleted, remove its associated files from disk

*Mentor notes: Evaluate multipart handling, file cleanup on deletion (what happens if file deletion fails mid-way?), database schema changes (how are files tracked?), migration quality. Check for path traversal vulnerabilities in file handling.*

---

### Part 4 - Cloud Storage Migration

Swap local file storage for AWS S3.

Create a migration script that:
- Uploads each locally stored file to S3
- Updates the asset entity to reference the S3 location
- Deletes the local file after successful upload

The system must be backwards compatible during migration. Imagine the migration will take weeks to complete across all assets. Some assets will still reference local files while others point to S3.

The API should seamlessly serve files regardless of where they're stored.

*Mentor notes: Evaluate migration script safety (idempotency - can it be run multiple times safely? error handling - what if S3 upload succeeds but DB update fails? partial failure - what if it crashes mid-way?). Check for a proper abstraction layer (interface for storage backends). Evaluate the backwards compatibility approach.*

---

### Part 5 - Email Microservice and 2FA

Create a separate microservice for sending emails.

Implement 2FA using email verification:
- When signing up, send a confirmation email with a verification link/code
- The user must verify their email before the account is fully active
- Unverified accounts cannot perform any actions

The email service should be a separate Go application (separate `cmd/` entry point or separate repository) communicating with the main API via HTTP or gRPC - your choice.

*Mentor notes: Evaluate service boundaries (is the split clean?), inter-service communication design (HTTP vs gRPC, error handling across the network), email verification flow (token generation, expiry, replay prevention - can the same token be used twice?). Check how the system handles the email service being down.*

---

### Part 6 - Credit-Based Payments

Implement a credit-based payment system using Stripe or PayPal.

- Each asset creation costs X credits
- Users can purchase credit packs
- If a user has insufficient credits, asset creation should fail with a clear error
- Track all credit transactions (purchases, spending, current balance)

*Mentor notes: Evaluate payment integration (webhook handling - are webhooks idempotent? what about duplicate webhooks?), transaction safety (what if payment succeeds but credit update fails? what if the process crashes between payment confirmation and credit allocation?), credit balance consistency (can a race condition cause negative balance?).*

---

### Part 7 - Subscription Plans

Add subscription-based payments alongside the credit system.

Define subscription tiers (e.g., Basic, Pro, Enterprise) each including:
- A set number of asset creations per billing period
- Different feature limits (file size caps, files per asset)

Requirements:
- Users can subscribe to a plan via Stripe/PayPal
- Track usage against subscription limits
- Handle plan upgrades and downgrades
- Subscription usage resets each billing period

*Mentor notes: Evaluate subscription lifecycle management (what happens on renewal? on cancellation?), usage tracking accuracy, billing period reset logic, edge cases (what if subscription expires mid-month? what if a user upgrades - do they get a prorated reset? what about the existing credit system - do credits and subscriptions coexist?).*

---

### Part 8 - Super Admin Role

Introduce a new "Super Admin" role.

- Create a seed command or script that creates a Super Admin user if none exists (e.g., `go run ./cmd/seed`)
- Super Admin capabilities:
  - Cannot create assets - read and delete only
  - Full user management: create, remove, promote/demote users and admins
  - View system-wide statistics (total users, total assets, revenue)
- Super Admin cannot be created through the normal signup flow

*Mentor notes: Evaluate seed implementation (idempotent? secure default password handling?), role hierarchy enforcement (admin cannot promote to super admin, super admin cannot be demoted via normal admin endpoints), preventing privilege escalation. Check the authorization middleware - has it grown too complex? Does it need refactoring?*

---

### Part 9 - Organizations

Implement an "organizations" feature - team-based multi-tenancy.

- Admins are organization owners and can create/manage one organization
- Users can be members of multiple organizations
- An admin can only be part of the organization they own (max one)
- Organization-scoped access:
  - Admins manage assets and users within their organization only
  - Users see only assets belonging to organizations they're in
  - Super Admin has full control across all organizations
- Asset creation is now scoped to an organization

*Mentor notes: Evaluate multi-tenancy approach (shared database with org_id filtering vs schema per org - discuss trade-offs), query scoping (are there ANY queries that could leak data between organizations?), organization lifecycle (what happens when an admin is demoted? when an organization is deleted? when a user is removed from an org - what about their assets?). This is the most architecturally complex part - review the data model carefully.*
