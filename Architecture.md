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