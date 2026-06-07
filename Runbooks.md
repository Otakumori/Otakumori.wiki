<div align="center">

# Runbooks

### What to check when Otaku-Mori breaks, degrades, or behaves strangely.

`Incidents` · `Diagnostics` · `Recovery` · `Rollback` · `Provider Failures` · `Commerce Evidence`

<br />

![Runbooks](https://img.shields.io/badge/runbooks-operator_ready-black?style=for-the-badge)
![Recovery](https://img.shields.io/badge/recovery-evidence_first-9f7aea?style=for-the-badge)
![Safety](https://img.shields.io/badge/safety-no_guessing-ff8acb?style=for-the-badge)

<br />

> **Do not start with panic. Start with the evidence chain.**

</div>

---

## Purpose

This page documents operational runbooks for Otaku-Mori.

Runbooks are not theory. They are the steps to follow when something is broken, risky, confusing, or half-working. The goal is to reduce guessing and protect the system while investigating.

When something goes wrong, the first question is not “what feels broken?”

The first question is:

```text
Which layer failed?
```

---

## Incident Philosophy

A good incident response should be calm, narrow, and evidence-driven.

```text
Stabilize first.
Protect customers first.
Protect provider state first.
Do not create more side effects while debugging.
Follow records instead of guessing.
Document what happened.
```

For commerce issues, always follow the evidence chain:

```text
Product / Variant
  ↓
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

## Severity Levels

| Severity | Meaning | Example |
| --- | --- | --- |
| **SEV-1** | Production customer-impacting or money/provider risk | Checkout broken, webhook accepting invalid events, real fulfillment misfiring |
| **SEV-2** | Major feature broken, but no immediate money/provider damage | Profile unavailable, shop partially broken, admin diagnostics down |
| **SEV-3** | Limited issue with workaround | One product missing, isolated preview failure |
| **SEV-4** | Cosmetic, documentation, or low-risk issue | Copy issue, minor UI glitch, stale wiki section |

Severity is not about drama. It is about impact.

---

## General Incident Flow

```text
Identify affected environment.
  ↓
Confirm whether production is impacted.
  ↓
Stop unsafe side effects if needed.
  ↓
Check recent deployments/PRs.
  ↓
Follow logs and database evidence.
  ↓
Apply the smallest safe fix.
  ↓
Verify recovery.
  ↓
Document cause and follow-up.
```

---

## Runbook: Site Is Down

### Symptoms

```text
Production route does not load.
Vercel deployment shows error.
Users see 500, 404, or deployment failure.
Health route fails.
```

### First Checks

```text
Is this Production or Preview?
Did a new deployment just go live?
Does Vercel show the deployment as Ready?
Does the health route respond?
Are environment variables present?
Did the build fail?
```

### Recovery

```text
If latest deployment is bad, rollback to previous known-good Vercel deployment.
If build failed, inspect build logs.
If env var is missing, restore correct env configuration.
If database is unreachable, check database provider status and DATABASE_URL.
If route-specific failure exists, isolate the failing route before broad rollback.
```

### Verification

```text
Home loads.
Shop loads.
Auth routes do not loop.
Health route returns minimal safe output.
No public diagnostics leak sensitive data.
```

---

## Runbook: Auth Redirect Loop

### Symptoms

```text
Sign-in loops.
User cannot reach account/profile.
Clerk redirects to wrong route.
Protected route bounces user repeatedly.
```

### First Checks

```text
Are Clerk environment variables configured?
Are sign-in/sign-up URLs correct?
Are after-sign-in and after-sign-up URLs correct?
Does the custom domain match Clerk settings?
Was middleware changed recently?
Is this only Preview or also Production?
```

### Recovery

```text
Verify Clerk app settings.
Verify NEXT_PUBLIC_CLERK_* URL values.
Check route protection logic.
Confirm middleware does not protect the destination route incorrectly.
Rollback recent auth/middleware changes if production users are blocked.
```

### Verification

```text
Signed-out user can reach sign-in.
Signed-in user reaches intended destination.
Profile/account route loads.
Admin route still requires admin authorization.
```

---

## Runbook: Checkout Fails

### Symptoms

```text
Checkout button errors.
Stripe session is not created.
Customer cannot reach Stripe.
Cart/product route works, but checkout fails.
```

### First Checks

```text
Is STRIPE_SECRET_KEY configured?
Is NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY configured?
Is the product active?
Is the variant active?
Is the server calculating price?
Is the checkout route returning a safe error?
Did a recent PR change product, cart, or checkout logic?
```

### Recovery

```text
Confirm Stripe mode is test/live as intended.
Confirm product and variant records exist.
Confirm checkout does not rely on client-provided price.
Check server logs for Stripe API errors.
If production checkout is broken, rollback recent checkout changes.
```

### Verification

```text
Checkout session can be created.
Customer reaches Stripe.
No live charge is created unless production live checkout is intended.
Order is not marked paid until webhook confirmation.
```

---

## Runbook: Stripe Webhook Failure

### Symptoms

```text
Payment succeeds in Stripe, but order does not update.
Webhook returns 400, 401, or 500.
Duplicate order effects appear.
Rewards do not grant after payment.
Fulfillment does not start after payment.
```

### First Checks

```text
Is STRIPE_WEBHOOK_SECRET configured?
Is the webhook endpoint correct in Stripe?
Is the event signature being verified?
Did the event already process?
Is the webhook event stored?
Did the handler fail after partial processing?
```

### Recovery

```text
Do not manually mark orders paid without evidence.
Confirm Stripe event in Stripe dashboard.
Confirm signature verification config.
Check webhook event/idempotency records.
Replay Stripe event only if handler is idempotent.
Patch failure and redeploy if handler is broken.
```

### Verification

```text
Webhook verifies signature.
Duplicate webhook delivery no-ops safely.
Order state updates once.
Reward grant happens once.
Fulfillment dispatch happens once or records safe attempt.
Accounting records are not duplicated.
```

---

## Runbook: Printify Fulfillment Failure

### Symptoms

```text
Paid order does not fulfill.
Printify order is not created.
Fulfillment attempt fails.
Provider sync errors appear.
Product/provider mapping is missing.
```

### First Checks

```text
Is PRINTIFY_API_TOKEN configured?
Is PRINTIFY_SHOP_ID configured?
Is FULFILLMENT_PROVIDER intentional?
Is FULFILLMENT_DRY_RUN enabled or disabled?
Does the order have valid provider product/variant mapping?
Are provider-write routes protected?
Did Printify return an API error?
```

### Recovery

```text
Do not retry blindly if live provider writes are possible.
Check fulfillment attempt records.
Confirm dry-run vs live fulfillment mode.
Confirm product/variant provider mapping.
If provider token is missing, restore env or hold fulfillment manually.
If Printify API is failing, hold or retry after provider recovery.
```

### Verification

```text
Fulfillment attempt is recorded.
Mode is intentional: Printify, manual, disabled, or dry-run.
No duplicate provider orders were created.
Admin diagnostics explain the failure safely.
```

---

## Runbook: Catalog Sync Failure

### Symptoms

```text
Shop shows zero products.
Products are stale.
Printify products do not appear.
Product API fails.
Catalog sync route errors.
```

### First Checks

```text
Is the database available?
Is PRINTIFY_API_TOKEN configured?
Is PRINTIFY_SHOP_ID configured?
Is staging catalog sync enabled if required?
Is the sync route admin/internal/provider-write protected?
Did a migration change product tables?
```

### Recovery

```text
Check database connection.
Check provider credentials.
Check sync logs where available.
Run sync only from authorized/admin-safe path.
Avoid enabling live provider writes just to diagnose display state.
If Preview lacks DB, do not treat product API failure as app logic failure.
```

### Verification

```text
Product records exist.
Variants exist.
Active products display.
Checkout uses server-owned catalog records.
Provider IDs are not trusted from the client.
```

---

## Runbook: Rewards / Petals Incorrect

### Symptoms

```text
User did not receive petals.
User received duplicate petals.
Petal balance seems inflated.
Achievement did not unlock.
Admin grant behaves unexpectedly.
```

### First Checks

```text
What trusted event should have granted the reward?
Is there a reward ledger entry?
Was the event already processed?
Was a cap applied?
Was this a client-declared amount?
Was this an admin grant?
Did a webhook fail before reward processing?
```

### Recovery

```text
Do not directly edit balances unless absolutely necessary.
Inspect reward/petal ledger first.
Confirm idempotency behavior.
Confirm server-side reward calculation.
If manual correction is required, use protected admin path and record reason.
```

### Verification

```text
Reward ledger explains the grant.
Duplicate event does not grant again.
Balance reflects ledger.
Admin grant remains protected.
```

---

## Runbook: Database Connection Failure

### Symptoms

```text
Database-backed routes fail.
Prisma errors appear.
Product API fails.
Orders/profile/history fail.
Migrations fail.
```

### First Checks

```text
Is DATABASE_URL configured?
Is database provider healthy?
Did a migration recently run?
Does Prisma generate successfully?
Is this Preview, Production, or Local?
Does CI have a database if testing DB-backed routes?
```

### Recovery

```text
Restore correct DATABASE_URL.
Check provider dashboard.
Rollback deployment if new code expects unapplied schema.
Apply migration intentionally if reviewed and safe.
Do not run destructive migrations during panic.
```

### Verification

```text
Prisma connects.
DB-backed route responds.
Product/order/profile route behaves as expected.
No public diagnostics expose DB details.
```

---

## Runbook: Migration Problem

### Symptoms

```text
Build succeeds but runtime fails.
Prisma errors mention missing column/table.
Migration failed during deployment.
Old code and new schema conflict.
```

### First Checks

```text
Which migration changed?
Was it applied in Preview?
Was it applied in Production?
Is the Prisma client generated?
Is the change backward-compatible?
Does rollback require schema rollback?
```

### Recovery

```text
Pause deployment if production risk is active.
Identify whether code or schema is ahead.
Apply reviewed migration if schema is behind.
Rollback code if code is incompatible and migration cannot be safely applied.
Avoid destructive fixes without backup/review.
```

### Verification

```text
Prisma client matches schema.
Affected routes work.
Existing data remains intact.
No order/reward/accounting data was lost.
```

---

## Runbook: Public Diagnostics Leak

### Symptoms

```text
Health/status route exposes env details.
Public route shows stack trace.
Diagnostics include provider configuration.
Runtime status visible without auth.
```

### First Checks

```text
Which route is leaking?
Is it public?
Should it require admin/internal access?
Did a recent PR expand health output?
Does the response include secrets or sensitive metadata?
```

### Recovery

```text
Reduce public response to minimal safe shape.
Move detailed diagnostics behind admin/internal authorization.
Rotate any exposed secret.
Review logs and screenshots for spread.
Deploy fix immediately if production exposure exists.
```

### Verification

```text
Public route returns minimal output.
Detailed diagnostics require authorization.
No secrets appear in response.
No stack traces leak publicly.
```

---

## Runbook: Secret Exposure

### Symptoms

```text
.env file committed.
Secret appears in GitHub diff.
Token appears in logs or issue comments.
Database URL appears in screenshot.
```

### First Checks

```text
What secret was exposed?
Where was it exposed?
Was it committed to git history?
Was it visible publicly?
Which provider owns the credential?
Could it allow payment/provider/database/admin access?
```

### Recovery

```text
Remove the secret from visible files.
Rotate the credential with the provider.
Check provider logs for suspicious use.
Confirm .gitignore blocks recurrence.
Consider history cleanup if needed.
Document exposure and rotation.
```

### Verification

```text
Old credential no longer works.
New credential is stored only in provider/env settings.
Repo no longer contains visible secret.
Relevant workflows/deployments still function.
```

---

## Runbook: CI Failure

### Symptoms

```text
PR checks fail.
Workflow command not found.
Tests fail before app behavior is reached.
Smoke test fails against Preview.
Security audit fails.
```

### First Checks

```text
Which job failed?
Did the job call an existing package script?
Did the test require a missing database?
Was the failure from app logic or missing infrastructure?
Is the check supposed to be blocking or advisory?
Is this a known baseline failure?
```

### Recovery

```text
Fix invalid workflow commands.
Provision required infrastructure for DB-backed tests.
Split advisory checks from blocking checks.
Do not downgrade critical checks silently.
Track known baseline failures explicitly.
```

### Verification

```text
Workflow names are clear.
Commands exist.
Blocking checks block correctly.
Advisory checks are labeled honestly.
Critical commerce/security checks are not hidden by unrelated failures.
```

---

## Runbook: Vercel Preview Protection Blocks Smoke

### Symptoms

```text
Preview deployment is Ready, but smoke test gets auth/protection page.
Health check cannot reach app.
Automation cannot access preview URL.
```

### First Checks

```text
Is Vercel protection enabled?
Is VERCEL_AUTOMATION_BYPASS_SECRET configured?
Does the workflow send the bypass header/query correctly?
Is the deployment URL correct?
```

### Recovery

```text
Configure bypass secret if intended.
Update smoke test to use bypass mechanism.
Do not disable protection globally unless intentionally accepted.
Confirm smoke reaches the actual app, not a protection page.
```

### Verification

```text
Smoke test reaches app route.
Health route returns expected minimal output.
Protection remains appropriate for preview.
```

---

## Incident Notes Template

Use this format after a real incident.

```text
Title:
Date:
Environment:
Severity:
Impact:
Detected by:
Root cause:
Systems affected:
Customer impact:
Provider impact:
Data impact:
Immediate fix:
Long-term fix:
Follow-up tasks:
Validation performed:
```

---

## Operator Summary

When something breaks:

```text
Do not guess.
Do not spam provider writes.
Do not trust client claims.
Do not expose diagnostics publicly.
Do not manually fix balances without ledger review.
Do not replay webhooks unless idempotency is safe.
Do not deploy blind.
```

Start from evidence. Follow the chain. Make the smallest safe correction.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Database]]

<br />

`Otaku-Mori System Manual`

</div>