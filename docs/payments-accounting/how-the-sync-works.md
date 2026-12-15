---
title: "How the sync works"
---

# How the sync works

## Turfware ↔ Sawfish — near real-time

Turfware and Sawfish talk to each other by webhook, so changes cross within about a minute. When Sawfish records a payment or updates an invoice, the Turfware order reflects it almost immediately — amount paid, amount due, and paid status.

## Sawfish ↔ your accounting system — a timed sync (~15 minutes)

Sawfish syncs with your accounting system (MYOB or Xero) on a timed pull, roughly every 15 minutes. So a change made in your accounting system — a payment, or an invoice amendment — is picked up on the next sync, anywhere from 0 to about 15 minutes later, and then flows on to Turfware.

The interval is set per Sawfish account (normally 15 minutes) and staff can't change it — there's no button to force this transaction sync sooner. If you need a change to reach the customer's invoice quickly, make it on the Turfware / Sawfish side (near real-time) rather than in your accounting system.

!!! tip "The Sync now button"
    Sawfish has a Sync now button — Settings → Invoice Settings — that pulls your latest account assets (chart of accounts, items and tax codes) from your accounting system on demand, up to 10 times a day (it shows the attempts remaining). Use it after you add a new account code or item in MYOB/Xero so it's available in Sawfish straight away. It refreshes the accounting structure — it doesn't re-pull invoices or payments, which stay on the timed sync above.

    For the full detail, see [How invoice sync works](https://help.sawfish.com.au/invoicing/) in the Sawfish help centre.

## Customer details — Sawfish is the hub

Customer details (name, business name, email, phone, ABN, address) are kept in step across Turfware, Sawfish and your accounting system, with Sawfish in the middle. Turfware talks to Sawfish; Sawfish talks to Xero or MYOB. Turfware no longer writes customer details to your accounting system directly.

- **Edit a customer in Turfware** — the change is pushed to Sawfish the moment you save, and Sawfish passes it on to your accounting system. If Sawfish rejects the details — for example the email already belongs to another customer — the save doesn't go through and the message tells you which customer is using them.
- **Edit a customer in Sawfish or your accounting system** — a change made in Sawfish flows back to Turfware within about a minute. A change made in your accounting system is picked up by Sawfish on its timed sync (up to ~15 minutes), then reaches Turfware.
- **Sales terms and credit limits are set in Sawfish only.** Turfware reads them from the customer's Sawfish client and never sends them back, so saving a customer in Turfware doesn't change them. A change in Sawfish reaches Turfware within a minute or two. Invoice due dates follow these terms (see [What goes on the invoice](what-goes-on-the-invoice.md#due-dates)).
- **The latest change wins.** Whichever system was edited most recently is the one that sticks. Two exceptions are recorded rather than applied: an email coming from Sawfish that's already used by a different Turfware customer is kept as it was, and a customer's ABN is locked to Sawfish once a CreditGuard credit check or monitor exists for them.
- **See the sync state on the customer.** On the customer's summary, an ⓘ next to the Sawfish Client link shows when they last synced, and any sync error or conflict with its time (see [Customer summary](../web-app/customers/customer-summary.md#open-the-customer-in-sawfish)).

## What updates what

| You do this… | …and this happens |
|---|---|
| Take a payment in Sawfish (card, PayTo, PayID, direct debit, Tap to Pay, Apple/Google Pay) | Turfware shows the order Paid within ~1 min, or Partial for a part payment; Sawfish posts the payment to your accounting system on the next sync. If an invoice is reopened in Sawfish (a reversed payment), a Paid order goes back to Unpaid or Partial. Orders on Terms keep their Terms status |
| Record a manual (off-rails) payment in Turfware | Records the payment, in full or in part, on the Sawfish invoice (see [Recording payments](recording-payments.md)), and Sawfish applies it to the invoice in your accounting system; your bookkeeper still matches it against the actual takings |
| Record a payment in your accounting system (MYOB / Xero) | Flows accounting → Sawfish → Turfware on the next ~15-min sync |
| Edit a customer's details in Turfware | Pushed to Sawfish on save, then on to your accounting system; a rejection stops the save and shows why |
| Edit a customer's details in Sawfish or your accounting system | From Sawfish: back in Turfware within ~1 min. From your accounting system: up to ~15 min (the next sync). Latest change wins |
| Change an order whose invoice isn't paid | Save the order, then choose **Update Invoice** (or **Update and Send**) when Turfware asks. The updated invoice reaches Sawfish within ~1 min and your accounting system on the next sync (see [Changing a paid order](changing-a-paid-order.md#invoice-not-paid)) |
| Change an order whose invoice is paid | If the total went up, send a balance invoice for the difference. If it went below what was invoiced, raise a credit note in your accounting system (see [Changing a paid order](changing-a-paid-order.md)) |
| Change an invoice in your accounting system | Flows to Sawfish on the next sync, but not back to the Turfware order. Amend the order in Turfware to match |
| Change a customer's sales terms or credit limit in Sawfish | Turfware shows the new terms and limit within a minute or two. Terms and limits can't be changed in Turfware, and saving a customer in Turfware never changes them |

!!! warning "A paid invoice can't be changed"
    Once an invoice has a payment on it, it can't be changed in any system. If the order goes up, Turfware offers a balance invoice for the difference. If it goes below what was invoiced, raise a credit note in your accounting system. See [Changing a paid order](changing-a-paid-order.md).
