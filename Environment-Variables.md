<div align="center">

# Environment Variables

### Runtime configuration without leaking secrets.

`Vercel` · `Clerk` · `Stripe` · `Printify` · `Prisma` · `Resend` · `Redis`

<br />

![Secrets](https://img.shields.io/badge/secrets-never_commit-black?style=for-the-badge)
![Runtime](https://img.shields.io/badge/runtime-explicit-9f7aea?style=for-the-badge)
![Safety](https://img.shields.io/badge/missing_env-fail_closed-ff8acb?style=for-the-badge)

<br />

> **Document the name, purpose, and failure mode. Never document the value.**

</div>

---

## Purpose

This page documents the environment variables used by Otaku-Mori.

Environment variables control authentication, database access, payments, fulfillment, email, cache/state behavior, deployment validation, and runtime safety. They are powerful because they decide what the app can connect to. They are dangerous because leaking them can expose customer data, provider access, payment systems, or production infrastructure.

This page should explain what each variable does without ever exposing the real value.

---

## Hard Rule

Do not paste real secrets into this wiki.

Do not commit real secrets into the repository.

Do not expose real secrets in screenshots, issue comments, PR comments, deployment logs, or copied terminal output.

```text
Document the variable name.
Document what it does.
Document where it is required.
Document what breaks if it is missing.
Never document the value.
```

---

## Secret Handling Policy

Never commit files like:

```text
.env
.env.local
.env.production
.env.preview
.env.development
.env.test.local
```

If a secret is accidentally committed, removing it is not enough.

Correct response:

```text
Remove the secret from the repository.
Rotate the exposed credential with the provider.
Check provider logs for suspicious activity.
Confirm ignore rules prevent recurrence.
Document the exposure and cleanup.
```

Git history can preserve deleted values. Treat committed secrets as exposed.

---

## Environment Tiers

| Tier | Purpose | Safety Expectation |
| --- | --- | --- |
| **Local** | Developer machine and local testing | May use local/test credentials only |
| **Preview** | Vercel preview deployments and PR validation | Must avoid live provider side effects unless explicitly intended |
| **Production** | Live customer-facing environment | Must use correct live credentials and fail closed when security-critical config is missing |
| **Test** | CI/unit/integration testing | Should use isolated test credentials or mocks |

Preview is not a trash zone. Preview can still touch real services if configured incorrectly, so it needs explicit guardrails.

---

## Database

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `DATABASE_URL` | Local, Preview, Production, CI when DB-backed tests run | Main PostgreSQL connection string used by Prisma | Database-backed routes, Prisma commands, migrations, and app data access fail |
| `DIRECT_URL` | Only if Prisma datasource or provider setup requires it | Direct database connection for migrations or provider-specific workflows | Not required unless the schema/config expects it |

### Notes

`DATABASE_URL` is sensitive. It may contain username, password, host, database name, and connection parameters.

Never paste it into GitHub, the Wiki, screenshots, or PR comments.

---

## Clerk Authentication

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Local, Preview, Production | Public Clerk frontend key | Auth UI/client auth behavior breaks |
| `CLERK_SECRET_KEY` | Local, Preview, Production | Server-side Clerk authentication and user verification | Server auth checks fail |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | Where custom sign-in routes are used | Public sign-in route configuration | Redirect behavior may break |
| `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Where custom sign-up routes are used | Public sign-up route configuration | Registration redirect behavior may break |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL` | Where custom post-login routes are used | Redirect after sign-in | Users may land in wrong route |
| `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Where custom post-signup routes are used | Redirect after sign-up | New users may land in wrong route |

### Security Notes

Clerk identifies the user. It does not automatically mean the user is an admin.

Admin and internal authorization must still be enforced server-side.

---

## Admin and Internal Access

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `ADMIN_EMAILS` | Preview, Production | Defines owner/operator accounts allowed to use admin routes | Admin-only behavior should fail closed |
| `INTERNAL_API_SECRET` | If internal route secret validation is used | Protects internal/system-to-system routes | Internal-only routes should reject requests |
| `VERCEL_AUTOMATION_BYPASS_SECRET` | If protected preview checks use it | Allows automation to bypass Vercel protection where configured | Preview smoke checks may fail against protected deployments |

### Admin Rule

A hidden admin page is not access control.

The route must verify admin/internal authorization on the server.

---

## Stripe Payments

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `STRIPE_SECRET_KEY` | Local, Preview, Production | Server-side Stripe API access | Checkout/session/payment operations fail |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Local, Preview, Production | Public Stripe frontend key | Client-side Stripe behavior fails |
| `STRIPE_WEBHOOK_SECRET` | Preview, Production, local webhook testing | Verifies Stripe webhook signatures | Webhook route must fail closed |
| `STRIPE_PRICE_ID` | If subscription/static price flow uses it | Identifies Stripe price object | Related checkout flow fails |
| `STRIPE_COUPON_ID` | If coupon flow uses it | Applies specific Stripe coupon behavior | Coupon-specific behavior unavailable |

### Stripe Mode Rule

Stripe test keys and live keys must not be mixed.

Use test keys for local and preview unless intentionally validating live behavior. Production should use the intended live credentials only when the site is ready for real transactions.

---

## Printify Fulfillment

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `PRINTIFY_API_TOKEN` | Preview/Production when provider sync or fulfillment is enabled | Server-side Printify API access | Provider writes and sync should fail closed |
| `PRINTIFY_SHOP_ID` | Where shop-specific Printify calls are required | Identifies the Printify shop | Printify shop operations fail |
| `PRINTIFY_WEBHOOK_SECRET` | Where Printify webhook verification is configured | Verifies incoming Printify webhook events | Webhook route should fail closed if required |
| `FULFILLMENT_PROVIDER` | Preview, Production | Selects fulfillment provider behavior | Fulfillment should use safest configured fallback or block dispatch |
| `FULFILLMENT_DRY_RUN` | Preview, Production | Controls whether fulfillment simulates/records without live provider side effects | Missing value should not accidentally enable live provider writes |

### Fulfillment Rule

Provider credentials allow real external effects.

If Printify config is missing, the app should not silently continue with unsafe provider behavior.

---

## Resend Email

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `RESEND_API_KEY` | Where email sending is enabled | Server-side email sending | Email sending fails or enters dry-run behavior if supported |
| `RESEND_FROM_EMAIL` | Where email sending is enabled | Verified sender address | Outbound email may fail |
| `ADMIN_EMAIL` | If admin notification flow uses a single target | Receives operational/admin notifications | Admin notification flow unavailable |

### Email Rule

Preview should not accidentally send production-looking customer emails unless that behavior is intentional.

---

## Redis / Upstash

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `UPSTASH_REDIS_REST_URL` | Where REST Redis behavior is used | Redis REST endpoint | Redis-backed features fail or degrade |
| `UPSTASH_REDIS_REST_TOKEN` | Where REST Redis behavior is used | Redis REST auth token | Redis-backed features fail |
| `REDIS_URL` | Where TCP Redis behavior is used | Redis TCP connection string | TCP Redis-backed features fail |

### Redis Rule

Redis-dependent features should fail clearly or degrade intentionally. They should not silently create inconsistent app behavior.

---

## Vercel and Public Site Configuration

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Preview, Production | Public base URL used for links, redirects, metadata, callbacks | Links, redirects, and metadata can point to wrong location |
| `NEXT_PUBLIC_APP_URL` | Where app-specific URL is used | App base URL | App links or callbacks may break |
| `VERCEL_URL` | Vercel-provided | Deployment URL | Usually provided by Vercel automatically |
| `VERCEL_ENV` | Vercel-provided | Identifies production, preview, or development | Runtime environment detection may be incomplete |

### URL Rule

Public URLs should be explicit in production. A wrong site URL can break checkout return paths, auth redirects, emails, and metadata.

---

## Analytics and Monitoring

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_GA_ID` | Where Google Analytics is enabled | Public analytics measurement ID | Analytics unavailable |
| `SENTRY_DSN` | Where Sentry is enabled | Error reporting | Error monitoring unavailable |
| `NEXT_PUBLIC_SENTRY_DSN` | Where client-side Sentry is enabled | Public client error reporting DSN | Client error monitoring unavailable |

### Monitoring Rule

Monitoring should not expose secrets or raw customer/provider payloads.

---

## Feature Flags and Runtime Flags

| Variable | Required In | Purpose | Missing Behavior |
| --- | --- | --- | --- |
| `STAGING_CATALOG_SYNC_ENABLED` | Preview/staging where catalog sync is gated | Controls staging catalog sync behavior | Catalog sync remains blocked |
| `ENABLE_EXPERIMENTAL_FEATURES` | If experimental features are gated | Enables unfinished systems | Experimental features remain disabled |
| `NODE_ENV` | All environments | Standard runtime environment | Usually set automatically |
| `NEXT_PUBLIC_ENV` | If public environment display/logic uses it | Identifies public environment | Environment-specific UI may be unavailable |

### Feature Flag Rule

Feature flags should reduce risk. They should not bypass authorization.

---

## Public vs Secret Variables

Variables beginning with `NEXT_PUBLIC_` are exposed to the browser.

That means:

```text
NEXT_PUBLIC_* values are public.
They must not contain secrets.
They must not contain private tokens.
They must not contain provider credentials.
They must not contain webhook secrets.
```

Safe public examples:

```text
NEXT_PUBLIC_SITE_URL
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
```

Unsafe public examples:

```text
NEXT_PUBLIC_STRIPE_SECRET_KEY
NEXT_PUBLIC_PRINTIFY_API_TOKEN
NEXT_PUBLIC_DATABASE_URL
NEXT_PUBLIC_WEBHOOK_SECRET
```

If it starts with `NEXT_PUBLIC_`, assume anyone can see it.

---

## Fail-Closed Variables

These variables should fail closed when missing or invalid:

| Variable | Why |
| --- | --- |
| `STRIPE_WEBHOOK_SECRET` | Prevents forged payment events |
| `PRINTIFY_WEBHOOK_SECRET` | Prevents forged provider events where configured |
| `PRINTIFY_API_TOKEN` | Prevents unauthorized provider write fallback |
| `CLERK_SECRET_KEY` | Prevents unauthenticated server behavior |
| `ADMIN_EMAILS` | Prevents accidental admin access |
| `DATABASE_URL` | Prevents inconsistent DB-backed behavior |

Failing closed means the action stops safely instead of continuing with weaker protection.

---

## Local Setup Template

Use a local `.env.local` file for development.

Do not commit it.

Example structure only:

```bash
# Database
DATABASE_URL="..."

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="..."
CLERK_SECRET_KEY="..."

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="..."
STRIPE_SECRET_KEY="..."
STRIPE_WEBHOOK_SECRET="..."

# Printify
PRINTIFY_API_TOKEN="..."
PRINTIFY_SHOP_ID="..."
FULFILLMENT_PROVIDER="disabled"
FULFILLMENT_DRY_RUN="true"

# Site
NEXT_PUBLIC_SITE_URL="http://localhost:3000"

# Admin
ADMIN_EMAILS="your-admin-email@example.com"
```

This is a shape reference, not a place to paste live values.

---

## Vercel Setup Notes

Set environment variables in Vercel by environment:

```text
Production
Preview
Development
```

Do not assume Preview and Production should share the same values.

Recommended split:

| Environment | Suggested Behavior |
| --- | --- |
| **Development** | Local/test credentials, safe defaults |
| **Preview** | Test credentials, dry-run fulfillment, protected diagnostics |
| **Production** | Live credentials only when ready, strict webhook verification, protected provider writes |

---

## Environment Review Checklist

Before adding or changing an environment variable, ask:

```text
Is this secret or public?
Does this belong in NEXT_PUBLIC?
Which environments need it?
What breaks if it is missing?
Should missing config fail closed?
Does this enable provider writes?
Does this affect money?
Does this affect auth?
Does this affect deployment checks?
Does this need Vercel documentation?
```

If the variable touches auth, payments, fulfillment, webhooks, provider writes, or diagnostics, document it here.

---

## Summary

Environment variables are not just configuration. They are part of the security model.

```text
Secrets stay private.
Public keys stay public.
Missing security config fails closed.
Preview avoids live side effects.
Production uses intentional credentials.
The wiki documents behavior, never values.
```

The point is not to memorize every variable. The point is to make the system explainable without making it exposed.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Deployment]]

<br />

`Otaku-Mori System Manual`

</div>