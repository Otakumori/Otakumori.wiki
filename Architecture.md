<div align="center">

# Architecture

### The shape of Otaku-Mori beneath the storefront.

`Next.js App Router` · `Server Authority` · `Provider Boundaries` · `Commerce Safety`

<br />

![Layered System](https://img.shields.io/badge/architecture-layered_system-9f7aea?style=for-the-badge)
![Trust Model](https://img.shields.io/badge/trust-server_authoritative-ff8acb?style=for-the-badge)
![Risk](https://img.shields.io/badge/focus-commerce_safety-black?style=for-the-badge)

<br />

> **The brand can feel like a world. The backend has to behave like a machine.**

</div>

---

## Purpose

This page explains how Otaku-Mori is structured from the inside out.

The public site is meant to feel immersive: dark, nostalgic, game-adjacent, and alive. The architecture underneath has a different purpose. It needs to be predictable. It needs to separate display from authority. It needs to protect checkout, provider writes, rewards, fulfillment, diagnostics, and user data from accidental trust leaks.

The simplest rule is this:

```text
The client can request.
The server decides.
The provider confirms.
The database remembers.
The ledger explains.
```

That rule should guide every major feature.

---

## System Map

```text
Browser
  |
  | Home · Shop · Cart · Profile · Mini-Games · Community UI
  v
Next.js App Router
  |
  | Pages · Layouts · Server Components · Client Components
  v
Route Handlers
  |
  | API Routes · Webhooks · Admin Routes · Diagnostics
  v
Application Services
  |
  | Commerce · Fulfillment · Rewards · Security · Accounting
  v
Data and Providers
  |
  | Prisma · PostgreSQL · Stripe · Printify · Clerk · Resend · Redis · Vercel
```

Otaku-Mori should be treated as a layered application. The UI creates the experience. The server creates trust. The database records state. External providers confirm the parts of reality the app does not own by itself.

---

## Core Layers

| Layer | Owns | Must Avoid |
| --- | --- | --- |
| **Experience Layer** | Home, shop, profile, cart UI, mini-games, visual systems, interaction design | Deciding trusted business outcomes |
| **Route Layer** | API routes, webhooks, admin endpoints, diagnostics, request boundaries | Trusting raw client claims |
| **Domain Layer** | Commerce rules, rewards, fulfillment, accounting, provider policies | Scattering business rules across random components |
| **Data Layer** | Prisma models, migrations, ledgers, order state, user state | Storing unverified state as if it were truth |
| **Provider Layer** | Stripe, Printify, Clerk, Resend, Redis, Vercel-specific behavior | Mutating provider state without authorization |
| **Validation Layer** | TypeScript, lint, unit tests, integration tests, smoke tests | Pretending known failures are clean |

---

## Experience Layer

The experience layer is the part customers actually feel.

It includes:

```text
Home page
Shop pages
Cart surfaces
Checkout entry points
Profile hub
Wishlist
Mini-games
Petal interactions
Blog/community surfaces
Navigation
Themed UI components
```

This layer can be expressive. It can be weird, soft, nostalgic, dramatic, or game-like. That is part of the Otaku-Mori identity.

But it should not own truth.

A button can ask to start checkout. It cannot decide that a payment succeeded.

A mini-game can submit a completed action. It cannot decide the final petal reward.

A product card can display a price. It cannot be the authority for what Stripe charges.

---

## Route Layer

The route layer is where requests cross into server-controlled territory.

This layer includes:

```text
Public API routes
Authenticated API routes
Admin API routes
Internal routes
Stripe webhooks
Printify webhooks
Health/status routes
Diagnostics routes
Provider sync routes
```

The route layer should answer three questions before doing anything important:

```text
Who is asking?
Are they allowed?
What is the safest response if configuration is missing?
```

For public routes, the safest output is minimal.

For admin routes, authorization must be enforced server-side.

For provider-write routes, failure should be closed by default.

---

## Domain Layer

The domain layer is the rulebook of the app.

It owns decisions like:

```text
Can this product be sold?
Can this checkout session be created?
Has this payment already been processed?
Can this order be fulfilled?
Which fulfillment mode applies?
How many petals should this action grant?
Has this reward already been granted?
How should this order affect accounting?
```

This is where Otaku-Mori becomes more than a collection of pages.

The more business logic lives in clear service functions, the easier the app is to test, audit, and extend.

---

## Data Layer

The data layer is the app's memory.

It should preserve the state needed to explain what happened:

```text
Users
Products
Variants
Orders
Order items
Checkout sessions
Webhook events
Reward ledgers
Petal ledgers
Fulfillment attempts
Tax ledger entries
Business expenses
```

The database should not just store outcomes. It should help explain them.

A good commerce record should answer:

```text
Who placed the order?
What did they buy?
What did Stripe confirm?
Was fulfillment attempted?
What provider was used?
Were rewards granted?
What accounting effect was recorded?
```

---

## Provider Layer

External providers are powerful because they connect Otaku-Mori to real-world effects. That also makes them dangerous.

| Provider | Role | Main Risk |
| --- | --- | --- |
| **Clerk** | Authentication and user identity | Confusing signed-in access with admin authorization |
| **Stripe** | Checkout and payment confirmation | Trusting redirects instead of signed webhook events |
| **Printify** | Product and fulfillment provider | Allowing unguarded provider writes |
| **Prisma / PostgreSQL** | Application source of record | Unsafe migrations or inconsistent records |
| **Resend** | Email delivery | Sending live email during unsafe preview/testing |
| **Redis** | Cache, temporary state, or rate/state support where configured | Silent degradation when configuration is missing |
| **Vercel** | Hosting, preview deployments, production deployments | Environment mismatch between preview and production |

Provider integrations should be wrapped behind explicit service boundaries where possible. A route should not casually mutate Stripe, Printify, or fulfillment state without passing through authorization and runtime policy checks.

---

## Trust Boundary

The most important boundary in the app is the line between what the client says and what the server verifies.

```text
Client input
  ↓
Server authentication
  ↓
Server authorization
  ↓
Database validation
  ↓
Provider confirmation
  ↓
Server-side decision
  ↓
Recorded result
```

Unsafe pattern:

```text
Client: This order is paid.
Server: Okay.
```

Safe pattern:

```text
Stripe: This payment is complete.
Server: Signature verified.
Server: Event not processed before.
Server: Order state updated.
Server: Fulfillment, rewards, and accounting handled.
```

---

## High-Risk Areas

| Area | Why It Matters |
| --- | --- |
| **Checkout** | Directly affects money and order state |
| **Stripe Webhooks** | Can duplicate, forge, or miss payment side effects if mishandled |
| **Printify Sync / Orders** | Can mutate provider state or create real-world fulfillment effects |
| **Fulfillment Runtime** | Can send, hold, disable, or dry-run order dispatch |
| **Rewards** | Can inflate the petal economy if client-controlled |
| **Admin APIs** | Can expose privileged data or mutate protected state |
| **Diagnostics** | Can leak environment or provider details |
| **Prisma Migrations** | Can change production data shape |
| **CI Workflows** | Can create false confidence if checks are advisory but described as blocking |

---

## Server-Authority Pattern

Use this pattern for high-risk actions:

```text
Client Intent
  ↓
Authenticate
  ↓
Authorize
  ↓
Validate State
  ↓
Calculate Result
  ↓
Call Provider if allowed
  ↓
Record Outcome
```

This applies to checkout, fulfillment, reward grants, admin operations, sync jobs, and diagnostics.

---

## Runtime Behavior

Otaku-Mori should distinguish between live behavior and safe validation behavior.

| Mode | Meaning |
| --- | --- |
| **Production** | Customer-facing live environment |
| **Preview** | Vercel preview environment for validation |
| **Dry Run** | Simulates or records behavior without real provider side effects |
| **Printify Mode** | Allows eligible fulfillment through Printify |
| **Manual Mode** | Holds or records fulfillment for manual handling |
| **Disabled Mode** | Blocks fulfillment dispatch |
| **Development-only** | Safe only in local/dev contexts |

Runtime flags should never become a substitute for authorization. A dry-run route can still be sensitive. A disabled provider write still needs to avoid leaking privileged data.

---

## Recommended Code Direction

The architecture should keep moving toward:

```text
Small route handlers
Centralized authorization guards
Centralized provider-write policy
Explicit service functions
Idempotent webhook handling
Cents-only money math
Ledger-backed reward and accounting records
Preview-safe validation
Minimal public diagnostics
```

The less scattered the rules are, the easier it is to make Otaku-Mori bigger without making it fragile.

---

## Architecture Review Checklist

Before adding or changing a system, ask:

```text
Does this affect money?
Does this affect orders?
Does this affect provider state?
Does this affect rewards?
Does this expose diagnostics?
Does this require admin/internal access?
Does this need idempotency?
Does this need a database migration?
Does this behave differently in preview and production?
Does this belong in a reusable service instead of a route/component?
```

If the answer is yes, document the behavior and add validation evidence.

---

## Architecture Summary

Otaku-Mori can be imaginative at the surface because the lower layers are disciplined.

The site can have petals, runes, profiles, mini-games, and strange little moments because the backend stays boring where it matters: checkout, fulfillment, rewards, security, and accounting.

That is the balance.

```text
Make the world feel alive.
Make the money path predictable.
Make the trust boundary obvious.
Make every important action explainable.
```

---

<div align="center">

[[Home]] · [[Commerce System]] · [[Security Model]] · [[Database]] · [[Deployment]]

<br />

`Otaku-Mori System Manual`

</div>