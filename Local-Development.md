<div align="center">

# Local Development

### How to run Otaku-Mori safely on your machine without accidentally touching production behavior.

`pnpm` · `Next.js` · `Prisma` · `Clerk` · `Stripe Test Mode` · `Dry Run Fulfillment`

<br />

![Local](https://img.shields.io/badge/local-safe_defaults-black?style=for-the-badge)
![pnpm](https://img.shields.io/badge/package_manager-pnpm-9f7aea?style=for-the-badge)
![Safety](https://img.shields.io/badge/provider_writes-disabled_or_dry_run-ff8acb?style=for-the-badge)

<br />

> **Local development should make changes easy without making accidents easy.**

</div>

---

## Purpose

This page explains how to work on Otaku-Mori locally.

Local development should let you build, test, and debug the app without putting real customers, real orders, real provider state, or production secrets at risk.

The local environment should be treated as a sandbox.

That means:

```text
Use test credentials.
Avoid live provider writes.
Keep fulfillment disabled or dry-run unless intentionally testing.
Never commit local env files.
Run focused checks before pushing.
```

---

## Requirements

Before running the app locally, confirm you have:

```text
Node.js
pnpm
Git
Access to the Otaku-Mori repository
A local .env.local file
Database access or a local/test database
Provider test credentials where needed
```

Use the project’s configured Node version if specified in the repository.

---

## Install Dependencies

From the repository root:

```bash
pnpm install
```

If dependencies behave strangely, do not immediately delete lockfiles. First check whether the issue is local, package-manager-related, or caused by a recent dependency change.

---

## Environment Setup

Create a local environment file:

```bash
cp .env.example .env.local
```

If `.env.example` is not current, create `.env.local` manually using the environment variable wiki as a reference.

Do not commit `.env.local`.

Local env should prefer:

```text
Stripe test keys
Clerk development keys
Test database
Dry-run fulfillment
Disabled provider writes unless intentionally testing
Safe local site URL
```

Recommended local defaults:

```bash
NEXT_PUBLIC_SITE_URL="http://localhost:3000"
FULFILLMENT_PROVIDER="disabled"
FULFILLMENT_DRY_RUN="true"
```

Do not paste production secrets into local notes, screenshots, issue comments, PRs, or the wiki.

---

## Start the Development Server

Run:

```bash
pnpm dev
```

Default local URL:

```text
http://localhost:3000
```

After the app starts, check:

```text
Home page loads.
Shop route does not crash.
Auth routes do not loop.
API routes return safe errors when config is missing.
No provider writes happen unexpectedly.
```

---

## Common Local Commands

Basic app commands:

```bash
pnpm dev
pnpm build
pnpm start
```

Quality commands:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm test:unit
pnpm test:integration
pnpm test:e2e
pnpm test:e2e:smoke
```

Validation commands:

```bash
pnpm validate
pnpm validate:services
pnpm validate:security
pnpm validate:full
pnpm quality:check
pnpm quality:full
```

Database commands:

```bash
pnpm db:deploy
pnpm db:studio
pnpm db:seed
```

Always check `package.json` before adding commands to documentation or CI.

---

## Prisma Local Workflow

Prisma is used for database access and schema management.

Useful local flow:

```bash
pnpm db:deploy
pnpm db:studio
```

If Prisma client behavior looks stale, regenerate through the project’s configured scripts or install/build flow.

Before changing schema, ask:

```text
Does this affect orders?
Does this affect products?
Does this affect rewards?
Does this affect fulfillment?
Does this affect accounting?
Does this need a migration?
Can this migration be tested safely?
```

Schema changes should not be casual.

---

## Stripe Local Workflow

Stripe should use test mode locally.

Local Stripe work may include:

```text
Creating checkout sessions with test keys
Testing webhook handling with test events
Verifying idempotency
Confirming order state changes only after webhook confirmation
```

Do not use live keys locally unless there is an explicit reason and safety plan.

Stripe local rules:

```text
Use test keys.
Use webhook signing verification.
Do not mark orders paid from redirects alone.
Do not log raw sensitive payloads publicly.
```

---

## Printify Local Workflow

Printify can create real provider-side effects, so local behavior should be cautious.

Default local posture:

```text
FULFILLMENT_PROVIDER="disabled"
FULFILLMENT_DRY_RUN="true"
```

Before enabling Printify behavior locally, confirm:

```text
You are using safe/test-like provider conditions.
You understand whether the route can create a provider order.
Provider-write routes are protected.
You are not using production customer data.
You have a clear cleanup path.
```

Do not test live provider writes casually.

---

## Clerk Local Workflow

Clerk handles authentication.

Local auth checks should confirm:

```text
Sign-in works.
Sign-up works.
Redirects go to intended local routes.
Authenticated routes require sign-in.
Admin routes require admin authorization.
Signed-in users are not treated as admins by default.
```

If auth loops locally, check:

```text
Clerk env vars
Middleware behavior
Sign-in/sign-up URLs
After-sign-in URLs
Protected route patterns
```

---

## Safe Local Testing

For most changes, start focused.

```bash
pnpm typecheck
pnpm lint
pnpm test:unit
```

For route/API work:

```bash
pnpm test:api
pnpm test:integration
```

For browser/user-flow changes:

```bash
pnpm test:e2e:smoke
```

For deployment-sensitive work:

```bash
pnpm build
pnpm validate:services
```

Do not run broad, expensive, or provider-touching checks without understanding what they require.

---

## Local Development by Change Type

| Change Type | Recommended Checks |
| --- | --- |
| Copy/content | `pnpm typecheck`, `pnpm lint` |
| UI component | `pnpm typecheck`, `pnpm lint`, relevant unit tests |
| API route | `pnpm typecheck`, `pnpm lint`, API/integration tests |
| Checkout | Typecheck, lint, commerce tests, Stripe test validation |
| Webhook | Signature test, idempotency test, failure-mode test |
| Fulfillment | Runtime mode test, dry-run validation, provider-write guard test |
| Rewards | Reward calculation test, duplicate grant prevention |
| Prisma schema | Generate, migration review, test database validation |
| CI workflow | Confirm commands exist in `package.json` |

---

## Debugging Locally

When something breaks, isolate the layer.

```text
UI rendering issue?
Check component/page.

Route returns error?
Check route handler and env.

Database issue?
Check DATABASE_URL, Prisma schema, migration state.

Stripe issue?
Check Stripe keys, mode, webhook secret, event logs.

Printify issue?
Check token, shop ID, fulfillment mode, provider mapping.

Auth issue?
Check Clerk keys, middleware, redirects.

CI-only issue?
Check workflow commands and infrastructure assumptions.
```

Do not debug everything at once. Find the layer that failed.

---

## Local Safety Checklist

Before starting work:

```text
.env.local exists.
No production secrets are being pasted into code.
Stripe is in test mode.
Fulfillment is disabled or dry-run.
Database is local/test/preview-safe.
Admin routes still require admin access.
Provider-write routes are not public.
```

Before pushing:

```text
No .env files are staged.
No secrets appear in diff.
TypeScript passes or failure is understood.
Lint passes or failure is understood.
Relevant tests were run.
Wiki updates are included if behavior changed.
```

---

## Common Local Failure Modes

| Failure | Likely Cause | First Check |
| --- | --- | --- |
| App will not start | Missing dependency or env issue | `pnpm install`, `.env.local` |
| Prisma error | Missing DB or migration mismatch | `DATABASE_URL`, Prisma schema |
| Auth loop | Clerk URL/middleware mismatch | Clerk env vars and middleware |
| Checkout error | Stripe key or product state issue | Stripe env and catalog records |
| Webhook fails | Missing/invalid webhook secret | `STRIPE_WEBHOOK_SECRET` |
| Fulfillment unexpectedly active | Runtime flag mismatch | `FULFILLMENT_PROVIDER`, `FULFILLMENT_DRY_RUN` |
| Test fails only in CI | Missing CI infrastructure | DB, app URL, provider mocks |
| Build differs from dev | Server/client boundary or env issue | Build logs and dynamic route behavior |

---

## Do Not Do This Locally

```text
Do not commit .env files.
Do not use live Stripe keys casually.
Do not run live Printify order creation casually.
Do not bypass admin guards for convenience.
Do not hardcode secrets into source files.
Do not mark client redirects as payment confirmation.
Do not manually edit reward balances without ledger reasoning.
Do not add CI commands that do not exist locally.
```

Local shortcuts become production bugs when they are copied forward.

---

## Local Development Summary

A good local setup is fast, safe, and boring.

```text
Run the app.
Use test credentials.
Keep provider writes disabled or dry-run.
Validate focused changes.
Protect secrets.
Push only what is intentional.
```

The point is not to make local development restrictive. The point is to let you move quickly without creating hidden damage.

---

<div align="center">

[[Home]] · [[Repository Structure]] · [[Environment Variables]] · [[Deployment]] · [[CI and Quality Gates]]

<br />

`Otaku-Mori System Manual`

</div>