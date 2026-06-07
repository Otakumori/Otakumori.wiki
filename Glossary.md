<div align="center">

# Glossary

### Otaku-Mori language, system terms, and project-specific meanings.

`Brand Terms` · `Commerce Terms` · `Security Terms` · `Runtime Terms` · `Operator Language`

<br />

![Glossary](https://img.shields.io/badge/glossary-shared_language-black?style=for-the-badge)
![Brand](https://img.shields.io/badge/brand-otaku_mori-9f7aea?style=for-the-badge)
![Systems](https://img.shields.io/badge/systems-defined-ff8acb?style=for-the-badge)

<br />

> **A system gets easier to build when the words stop shifting underneath it.**

</div>

---

## Purpose

This page defines the language used across Otaku-Mori.

Some terms are technical. Some are brand-specific. Some are operating rules. The point of this glossary is to keep the project’s language consistent so the storefront, codebase, wiki, PRs, roadmap, and future contributors all describe the same ideas the same way.

Otaku-Mori has a specific tone: anime-coded, game-adjacent, dark, nostalgic, and slightly mythic. That tone is allowed to show up in the product experience. The system language underneath still needs to be clear.

---

## Brand and World Terms

| Term | Meaning |
| --- | --- |
| **Otaku-Mori** | The overall brand and platform. A commerce, community, and interactive reward world built around anime and gaming culture. |
| **Mori** | The “forest” layer of the brand language. Used as a world metaphor for discovery, memory, rewards, and exploration. |
| **Commander** | A signed-in user/customer identity concept. Used as a branded alternative to generic account/customer language. |
| **Petals** | The reward currency of Otaku-Mori. Petals may be earned through purchases, actions, mini-games, achievements, campaigns, or admin grants. |
| **The Petal Economy** | The total reward system around earning, spending, capping, granting, and auditing petals. |
| **Runes** | A visual/community language concept used for mysterious messages, status markers, unlocks, or thematic UI. |
| **Soapstones** | Community-style message elements inspired by game-world notes. Intended for short user-facing messages, hints, or interaction markers. |
| **Achievements** | Progression milestones earned by user actions, purchases, exploration, or events. |
| **Titles** | Profile-facing labels users may unlock or equip. |
| **Profile Hub** | The user’s account/profile area, including identity, order history, rewards, achievements, and future inventory-like systems. |
| **Mini-Games** | Interactive site experiences that may create engagement, reward triggers, or seasonal events. |
| **Trade Center** | Planned/future concept for swapping, exchanging, or managing certain digital/profile items. |
| **Memory Card** | Planned/future profile/save-state metaphor for user history, settings, unlocks, and account memory. |
| **Petal Shop** | Planned/future area where petals can be exchanged for digital rewards, profile cosmetics, titles, coupons, or other unlocks. |

---

## Commerce Terms

| Term | Meaning |
| --- | --- |
| **Catalog** | The application-owned product and variant records used by the shop. |
| **Product** | A parent sellable item, such as a shirt, print, keychain, mug, or accessory. |
| **Variant** | A specific sellable version of a product, such as size, color, material, or provider variant. |
| **Provider Mapping** | The trusted server/database relationship between a local product/variant and an external provider product/variant. |
| **Checkout Session** | A server-created Stripe checkout session used to collect payment. |
| **Order** | The application record of a customer purchase. |
| **Order Item** | A specific product/variant/quantity included in an order. |
| **Payment Confirmation** | The trusted indication that payment succeeded. For Stripe, this should come from verified webhook events, not client redirects. |
| **Fulfillment** | The process of handling a paid order through Printify, manual handling, disabled mode, or dry-run behavior. |
| **Fulfillment Attempt** | A record of an attempt to fulfill an order, including mode, provider behavior, success/failure, and diagnostic context. |
| **Provider Cost** | The cost charged by a fulfillment provider such as Printify. |
| **Accounting Ledger** | Records that explain business impact, including customer amount, provider cost, refund amount, tax, expenses, and net effect. |
| **Cents-Only Math** | The rule that money should be stored/calculated as integer cents instead of floating-point decimals. |

---

## Provider Terms

| Term | Meaning |
| --- | --- |
| **Provider** | An external system Otaku-Mori integrates with, such as Stripe, Printify, Clerk, Resend, Redis, or Vercel. |
| **Stripe** | Payment provider used for checkout and payment confirmation. |
| **Printify** | Fulfillment provider used for print-on-demand product/order handling. |
| **Clerk** | Authentication provider used for user identity and sign-in/sign-up flows. |
| **Prisma** | ORM used to manage database access and schema migrations. |
| **PostgreSQL** | Relational database used as the application source of record. |
| **Resend** | Email provider used where email sending is configured. |
| **Redis / Upstash** | Cache, state, or rate-limit infrastructure where configured. |
| **Vercel** | Hosting and deployment platform used for Preview and Production deployments. |

---

## Security Terms

| Term | Meaning |
| --- | --- |
| **Authentication** | Confirming who the user is. Clerk handles this layer. |
| **Authorization** | Deciding what the authenticated user is allowed to do. Admin/internal/provider-write checks live here. |
| **Admin** | A privileged operator/owner role that can access protected controls. |
| **Internal** | A trusted system or automation path, usually protected separately from normal user access. |
| **Provider Write** | Any action that mutates an external provider or triggers a real provider-side effect. |
| **Provider Write Guard** | Server-side protection that prevents unauthorized provider mutations. |
| **Fail Closed** | Missing, invalid, or uncertain configuration blocks the action instead of allowing unsafe fallback behavior. |
| **Webhook Verification** | Confirming a webhook event actually came from the provider, usually through signatures/secrets. |
| **Idempotency** | Processing an event/action only once, even if the same request/event arrives more than once. |
| **Diagnostics** | Health, runtime, status, or debug output used to inspect system behavior. |
| **Minimal Public Diagnostics** | A safe public response that proves the app is alive without exposing sensitive internals. |
| **Secret Hygiene** | Keeping credentials, tokens, database URLs, and webhook secrets out of source control, logs, screenshots, and public output. |

---

## Runtime Terms

| Term | Meaning |
| --- | --- |
| **Local** | Developer machine environment. Should use test credentials and safe defaults. |
| **Preview** | Vercel preview environment, usually tied to a branch or pull request. |
| **Production** | Live customer-facing environment. |
| **Dry Run** | A safe execution mode that simulates or records behavior without real provider side effects. |
| **Manual Mode** | Fulfillment mode where orders are held or recorded for internal/manual handling. |
| **Disabled Mode** | Fulfillment mode where dispatch is intentionally blocked. |
| **Printify Mode** | Fulfillment mode where eligible orders may be sent to Printify. |
| **Development-Only** | A route, flag, or behavior that should exist only in local/development contexts. |
| **Runtime Flag** | An environment variable or config value that changes app behavior at runtime. |

---

## CI and Release Terms

| Term | Meaning |
| --- | --- |
| **CI** | Continuous integration checks that run against code changes. |
| **Quality Gate** | A check that must pass or be acknowledged before a change moves forward. |
| **Blocking Check** | A failed check that prevents merge/release. |
| **Advisory Check** | A failed check that reports risk but does not block by itself. |
| **Baseline Gate** | A strategy where known existing failures are tracked while new regressions are blocked. |
| **Smoke Test** | A lightweight test that confirms a deployed app route or flow works. |
| **E2E Test** | End-to-end browser or full-flow test, often using Playwright. |
| **Preflight** | Validation run before release or deployment. |
| **Rollback** | Returning code/deployment to a previous known-good state. |
| **Release Evidence** | The checks, logs, deployment status, and manual validation used to support a release decision. |

---

## Documentation Terms

| Term | Meaning |
| --- | --- |
| **Wiki** | The GitHub Wiki operator manual for Otaku-Mori. |
| **ADR** | Architecture Decision Record. A documented technical/product decision with context and consequences. |
| **Runbook** | Step-by-step operational guidance for incidents, failures, and recovery. |
| **System Manual** | The full wiki collection explaining how Otaku-Mori works and how to operate it safely. |
| **Source of Truth** | The trusted place where a given kind of information is decided or stored. |
| **Evidence Chain** | The ordered records used to investigate an event, such as checkout session → Stripe event → order → fulfillment attempt → ledger. |

---

## Common Phrases

### “The client can ask. The server decides.”

Means the browser can submit intent, but trusted outcomes are calculated and recorded by the server.

### “Fail closed.”

Means missing or invalid security-critical configuration stops the action. It should not silently allow weaker behavior.

### “Do not fake green CI.”

Means a check should not claim success unless it actually validated what it claims.

### “The ledger explains.”

Means reward, accounting, fulfillment, and commerce effects should be recorded in a way that can be audited later.

### “Keep commerce boring.”

Means checkout, payment confirmation, fulfillment, and accounting should be predictable, testable, and conservative even if the user experience is highly stylized.

---

## Naming Rules

Use consistent words in code, PRs, and docs.

Preferred language:

```text
Petals
Commander
Provider write
Fulfillment attempt
Reward ledger
Accounting ledger
Webhook event
Dry run
Fail closed
Server-authoritative
```

Avoid vague language:

```text
Stuff
Thing
Magic
Helper
Temp
Final
Quick fix
Probably safe
```

The project _can_ be **stylish** without being unclear.

---

## Glossary Summary

Shared language makes the system easier to build.

```text
Brand words create the world.
Technical words protect the system.
Security words define the boundaries.
Release words keep the project honest.
```

When a term becomes important enough to affect code, commerce, security, or user experience, add it here.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Roadmap]]

<br />

`Otaku-Mori System Manual`

</div>