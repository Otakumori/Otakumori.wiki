<div align="center">

# ADRs

### Architecture Decision Records for Otaku-Mori.

`Decisions` · `Tradeoffs` · `Context` · `Consequences` · `Future Review`

<br />

![ADRs](https://img.shields.io/badge/adrs-decision_log-black?style=for-the-badge)
![Context](https://img.shields.io/badge/context-preserved-9f7aea?style=for-the-badge)
![Tradeoffs](https://img.shields.io/badge/tradeoffs-explicit-ff8acb?style=for-the-badge)

<br />

> **A decision without context becomes a mystery later.**

</div>

---

## Purpose

This page records major architecture decisions for Otaku-Mori.

An ADR, or Architecture Decision Record, explains what decision was made, why it was made, what alternatives were considered, and what consequences come with it.

The point is not to make the project look formal for no reason. The point is to keep future decisions from becoming archaeology.

When someone asks, “why did we do it this way?” the answer should not depend on memory.

---

## ADR Format

Use this structure for each decision.

```text
ADR-000: Title

Status:
Accepted, Proposed, Superseded, Deprecated, or Rejected

Date:
YYYY-MM-DD

Context:
What problem existed? What constraints mattered?

Decision:
What did we choose?

Alternatives Considered:
What else was considered?

Consequences:
What improves? What gets harder? What risks remain?

Review Trigger:
When should this decision be revisited?
```

---

## ADR Status Labels

| Status | Meaning |
| --- | --- |
| **Proposed** | Suggested but not fully accepted |
| **Accepted** | Current active decision |
| **Superseded** | Replaced by a newer ADR |
| **Deprecated** | Still exists but should not be extended |
| **Rejected** | Considered and intentionally not chosen |

Do not delete old ADRs just because the system changes. Mark them superseded instead. The history matters.

---

## ADR-001: Use Next.js App Router as the Application Framework

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori needs a framework that can support public pages, authenticated user areas, server-side API routes, provider webhooks, dynamic commerce behavior, and production deployment through Vercel.

The project also needs a structure that can grow from storefront features into profile systems, mini-games, rewards, admin tools, and provider-backed fulfillment.

### Decision

Use Next.js App Router as the primary application framework.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Static site only | Not enough server authority for checkout, auth, webhooks, and rewards |
| Express-only app | More manual infrastructure and less native Vercel alignment |
| Shopify-only storefront | Less control over gamification, custom reward logic, and site identity |
| WordPress/WooCommerce | More plugin dependency and less control over custom commerce/game systems |

### Consequences

This gives Otaku-Mori a strong full-stack foundation with server routes, React UI, and Vercel deployment alignment.

It also means route boundaries, server/client separation, and dynamic rendering behavior need to be handled carefully.

### Review Trigger

Revisit only if Next.js becomes a blocker for commerce reliability, deployment stability, or developer velocity.

---

## ADR-002: Use Clerk for Authentication

**Status:** Accepted  
**Date:** 2026-06-07

### Context

The project needs user accounts, sign-in/sign-up flows, authenticated profile surfaces, customer order access, and admin separation.

Building custom authentication would add security burden and slow the platform down.

### Decision

Use Clerk for authentication.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Custom auth | Higher security risk and maintenance burden |
| Supabase Auth | Supabase was removed from the active stack |
| NextAuth/Auth.js | More self-managed integration work |
| Shopify customer accounts | Too tied to Shopify storefront assumptions |

### Consequences

Clerk reduces auth implementation burden and supports a polished user account experience.

The important constraint is that authentication is not the same as authorization. Admin routes, internal routes, and provider-write routes still need explicit server-side permission checks.

### Review Trigger

Revisit if Clerk becomes too expensive, too restrictive, or incompatible with Otaku-Mori’s user/profile architecture.

---

## ADR-003: Use Prisma with PostgreSQL as the Application Data Layer

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori needs relational data for users, products, variants, checkout sessions, orders, order items, webhook events, rewards, fulfillment attempts, and accounting records.

The data layer needs migrations, type-safe access, and enough structure to explain business events over time.

### Decision

Use Prisma with PostgreSQL.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Firebase/Firestore | Less natural for relational commerce/accounting records |
| Supabase-only architecture | Supabase was removed from the active stack |
| MongoDB | Less ideal for relational order/accounting data |
| Flat-file/static data | Not viable for authenticated commerce and rewards |

### Consequences

Prisma/PostgreSQL gives the project a clear relational source of record.

This creates responsibility around migration safety, schema review, idempotency records, and cents-based accounting.

### Review Trigger

Revisit if Prisma migration behavior or database provider constraints become a recurring blocker.

---

## ADR-004: Use Stripe for Checkout and Payment Confirmation

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori needs a reliable payment provider that can support checkout, payment confirmation, webhook events, and future subscription/coupon behavior.

The app should not directly handle sensitive payment card data.

### Decision

Use Stripe for checkout and payment event confirmation.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| PayPal-only | Less aligned with the current checkout architecture |
| Shopify checkout | Less control over custom commerce/reward integration |
| Manual invoices | Not scalable for customer-facing e-commerce |
| Custom payment handling | Not acceptable due to PCI/security burden |

### Consequences

Stripe gives the app a mature payment flow and webhook-backed event model.

The key security rule is that the Stripe webhook is the trusted payment confirmation path. A customer redirect back to the site is not proof of payment.

### Review Trigger

Revisit if Stripe fees, embedded checkout constraints, or business requirements demand a second payment provider.

---

## ADR-005: Use Printify as the Primary Fulfillment Provider

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori needs a print-on-demand provider for physical merchandise fulfillment. The provider should support product creation/sync and order fulfillment without requiring local inventory.

Printify fits the current business model better than providers that heavily price-gouge the customer or lock the storefront into a less flexible system.

### Decision

Use Printify as the primary fulfillment provider.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Printful | Potentially higher pricing and margin pressure |
| Shopify-only fulfillment | Less control over custom storefront and reward logic |
| Manual fulfillment only | Not scalable |
| Local inventory first | Higher upfront cost and operational complexity |

### Consequences

Printify enables fast catalog and fulfillment operations.

It also introduces provider-write risk. Product sync, inventory sync, and order creation must be protected with server-side authorization and safe runtime modes.

### Review Trigger

Revisit if provider pricing, quality, shipping performance, API limitations, or product coverage becomes unacceptable.

---

## ADR-006: Keep Commerce Server-Authoritative

**Status:** Accepted  
**Date:** 2026-06-07

### Context

The project includes checkout, payments, fulfillment, rewards, and accounting. These areas cannot safely depend on client-declared values.

Client-controlled price, provider IDs, payment state, reward values, or fulfillment state could create underpayment, provider abuse, petal inflation, or corrupted business records.

### Decision

All commerce-sensitive decisions must be server-authoritative.

The client may submit intent. The server calculates and records truth.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Trust client price/variant payloads | Unsafe and easy to manipulate |
| Let client mark checkout complete | Redirects are not payment proof |
| Let client submit reward amounts | Creates reward economy abuse |
| Call providers directly from client | Exposes provider credentials and authority |

### Consequences

This improves safety, auditability, and consistency.

It requires more server-side validation, clearer service functions, stronger tests, and careful webhook handling.

### Review Trigger

This should not be reversed. Revisit only to strengthen the pattern.

---

## ADR-007: Use Ledger-Backed Rewards and Accounting

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori uses petals, achievements, purchase rewards, possible admin grants, and accounting records. These systems need to be explainable after the fact.

A single mutable balance is not enough.

### Decision

Use ledger-backed records for reward and accounting effects.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Store only current balance | Cannot explain how balance was reached |
| Trust client reward events | Unsafe |
| Manual spreadsheet accounting only | Not integrated with order/payment flow |
| Floating-point money records | Risky for currency calculations |

### Consequences

Ledger-backed records make the system more auditable and easier to debug.

They also require discipline around idempotency, source event tracking, and cents-based money math.

### Review Trigger

Revisit if ledger structure becomes too noisy or if reporting/export needs require a more formal accounting subsystem.

---

## ADR-008: Use Vercel for Hosting and Preview Deployments

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori is built on Next.js and benefits from a hosting platform that supports Next.js deployment, preview deployments, environment separation, and production aliases.

### Decision

Use Vercel as the deployment platform.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Self-hosted VPS | More operational burden |
| Netlify | Less aligned with the current Next.js/Vercel workflow |
| Shopify-hosted site | Less control over custom app stack |
| Static hosting only | Not enough for auth, webhooks, and dynamic commerce |

### Consequences

Vercel supports fast preview and production deployment workflows.

The risk is environment mismatch. Preview and Production must be configured intentionally, especially for Stripe, Printify, database, fulfillment, and diagnostics.

### Review Trigger

Revisit if Vercel build/runtime constraints become a recurring blocker.

---

## ADR-009: Treat CI as Honest Validation, Not Decoration

**Status:** Accepted  
**Date:** 2026-06-07

### Context

The project has multiple quality concerns: TypeScript, linting, tests, preview smoke checks, security audit policy, workflow command correctness, and environment-dependent behavior.

Some suites may have known pre-existing failures. Some checks may require infrastructure such as a database.

### Decision

CI should be baseline-aware and honest.

Critical paths should block. Known baseline failures should be tracked. Advisory checks should be labeled advisory. Workflows should not claim to validate infrastructure they do not provision.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Strict full suite immediately | Can block unrelated work if known baseline failures exist |
| Advisory everything | Too weak for commerce/security risk |
| Ignore failing checks | Creates false confidence |
| Test DB-backed APIs without DB | Invalid signal |

### Consequences

This makes CI more useful and less performative.

It requires clear workflow names, documented gate policy, and follow-up work to reduce the baseline over time.

### Review Trigger

Revisit when known failing suites are resolved and the project can move toward stricter enforcement.

---

## ADR-010: Keep GitHub Wiki as the Operator Manual

**Status:** Accepted  
**Date:** 2026-06-07

### Context

Otaku-Mori has enough moving parts that decisions, runbooks, and system rules need to be documented somewhere visible.

The GitHub Wiki is easy to browse from the repository and works well for operator-oriented documentation.

### Decision

Use the GitHub Wiki as the main operator manual.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| README only | Too small for architecture, runbooks, and system policy |
| Docs inside repo only | Versioned, but less visible from the Wiki tab |
| External Notion/Google Doc | Easier to drift away from the repo |
| No documentation | Too risky for a growing commerce system |

### Consequences

The wiki becomes the first place to look for system behavior, deployment rules, security posture, and runbooks.

It must be kept current. A stale wiki creates false confidence.

### Review Trigger

Revisit if documentation needs outgrow GitHub Wiki or if docs-as-code becomes a stronger requirement.

---

## ADR Template

Copy this for future decisions.

```text
## ADR-011: Title

**Status:** Proposed  
**Date:** YYYY-MM-DD

### Context

Explain the problem, constraints, risks, and why the decision matters.

### Decision

Explain the chosen path.

### Alternatives Considered

| Alternative | Reason Not Chosen |
| --- | --- |
| Option A | Reason |
| Option B | Reason |

### Consequences

Explain what improves, what gets harder, and what risks remain.

### Review Trigger

Explain when this decision should be revisited.
```

---

## ADR Maintenance Rules

```text
Do not delete old ADRs.
Mark replaced decisions as Superseded.
Link newer ADRs when one decision replaces another.
Keep dates specific.
Record tradeoffs honestly.
Do not rewrite history just because the system changed.
```

---

## ADR Summary

ADRs keep the project from forgetting itself.

```text
Record the decision.
Record the context.
Record the tradeoffs.
Record the consequences.
Revisit when reality changes.
```

The goal is not paperwork. The goal is continuity.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Runbooks]]

<br />

`Otaku-Mori System Manual`

</div>