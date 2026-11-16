---
title: "Billing"
---

# Billing

The Billing tab shows all of a customer's orders and their account position in one place.

## Where to find it

Open the customer → Billing tab.

## What it shows

- **Current and Overdue balances** — two boxes at the top show the customer's Current and Overdue amounts at a glance. Both are calculated from the customer's **invoices**, the same way Sawfish calculates them, so they match what the customer sees: Current is invoiced amounts not yet due, Overdue is invoiced amounts past their due date. Orders that haven't been invoiced yet aren't counted — un-billed work isn't money owed.
- **Unbilled** — a third box: the total of the customer's orders with a delivery date from the Sawfish cutover onwards that have no invoice yet — including confirmed orders whose delivery date is still to come. Quotes, Pending and Lost orders aren't counted. It's shown separately because un-billed work isn't money owed; it never counts towards Current or Overdue. If the work *was* invoiced directly in Sawfish, [link that invoice to the order](../order-management/creating-and-managing-an-order.md#generate-invoice) and it moves out of Unbilled into the balance. An invoice still in Draft in Sawfish counts in none of the three boxes until it's approved.
- **Orders table** — the customer's orders (Lost orders are left out), line by line: order number, invoice number, PO / reference, suburb, status, date (the delivery date), due date, paid and due. Click the order number to open that order. Each row shows one invoice, so on an order with a deposit invoice, or one whose invoice was voided, the Paid and Due shown may be for that invoice rather than the order's full position.
- **Money in and out over last 12 months** — a bar chart under the table: the value of the customer's paid orders, by delivery month.
- **Account Status and Sale Terms** — down the right, alongside the search, the customer's account status and payment terms (for example *15 days after bill date*), read from their Sawfish client.
- **Search** — find an order by order number, invoice number or PO / reference.

![Billing — current and overdue balances, and every order](../../assets/customer-billing.png)

!!! note "The balances follow the invoice, not the order"
    The figures track the invoice's real state in Sawfish. If an invoice is reopened there — a reversed payment or a credit — the customer's balance here updates to match, rather than the order staying marked as paid.

!!! tip "Chasing payment"
    The Overdue box plus the per-order due date column make this the quickest place to see what a customer owes and follow it up.
