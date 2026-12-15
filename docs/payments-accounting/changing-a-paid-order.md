---
title: "Changing a paid order"
---

# Changing a paid order

Orders change. A customer adds a pallet, or drops one. You make the change on the same order in Turfware, so harvest and delivery keep working from one order. What happens to the invoice depends on whether it has a payment on it.

## The rule {#the-rule}

- **The invoice has no payment yet.** Turfware updates the invoice to match the order. See [The invoice isn't paid yet](#invoice-not-paid).
- **The invoice has a payment.** A paid (or part-paid) invoice can't be changed in any system. If the order goes up, Turfware bills the difference on a balance invoice. If the order goes below what was invoiced, you raise a credit note in your accounting system.

You never need to remove a payment from an invoice to change an order.

## Unlock a paid order {#unlock}

A paid order is locked. To change it, click the padlock next to the order number (**Unlock Order**). Administrators, Super Users and Users can unlock a paid order.

Turfware asks first, in the **Paid Order** window: "This order is paid. If the total goes up, you'll be offered a balance invoice. If it goes below what was invoiced, a credit note is needed in your accounting system. Unlock the order?"

- **Unlock** unlocks the order so you can change it.
- **Cancel** leaves it locked.

This window shows on an order whose payment status is Paid. A part-paid order unlocks without it.

## The order goes up: the balance invoice {#balance-invoice}

1. Unlock the order and make the change (add turf, a product, freight and so on).
2. Click **Save changes**.
3. Turfware asks, in the **Balance Invoice** window: "The order is now $X more than what was invoiced. Send balance invoice for $X?"
    - **Send** raises the balance invoice, approves it and emails it to the customer straight away.
    - **Later** saves the order without an invoice. A banner stays on the order: "The order is $X more than what was invoiced." with a **Send balance invoice** button. You can also send it from the actions menu (the **…** button) with **Send Balance Invoice**.

The amount shows as *$X (inc GST)* or *$X + GST*, the same way your prices are entered.

### What the balance invoice holds

- **Its number.** The order's invoice number with *-2* on the end (51234-2). The next balance invoice on the same order is *-3*, and so on.
- **Its lines.** The whole order as it is now, then one *Less invoice {number}* line for each earlier invoice on the order (oldest first), at minus what that invoice billed. A deposit invoice is taken off as *Less deposit Paid*. So the customer is billed only the difference. See [What goes on the invoice](what-goes-on-the-invoice.md#balance-invoice-lines).
- **Its due date.** It follows the customer's sales terms in Sawfish (see [What goes on the invoice](what-goes-on-the-invoice.md#the-invoice-header)).

You can repeat this as often as the order grows. Each time, Turfware bills only what hasn't been invoiced yet.

### The payment status while it's owing

Once the balance invoice is sent, the order shows **Partial** while the balance is owing, and **Paid** once everything is paid. A customer on account terms stays on **Terms**. **Received Payment** shows on the order again, so you can record the balance when it comes in (see [Recording payments](recording-payments.md#part-payments)).

### When Send Balance Invoice isn't offered

Turfware offers a balance invoice only when all of these are true:

- the order is Confirmed or further along (Harvested, On loading bay, Ready To Dispatch, Delivered, Picked up), or it's Pending (see [Pending orders](#pending-orders));
- the order's total is more than its invoices billed;
- the order isn't Lost;
- the order's latest invoice has a payment on it, or the order has only its deposit invoice.

If the latest invoice isn't paid yet, there's nothing new to raise: Turfware updates that invoice instead (below). It never raises a second balance invoice while one is still unpaid.

!!! note "Invoice automation never raises a balance invoice"
    If you use Sending Invoice Automation (see [Company Information](../web-app/turfware-setup/farm-setup/company-information.md#sending-invoice-automation)), it sends an unpaid invoice on its scheduled day, but it never raises a balance invoice. When an order grows after it's paid, use **Send Balance Invoice**.

## Pending orders {#pending-orders}

A Pending order with a paid deposit can have its balance billed before it's confirmed. When the deposit invoice is paid, **Send Balance Invoice** shows in the actions menu (the **…** button) on the Pending order. It raises the final invoice for the order less the deposit, approves it and emails it. The order stays Pending and shows **Partial** until the balance is paid.

**Send Balance Invoice** isn't shown on a Pending order that's [On Hold](../web-app/order-management/on-hold.md). Take it off hold first.

For raising the deposit invoice in the first place, see [Deposit invoice](../web-app/order-management/creating-and-managing-an-order.md#deposit-invoice).

## The order goes down: credit note {#credit-note}

A paid invoice can't be changed. If you lower an order below what was invoiced, Turfware warns you before it saves, in the **Order Lower Than Invoiced** window: "This order will be $X less than what was invoiced. A paid invoice can't be changed: raise a credit note in your accounting system for the difference. No balance invoice is needed. Do you want to continue saving the order?"

- **Continue** saves the order.
- **Cancel** discards your changes and locks the order again.

After the save, a banner stays on the order: "The order is $X lower than what was invoiced. A paid invoice can't be changed: raise a credit note in your accounting system for the difference."

Raise the credit note for that amount in your accounting system (MYOB or Xero) and apply it to the paid invoice. See [Refunds & credits](refunds-and-credits.md) for the refund steps.

!!! note "The banner stays after the credit note"
    The credit note is raised in your accounting system, not on the order, so Turfware keeps showing the banner. That's expected once the credit note is done.

A small cut that still leaves the order above what was invoiced isn't a credit: the order saves straight away, and if there's a balance still to bill, Turfware offers the balance invoice as above.

## The invoice isn't paid yet {#invoice-not-paid}

When the order's latest invoice has no payment, change the order and click **Save changes**. Turfware sees the invoice no longer matches and asks, in the **Invoice Out of Date** window:

- "The order no longer matches its invoice. Update the invoice?", or
- if the invoice has already been emailed: "The order no longer matches its invoice, which has already been emailed to the customer. Update the invoice and send the new version?"

You can change the **Issue Date** and **Due Date** in the window. Then choose:

- **Update Invoice** updates the invoice in Sawfish. It isn't emailed again.
- **Update and Send** updates it and emails the new version to the customer.
- **Cancel** leaves the invoice as it was. A banner stays on the order, "The invoice no longer matches this order.", with an **Update invoice** button for later.

This also applies to an unpaid balance invoice (for example 51234-2): Turfware updates that one.

## If the invoice was changed in your accounting system {#changed-in-accounting}

The order and the invoice are separate records. If someone changes an invoice directly in your accounting system, the change reaches Sawfish on the next timed sync (up to ~15 minutes), but it doesn't change the Turfware order. Amend the order in Turfware so the two match.

!!! tip "Make changes in Turfware"
    Make order and invoice changes in Turfware where you can. They reach Sawfish within about a minute, and the customer's digital invoice shows the new amount straight away.
