---
title: "Recording payments"
---

# Recording payments

A payment reaches an order one of two ways: through Sawfish (on the digital invoice) or off-rails (recorded manually).

## Payments through Sawfish

Customers can pay their digital invoice through Sawfish by:

- Credit / debit card
- PayTo
- PayID
- Tap to Pay
- Apple Pay
- Google Pay
- Direct debit

Each method is enabled per account (through our merchant partners), so which ones your customers see depends on your Sawfish account setup. A payment taken this way flows automatically: Sawfish marks the invoice paid, Turfware shows the order paid within ~1 minute, and Sawfish posts the payment to your accounting system on the next sync.

For how these options appear to your customer on the digital invoice, see [How customers can pay](https://help.sawfish.com.au/getting-paid/) in the Sawfish help centre.

## Manual (off-rails) payments

Use Received Payment (manual) when a customer pays outside Sawfish — for example cash or an EFTPOS / merchant terminal. It marks the Turfware order as paid so the order can keep moving through the workflow. You'll find it under Payment Status on the order.

![The Payment Status section on an order, with the Received Payment button](../assets/pa-received-payment.png)

When you record a manual payment, complete the popup with the payment details — method, date, reference and any notes — then click Submit.

![The Payment Status Manual Change popup — payment method, date, reference and notes](../assets/pa-manual-payment-modal.png)

If the order has no invoice yet (or only its deposit invoice), Turfware first creates and approves the invoice in Sawfish, then marks it paid. On an order with a deposit, that's the final invoice with its *Less deposit Paid* line (see [What goes on the invoice](what-goes-on-the-invoice.md#the-deposit-invoice)). This needs an email address on the customer's Sawfish client; without one the invoice is created but the payment isn't recorded, and Turfware shows an error.

Turfware then:

- marks the Sawfish invoice as paid — which stops Sawfish's automatic payment-reminder emails to the customer — and Sawfish records the payment against the invoice in your accounting system,
- emails the record to your accounts email (set in [Company Information](../web-app/turfware-setup/farm-setup/company-information.md)), and
- saves it to the order's Documents tab.

!!! warning "The money still has to be reconciled"
    A manual payment is applied to the invoice in your accounting system (MYOB or Xero), so the invoice shows as paid there too. The money itself didn't come through Sawfish, so your bookkeeper still has to match that payment against the actual takings in your accounting system's bank reconciliation (cash till balanced, merchant / terminal statement, etc.).
