# Nest.js Project - Content Publishing Platform API

This project is designed to teach Nest.js through building a real-world REST API. Requirements change intentionally between parts to simulate real-life situations where clients shift priorities and scope evolves.

If you've already completed a previous mentorship project, this one is deliberately different so you face fresh problems rather than re-implementing something you've already solved.

**Rules:**
- Use TypeScript with strict mode enabled
- Use Nest.js
- Use PostgreSQL as your database
- Organize by modules (one module per feature)
- No server-side rendering, no templating engines
- Write tests as you go
- Each part builds on the previous - don't plan ahead, don't skip parts
- All the complications are intentional

---

### Part 1 - Core API

Build a content publishing platform where users create and manage articles.

**Authentication**
- Signup (email + password, hash with bcrypt)
- Signin (return a JWT token)

**Authorization**
- Author role:
  - Can create articles (title, body, status: draft/published)
  - Can read their own articles (single + list with pagination)
  - Can update their own articles
  - Cannot view other authors' draft articles
  - Can view any author's published articles
  - Cannot delete articles
- Editor role:
  - Everything an author can do
  - Can view all articles (including other authors' drafts)
  - Can delete any article
  - Can promote authors to editors

**Article Resource**
- Create an article (title, body, status defaults to draft)
- Get a single article (by ID, respecting visibility rules)
- Get many articles (with pagination, filterable by status and author)
- Update an article (only own articles for authors)
- Delete an article (editor only)
- Publish an article (change status from draft to published)

*Mentor notes: Evaluate module structure, proper use of Nest decorators, guards for auth/authorization, DTOs with class-validator, service layer separation, repository pattern. Are visibility rules enforced at the query level or only in application logic?*

---

### Part 2 - GitHub OAuth

Add support for GitHub signin/signup.

- Email is the source of truth - if a user signed up with email/password and later signs in with GitHub using the same email, link the accounts
- Support both authentication methods going forward
- Use Passport.js with `@nestjs/passport` for the integration

*Mentor notes: Evaluate Passport strategy implementation, how guards are composed (JWT + GitHub), account linking logic. Is the OAuth flow handled cleanly through Nest's module system?*

---

### Part 3 - Categories and Tags

Articles should now support categorization:

- **Categories** - An article belongs to exactly one category. Categories are predefined by editors (CRUD for editors only, authors can only read/assign).
- **Tags** - An article can have multiple tags. Tags are free-form - authors can create new tags when writing an article, or reuse existing ones.
- **Filtering** - Update the "get many articles" endpoint to support filtering by category, by tags (articles matching ANY of the provided tags), by author, and by status. Filters should be combinable.
- **Full-text search** - Add a search endpoint that searches across article title and body using PostgreSQL's built-in full-text search (`tsvector`/`tsquery`). Support ranking results by relevance.

*Mentor notes: Evaluate the many-to-many relationship design (tags), one-to-many (categories), migration quality. Is full-text search implemented with proper PostgreSQL indexes (GIN index on tsvector)? How does filtering interact with the existing visibility rules (an author searching shouldn't see other authors' drafts)? Are query parameters validated with DTOs?*

---

### Part 4 - Comments and Reactions

Users can now interact with published articles.

**Comments**
- Any authenticated user can comment on published articles
- Comments have a body and an author
- Support nested replies (one level deep - a reply to a comment, but no reply to a reply)
- Authors can delete comments on their own articles
- Editors can delete any comment
- Users can edit and delete their own comments

**Reactions**
- Any authenticated user can react to a published article (like, bookmark)
- A user can only react once per type per article (can't like the same article twice)
- Add reaction counts to the article response (total likes, total bookmarks)
- Add a "has the current user reacted?" indicator to the article response

*Mentor notes: Evaluate nested comment implementation (how is the parent-child relationship modeled? self-referencing foreign key? adjacency list?), reaction uniqueness enforcement (database constraint or application logic?), N+1 query risk when loading articles with reaction counts and user-specific reaction status. Is the comment deletion permission logic clean or getting tangled with the existing authorization?*

---

### Part 5 - Notification Microservice

Create a separate Nest.js microservice for handling notifications.

This microservice should:
- Send email notifications (using a provider like SendGrid, Mailgun, or a local SMTP server)
- Be a separate Nest application communicating with the main API

Implement:
- Email verification on signup (2FA) - user must verify email before account is active
- Notification when an article is published (email the author a confirmation)
- Notification when an editor deletes someone's article (email the author)
- Notification when someone comments on your article

*Mentor notes: Evaluate Nest's microservice transport layer (TCP, Redis, RabbitMQ - which did they choose and why?), `@MessagePattern` and `@EventPattern` usage, service boundaries. How does the main API handle the notification service being unavailable? Is publishing an article blocked if the notification fails? Are notifications fire-and-forget or guaranteed delivery?*

---

### Part 6 - Article Versioning

Implement revision history for articles.

- Every time an article is updated, save the previous version as a revision
- Each revision stores: the full article content at that point, who made the change, and when
- Authors can view the revision history of their own articles
- Editors can view revision history of any article
- Authors can restore a previous revision (which creates a new revision with the restored content)
- Published articles that are updated go back to draft status (require re-publishing)

*Mentor notes: Evaluate the versioning data model (separate revisions table? JSONB snapshots? event sourcing?), storage efficiency (storing full snapshots vs diffs), the restore flow (does it handle edge cases like restoring a version that had a category that no longer exists?). How does versioning interact with the existing update endpoint - is it transparent or does the API change?*

---

### Part 7 - Super Admin and Content Moderation

Introduce a new "Super Admin" role and content moderation capabilities.

- Create a seed command (standalone script or Nest CLI command) that creates a Super Admin if none exists
- Super Admin capabilities:
  - Cannot create or author articles
  - Can read and delete any article across the platform
  - Full user management: create, remove, promote/demote authors and editors
  - Can flag articles as "under review" (a new status that hides the article from public view)
  - View platform-wide analytics (total users, total articles by status, most active authors, most popular categories)
- Super Admin cannot be created through signup

*Mentor notes: Evaluate seed implementation, the new "under review" status (how does it interact with the existing draft/published flow? can an author still edit a flagged article? what happens to comments and reactions on a flagged article?), role hierarchy enforcement, analytics implementation (are stats calculated on the fly or pre-aggregated? any caching?). Has the guard/authorization system grown unwieldy? Does it need refactoring?*

---

### Part 8 - Workspaces

Implement a "workspaces" feature - collaborative content publishing.

- Editors can create and manage one workspace
- Authors can be members of multiple workspaces
- An editor can only belong to the workspace they own
- Workspace-scoped content:
  - Articles created within a workspace belong to that workspace
  - Authors can only see articles in workspaces they belong to
  - Editors manage articles and members within their workspace only
  - Super Admin has full control across all workspaces
- Authors can still have personal articles outside of any workspace
- Categories are now per-workspace (each workspace has its own set of categories)
- Tags remain global (shared across workspaces)

*Mentor notes: Evaluate multi-tenancy approach (shared DB with workspace_id vs schema isolation), query scoping (can a user in Workspace A ever see Workspace B's articles?), the "personal vs workspace" article distinction (how is this modeled?), per-workspace categories vs global tags (does this complicate the search/filter logic?). What happens when an editor is demoted - who owns the workspace? What happens to the workspace articles? This is architecturally the hardest part.*

---

### Part 9 - Payments

Implement a payment system using a provider of your choice: **Stripe**, **PayPal**, or **Paddle**.

**Credit-Based Publishing**
- Creating a draft is free
- Publishing an article costs X credits
- Users can purchase credit packs through the payment provider
- If insufficient credits, publishing fails with a clear error (article stays as draft)
- Track all credit transactions (purchases, spending, refunds)
- When an editor deletes a published article, refund the publishing credits to the author

**Subscription Plans**
- Define subscription tiers (e.g., Free, Professional, Enterprise) each including:
  - A monthly limit on published articles
  - Feature access (e.g., Free tier has no full-text search, Professional gets analytics on their articles, Enterprise gets unlimited publishing)
- Users can subscribe through the payment provider
- Track usage against subscription limits
- Handle plan upgrades and downgrades
- Usage resets each billing period
- Credits and subscriptions coexist - subscriptions cover the base allowance, credits can be used for overages

*Mentor notes: Evaluate payment provider integration (webhook handling, idempotency, duplicate events), transaction safety (what if payment succeeds but credit update fails?), the refund flow (what prevents abuse - e.g., publish, get refund via deletion, repeat?), credit balance consistency under concurrent requests. How do subscriptions and credits interact? What happens when a subscription expires - do remaining credits still work? How does workspace billing work - is it the workspace owner's subscription/credits that are charged? Is the payment provider abstracted behind an interface so switching providers is feasible?*
