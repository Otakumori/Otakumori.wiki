<div align="center">

# Security Model

### The guardrails that keep Otaku-Mori safe when the system starts touching money, providers, rewards, and customer data.

`Clerk` · `Admin Guard` · `Provider Write Guard` · `Webhook Verification` · `Secret Hygiene`

<br />

![Security](https://img.shields.io/badge/security-fail_closed-black?style=for-the-badge)
![Auth](https://img.shields.io/badge/auth-clerk-9f7aea?style=for-the-badge)
![Webhooks](https://img.shields.io/badge/webhooks-verified-ff8acb?style=for-the-badge)

<br />

> **Security is not just about blocking attackers. It is about stopping the app from trusting the wrong thing.**

</div>

---

## Purpose

This page documents the security model for Otaku-Mori.

The project connects public pages, authenticated customer areas, admin controls, Stripe payments, Printify fulfillment, reward grants, diagnostics, and database-backed order state. That means a weak route is not just a weak route. It can become a money issue, a provider issue, a data leak, or a reward economy problem.

The security model should make one thing clear:

```text
Public means safe to expose.
Authenticated means user-owned.
Admin means privileged.
Internal means system-trusted.
Provider-write means dangerous.
```

Those categories should not blur.

---

## Core Security Rules

```text
Do not trust the client with money.
Do not trust redirects as payment proof.
Do not expose diagnostics publicly.
Do not mutate providers from public routes.
Do not grant rewards from client-declared amounts.
Do not accept webhooks without verification.
Do not commit secrets.
Do not let dry-run replace authorization.
```

These rules are intentionally blunt because the risky parts of the app need blunt boundaries.

---

## Access Levels

| Level | Meaning | Examples |
| --- | --- | --- |
| **Public** | Anyone can access it safely | Home page, minimal health response, public product display |
| **Authenticated** | Signed-in user with user-owned access | Profile, order history, wishlist, customer reward view |
| **Admin** | Owner/operator access | Admin diagnostics, exports, manual grants, sync controls |
| **Internal** | Trusted system or deployment validation path | Internal health checks, protected runtime status |
| **Provider-write** | Permission to mutate external provider state | Printify sync, inventory sync, fulfillment dispatch, shipping purchase |

A signed-in user is not automatically an admin.  
An admin-only UI button is not enough protection.  
The route itself must enforce the rule.

---

## Authentication

Clerk handles identity.

Authentication answers:

```text
Who is this user?
Are they signed in?
What account do they belong to?
```

Authentication does not automatically answer:

```text
Are they an admin?
Can they mutate provider state?
Can they view diagnostics?
Can they export accounting data?
Can they grant rewards?
```

Those require authorization.

---

## Authorization

Authorization is the server-side decision about whether a requester may perform an action.

Every sensitive route should answer:

```text
Who is asking?
What are they trying to do?
What permission does that action require?
What should happen if the permission is missing?
```

For high-risk areas, the safest default is denial.

```text
Missing auth?
Deny.

Missing admin permission?
Deny.

Missing provider-write permission?
Deny.

Missing required env secret?
Fail closed.
```

---

## Provider Write Guard

Provider-write actions are dangerous because they can create real external effects.

Provider-write routes include anything that can:

```text
Sync provider products
Sync provider inventory
Create provider orders
Buy shipping
Request shipping rates
Trigger fulfillment
Mutate Printify state
Call external provider write APIs
Run debug/test provider triggers
```

These routes should not be public, even if they are hard to find.

Security through obscurity is not protection.

### Provider Write Rule

```text
If a route can mutate Stripe, Printify, shipping, fulfillment, rewards, or accounting,
it needs explicit server-side authorization.
```

---

## Webhook Security

Webhooks are trusted only after verification.

A webhook is not safe because it came to the right URL. URLs can be guessed, copied, leaked, or replayed.

### Stripe Webhooks

Stripe webhook routes should:

```text
Verify the Stripe signature.
Require the configured webhook secret.
Fail closed when the secret is missing.
Process events idempotently.
Avoid trusting client redirects.
Avoid logging raw sensitive payloads publicly.
```

Stripe is the authority for payment confirmation.

The customer return page is not.

### Printify Webhooks

Printify webhook routes should:

```text
Validate the configured secret or signature behavior where available.
Fail closed when required configuration is missing.
Reject missing or invalid verification.
Avoid logging sensitive provider payloads publicly.
Process known event types intentionally.
```

If a provider webhook cannot be verified, it should not be trusted.

---

## Idempotency

Idempotency prevents duplicate side effects.

Providers may send the same webhook more than once. Users may retry requests. CI may rerun jobs. Network failures may create ambiguous states.

A safe process should look like:

```text
Receive event
  ↓
Verify permission or signature
  ↓
Check whether event/action was already processed
  ↓
If already processed, no-op safely
  ↓
If new, process once
  ↓
Record that it was processed
```

Idempotency matters most for:

```text
Stripe events
Order creation
Fulfillment dispatch
Reward grants
Accounting records
Provider sync jobs
```

---

## Diagnostics Policy

Diagnostics are useful, but they can leak too much.

Public diagnostics should be minimal.

Safe public shape:

```json
{
  "ok": true,
  "status": "minimal"
}
```

Detailed diagnostics should require admin or internal authorization.

Do not expose publicly:

```text
Environment variable values
Database URLs
Provider tokens
Webhook secrets
Customer records
Raw provider payloads
Stack traces
Internal route maps
Admin emails
Runtime secret names with values
```

A health route should prove the app is alive, not reveal how to attack it.

---

## Secrets Policy

Never commit real secrets.

Do not commit:

```text
.env
.env.local
.env.production
.env.preview
.env.development
Database URLs
API tokens
Webhook secrets
Private keys
Provider credentials
Vercel bypass secrets
```

If a secret is committed, deletion is not enough.

Correct response:

```text
Remove the secret from the repository.
Rotate the exposed credential with the provider.
Check provider logs for suspicious use.
Confirm ignore rules prevent recurrence.
Document what happened.
```

Git history can preserve deleted secrets. Treat exposure as exposure.

---

## Environment Variable Safety

Missing security-critical env vars should not silently downgrade protection.

Bad behavior:

```text
Webhook secret missing.
Route accepts webhook anyway.
```

Good behavior:

```text
Webhook secret missing.
Route returns failure and does not process event.
```

Security-critical configuration should fail closed.

Examples:

| Variable Type | Safe Missing Behavior |
| --- | --- |
| Webhook secret | Reject webhook |
| Provider token | Block provider write |
| Database URL | Fail database-backed route |
| Admin allowlist | Block admin-only behavior |
| Fulfillment mode | Use safest non-live behavior or block dispatch |

---

## Reward Security

Rewards are part of the business system, not just visual flair.

Petals, achievements, profile progression, and future inventory unlocks must be protected from inflation.

Unsafe reward pattern:

```text
Client: I earned 500 petals.
Server: Granted.
```

Safe reward pattern:

```text
Client: I completed an action.
Server: Verify action.
Server: Calculate reward.
Server: Check cap and idempotency.
Server: Write ledger entry.
```

Reward grants should always be:

```text
Server-calculated
Ledger-recorded
Cap-aware
Idempotent where tied to events
Admin-protected when manually granted
```

---

## Commerce Security

Commerce security is mostly about refusing to trust client-declared truth.

The server should own:

```text
Final price
Checkout session structure
Payment confirmation
Order ownership
Fulfillment mode
Provider write permission
Reward amount
Accounting impact
Refund records
```

The client can own:

```text
Browsing
Selection intent
Cart display
Checkout button press
Profile interaction
```

The split matters.

A beautiful storefront still needs a boring money path.

---

## Admin Security

Admin routes are high-risk because they may expose internal state or trigger powerful behavior.

Admin routes may include:

```text
Diagnostics
Accounting exports
Reward grants
Provider sync
Fulfillment controls
Runtime status
Catalog management
Order review
```

Admin security should be enforced at the server route level, not only in the UI.

A hidden button is not a permission system.

---

## Preview and Development Safety

Preview and development environments should be safer than production, not looser in dangerous ways.

Preview-safe behavior should:

```text
Avoid live provider side effects unless explicitly intended.
Use dry-run behavior where appropriate.
Protect provider-write routes.
Fail closed on missing webhook secrets.
Avoid exposing detailed diagnostics publicly.
Keep test data separate from live data.
```

Development-only routes should not become production-accessible by accident.

---

## Route Review Checklist

Before merging a new or changed route, ask:

```text
Is this route public?
Does it read private data?
Does it write data?
Does it affect money?
Does it affect rewards?
Does it call Stripe?
Does it call Printify?
Does it trigger fulfillment?
Does it expose diagnostics?
Does it need admin access?
Does it need internal access?
Does it need provider-write permission?
Does it need idempotency?
Does it fail closed when env vars are missing?
```

If the route touches money, rewards, providers, fulfillment, diagnostics, or admin state, treat it as sensitive.

---

## Security Failure Modes

| Failure | Risk | Correct Behavior |
| --- | --- | --- |
| Missing webhook secret | Forged event acceptance | Fail closed |
| Invalid webhook signature | Forged provider event | Reject |
| Public provider sync route | Unauthorized provider mutation | Require provider-write permission |
| Client-declared price | Underpayment or manipulation | Server calculates price |
| Client-declared reward | Petal inflation | Server calculates reward |
| Public diagnostics | Secret or infra leakage | Return minimal public status |
| Committed `.env.production` | Credential exposure | Remove, rotate, document |
| Advisory audit mislabeled as blocking | False confidence | Align docs and workflow behavior |

---

## Security Summary

Otaku-Mori can be expressive because the system underneath is strict.

```text
Let public pages be public.
Let customer data be user-owned.
Let admin actions be admin-only.
Let provider writes be guarded.
Let webhooks prove themselves.
Let secrets stay out of git.
Let the server decide what is real.
```

Security is not a separate feature. It is the shape of the entire app when real money, real users, real providers, and real records are involved.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Environment Variables]] · [[Deployment]]

<br />

`Otaku-Mori System Manual`

</div>