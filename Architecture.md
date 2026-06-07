<div align="center">

# Architecture

### The shape of Otaku-Mori beneath the storefront.

`Next.js App Router` · `Server Authority` · `Provider Boundaries` · `Commerce Safety`

<br />

[![Layered System](https://img.shields.io/badge/architecture-layered_system-9f7aea?style=for-the-badge)](#)
[![Trust Model](https://img.shields.io/badge/trust-server_authoritative-ff8acb?style=for-the-badge)](#)
[![Risk](https://img.shields.io/badge/focus-commerce_safety-black?style=for-the-badge)](#)

<br />

> **The brand can feel like a world. The backend has to behave like a machine.**

</div>

---

## Purpose

This page explains how Otaku-Mori is structured from the inside out.

The public site is meant to feel immersive: dark, nostalgic, game-adjacent, and alive. The architecture underneath has a different purpose. It needs to be predictable. It needs to separate display from authority. It needs to protect checkout, provider writes, rewards, fulfillment, diagnostics, and user data from accidental trust leaks.

The simplest rule (aforementioned) is this:

```text
The client can request.
The server decides.
The provider confirms.
The database remembers.
The ledger explains.

<html>
<body>
<!--StartFragment--><pre class="overflow-visible! px-0!" data-start="439" data-end="1610"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>&lt;div align="center"&gt;</span><br><br><span># Architecture</span><br><br><span>### The shape of Otaku-Mori beneath the storefront.</span><br><br><span>`Next.js App Router` · `Server Authority` · `Provider Boundaries` · `Commerce Safety`</span><br><br><span>&lt;br /&gt;</span><br><br><span>[![Layered System](https://img.shields.io/badge/architecture-layered_system-9f7aea?style=for-the-badge)](#)</span><br><span>[![Trust Model](https://img.shields.io/badge/trust-server_authoritative-ff8acb?style=for-the-badge)](#)</span><br><span>[![Risk](https://img.shields.io/badge/focus-commerce_safety-black?style=for-the-badge)](#)</span><br><br><span>&lt;br /&gt;</span><br><br><span>&gt; **The brand can feel like a world. The backend has to behave like a machine.**</span><br><br><span>&lt;/div&gt;</span><br><br><span>---</span><br><br><span>## Purpose</span><br><br><span>This page explains how Otaku-Mori is structured from the inside out.</span><br><br><span>The public site is meant to feel immersive: dark, nostalgic, game-adjacent, and alive. The architecture underneath has a different purpose. It needs to be predictable. It needs to separate display from authority. It needs to protect checkout, provider writes, rewards, fulfillment, diagnostics, and user data from accidental trust leaks.</span><br><br><span>The simplest rule is this:</span><br><br><span>```text</span><br><span>The client can request.</span><br><span>The server decides.</span><br><span>The provider confirms.</span><br><span>The database remembers.</span><br><span>The ledger explains.</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1612" data-end="1655">That rule should guide every major feature.</p>
<hr data-start="1657" data-end="1660">
<h2 data-section-id="15903b0" data-start="1662" data-end="1675">System Map</h2>
<pre class="overflow-visible! px-0!" data-start="1677" data-end="3112"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>┌─────────────────────────────────────────────────────────────┐</span><br><span>│ Browser                                                     │</span><br><span>│ Home · Shop · Cart · Profile · Mini-Games · Community UI    │</span><br><span>└───────────────────────────────┬─────────────────────────────┘</span><br><span>                                ↓</span><br><span>┌─────────────────────────────────────────────────────────────┐</span><br><span>│ Next.js App Router                                           │</span><br><span>│ Pages · Layouts · Server Components · Client Components      │</span><br><span>└───────────────────────────────┬─────────────────────────────┘</span><br><span>                                ↓</span><br><span>┌─────────────────────────────────────────────────────────────┐</span><br><span>│ Route Handlers                                               │</span><br><span>│ API Routes · Webhooks · Admin Routes · Diagnostics           │</span><br><span>└───────────────────────────────┬─────────────────────────────┘</span><br><span>                                ↓</span><br><span>┌─────────────────────────────────────────────────────────────┐</span><br><span>│ Application Services                                         │</span><br><span>│ Commerce · Fulfillment · Rewards · Security · Accounting     │</span><br><span>└───────────────────────────────┬─────────────────────────────┘</span><br><span>                                ↓</span><br><span>┌─────────────────────────────────────────────────────────────┐</span><br><span>│ Data and Providers                                           │</span><br><span>│ Prisma · PostgreSQL · Stripe · Printify · Clerk · Resend     │</span><br><span>└─────────────────────────────────────────────────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3114" data-end="3333">Otaku-Mori should be treated as a layered application. The UI creates the experience. The server creates trust. The database records state. External providers confirm the parts of reality the app does not own by itself.</p>
<hr data-start="3335" data-end="3338">
<h2 data-section-id="1yxe3ri" data-start="3340" data-end="3354">Core Layers</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Layer | Owns | Must Avoid
-- | -- | --
Experience Layer | Home, shop, profile, cart UI, mini-games, visual systems, interaction design | Deciding trusted business outcomes
Route Layer | API routes, webhooks, admin endpoints, diagnostics, request boundaries | Trusting raw client claims
Domain Layer | Commerce rules, rewards, fulfillment, accounting, provider policies | Scattering business rules across random components
Data Layer | Prisma models, migrations, ledgers, order state, user state | Storing unverified state as if it were truth
Provider Layer | Stripe, Printify, Clerk, Resend, Redis, Vercel-specific behavior | Mutating provider state without authorization
Validation Layer | TypeScript, lint, unit tests, integration tests, smoke tests | Pretending known failures are clean

</div></div>
<p data-start="10549" data-end="10726">Runtime flags should never become a substitute for authorization. A dry-run route can still be sensitive. A disabled provider write still needs to avoid leaking privileged data.</p>
<hr data-start="10728" data-end="10731">
<h2 data-section-id="1yf5xvc" data-start="10733" data-end="10762">Recommended Code Direction</h2>
<p data-start="10764" data-end="10807">The architecture should keep moving toward:</p>
<pre class="overflow-visible! px-0!" data-start="10809" data-end="11080"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Small route handlers</span><br><span>Centralized authorization guards</span><br><span>Centralized provider-write policy</span><br><span>Explicit service functions</span><br><span>Idempotent webhook handling</span><br><span>Cents-only money math</span><br><span>Ledger-backed reward and accounting records</span><br><span>Preview-safe validation</span><br><span>Minimal public diagnostics</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11082" data-end="11185">The less scattered the rules are, the easier it is to make Otaku-Mori bigger without making it fragile.</p>
<hr data-start="11187" data-end="11190">
<h2 data-section-id="1fa6xqm" data-start="11192" data-end="11224">Architecture Review Checklist</h2>
<p data-start="11226" data-end="11266">Before adding or changing a system, ask:</p>
<pre class="overflow-visible! px-0!" data-start="11268" data-end="11648"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Does this affect money?</span><br><span>Does this affect orders?</span><br><span>Does this affect provider state?</span><br><span>Does this affect rewards?</span><br><span>Does this expose diagnostics?</span><br><span>Does this require admin/internal access?</span><br><span>Does this need idempotency?</span><br><span>Does this need a database migration?</span><br><span>Does this behave differently in preview and production?</span><br><span>Does this belong in a reusable service instead of a route/component?</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="11650" data-end="11722">If the answer is yes, document the behavior and add validation evidence.</p>
<hr data-start="11724" data-end="11727">
<h2 data-section-id="9v3qd8" data-start="11729" data-end="11752">Architecture Summary</h2>
<p data-start="11754" data-end="11840">Otaku-Mori can be imaginative at the surface because the lower layers are disciplined.</p>
<p data-start="11842" data-end="12032">The site can have petals, runes, profiles, mini-games, and strange little moments because the backend stays boring where it matters: checkout, fulfillment, rewards, security, and accounting.</p>
<p data-start="12034" data-end="12054">That is the balance.</p>
<pre class="overflow-visible! px-0!" data-start="12056" data-end="12201"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Make the world feel alive.</span><br><span>Make the money path predictable.</span><br><span>Make the trust boundary obvious.</span><br><span>Make every important action explainable.</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="12203" data-end="12206">
&lt;div align="center"&gt;
<p data-start="12230" data-end="12313">[[Home]] · [[Commerce System]] · [[Security Model]] · [[Database]] · [[Deployment]]</p>
&lt;br /&gt;
<p data-start="12323" data-end="12349"><code data-start="12323" data-end="12349">Otaku-Mori System Manual</code></p>
&lt;/div&gt;
```<!--EndFragment-->
</body>
</html>