<div align="center">

# Otaku-Mori

### A commerce system, community layer, and interactive reward world built for anime and gaming culture.

`Next.js` · `TypeScript` · `Clerk` · `Stripe` · `Printify` · `Prisma` · `PostgreSQL` · `Vercel`

<br />

[![Status](https://img.shields.io/badge/status-production_active-ff8acb?style=for-the-badge)](#)
[![Stack](https://img.shields.io/badge/stack-next.js_/_stripe_/_printify-black?style=for-the-badge)](#)
[![Docs](https://img.shields.io/badge/wiki-system_manual-9f7aea?style=for-the-badge)](#)

<br />

> **The storefront is only the surface. The system underneath is the world.**

</div>

---

## Welcome to the Otaku-Mori System Manual

Otaku-Mori is a growing platform where commerce, identity, rewards, fulfillment, and community mechanics all connect into one experience.

The public side is meant to feel immersive: dark, playful, nostalgic, anime-coded, and game-adjacent. The backend has a different job. It needs to be deliberate, boring in the right places, secure, auditable, and hard to break.

This wiki exists for that second layer.

It explains how the project works, why certain decisions were made, where the dangerous edges are, and how to make changes without accidentally damaging checkout, fulfillment, rewards, user data, or production stability.

---

## What Otaku-Mori Is

At its core, Otaku-Mori is a Next.js commerce platform with a themed engagement layer wrapped around it.

It combines:

| System | Role |
| --- | --- |
| **Storefront** | Product browsing, cart entry points, checkout flow, and customer-facing commerce |
| **Authentication** | Clerk-powered account access and user identity |
| **Payments** | Stripe checkout and webhook-confirmed payment state |
| **Fulfillment** | Printify-backed fulfillment, with manual and disabled modes where configured |
| **Database** | Prisma-managed PostgreSQL records for users, products, orders, rewards, and ledgers |
| **Rewards** | Petals, achievements, profile progression, and future inventory-style unlocks |
| **Community Layer** | Blog/comment concepts, soapstone-style messages, profile identity, and interaction hooks |
| **Operations** | CI checks, preview validation, deployment rules, security controls, and recovery runbooks |

The goal is not to bolt gamification onto a store as an afterthought. The goal is to make the store feel like part of a world while keeping the business logic clean enough to trust.

---

## The Operating Philosophy

Otaku-Mori should feel expressive on the outside and disciplined on the inside.

That means the UI can be strange, soft, nostalgic, or game-like. The backend cannot be. Checkout has to be exact. Webhooks have to be verified. Provider writes have to be protected. Rewards have to be calculated by the server. Logs and diagnostics have to avoid leaking secrets. All regular boring compliant stuff..

The short version:

```text
The client can ask.
The server decides.
The provider confirms.
The database remembers.
The ledger explains.