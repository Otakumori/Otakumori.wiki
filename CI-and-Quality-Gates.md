<div align="center">

# CI and Quality Gates

### The checks that keep Otaku-Mori honest before code reaches production.

`TypeScript` · `Lint` · `Vitest` · `Playwright` · `Security Audit` · `Preview Smoke`

<br />

![CI](https://img.shields.io/badge/ci-honest_checks-black?style=for-the-badge)
![Tests](https://img.shields.io/badge/tests-baseline_aware-9f7aea?style=for-the-badge)
![Quality](https://img.shields.io/badge/quality-no_false_green-ff8acb?style=for-the-badge)

<br />

> **A green check only matters when it proves the thing it claims to prove.**

</div>

---

## Purpose

This page documents how Otaku-Mori should use CI, tests, smoke checks, security audits, and deployment gates.

The goal is not to collect green badges for decoration. The goal is to prevent unsafe changes from reaching production, especially changes that affect checkout, webhooks, fulfillment, rewards, provider writes, authentication, diagnostics, and database state.

A good quality gate should be:

```text
Specific
Reliable
Repeatable
Honest
Aligned with the risk it claims to cover
```

A bad quality gate creates false confidence.

---

## Quality Philosophy

Otaku-Mori should avoid two opposite mistakes.

The first mistake is letting risky code merge without enough validation.

The second mistake is pretending every known legacy or baseline failure should block every unrelated change forever.

The correct path is disciplined and honest:

```text
Critical protected paths should block merges.
Known baseline failures should be tracked.
New changes should not make the baseline worse.
Advisory checks should be labeled advisory.
Blocking checks should actually block.
```

---

## Local Validation Commands

Use `pnpm` unless a specific script says otherwise.

Basic validation:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

Deeper validation:

```bash
pnpm validate
pnpm validate:services
pnpm validate:security
pnpm validate:full
pnpm quality:check
pnpm quality:full
```

Testing commands:

```bash
pnpm test:unit
pnpm test:integration
pnpm test:api
pnpm test:e2e
pnpm test:e2e:smoke
pnpm test:e2e:a11y
pnpm test:e2e:perf
```

Database commands that may matter for validation:

```bash
pnpm db:deploy
pnpm db:studio
```

---

## Gate Types

| Gate | Purpose | Should Block? |
| --- | --- | --- |
| **Typecheck** | Prevent invalid TypeScript from merging | Yes |
| **Lint** | Catch code quality, consistency, and safety issues | Usually yes |
| **Build** | Confirm app can compile for deployment | Yes |
| **Unit Tests** | Protect domain logic and utility behavior | Yes for protected suites |
| **Integration Tests** | Confirm service interactions | Yes when infrastructure is provisioned |
| **E2E Smoke** | Confirm deployed user/API paths work | Yes only when environment is valid |
| **Security Audit** | Catch dependency risk | Depends on declared policy |
| **Preview Deploy** | Confirm hosted build/runtime behavior | Yes for release confidence |
| **Provider Checks** | Confirm external services are reachable/configured | Advisory or blocking based on environment safety |

---

## Blocking vs Advisory

The wiki, PR description, and workflow behavior must agree.

Bad pattern:

```text
PR says critical audit is blocking.
Workflow marks audit as advisory.
Reviewers assume security is enforced.
```

Good pattern:

```text
PR says critical audit is advisory temporarily.
Workflow does not block on audit.
Follow-up issue tracks making audit blocking again.
```

Use honest labels.

| Label | Meaning |
| --- | --- |
| **Blocking** | Failure prevents merge |
| **Advisory** | Failure is reported but does not prevent merge |
| **Baseline** | Known existing failures are tracked, but new regressions are blocked |
| **Informational** | Output is for visibility only |

---

## Baseline Gate Strategy

When a repository has known pre-existing test failures, strict full-suite enforcement can block unrelated work without improving safety.

A baseline gate is better.

Baseline gate means:

```text
Known failures are documented.
New changes cannot introduce new failures.
Critical protected tests still pass.
The baseline is reduced over time.
The workflow does not pretend everything is clean.
```

This is especially important while Otaku-Mori still has known historical suites or environment-dependent tests that are not fully stabilized.

---

## Critical Protected Paths

Some areas should receive stricter validation because failure has real business or security impact.

| Path | Why It Is Critical |
| --- | --- |
| **Checkout** | Affects customer payment flow |
| **Stripe Webhooks** | Confirms payment and triggers order effects |
| **Printify Fulfillment** | Can create real provider-side orders |
| **Provider Write Guards** | Prevent unauthorized external mutations |
| **Rewards / Petals** | Protects reward economy from inflation |
| **Accounting** | Preserves business records |
| **Admin APIs** | Protects privileged access |
| **Diagnostics** | Prevents internal leakage |
| **Prisma Migrations** | Changes data shape and persistence |

If a PR touches these areas, validation should be stronger than “the app builds.”

---

## E2E Smoke Tests

E2E smoke tests are useful only when the environment supports the path being tested.

If a smoke test calls a database-backed route, then CI needs a database.

Example:

```text
Smoke test calls /api/v1/products.
That route needs database access.
CI does not provision a database.
Result: test proves infrastructure is incomplete, not that product API is broken.
```

Safe options:

```text
Provision an ephemeral database for the workflow.
Use a route that does not require database access.
Mark the DB-backed smoke as advisory until the environment is provisioned.
Split static smoke from database integration smoke.
```

Do not let a smoke test claim to validate product API behavior when the workflow lacks the required database.

---

## Security Audit Policy

Security audit behavior should match project policy.

If critical dependency vulnerabilities are meant to block a PR, then the audit job should block.

If critical audit failures are temporarily advisory, the workflow and PR should say that clearly.

Recommended language:

```text
Security audit is blocking for critical vulnerabilities unless explicitly marked advisory in the PR with a follow-up issue.
```

Avoid silent downgrades.

---

## Preview Deployment Checks

Preview deployment should validate hosted behavior without creating production side effects.

Preview checks should confirm:

```text
Preview deployment is ready.
Public routes respond.
Auth redirects behave correctly.
Health route returns minimal safe output.
Database-backed checks only run when DB is provisioned.
Stripe uses test mode unless live validation is intentional.
Fulfillment is dry-run, manual, or disabled unless live behavior is intentional.
Provider-write routes remain protected.
```

---

## Production Readiness Gates

Before production release, confirm:

```text
Typecheck passed.
Lint passed or known warnings are documented.
Build passed.
Critical unit tests passed.
Critical commerce tests passed.
Webhook behavior is verified.
Environment variables are configured.
Fulfillment mode is intentional.
Database migrations are reviewed.
Preview deployment was validated.
Rollback path is known.
```

Production readiness is not the same thing as “the GitHub checks are green.”

---

## Workflow Design Rules

Good workflow design:

```text
Names jobs clearly.
Separates static checks from runtime checks.
Separates unit tests from environment-dependent integration tests.
Does not require unavailable services.
Uses explicit env requirements.
Fails closed for security-critical checks.
Marks advisory jobs honestly.
Uploads useful artifacts when failures happen.
```

Bad workflow design:

```text
Calls DB routes without DB.
Runs live provider writes in preview.
Ignores critical audit while calling it required.
Mixes unrelated failures into one unreadable job.
Requires missing tools.
Uses commands that do not exist in package scripts.
```

---

## Known Quality Risks

| Risk | Why It Matters | Safer Handling |
| --- | --- | --- |
| Known pre-existing failing suites | Strict full-suite gate blocks unrelated work | Use baseline gate |
| Missing DB in CI | DB smoke tests fail for infrastructure reasons | Provision DB or split test |
| Advisory security audit | Critical findings may merge | Align policy and workflow |
| Missing workflow tools | CI fails before testing app behavior | Use installed tools or install them |
| Provider-write testing | Can create real external effects | Use dry-run or mock provider |
| Vercel/env mismatch | Preview behavior differs from local | Validate env explicitly |
| Tracked env files | Secrets can leak | Remove, rotate, ignore |

---

## PR Validation Matrix

Use this matrix to decide what validation a PR needs.

| PR Type | Minimum Validation |
| --- | --- |
| Copy or static UI | Typecheck, lint, build |
| Component behavior | Typecheck, lint, relevant unit/UI tests |
| API route | Typecheck, lint, unit/API tests |
| Auth/admin route | Typecheck, lint, auth tests, manual review |
| Checkout | Typecheck, lint, commerce tests, Stripe-safe validation |
| Webhook | Signature test, idempotency test, failure-mode test |
| Fulfillment | Runtime-mode test, provider-write guard test, dry-run validation |
| Prisma migration | Generate, migration review, preview DB validation |
| CI workflow | Workflow syntax review, command existence check, dry run where possible |
| Security hardening | Focused tests, route review, fail-closed validation |

---

## Command Existence Rule

A workflow should not call commands that do not exist.

Before adding CI commands, check `package.json`.

If a workflow calls:

```text
pnpm check-deps
```

then `check-deps` must exist in `package.json`, or the workflow must be changed to a real command.

CI should fail because the app is unsafe, not because the workflow invented a script.

---

## Test Infrastructure Rule

Tests should declare their infrastructure requirements.

| Test Type | Needs |
| --- | --- |
| Static route smoke | Deployed app URL |
| DB-backed API smoke | App URL and database |
| Stripe webhook test | Stripe webhook secret or mocked signature |
| Printify provider test | Mock provider or safe dry-run credentials |
| Prisma migration test | Database |
| E2E browser test | Playwright browsers and app URL |

If the infrastructure is absent, the test should be skipped, advisory, or moved to a properly provisioned job. It should not be presented as a real pass/fail signal.

---

## Merge Decision Language

Use clear merge language.

Good:

```text
Blocking checks passed.
Security audit is advisory temporarily and tracked.
DB-backed smoke is deferred until ephemeral Postgres is provisioned.
Critical commerce tests passed.
```

Bad:

```text
Looks fine.
CI is mostly green.
The failing stuff is probably unrelated.
```

A maintainer should be able to understand the actual risk state from the PR summary.

---

## Quality Gate Summary

CI should make the project safer, not louder.

```text
Block what matters.
Label advisory checks honestly.
Track known baseline failures.
Validate the environment before judging the app.
Protect checkout, webhooks, fulfillment, rewards, and admin routes.
Never confuse a green badge with production truth.
```

A good gate tells the truth even when the truth is inconvenient.

---

<div align="center">

[[Home]] · [[Architecture]] · [[Commerce System]] · [[Security Model]] · [[Deployment]]

<br />

`Otaku-Mori System Manual`

</div>