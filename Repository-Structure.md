<div align="center">

# Repository Structure

### Where code belongs, what each area owns, and how to avoid turning the repo into a junk drawer.

`Next.js` · `App Router` · `Components` · `Prisma` · `Scripts` · `Tests` · `Workflows`

<br />

![Repo](https://img.shields.io/badge/repo-structured-black?style=for-the-badge)
![Boundaries](https://img.shields.io/badge/boundaries-explicit-9f7aea?style=for-the-badge)
![Ownership](https://img.shields.io/badge/ownership-clear-ff8acb?style=for-the-badge)

<br />

> **A clean repo is not about neatness. It is about making the right change obvious.**

</div>

---

## Purpose

This page explains how the Otaku-Mori repository should be read and maintained.

The project has several different kinds of code living together: public pages, API routes, server services, commerce logic, provider integrations, Prisma schema, tests, scripts, assets, and GitHub workflows.

Without clear boundaries, a feature can slowly turn into scattered logic across components, routes, scripts, and provider calls. That makes the app harder to test, harder to secure, and harder to change.

The goal is simple:

```text
Pages render experiences.
Routes enforce boundaries.
Services own business rules.
Prisma records state.
Tests protect behavior.
Scripts automate repeatable work.
Workflows validate changes.
```

---

## High-Level Layout

The exact tree may change over time, but the repository should generally be understood like this:

```text
.
├── app/
├── components/
├── lib/
├── prisma/
├── public/
├── scripts/
├── tests/
├── .github/
├── package.json
├── pnpm-lock.yaml
├── next.config.*
├── tsconfig.json
└── README.md
```

If a new folder does not fit into this mental model, document why it exists.

---

## `app/`

The `app/` directory owns Next.js App Router routes.

It may include:

```text
Pages
Layouts
Route handlers
Server components
Client components tied closely to a route
API routes
Webhook routes
Admin/internal routes
```

### What Belongs Here

```text
Route-specific UI
Route-specific loading/error states
API route handlers
Webhook entry points
Page-level composition
Metadata tied to route behavior
```

### What Does Not Belong Here

```text
Reusable domain logic
Provider API clients scattered across route files
Large business rules embedded in components
Secrets or raw environment dumps
Test-only debug behavior exposed to production
```

### Rule

A route handler should be the doorway, not the whole building.

If a route is doing too much, move the business logic into a service function.

---

## `app/api/`

The `app/api/` area is high-risk because it receives requests and can trigger server-side behavior.

API routes may include:

```text
Public endpoints
Authenticated endpoints
Admin endpoints
Internal endpoints
Stripe webhooks
Printify webhooks
Commerce routes
Diagnostics routes
Provider sync routes
```

### API Route Expectations

Every API route should be clear about:

```text
Is it public?
Does it require authentication?
Does it require admin/internal authorization?
Does it mutate data?
Does it call a provider?
Does it affect money?
Does it grant rewards?
Does it need idempotency?
Does it fail closed when env vars are missing?
```

### Rule

If a route can touch money, rewards, fulfillment, provider writes, diagnostics, or admin data, treat it as sensitive.

---

## `components/`

The `components/` directory owns reusable UI pieces.

It may include:

```text
Navigation
Header/footer elements
Product cards
Profile widgets
Cart UI
Home sections
Hero pieces
Interactive visual components
Shared layout elements
```

### What Belongs Here

```text
Reusable presentation logic
Small interactive UI components
Brand visual systems
Page section components
Shared customer-facing UI
```

### What Does Not Belong Here

```text
Stripe secret logic
Printify provider calls
Database writes
Admin authorization decisions
Reward grant authority
Fulfillment decisions
```

### Rule

Components can display state and collect intent. They should not decide trusted outcomes.

---

## `lib/`

The `lib/` directory should hold reusable application logic.

This is where shared services, guards, utilities, and provider wrappers should live when they are not route-specific.

Possible areas:

```text
Auth guards
Admin authorization helpers
Provider-write guards
Commerce services
Reward services
Fulfillment services
Accounting helpers
Stripe helpers
Printify helpers
Database utilities
Formatting utilities
Validation utilities
```

### What Belongs Here

```text
Reusable server-side logic
Shared domain functions
Provider clients/wrappers
Authorization helpers
Money/accounting helpers
Reward calculation logic
Fulfillment dispatch logic
```

### What Does Not Belong Here

```text
Route-only JSX
One-off page layout code
Secrets as constants
Hardcoded production credentials
Duplicate provider logic already handled elsewhere
```

### Rule

If two routes need the same business rule, that rule probably belongs in `lib/`.

---

## `prisma/`

The `prisma/` directory owns database schema and migrations.

It may include:

```text
schema.prisma
migrations/
seed files
database-related setup
```

### What Belongs Here

```text
Data model definitions
Migration history
Seed behavior where configured
Database source-of-truth structure
```

### What Does Not Belong Here

```text
Runtime business logic
Provider API calls
Raw production data dumps
Secrets
Ad hoc SQL that is not documented
```

### Rule

Prisma changes should be reviewed as business changes, not just technical changes.

A schema change can affect checkout, rewards, order history, fulfillment, and accounting.

---

## `scripts/`

The `scripts/` directory owns repeatable automation.

Scripts may support:

```text
Environment validation
Service validation
Build checks
Catalog validation
Asset processing
Security scans
Performance budgets
Seed/unseed behavior
Operational exports
Feature flag helpers
```

### What Belongs Here

```text
Repeatable command-line tasks
Validation utilities
Maintenance tasks
Build/deploy helpers
One-off migrations only if documented and safe
```

### What Does Not Belong Here

```text
Undocumented production mutations
Hardcoded secrets
Provider writes without dry-run protection
Scripts that bypass authorization expectations
```

### Rule

If a script can affect production data, provider state, rewards, orders, or accounting, document its expected environment and safety behavior.

---

## `tests/`

The `tests/` directory owns behavior protection.

Tests may include:

```text
Unit tests
Integration tests
API tests
E2E tests
Smoke tests
Accessibility tests
Performance tests
Critical commerce tests
```

### What Belongs Here

```text
Tests for business rules
Tests for route behavior
Tests for webhook behavior
Tests for idempotency
Tests for auth/authorization boundaries
Tests for safe commerce behavior
```

### What Does Not Belong Here

```text
Live provider writes without explicit safety
Tests that require infrastructure but do not declare it
Tests that depend on production secrets
Unlabeled baseline failures
```

### Rule

A test should make risk clearer. If it fails because required infrastructure is missing, either provision the infrastructure or label the check honestly.

---

## `.github/`

The `.github/` directory owns GitHub-specific project automation.

It may include:

```text
workflows/
pull request templates
issue templates
dependabot config
code owners
```

### What Belongs Here

```text
CI workflows
Preview validation workflows
Security audit workflows
PR/issue templates
Repository automation
```

### What Does Not Belong Here

```text
Application business logic
Secrets
Commands that do not exist in package.json
Provider writes without safety controls
```

### Rule

Workflows must call real commands and provision the infrastructure required by the tests they run.

---

## `public/`

The `public/` directory owns static public assets.

It may include:

```text
Images
Icons
Fonts if legally allowed
Static files
Public metadata assets
```

### What Belongs Here

```text
Public assets safe for browser access
Brand imagery
Static icons
Openly served files
```

### What Does Not Belong Here

```text
Private source files
Secrets
Customer uploads that should be protected
Licensed files that should not be publicly redistributed
```

### Rule

Anything in `public/` should be treated as visible to the world.

---

## Root Config Files

The root of the repository usually contains project-level configuration.

Examples:

```text
package.json
pnpm-lock.yaml
tsconfig.json
next.config.*
eslint config
prettier config
playwright config
vitest config
README.md
```

### Root File Rule

Root files should be limited to project-wide configuration and essential documentation.

Do not let the root become a dump for temporary scripts, exported data, screenshots, or provider payloads.

---

## Naming Rules

Use names that explain responsibility.

Good names:

```text
authorizeProviderWrite
createCheckoutSession
recordWebhookEvent
dispatchFulfillment
grantPetals
calculateOrderEconomics
validateServices
```

Weak names:

```text
helper
thing
misc
utils2
newStuff
fix
finalFinal
```

A name should make the boundary clearer.

---

## Where New Code Should Go

| New Thing | Likely Location |
| --- | --- |
| New public page | `app/` route |
| New API route | `app/api/` |
| New reusable UI component | `components/` |
| Route-specific component | Nearby route folder or components area, depending on reuse |
| Commerce rule | `lib/` service/domain area |
| Auth/admin guard | `lib/` security/auth area |
| Stripe helper | `lib/` provider or commerce area |
| Printify helper | `lib/` provider or fulfillment area |
| Prisma model | `prisma/schema.prisma` plus migration |
| Validation script | `scripts/` |
| Unit test | `tests/` or colocated test pattern if repo uses one |
| GitHub Action | `.github/workflows/` |

---

## Sensitive Areas

Changes in these areas need extra review:

```text
app/api/
app/api/webhooks/
app/api/internal/
app/api/admin/
lib/security/
lib/stripe/
lib/printify/
lib/fulfillment/
lib/rewards/
lib/accounting/
prisma/
.github/workflows/
```

These areas can affect money, provider state, admin access, secrets, or production stability.

---

## Anti-Patterns

Avoid these patterns:

```text
Business logic buried inside UI components.
Provider calls directly inside public components.
Client-controlled price or reward values.
Debug routes left public.
Workflow commands that do not exist.
Database-backed smoke tests without a database.
One-off scripts with production side effects.
Duplicate webhook handling in multiple places.
Secrets committed to source control.
```

Most production problems begin as a boundary problem.

---

## Code Review Checklist

Before approving structural changes, ask:

```text
Does this code live in the right place?
Is business logic reusable and testable?
Is the route boundary clear?
Is authorization handled server-side?
Does this duplicate provider logic?
Does this touch a sensitive area?
Does this require wiki updates?
Does this require tests?
Does this require env variable documentation?
```

---

## Repository Summary

The repository should make the correct path obvious.

```text
Routes receive.
Services decide.
Providers confirm.
Prisma records.
Tests protect.
Workflows validate.
Docs explain.
```

If a future contributor can find the right place without asking, the structure is doing its job.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Local Development]]

<br />

`Otaku-Mori System Manual`

</div>