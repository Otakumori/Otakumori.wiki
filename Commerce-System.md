<div align="center">

# Commerce System

### The money path, fulfillment path, reward path, and ledger path.

`Stripe` · `Printify` · `Prisma` · `Fulfillment Runtime` · `Petals` · `Accounting`

<br />

![Commerce](https://img.shields.io/badge/commerce-server_authoritative-ff8acb?style=for-the-badge)
![Payments](https://img.shields.io/badge/payments-stripe-black?style=for-the-badge)
![Fulfillment](https://img.shields.io/badge/fulfillment-printify-9f7aea?style=for-the-badge)

<br />

> **The storefront can feel magical. The money path should be boring, exact, and explainable.**

</div>

---

## Purpose

This page documents how Otaku-Mori handles commerce.

Commerce is the highest-risk part of the application because it connects customer intent to real payment state, provider fulfillment, reward grants, order history, and accounting records.

The goal is not just to make checkout work. The goal is to make checkout trustworthy.

A good commerce system should be able to answer:

```text
What did the customer try to buy?
What did the server approve?
What did Stripe confirm?
What did the database record?
What fulfillment action happened?
What reward was granted?
What accounting effect was created?
```

If the system cannot answer those questions clearly, it is not ready to be treated as reliable.

---

## Commerce Doctrine

Otaku-Mori commerce should follow one rule above everything else:

```text
The client sends intent.
The server validates truth.
Stripe confirms payment.
Printify handles fulfillment only when allowed.
The database records what happened.
The ledger explains why it happened.
```

The browser should never be trusted for final commerce truth.

The client may submit:

```text
Product selection
Variant selection
Quantity intent
Cart intent
Checkout request
```

The server must decide:

```text
Final price
Product availability
Variant validity
Checkout session structure
Payment state
Reward amount
Fulfillment mode
Provider write permission
Accounting totals
```

---

## End-to-End Flow

```text
Product Catalog
  |
  | Product and variant records define what can be sold
  v
Shop Interface
  |
  | Customer browses and chooses items
  v
Cart Intent
  |
  | Client asks to begin checkout
  v
Server Validation
  |
  | Server validates product, variant, price, and availability
  v
Stripe Checkout Session
  |
  | Stripe handles payment collection
  v
Stripe Webhook Confirmation
  |
  | Server verifies signed event and processes payment state
  v
Order Record
  |
  | Database records order, items, checkout state, and customer ownership
  v
Fulfillment Dispatch
  |
  | Runtime mode decides Printify, manual, disabled, or dry-run behavior
  v
Reward Grant
  |
  | Server calculates petals and achievements from trusted events
  v
Accounting Ledger
  |
  | Cents-based records explain business impact
  v
Customer Order History
```

---

## Commerce Trust Boundary

The most important line in commerce is the boundary between customer intent and verified state.

Unsafe pattern:

```text
Client: This item costs $10.
Server: Okay.
```

Safe pattern:

```text
Client: I want to buy this item.
Server: I will look up the product and calculate the Stripe session.
```

Unsafe pattern:

```text
Client: My payment succeeded.
Server: Mark order paid.
```

Safe pattern:

```text
Stripe: Payment succeeded.
Server: Signature verified.
Server: Event not processed before.
Server: Mark order paid.
```

Unsafe pattern:

```text
Client: Grant me 500 petals.
Server: Granted.
```

Safe pattern:

```text
Server: Trusted order completed.
Server: Calculate eligible reward.
Server: Check cap and idempotency.
Server: Record reward ledger entry.
```

---

## System Ownership

| Commerce Area | Source of Truth |
| --- | --- |
| Product existence | Database / synced catalog |
| Variant availability | Database / provider-aware catalog state |
| Customer intent | Client request |
| Final price | Server-side calculation |
| Payment success | Stripe webhook |
| Order ownership | Database |
| Fulfillment mode | Server runtime configuration |
| Provider write permission | Server authorization guard |
| Petal reward amount | Server reward logic |
| Accounting effect | Server ledger logic |

---

## Product Catalog

The catalog is the application-owned product layer.

It should answer:

```text
What is this product?
Is it active?
What variants can be sold?
What does each variant cost?
What images should be shown?
Which provider product or variant does this map to?
Can this item be checked out right now?
```

The shop UI should display catalog data. It should not directly become the source of pricing, provider identity, or fulfillment truth.

### Catalog Responsibilities

| Responsibility | Why It Matters |
| --- | --- |
| Store product records | Gives the app a stable sellable layer |
| Store variant records | Prevents ambiguous product selection |
| Track active/inactive state | Blocks checkout for unavailable items |
| Preserve provider mapping | Allows fulfillment without trusting client input |
| Store display assets | Keeps public shop rendering fast and consistent |
| Support sync state | Helps diagnose Printify/catalog mismatches |

---

## Checkout

Checkout begins when a customer asks to purchase something. That request is only intent.

The server should validate:

```text
Is the product active?
Is the variant active?
Is the requested quantity valid?
Is the price server-approved?
Is the customer allowed to buy this?
Is Stripe configured?
Is the checkout session safe to create?
```

Then the server creates the Stripe checkout session.

### Checkout Must Not Trust

```text
Client-provided price
Client-provided provider product ID
Client-provided provider variant ID
Client-provided reward amount
Client-provided fulfillment status
Client-provided payment success
```

The client can ask to buy. The server builds the purchase.

---

## Stripe

Stripe is the payment provider.

Stripe checkout may collect the payment, but the Stripe webhook is the trusted confirmation path.

A customer returning from checkout is not enough to mark an order paid.

### Stripe Flow

```text
Server creates Stripe checkout session
  ↓
Customer completes Stripe checkout
  ↓
Stripe sends signed webhook
  ↓
Server verifies signature
  ↓
Server checks idempotency
  ↓
Server updates order/payment state
  ↓
Server triggers fulfillment/rewards/accounting where appropriate
```

### Stripe Webhook Rules

| Rule | Reason |
| --- | --- |
| Verify webhook signature | Prevent forged events |
| Fail closed when webhook secret is missing | Avoid accepting unauthenticated payment events |
| Process idempotently | Prevent duplicate order, reward, or fulfillment effects |
| Treat webhook as payment authority | Redirects are not proof of payment |
| Log safely | Avoid leaking customer or provider-sensitive payloads |

---

## Printify

Printify is the fulfillment provider.

Printify integration is powerful because it can create real provider-side effects. That means Printify writes must be protected.

Examples of sensitive Printify/provider actions:

```text
Product sync
Inventory sync
Order creation
Fulfillment dispatch
Shipping/rate operations
External provider mutation
Debug/test provider triggers
```

These actions should not be public. They should require admin, internal, or provider-write authorization depending on the route.

### Printify Rules

| Rule | Reason |
| --- | --- |
| Do not trust client provider IDs | Prevent checkout/fulfillment manipulation |
| Protect provider writes | Avoid unauthorized external side effects |
| Fail closed when required env is missing | Avoid unsafe fallback behavior |
| Record fulfillment attempts | Make failures diagnosable |
| Keep preview behavior safe | Avoid accidental real-world orders |

---

## Fulfillment Runtime

Fulfillment should be runtime-controlled so that preview, production, manual handling, and disabled states behave clearly.

| Mode | Meaning |
| --- | --- |
| **Printify** | Eligible orders can be dispatched to Printify |
| **Manual** | Order is held or recorded for internal/manual handling |
| **Disabled** | Fulfillment dispatch is intentionally blocked |
| **Dry Run** | The action is simulated or recorded without live provider side effects |

Runtime mode should decide what fulfillment can do. Authorization should decide who is allowed to trigger or inspect it.

Runtime flags are not a replacement for security.

---

## Fulfillment Flow

```text
Trusted paid order exists
  ↓
Server checks fulfillment mode
  ↓
Server checks provider-write permission where needed
  ↓
Server validates provider mapping
  ↓
Server dispatches or records fulfillment behavior
  ↓
Server records fulfillment attempt
  ↓
Order history/admin diagnostics can explain result
```

Fulfillment should not happen because a client claims an order is paid. It should happen only after trusted payment/order state exists.

---

## Rewards and Petals

Petals are part of the Otaku-Mori reward economy.

Rewards must be server-calculated, capped where needed, and recorded in a ledger. The reward system should be generous enough to feel meaningful, but strict enough that it cannot be inflated through client manipulation.

### Reward Sources

| Source | Example |
| --- | --- |
| Purchase reward | Petals granted after a trusted paid order |
| Mini-game reward | Server-validated game action |
| Achievement reward | Milestone or progression trigger |
| Admin grant | Authorized owner/operator action |
| Seasonal campaign | Event-based reward logic |

### Reward Flow

```text
Trusted event occurs
  ↓
Server validates eligibility
  ↓
Server calculates reward amount
  ↓
Server checks cap and idempotency
  ↓
Server writes reward ledger
  ↓
User balance updates
```

### Reward Rules

```text
Never trust client-declared reward amounts.
Never grant the same event twice.
Record why the reward was granted.
Respect daily or event-specific caps.
Keep admin grants protected.
```

---

## Accounting

Accounting records should explain business impact.

Money should be represented in integer cents, not floating-point decimals.

Accounting should be able to explain:

```text
Customer amount
Stripe amount
Provider cost
Tax amount
Refund amount
Business expense
Net effect
Ledger source
```

### Accounting Principles

| Principle | Why It Matters |
| --- | --- |
| Use cents-only math | Avoid floating point money errors |
| Preserve source events | Makes audit/review possible |
| Record refunds separately | Keeps order economics explainable |
| Track provider cost | Shows actual fulfillment impact |
| Keep admin exports protected | Accounting data is sensitive |

---

## Webhook Idempotency

Webhooks can be delivered more than once. The app must treat duplicate delivery as normal.

A safe webhook process should look like:

```text
Receive event
  ↓
Verify signature
  ↓
Check event ID or idempotency record
  ↓
If already processed, no-op safely
  ↓
If new, process event
  ↓
Record processed event
```

This protects against duplicate orders, duplicate petals, duplicate fulfillment attempts, and duplicate accounting records.

---

## Common Failure Modes

| Failure | Expected Behavior |
| --- | --- |
| Missing Stripe webhook secret | Fail closed |
| Invalid Stripe signature | Reject |
| Duplicate Stripe event | Idempotent no-op |
| Missing Printify token | Do not provider-write |
| Product inactive | Block checkout |
| Variant mismatch | Block checkout |
| Missing provider mapping | Hold or fail fulfillment safely |
| Fulfillment dispatch failure | Record attempt and expose safe admin diagnostics |
| Reward already granted | Prevent duplicate grant |
| Accounting mismatch | Preserve ledger evidence for review |
| Preview env missing database | Do not run DB-dependent smoke as if infrastructure exists |

---

## Preview Safety

Preview deployments should prove behavior without causing real-world damage.

Preview-safe validation should confirm:

```text
The app builds.
Required env vars are present.
Public routes respond.
Health routes return minimal safe output.
Checkout paths do not create live charges.
Fulfillment does not create unintended provider orders.
Provider-write routes remain protected.
Webhook routes fail closed when secrets are missing.
```

If a preview workflow tests a database-backed API route, the workflow must provision a database. Otherwise, the test is not proving application behavior. It is proving the environment is incomplete.

---

## Production Safety

Production commerce should only be changed with clear validation evidence.

Before production commerce changes, confirm:

```text
Stripe mode is correct.
Stripe webhook secret is configured.
Printify credentials are correct.
Fulfillment mode is intentional.
Dry-run is disabled only when live fulfillment is intended.
Database migrations are reviewed.
Provider-write routes are protected.
Admin diagnostics are protected.
Rewards are server-calculated.
Accounting records use cents-based values.
```

---

## Dangerous Changes

These changes need extra review:

| Change | Why It Is Dangerous |
| --- | --- |
| Changing checkout session creation | Can affect price/payment behavior |
| Changing Stripe webhook handling | Can break paid order processing |
| Changing Printify dispatch | Can create or block real fulfillment |
| Changing reward grants | Can inflate or suppress the petal economy |
| Changing order schema | Can corrupt customer/order history |
| Changing accounting logic | Can make business records unreliable |
| Changing provider-write guards | Can expose external mutation routes |
| Changing CI smoke endpoints | Can make checks falsely fail or falsely pass |

---

## Commerce Review Checklist

Before merging commerce work, ask:

```text
Does this affect money?
Does this affect payment state?
Does this affect checkout?
Does this affect Stripe?
Does this affect Printify?
Does this affect fulfillment?
Does this affect rewards?
Does this affect accounting?
Does this affect order history?
Does this rely on client-provided truth?
Does this need idempotency?
Does this need admin or internal authorization?
Does this behave safely in preview?
```

If the answer is yes, the PR should include validation evidence.

---

## Recommended Test Coverage

Commerce should have tests around:

```text
Checkout session validation
Inactive product blocking
Variant mismatch blocking
Stripe webhook signature behavior
Stripe webhook idempotency
Order persistence
Fulfillment mode selection
Dry-run fulfillment behavior
Reward grant calculation
Duplicate reward prevention
Accounting cents math
Admin/export authorization
```

Known baseline failures should be separated from critical commerce regressions. A failing unrelated suite should not hide a real checkout or webhook failure.

---

## Operator Notes

When debugging commerce, follow the chain of evidence instead of guessing.

Start here:

```text
Product record
  ↓
Variant record
  ↓
Checkout session
  ↓
Stripe event
  ↓
Webhook event record
  ↓
Order record
  ↓
Fulfillment attempt
  ↓
Reward ledger
  ↓
Accounting ledger
```

If one link is missing, that is where the investigation begins.

---

## Commerce Summary

Otaku-Mori can have a playful storefront because commerce itself stays disciplined.

```text
Let the shop feel alive.
Let checkout stay boring.
Let Stripe confirm payment.
Let Printify fulfill only when authorized.
Let rewards be earned, not claimed.
Let accounting explain the business.
```

A system like this does not need to be flashy underneath. It needs to be consistent, guarded, and honest.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Security Model]] · [[Environment Variables]] · [[Deployment]]

<br />

`Otaku-Mori System Manual`

</div>