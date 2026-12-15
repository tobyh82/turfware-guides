---
title: Payments & Accounting
---

# Payments & Accounting

Turfware doesn't keep your books — it works alongside two other systems. Understanding how the three connect explains where a payment or invoice lives, why a change can take a few minutes to appear, and how to handle payments, order changes and refunds cleanly.

## The three systems

- **Turfware** — your operational system: orders, harvest, delivery, and the operational order status.
- **Sawfish** — the invoicing & payments hub: it generates the invoice, takes customer payments (card, PayTo, PayID, direct debit, Tap to Pay, Apple Pay and Google Pay), and sits between Turfware and your accounting system.
- **Your accounting system** — MYOB (or Xero): your books, and the source of truth for the invoice and its payments.

## How they connect

- **Turfware ↔ Sawfish** — near real-time. Changes cross by webhook, usually within about a minute.
- **Sawfish ↔ your accounting system** — a timed sync, roughly every 15 minutes. A change made in MYOB (or Xero) can take up to ~15 minutes to appear in Sawfish and then Turfware. Sawfish also has a Sync now button that refreshes your account assets on demand — see [How the sync works](how-the-sync-works.md).

## In this section

- [How the sync works](how-the-sync-works.md) — the direction and timing of every sync.
- [What goes on the invoice](what-goes-on-the-invoice.md) — which order field ends up on which invoice line, and the codes each line posts to.
- [Recording payments](recording-payments.md) — Sawfish payment methods, and manual (off-rails) payments in full or in part.
- [Changing a paid order](changing-a-paid-order.md) — updating the invoice, sending a balance invoice, or a credit note.
- [Refunds & credits](refunds-and-credits.md) — the recommended refund process.
- [Cancelling & voiding](cancelling-and-voiding.md) — voiding an invoice and closing an order that isn't going ahead.
