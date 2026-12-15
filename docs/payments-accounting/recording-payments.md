---
title: "Recording payments"
---

# Recording payments

A payment reaches an order one of two ways: through Sawfish (on the digital invoice) or off-rails (recorded manually in Turfware). Either way, it can pay an invoice in full or in part.

## Payments through Sawfish

Customers can pay their digital invoice through Sawfish by:

- Credit / debit card
- PayTo
- PayID
- Tap to Pay
- Apple Pay
- Google Pay
- Direct debit

Each method is enabled per account (through our merchant partners), so which ones your customers see depends on your Sawfish account setup. A payment taken this way flows automatically: Sawfish records it on the invoice, Turfware shows the order **Paid** (or **Partial** if some is still owing) within about a minute, and Sawfish posts the payment to your accounting system on the next sync.

For how these options appear to your customer on the digital invoice, see [How customers can pay](https://help.sawfish.com.au/getting-paid/) in the Sawfish help centre.

## Manual (off-rails) payments

Use **Received Payment** when a customer pays outside Sawfish, for example cash or an EFTPOS / merchant terminal. You'll find it under **Payment Status** on the order.

![The Payment Status section on an order, with the Received Payment button](../assets/pa-received-payment.png)

1. Click **Received Payment**. The **Payment Status Manual Change** window opens.
2. Choose **Pay in full** (the default) or **Part payment**. For a part payment, enter the amount in **Amount (owing $Y)**. It must be more than $0 and no more than what's owing.
3. Choose the **Payment Method**, the **Date**, and enter a **Payment Reference** and any **Comments / Notes**.
4. Click **Submit**.

![The Payment Status Manual Change window: Pay in full or Part payment, amount, method, date, reference and notes](../assets/pa-manual-payment-modal.png)

The payment methods in the list are the ones set up under [Payment Methods](../web-app/turfware-setup/farm-setup/payment-methods.md).

If the order has more than one open invoice, the Pay in full / Part payment choice is hidden and the window shows "Record each invoice's payment on the Invoice tab". **Submit** then pays every open invoice in full. To pay one invoice, or part of one, use **Record payment** on the Invoicing tab instead (below).

If the order has no invoice yet (or only its deposit invoice), Turfware first creates and approves the invoice in Sawfish, then records the payment on it. On an order with a deposit, that's the final invoice with its *Less deposit Paid* line (see [What goes on the invoice](what-goes-on-the-invoice.md#the-deposit-invoice)). This needs an email address on the customer's Sawfish client. Without one, the invoice is created but the payment isn't recorded, and Turfware shows an error.

If the invoice is still a Draft in Sawfish, approve it first. Sawfish only takes a payment on an approved invoice.

When Sawfish accepts the payment, Turfware:

- records it on the Sawfish invoice. A full payment marks the invoice paid. A part payment records the amount and leaves the rest owing. Sawfish then applies the payment to the invoice in your accounting system;
- saves a record of the payment to the order's Documents tab;
- lists the payment on the Invoicing tab (see [The payments list](#payments-list)).

If Sawfish refuses the payment, nothing is saved on the order.

!!! warning "The money still has to be reconciled"
    A manual payment is applied to the invoice in your accounting system (MYOB or Xero), so the invoice shows as paid there too. The money itself didn't come through Sawfish, so your bookkeeper still has to match that payment against the actual takings in your accounting system's bank reconciliation (cash till balanced, merchant / terminal statement, etc.).

## Part payments {#part-payments}

An order with a part payment shows the payment status **Partial** (**PARTIAL - MANUAL** if it was recorded in Turfware). Under **Payment Status**, the order shows what's been paid and what's still owing, for example *Paid $100.00 · Owing $279.24*. This line shows whenever the order has an invoice.

The order shows **Paid** once nothing is owing on any of its invoices.

### Recording the rest of a payment {#record-payment}

Once a payment has been recorded in Turfware, **Received Payment** hides. Record the next payment on the invoice itself:

1. Open the order and go to the **Invoicing** tab.
2. On the invoice, open its actions menu (the arrow next to Send) and choose **Record payment**.
3. The **Record payment** window shows the invoice and what's owing, for example *Invoice #51234 · Owing $279.24*. Enter the **Amount** (it starts at the full amount owing), **Payment Method**, **Date**, **Payment Reference** and **Comments / Notes**.
4. Click **Record payment**.

**Record payment** is offered on any invoice that isn't voided, is approved (Pending) in Sawfish and still has an amount owing. It isn't offered on a Draft invoice. The order's History logs *Part payment $X recorded* or *Payment $X recorded*, with the reference when you entered one.

## The payments list {#payments-list}

On the **Invoicing** tab, under **Amount Paid**, each payment recorded in Turfware gets its own line: the date, the amount and the reference, for example *2026-11-23 · $100.00 · Ref Cash part 1*. Payments made by **Received Payment** and **Record payment** are both listed.

Payments the customer made in Sawfish (card, PayTo and so on) aren't listed here. They show in the invoice's **Amount Paid** and in Sawfish.

## Payments and the order status {#payment-and-order-status}

A payment never moves an order backwards. If the order is Harvested, On loading bay, Ready To Dispatch, Delivered or Picked up, or it's Lost or a Lead, its status stays as it is.

A payment on an order that isn't confirmed yet (for example Pending) also confirms it, and takes it off hold if it was on hold. The exception is a full day or a cut-off that has passed (below).

## Full days and the cut-off {#full-days-cut-off}

A payment is always taken. But it doesn't confirm an order onto a full day, or past a farm group's cut-off for that delivery date. In that case:

- the payment is recorded and the invoice raised for it stays;
- the order keeps its status (for example Pending);
- Turfware tells you in a **Payment taken** window, for example "Order not confirmed: 12/06/2026 is full: 53 of 50 pallet spaces (…). A manager must confirm it.";
- the order's Timeline gets a **Payment held** entry with the same reason.

A manager then confirms the order (or moves it to a day with room). Confirming doesn't raise another invoice.

If your capacity counts Pending and confirmed orders, a payment saved together with a move to a full day is checked like any other booking, and refused if the day is full. A payment on its own leaves the order's day as it was.

How full days are worked out, and who can book over them, is set under [Order Workflow](../web-app/turfware-setup/farm-setup/company-information.md#order-workflow) in Company Information.

For how an order's status can move once it's harvested, see [Status gates](../web-app/order-management/creating-and-managing-an-order.md#status-gates).
