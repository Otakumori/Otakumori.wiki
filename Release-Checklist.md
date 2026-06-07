<div align="center">

# Release Checklist

### The final sanity pass before Otaku-Mori changes reach production.

`Preflight` · `Preview` · `Production` · `Rollback` · `Post-Deploy Review`

<br />

![Release](https://img.shields.io/badge/release-intentional-black?style=for-the-badge)
![Checklist](https://img.shields.io/badge/checklist-risk_aware-9f7aea?style=for-the-badge)
![Production](https://img.shields.io/badge/production-no_guessing-ff8acb?style=for-the-badge)

<br />

> **A release is not done when it deploys. A release is done when the system proves it is still trustworthy.**

</div>

---

## Purpose

This page is the release checklist for Otaku-Mori.

Use it before merging risky pull requests, promoting production deployments, or touching systems that affect checkout, authentication, provider writes, fulfillment, rewards, accounting, database schema, or deployment configuration.

The point is not to slow everything down. The point is to stop preventable mistakes from reaching the parts of the app that matter most.

---

## Release Philosophy

A release should be intentional.

```text
Know what changed.
Know what it can break.
Know what was validated.
Know how to roll it back.
Know what to check after deploy.
```

A green build is useful, but it is not enough by itself.

---

## Change Classification

Start by identifying what kind of change this is.

| Change Type | Risk Level | Extra Care Needed |
| --- | --- | --- |
| Copy/content only | Low | Basic validation |
| Styling/UI only | Low to Medium | Visual check and build |
| Public page behavior | Medium | Route smoke and UX check |
| Auth behavior | High | Clerk redirect and protected route validation |
| Checkout behavior | Critical | Stripe-safe validation |
| Webhook behavior | Critical | Signature and idempotency validation |
| Fulfillment behavior | Critical | Runtime mode and provider-write validation |
| Rewards/petals | High | Ledger and duplicate grant validation |
| Database migration | High to Critical | Migration review and rollback planning |
| CI workflow | Medium to High | Command/infrastructure validation |
| Security hardening | High | Fail-closed and route review |

If the PR touches more than one critical area, treat it as a critical release.

---

## Pre-Merge Checklist

Before merging:

```text
PR scope is clear.
Changed files match the stated purpose.
No unrelated work is mixed into the release.
No secrets appear in the diff.
No .env files are committed.
TypeScript status is known.
Lint status is known.
Build status is known.
Relevant tests were run.
Known failures are documented.
Advisory checks are labeled honestly.
Blocking checks are actually blocking.
Wiki updates are included if behavior changed.
```

---

## Code Review Checklist

Ask these before approving:

```text
Does this change affect money?
Does this change affect authentication?
Does this change affect admin/internal access?
Does this change affect Stripe?
Does this change affect Printify?
Does this change affect fulfillment?
Does this change affect rewards?
Does this change affect accounting?
Does this change expose diagnostics?
Does this change require new env vars?
Does this change require a migration?
Does this change alter CI expectations?
```

If yes, the PR needs focused validation evidence.

---

## Local Validation

Run the checks that match the change.

Basic validation:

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
```

For database/schema changes:

```bash
pnpm db:deploy
pnpm db:studio
```

Do not add or cite commands that do not exist in `package.json`.

---

## Preview Validation

Before production, use Preview to confirm hosted behavior.

Preview should validate:

```text
Deployment is Ready.
Home page loads.
Shop route loads.
Auth routes do not loop.
Health route returns minimal safe output.
Database-backed routes work only if Preview DB is configured.
Stripe uses test mode unless live validation is intentional.
Fulfillment is dry-run, manual, or disabled unless live behavior is intentional.
Provider-write routes remain protected.
Admin diagnostics remain protected.
```

Preview is not harmless by default. It is only safe when the environment is configured safely.

---

## Commerce Release Checklist

Use this for checkout, Stripe, Printify, fulfillment, rewards, or accounting changes.

```text
Server calculates checkout price.
Client-provided price is not trusted.
Client-provided provider IDs are not trusted.
Stripe webhook secret is configured.
Stripe webhook verifies signatures.
Stripe webhook processing is idempotent.
Order state is updated from trusted events.
Fulfillment mode is intentional.
Provider writes are protected.
Dry-run behavior is intentional.
Rewards are server-calculated.
Duplicate rewards are prevented.
Accounting uses integer cents.
Admin exports remain protected.
```

If any of these are uncertain, pause the release.

---

## Stripe Checklist

```text
Correct Stripe mode is configured.
Secret key is present.
Publishable key is present.
Webhook secret is present.
Webhook endpoint is configured in Stripe.
Webhook fails closed on invalid signature.
Webhook does not trust redirects.
Duplicate webhook delivery no-ops safely.
Logs avoid raw sensitive payload exposure.
```

A successful customer return from Stripe is not payment proof. The webhook is the trusted path.

---

## Printify / Fulfillment Checklist

```text
PRINTIFY_API_TOKEN is configured only where intended.
PRINTIFY_SHOP_ID is correct.
FULFILLMENT_PROVIDER is intentional.
FULFILLMENT_DRY_RUN is intentional.
Provider-write routes require authorization.
Preview does not create live provider orders unintentionally.
Fulfillment attempts are recorded.
Failures can be diagnosed safely.
No duplicate provider orders are created.
```

If the release can create real Printify orders, treat it as critical.

---

## Rewards Checklist

```text
Reward amount is calculated server-side.
Client-declared reward amounts are ignored or rejected.
Reward source is recorded.
Reward ledger entry is created.
Duplicate grants are prevented.
Daily/event caps are respected where applicable.
Admin grants require admin authorization.
Balance can be explained from ledger history.
```

Rewards are part of the business system, not just decoration.

---

## Database / Migration Checklist

Before a schema release:

```text
Migration purpose is clear.
Prisma client generates.
Migration applies cleanly.
Preview/staging database was tested where possible.
Existing data impact is understood.
Backfill plan exists if needed.
Rollback or mitigation path is known.
No destructive change is hidden in a large PR.
App code and schema are compatible.
```

Database releases change the shape of the app’s memory. Treat them accordingly.

---

## Security Checklist

```text
No secrets in diff.
No secrets in logs/screenshots/comments.
Admin routes enforce server-side authorization.
Internal routes enforce internal authorization.
Provider-write routes fail closed.
Webhooks verify signatures.
Missing webhook secrets block processing.
Public diagnostics are minimal.
Detailed diagnostics require authorization.
Security audit policy matches workflow behavior.
```

Security should not rely on UI hiding, route obscurity, or “nobody knows this URL.”

---

## CI Checklist

```text
Workflow commands exist in package.json.
Required tools are installed or available.
DB-backed tests have a database.
Provider tests use mocks, dry-run, or safe credentials.
Blocking jobs are truly blocking.
Advisory jobs are labeled advisory.
Known baseline failures are documented.
Critical commerce/security checks are not hidden by unrelated failures.
```

A CI failure should tell the truth about the system. A CI pass should not overstate what was validated.

---

## Production Release Checklist

Before considering production healthy:

```text
Production deployment is Ready.
Public home route loads.
Shop route loads.
Auth routes behave correctly.
Checkout entry point behaves as intended.
Stripe webhook endpoint is configured.
Health/status route returns minimal output.
Admin diagnostics require authorization.
Fulfillment runtime is intentional.
Provider writes remain protected.
No unexpected provider actions occurred.
No new secret exposure exists.
Logs do not show repeated critical errors.
```

---

## Rollback Checklist

Before risky deployment, know the rollback path.

```text
Can the previous deployment be restored?
Did this release include a database migration?
Is the migration backward-compatible?
Did this release create provider-side effects?
Did this release send emails?
Did this release grant rewards?
Did this release change accounting records?
Do any side effects need manual correction?
```

Code rollback is not always full rollback.

Provider orders, reward grants, emails, accounting records, and migrations may need separate handling.

---

## Post-Deploy Verification

After release, check:

```text
Home loads.
Shop loads.
Profile/auth behavior works.
Health route stays minimal.
Admin diagnostics stay protected.
Checkout route behaves correctly.
Webhook route is configured.
No repeated errors in logs.
No unexpected fulfillment dispatch occurred.
Reward and accounting behavior is explainable.
```

For commerce releases, follow the evidence path:

```text
Checkout Session
  ↓
Stripe Event
  ↓
Webhook Event Record
  ↓
Order Record
  ↓
Fulfillment Attempt
  ↓
Reward Ledger
  ↓
Accounting Ledger
```

---

## Release Notes Template

Use this for meaningful releases.

```text
Release:
Date:
Environment:
PR(s):
Summary:
Risk level:
Systems changed:
Validation performed:
Known issues:
Rollback path:
Post-deploy checks:
Follow-up tasks:
```

---

## Stop-the-Release Conditions

Stop or pause release if:

```text
A secret appears in the diff.
Checkout behavior is unclear.
Webhook signature behavior is broken.
Provider-write routes are public or uncertain.
Fulfillment mode is unknown.
Database migration impact is unclear.
CI is failing for an unexplained critical path.
Security audit policy and workflow behavior disagree.
Preview is testing DB routes without a DB.
Rollback path is unknown for a critical change.
```

Do not ship through uncertainty when the uncertainty affects money, provider state, user data, or production trust.

---

## Release Summary

A strong release is boring in the best way.

```text
The scope is clear.
The checks are honest.
The environment is intentional.
The dangerous paths are protected.
The rollback path is known.
The system still explains itself after deploy.
```

That is the standard.

---

<div align="center">

[[Home]] · [[Deployment]] · [[CI and Quality Gates]] · [[Runbooks]] · [[ADRs]]

<br />

`Otaku-Mori System Manual`

</div>