<div align="center">

# Deployment

### How Otaku-Mori moves from code to preview to production without lying to itself.

`Vercel` · `Preview Deployments` · `Production` · `Runtime Flags` · `Rollback Discipline`

<br />

![Deploy](https://img.shields.io/badge/deploy-vercel-black?style=for-the-badge)
![Preview](https://img.shields.io/badge/preview-validate_first-9f7aea?style=for-the-badge)
![Production](https://img.shields.io/badge/production-intentional-ff8acb?style=for-the-badge)

<br />

> **Deployments should prove the system is safe, not just prove that the build finished.**

</div>

---

## Purpose

This page documents how Otaku-Mori should be deployed, validated, and rolled back.

Deployment is not only a hosting step. For this project, deployment can affect authentication, checkout, Stripe webhooks, Printify fulfillment, Prisma migrations, rewards, diagnostics, and production customer experience.

A deployment is safe only when the environment, runtime flags, database state, and provider behavior all match the intended release.

---

## Deployment Philosophy

The deployment process should follow one rule:

```text
Build success is not release confidence.
Validation creates release confidence.
```

A passing build means the code compiled. It does not automatically mean:

```text
Stripe is configured correctly.
Webhooks are verified.
The database is migrated.
Fulfillment is in the intended mode.
Provider writes are protected.
Preview tests have the right infrastructure.
Public diagnostics are safe.
```

Those need explicit validation.

---

## Deployment Environments

| Environment | Purpose | Expected Behavior |
| --- | --- | --- |
| **Local** | Developer work and isolated testing | Safe credentials, local env, no live side effects |
| **Preview** | PR and staging validation on Vercel | Test credentials, protected provider writes, dry-run behavior where needed |
| **Production** | Live customer-facing deployment | Intentional live configuration, protected routes, verified webhooks |

Preview should be treated as serious. It may still have real secrets and real provider access if configured incorrectly.

---

## High-Level Deployment Flow

```text
Code change
  ↓
Pull request
  ↓
CI validation
  ↓
Vercel preview deployment
  ↓
Preview smoke checks
  ↓
Review runtime/environment behavior
  ↓
Merge
  ↓
Production deployment
  ↓
Post-deploy verification
```

Deployment is not one event. It is a chain of checks.

---

## Local Preflight

Before pushing a deployment-affecting change, run the relevant local checks.

Basic local validation:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

For deeper validation:

```bash
pnpm validate
pnpm validate:services
pnpm validate:security
pnpm quality:check
pnpm test:unit
pnpm test:integration
pnpm test:e2e:smoke
```

Database-related changes may also require:

```bash
pnpm db:deploy
pnpm db:studio
```

Use judgment. A copy change does not need the same validation as a checkout, webhook, or migration change.

---

## Preview Deployment

Preview deployments should prove that a change works in a hosted environment without creating unintended production effects.

Preview should validate:

```text
The app builds.
Required environment variables exist.
Public routes respond.
Health/status routes return safe output.
Auth redirects behave correctly.
Database-backed routes have database access if tested.
Stripe uses test mode unless live validation is intentional.
Fulfillment does not create real provider orders unless explicitly intended.
Provider-write routes remain protected.
```

### Preview Safety Rules

```text
Do not assume Preview is harmless.
Do not run live fulfillment by accident.
Do not expose detailed diagnostics publicly.
Do not run DB-dependent smoke tests without a DB.
Do not mix production secrets into unsafe preview workflows.
```

Preview should be close enough to production to catch real issues, but guarded enough to avoid real-world damage.

---

## Production Deployment

Production deployment should happen only when the release state is intentional.

Before production release, confirm:

```text
Build passed.
Critical tests passed or known baseline is documented.
Database migrations are understood.
Stripe mode is correct.
Stripe webhook secret is configured.
Printify credentials are intentional.
Fulfillment mode is intentional.
Dry-run behavior is intentional.
Provider-write routes are protected.
Admin/internal routes are protected.
Public diagnostics are minimal.
Rollback path is known.
```

Production should never be treated as “just another Vercel deploy.”

---

## Runtime Configuration

Runtime flags and environment variables decide how the deployed app behaves.

Key runtime areas:

| Area | Example Variables | Why It Matters |
| --- | --- | --- |
| Database | `DATABASE_URL`, `DIRECT_URL` | Controls app persistence and migrations |
| Auth | `CLERK_SECRET_KEY`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Controls identity and auth flow |
| Stripe | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Controls checkout and payment verification |
| Printify | `PRINTIFY_API_TOKEN`, `PRINTIFY_SHOP_ID` | Controls provider sync and fulfillment |
| Fulfillment | `FULFILLMENT_PROVIDER`, `FULFILLMENT_DRY_RUN` | Controls live/manual/disabled/dry-run behavior |
| Admin | `ADMIN_EMAILS`, internal secrets where configured | Controls privileged access |
| Site URLs | `NEXT_PUBLIC_SITE_URL`, Vercel URL vars | Controls redirects, metadata, callbacks |
| Email | `RESEND_API_KEY`, sender config | Controls email delivery |
| Redis | Upstash/Redis vars | Controls cache/rate/state features |

A deployment can be broken even when the code is correct if these values are wrong.

---

## Fulfillment Deployment Risk

Fulfillment deserves special attention because it can create real provider-side effects.

Before deploying fulfillment-related changes, confirm:

```text
Which fulfillment provider is active?
Is dry-run enabled or disabled?
Can this code create Printify orders?
Are provider-write routes protected?
Are fulfillment attempts recorded?
Can failures be diagnosed safely?
Does preview avoid live side effects?
```

If a deployment can send a real order to Printify, treat it as high-risk.

---

## Stripe Deployment Risk

Stripe changes are high-risk because they affect payment and order state.

Before deploying Stripe-related changes, confirm:

```text
Are test and live keys separated correctly?
Is the webhook secret configured?
Does the webhook fail closed when secret verification fails?
Is webhook processing idempotent?
Does checkout use server-calculated pricing?
Does order creation rely on webhook confirmation rather than redirect alone?
```

A successful redirect is not proof of payment.

---

## Database Deployment Risk

Database changes should be explicit and reviewed.

Before deploying migrations, confirm:

```text
What tables or columns change?
Is data backfilled or transformed?
Can old code tolerate the new schema?
Can new code tolerate existing data?
Is rollback possible?
Does Prisma generate successfully?
Were migrations tested against a preview/staging database?
```

Database changes are not just code changes. They change the shape of the app’s memory.

---

## Diagnostics and Health Checks

Health checks should prove the app is alive without exposing sensitive information.

Safe public health response:

```json
{
  "ok": true,
  "status": "minimal"
}
```

Detailed diagnostics should require admin or internal authorization.

Do not expose:

```text
Database URLs
Provider tokens
Webhook secrets
Environment variable values
Customer records
Raw provider payloads
Stack traces
Admin allowlists
```

---

## CI and Deployment Relationship

CI should support deployment decisions. It should not create false confidence.

A check is only useful if it is honest.

| Check Type | Good Use | Bad Use |
| --- | --- | --- |
| Typecheck | Block invalid TypeScript | Ignore obvious compile failures |
| Lint | Catch consistency/safety issues | Pretend warnings do not matter if they hide real errors |
| Unit tests | Protect domain logic | Let unrelated baseline failures obscure critical regressions |
| Smoke tests | Validate deployed route behavior | Test DB-backed APIs without provisioning a DB |
| Security audit | Enforce declared policy | Mark critical issues advisory while docs say blocking |
| Preview deploy | Validate hosted behavior | Treat “Ready” as full release proof |

---

## Deployment Checklist

Use this before merging or promoting deployment-sensitive changes.

```text
Does this change affect checkout?
Does this change affect Stripe?
Does this change affect Printify?
Does this change affect fulfillment?
Does this change affect rewards?
Does this change affect accounting?
Does this change affect auth?
Does this change affect environment variables?
Does this change require a database migration?
Does this change expose or alter diagnostics?
Does this change require rollback planning?
```

If yes, add validation evidence.

---

## Production Release Checklist

Before treating production as healthy:

```text
Production deployment is ready.
Main public routes load.
Auth routes behave correctly.
Shop routes load.
Checkout entry point behaves as intended.
Stripe webhook endpoint is configured.
Health/status output is minimal.
Admin/internal diagnostics remain protected.
Fulfillment runtime is intentional.
No unexpected provider writes occurred.
No new secret exposure exists.
```

---

## Rollback Strategy

A rollback should be possible before a risky release goes live.

Rollback questions:

```text
Can the previous deployment be restored?
Did this release include a database migration?
Is the migration backward-compatible?
Did this release create provider-side effects?
Did this release send customer emails?
Did this release grant rewards?
Did this release change accounting records?
```

Code rollback is not always full rollback. If a release created orders, provider requests, rewards, or database migrations, those effects may need operational cleanup.

---

## Post-Deploy Review

After deployment, check:

```text
Public site responds.
Auth does not loop.
Shop loads expected catalog state.
Checkout path reaches Stripe when intended.
Webhook route is configured.
Health route does not leak details.
Admin diagnostics require authorization.
Logs do not show repeated provider failures.
No unexpected fulfillment dispatch occurred.
```

For commerce releases, follow the evidence chain:

```text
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

---

## Known Deployment Risks

| Risk | Why It Matters | Safer Handling |
| --- | --- | --- |
| Preview missing database | DB-backed smoke tests fail for infrastructure reasons | Provision DB or test non-DB route |
| Mixed Stripe modes | Test/live behavior becomes unclear | Separate test and live envs |
| Fulfillment dry-run mismatch | Real orders can be created unexpectedly | Document and verify runtime mode |
| Public diagnostics | Secrets or internals can leak | Minimal public response |
| Tracked env files | Credentials can leak through git | Remove, rotate, ignore |
| Advisory checks mislabeled as blocking | False confidence | Align workflow and documentation |
| Non-backward-compatible migration | Rollback becomes unsafe | Review migration plan first |

---

## Deployment Summary

A good Otaku-Mori deployment is not just “green.”

It is intentional.

```text
Build cleanly.
Validate honestly.
Protect provider writes.
Verify webhooks.
Keep diagnostics quiet.
Know the runtime mode.
Know the rollback path.
```

The goal is not to deploy fast at any cost. The goal is to deploy without making the system less trustworthy.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[CI and Quality Gates]]

<br />

`Otaku-Mori System Manual`

</div>