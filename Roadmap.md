<div align="center">

# Roadmap

### The build path for Otaku-Mori from stable commerce foundation to interactive world.

`Commerce Core` · `Security Hardening` · `Rewards` · `Profiles` · `Mini-Games` · `Community Layer`

<br />

![Roadmap](https://img.shields.io/badge/roadmap-system_growth-black?style=for-the-badge)
![Priority](https://img.shields.io/badge/priority-commerce_first-9f7aea?style=for-the-badge)
![World](https://img.shields.io/badge/world-petals_and_profiles-ff8acb?style=for-the-badge)

<br />

> **Build the foundation first. Then let the world get strange.**

</div>

---

## Purpose

This page tracks the product and engineering direction for Otaku-Mori.

The roadmap should keep the project from drifting. Otaku-Mori has a lot of creative surface area: shop systems, petals, profiles, mini-games, community messages, achievements, avatars, inventory concepts, and future trade mechanics.

Those ideas are strong, but they need sequencing.

The order matters:

```text
Stabilize commerce.
Protect security boundaries.
Make operations reliable.
Then expand rewards, profiles, mini-games, and community systems.
```

---

## Roadmap Philosophy

Otaku-Mori should grow in layers.

The storefront can become immersive only if the core systems are stable. Checkout, webhooks, fulfillment, auth, diagnostics, database records, and deployment checks are not glamorous, but they make the fun parts safe to build.

The product direction should follow this rule:

```text
Foundation before expansion.
Trust before complexity.
Ledgers before economies.
Profiles before trading.
Validation before launch pressure.
```

---

## Current Strategic Priorities

| Priority | Why It Matters |
| --- | --- |
| **Commerce reliability** | Checkout, payment confirmation, fulfillment, and order records are the business core |
| **Security hardening** | Provider writes, admin routes, diagnostics, and secrets must stay protected |
| **Preview/CI honesty** | Deployment checks should prove real readiness instead of creating false confidence |
| **Catalog readiness** | Products and variants need a reliable source of truth |
| **Reward integrity** | Petals and achievements need server-side authority and ledger records |
| **Profile foundation** | User identity, rewards, orders, and unlocks need one coherent account experience |
| **World layer expansion** | Mini-games, soapstones, runes, titles, and seasonal mechanics can grow once the foundation is stable |

---

## Phase 1: Commerce Core Stability

**Status:** Active

### Goal

Make the commerce path reliable, explainable, and safe.

### Scope

```text
Product catalog stability
Product/variant active state
Server-created Stripe checkout sessions
Stripe webhook verification
Webhook idempotency
Order persistence
Fulfillment runtime behavior
Reward grant from trusted events
Accounting ledger records
Admin-safe diagnostics
```

### Success Criteria

```text
Checkout uses server-owned product/variant data.
Stripe webhook is the trusted payment confirmation path.
Duplicate webhook events do not duplicate side effects.
Fulfillment mode is intentional and recorded.
Rewards are server-calculated.
Accounting uses integer cents.
Admin diagnostics remain protected.
```

### Risks

```text
Client-controlled provider IDs
Webhook duplication
Missing environment variables
Preview tests without database infrastructure
Fulfillment mode mismatch
Tracked secrets
```

---

## Phase 2: Security and Operations Hardening

**Status:** Active

### Goal

Protect dangerous routes and make release/deployment behavior honest.

### Scope

```text
Admin authorization
Internal route protection
Provider-write guard coverage
Minimal public health output
Fail-closed webhook handling
Secret hygiene
CI gate clarity
Preview deployment validation
Runbook completeness
Release checklist usage
```

### Success Criteria

```text
Provider-write routes are not public.
Diagnostics do not leak sensitive details.
Webhook routes reject missing/invalid verification.
Security audit policy matches workflow behavior.
CI commands exist and are meaningful.
DB-backed smoke tests have DB infrastructure or are labeled correctly.
```

### Risks

```text
Advisory checks described as blocking
Workflow commands that do not exist
Public diagnostics expanding over time
Preview behavior accidentally using live provider effects
```

---

## Phase 3: Catalog and Shop Experience

**Status:** Active / Next

### Goal

Make the shop feel intentional while keeping the catalog system reliable.

### Scope

```text
Product display
Variant selection
Search/filter behavior
Wishlist behavior
Cart surfaces
Shop navigation
Featured product sections
Product image handling
Provider sync visibility
Out-of-stock/unavailable behavior
```

### Success Criteria

```text
Products display from trusted catalog records.
Unavailable products cannot be checked out.
Variant selection is clear.
Shop UI feels aligned with Otaku-Mori visual identity.
Catalog sync failures are diagnosable.
```

### Future Enhancements

```text
Collections
Seasonal drops
Limited-time items
Petal Shop tie-ins
Commander-only products
Achievement-locked digital items
```

---

## Phase 4: Rewards and Petal Economy

**Status:** Planned / Partially Active

### Goal

Make petals meaningful, safe, and fun.

### Scope

```text
Purchase rewards
Mini-game rewards
Achievement rewards
Admin grants
Daily caps
Reward ledger visibility
Profile balance display
Petal Shop planning
Seasonal petal variants
Anti-abuse behavior
```

### Success Criteria

```text
Petal grants are server-calculated.
Duplicate reward grants are prevented.
Ledger explains balance changes.
Caps are enforced where needed.
Rewards feel meaningful without becoming abusable.
```

### Open Design Questions

```text
What is the final petals-to-discount ratio?
Which rewards are cosmetic vs coupon-based?
What is the daily earning cap by source?
How should seasonal petals convert or expire?
Which rewards should be account-bound?
```

---

## Phase 5: Profile Hub and Identity

**Status:** Planned / Partially Active

### Goal

Give Commanders a profile space that feels like part of the world, not a generic account page.

### Scope

```text
Profile overview
Order history
Petal balance
Achievements
Titles
Avatar/preset display
Wishlist
Unlocked items
Comments or profile notes
Account settings
```

### Success Criteria

```text
Profile shows user-owned data only.
Order history is accurate.
Rewards and achievements are explainable.
Titles/unlocks are account-bound.
Profile UI feels branded without hiding important account functions.
```

### Future Enhancements

```text
Profile frames
Avatar cosmetics
Censor bars
Overlays
Music/player unlocks
Friend/comment systems
Commander rank display
```

---

## Phase 6: Mini-Games and Interactive Systems

**Status:** Planned

### Goal

Add interactive loops that make the site feel alive while protecting the reward economy.

### Scope

```text
Petal collection
Samurai Petal Slice
Memory Match
Rhythm Beat-Em-Up
Quick Math
Bubble/Ragdoll concept
Mini-game reward validation
Anti-spam/anti-bot behavior
Daily caps
Seasonal event variants
```

### Success Criteria

```text
Mini-games are fun without being exploitable.
Rewards are validated server-side.
Daily caps prevent farming abuse.
Game surfaces do not harm core commerce performance.
Accessibility is considered.
```

### Design Rule

Mini-games can feel playful. Reward grants cannot be loose.

---

## Phase 7: Community Layer

**Status:** Planned

### Goal

Add social texture without creating moderation chaos.

### Scope

```text
Blog comments
Soapstone-style messages
Rune messages
Profile comments
Rating/upvote behavior
Rate limits
Moderation controls
Abuse reporting
Admin review tools
```

### Success Criteria

```text
Messages are rate-limited.
Abuse can be moderated.
Public content does not expose private user data.
Community layer supports the brand instead of overwhelming it.
```

### Risks

```text
Spam
Harassment
Unmoderated public content
Database growth
Performance impact
```

---

## Phase 8: Petal Shop and Digital Inventory

**Status:** Planned

### Goal

Create a meaningful use for petals beyond simple discounts.

### Scope

```text
Digital profile items
Titles
Frames
Avatar parts
Censor bars
Overlays
Seasonal cosmetics
Coupon rewards
Free shipping rewards
Inventory records
Unlock/equip behavior
```

### Success Criteria

```text
Users can spend petals intentionally.
Inventory is account-bound.
Redemptions are ledgered.
Coupons/rewards cannot be duplicated.
Digital items display correctly in profile.
```

### Dependency

This should come after reward ledger stability and profile foundation.

---

## Phase 9: Trade Center

**Status:** Future

### Goal

Explore controlled exchange mechanics for digital/profile items.

### Scope

```text
Tradeable item rules
Account-bound item rules
Trade requests
Trade history
Anti-abuse limits
Admin moderation
Fraud prevention
```

### Success Criteria

```text
Trades cannot duplicate items.
Trade history is auditable.
Restricted items remain non-transferable.
Abuse controls exist before launch.
```

### Dependency

Do not build Trade Center before inventory is stable.

---

## Phase 10: Content, SEO, and Brand Expansion

**Status:** Planned

### Goal

Build Otaku-Mori’s public identity through content, collections, product storytelling, and searchable pages.

### Scope

```text
Blog posts
Collection pages
Product storytelling
SEO metadata
Internal linking
Open graph images
Search behavior
Landing pages
Seasonal campaigns
```

### Success Criteria

```text
Content supports brand and commerce.
Pages load quickly.
Metadata is accurate.
Search engines can understand important public pages.
Brand voice stays consistent.
```

---

## Technical Debt Track

This track runs across all phases.

| Debt Area | Direction |
| --- | --- |
| Known failing tests | Move from baseline to stricter enforcement over time |
| CI workflow clarity | Keep blocking/advisory jobs honest |
| Env documentation | Keep variables current with runtime behavior |
| Provider-write coverage | Continue hardening every mutation route |
| Public diagnostics | Keep minimal and protected |
| Prisma migrations | Keep reviewed and intentional |
| Secret hygiene | Remove tracked env risks and rotate exposed credentials where needed |
| Accessibility | Keep decorative symbols hidden or explained properly |

---

## Roadmap Decision Rules

When deciding what to build next, ask:

```text
Does this protect money?
Does this protect users?
Does this protect provider state?
Does this make releases safer?
Does this make rewards more trustworthy?
Does this unlock future product systems?
Does this add complexity before foundation?
```

Prefer work that strengthens the base before adding surface complexity.

---

## Near-Term Recommended Order

```text
Finish security/commerce hardening.
Stabilize catalog sync and product display.
Make CI gates honest and baseline-aware.
Confirm deployment/runbook process.
Expand profile and reward visibility.
Add controlled mini-game rewards.
Build Petal Shop after ledger confidence.
Add community layer with moderation/rate limits.
```

---

## Roadmap Summary

Otaku-Mori should not become big by becoming messy.

```text
First, make the shop trustworthy.
Then, make the rewards meaningful.
Then, make the profile feel alive.
Then, make the world interactive.
Then, let the community grow.
```

The long-term vision is immersive. The build order should stay disciplined.

---

<div align="center">

[[Home]] · [[Glossary]] · [[Architecture]] · [[Commerce System]] · [[Release Checklist]]

<br />

`Otaku-Mori System Manual`

</div>