<div align="center">

# Database

### The memory layer for users, products, orders, rewards, fulfillment, and accounting.

`Prisma` · `PostgreSQL` · `Migrations` · `Ledgers` · `Webhook Events` · `Order State`

<br />

![Database](https://img.shields.io/badge/database-postgresql-black?style=for-the-badge)
![ORM](https://img.shields.io/badge/orm-prisma-9f7aea?style=for-the-badge)
![State](https://img.shields.io/badge/state-ledger_backed-ff8acb?style=for-the-badge)

<br />

> **The database should not just remember outcomes. It should explain them.**

</div>

---

## Purpose

This page documents how Otaku-Mori should treat its database layer.

The database is the project’s memory. It records users, products, variants, checkout sessions, orders, rewards, fulfillment attempts, webhook events, accounting records, and other business-critical state.

That means database changes are never just “schema changes.” They change what the application can remember, prove, recover, and explain.

A good database layer should answer:

```text
Who did this belong to?
What happened?
When did it happen?
What provider confirmed it?
Was it already processed?
What business effect did it create?
Can the result be audited later?
```

---

## Database Stack

| Area | Current Direction |
| --- | --- |
| **ORM** | Prisma |
| **Database** | PostgreSQL |
| **Primary connection** | `DATABASE_URL` |
| **Migration system** | Prisma migrations |
| **Local inspection** | Prisma Studio |
| **Money format** | Integer cents, not floating-point currency |
| **Sensitive data rule** | Do not expose raw secrets, provider payloads, or private customer data publicly |

---

## Core Rule

The database should preserve trusted state, not unverified claims.

Unsafe pattern:

```text
Client says order is paid.
Database records order as paid.
```

Safe pattern:

```text
Stripe sends signed webhook.
Server verifies signature.
Server checks idempotency.
Database records payment/order state.
```

Unsafe pattern:

```text
Client says reward is 500 petals.
Database records 500 petals.
```

Safe pattern:

```text
Server validates trusted event.
Server calculates reward.
Database records reward ledger entry.
```

---

## Data Ownership Map

| Data Area | Source of Truth |
| --- | --- |
| User identity | Clerk plus local user record where needed |
| Product sellable state | Local catalog tables |
| Provider product mapping | Local product/variant records synced from provider |
| Checkout session | Server-created Stripe checkout session and local record |
| Payment confirmation | Stripe webhook |
| Order state | Local order tables updated from trusted events |
| Fulfillment state | Local fulfillment attempt/order records |
| Reward balance | Reward and petal ledgers |
| Accounting impact | Accounting ledger records |
| Webhook processing | Webhook event/idempotency records |

---

## Important Model Categories

The exact Prisma schema may evolve, but the model categories should stay understandable.

| Category | Purpose |
| --- | --- |
| **User / Account Models** | Connect authenticated identity to local profile, commerce, and reward state |
| **Product Models** | Store product listings, variants, provider mapping, pricing, and active state |
| **Checkout Models** | Track checkout sessions and payment flow state |
| **Order Models** | Store customer orders, line items, totals, ownership, and fulfillment state |
| **Webhook Event Models** | Preserve provider event processing and idempotency |
| **Reward / Petal Models** | Track petal grants, balances, reasons, caps, and achievements |
| **Fulfillment Models** | Record provider/manual/disabled fulfillment attempts and results |
| **Accounting Models** | Record cents-based business impact, refunds, tax, provider cost, and expenses |
| **Content / Community Models** | Store pages, posts, comments, soapstone/rune concepts, or other content surfaces where implemented |

---

## Commerce-Related Records

Commerce records should explain the complete customer purchase chain.

```text
Product
  ↓
Product Variant
  ↓
Checkout Session
  ↓
Stripe Event
  ↓
Order
  ↓
Order Item
  ↓
Fulfillment Attempt
  ↓
Reward Ledger
  ↓
Accounting Ledger
```

If an order investigation starts, this is the evidence path.

---

## Product and Variant Data

Product records should explain what the shop can sell.

Product data should answer:

```text
What is the product?
Is it active?
What variants exist?
What does each variant cost?
Which provider product does it map to?
Which provider variant does it map to?
What images are safe to display?
Can checkout use this product right now?
```

Product records should not rely on client-submitted provider IDs during checkout. Provider mapping should come from trusted local records.

---

## Checkout and Order Data

Checkout and order records should explain what happened between customer intent and confirmed payment.

They should answer:

```text
Who initiated checkout?
Which products and variants were selected?
What Stripe session was created?
Did Stripe confirm payment?
Was the event already processed?
What order was created?
What items were included?
What totals were recorded?
```

Order state should be updated from trusted server/provider events, not from client redirects alone.

---

## Webhook Event Records

Webhook event records protect idempotency and auditability.

They should help answer:

```text
Which provider sent this event?
What event ID was received?
Was the signature verified?
Was the event processed already?
What action did the app take?
Did processing fail?
When did processing happen?
```

Webhook event records are important because providers may deliver the same event more than once.

Duplicate delivery should not create duplicate orders, rewards, fulfillment attempts, or accounting records.

---

## Fulfillment Records

Fulfillment records should explain what happened after an order became eligible for fulfillment.

They should answer:

```text
Was fulfillment attempted?
Which mode was active?
Was it Printify, manual, disabled, or dry-run?
Which provider request was made?
Did it succeed?
Did it fail?
What error was recorded safely?
Can an admin diagnose the failure later?
```

Fulfillment attempts matter because provider actions can create real-world consequences.

---

## Reward and Petal Records

Reward data should be ledger-backed.

A reward ledger should explain:

```text
Who received petals?
How many petals were granted?
Why were they granted?
Which trusted event caused the grant?
Was a cap applied?
Was this grant idempotent?
Who granted it if it was manual/admin?
```

The petal economy should not be based on client-declared amounts.

Good reward records make abuse easier to detect and correction easier to perform.

---

## Accounting Records

Accounting records should use integer cents.

They should explain:

```text
Customer amount
Stripe amount
Provider cost
Refund amount
Tax amount
Business expense
Net effect
Source event
Order relationship
Admin/export visibility
```

Avoid floating-point money values. Cents-based integer math is easier to audit and less error-prone.

---

## Migration Policy

Database migrations should be intentional.

Before merging a migration, ask:

```text
What tables are added, changed, or removed?
What columns are added, changed, or removed?
Is any existing data affected?
Is a backfill required?
Can old code tolerate the new schema?
Can new code tolerate existing data?
Can the migration run safely in preview?
Can the migration run safely in production?
Is rollback possible?
```

A migration changes the shape of the application’s memory. Treat it with respect.

---

## Prisma Commands

Common Prisma/database commands:

```bash
pnpm db:deploy
pnpm db:studio
pnpm db:seed
```

Other scripts may exist depending on the repo state, but database commands should always be checked against `package.json` before adding them to CI or documentation.

---

## Migration Safety Checklist

Use this checklist before applying production-impacting schema changes.

```text
Prisma client generates.
Migration applies cleanly.
Preview database was tested.
Production data impact is understood.
No destructive change is hidden inside a large PR.
Indexes are considered where query volume matters.
Required columns have safe defaults or backfill plan.
Rollback or mitigation path is known.
Environment variables are configured.
```

---

## Data Privacy

The database may contain customer and operational data.

Do not expose publicly:

```text
Customer email addresses
Shipping addresses
Order details
Raw provider payloads
Payment identifiers beyond what is operationally needed
Webhook secrets
Database URLs
Admin emails or internal allowlists
```

Admin exports and diagnostics should require authorization.

---

## Database Failure Modes

| Failure | Risk | Safer Handling |
| --- | --- | --- |
| Missing `DATABASE_URL` | App cannot access persistence | Fail DB-backed routes clearly |
| Migration not applied | Runtime/schema mismatch | Apply migration intentionally |
| Duplicate webhook processing | Duplicate orders/rewards/fulfillment | Use idempotency records |
| Client-controlled reward writes | Petal inflation | Server-calculated ledger entries |
| Floating-point money math | Rounding/accounting errors | Use integer cents |
| Unsafe destructive migration | Data loss | Review, backup, stage, migrate carefully |
| Public diagnostics exposing DB info | Information leak | Minimal public health output |

---

## Investigation Path

When debugging a commerce/database issue, follow evidence in order.

```text
User
  ↓
Product / Variant
  ↓
Checkout Session
  ↓
Stripe Webhook Event
  ↓
Order
  ↓
Order Item
  ↓
Fulfillment Attempt
  ↓
Reward Ledger
  ↓
Accounting Ledger
```

Do not start by guessing. Start with the record chain.

---

## Database Summary

The database is not just storage.

It is memory, evidence, and accountability.

```text
Store trusted state.
Preserve the event trail.
Use ledgers for rewards and accounting.
Make migrations intentional.
Keep private data private.
Make every important outcome explainable.
```

If the storefront is the world customers see, the database is the archive that proves what actually happened.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Runbooks]]

<br />

`Otaku-Mori System Manual`

</div>