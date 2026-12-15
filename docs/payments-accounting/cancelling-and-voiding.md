---
title: "Cancelling an order & voiding an invoice"
---

# Cancelling an order & voiding an invoice

When a job isn't going ahead, there are two separate things to deal with — the **invoice** (so the customer isn't chased for money they don't owe) and the **order** itself. Both are done from Turfware.

## Void the invoice

Voiding an invoice from Turfware also cancels it in your accounting system (Sawfish) — Turfware does that for you.

1. Open the order and go to the **Invoicing** tab.
2. On the invoice, open its actions menu (the arrow next to Send) and choose **Void Invoice**.
3. Confirm when prompted — "Are you sure you want to void the invoice?".

![The Invoicing tab — Void Invoice in the actions menu, and the order status set to Lost](../assets/pa-void-invoice.png)

The invoice is voided in Sawfish, marked **VOIDED**, and removed from the customer's balance. Nothing more is needed on the accounting side. A voided invoice can't be paid through any Sawfish channel — its payment link shows a cancelled notice instead — and an invoice voided in your accounting system shows as cancelled in Sawfish the same way.

Two rules apply to voiding:

- An invoice can only be voided on an order that is **Lost** or has been **deleted** — so set the status to Lost first (below).
- An invoice that already has a **payment against it can't be voided**. Each invoice is checked on its own, so on a Lost order whose first invoice is paid you can still void an unpaid balance invoice. For a paid invoice, reinstate the order instead, or handle the payment in your accounting system (a credit note or refund, see [Refunds & credits](refunds-and-credits.md)).

The same screen is where you close the order — set the status to **Lost** (top right) and Save changes, as below.

## A Lost order is never billed again {#lost-no-balance}

A Lost order is never offered a balance invoice: **Send Balance Invoice** and the balance banner don't show, even if a voided balance invoice left part of the order unbilled. A Lost order with a paid invoice shows no credit-note banner either. If you reinstate the order, Turfware offers the balance invoice again, because that money is owed.

## Close the order

Voiding the invoice does not close the order. To take it out of your workflow, set the order's status to **Lost** — see [Lost](../web-app/order-management/lost.md). It's kept as a record of the job that didn't convert.

!!! note "Deleting an invoiced order"
    Deleting an order now takes care of the invoice for you. If the invoice is open with nothing paid, you're asked to confirm and Turfware voids it in Sawfish as part of the delete. If a payment has already been taken against the invoice, the order can't be deleted — deal with the invoice in Sawfish first. Moving the order to Lost (above) is still the better choice when you want to keep a record of the job. See the [Delete section](../web-app/delete/index.md).
