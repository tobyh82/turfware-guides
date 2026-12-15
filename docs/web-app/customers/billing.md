---
title: "Billing"
---

# Billing

The Billing tab shows all of a customer's orders and their account position in one place.

## Where to find it

Open the customer → Billing tab.

## What it shows

- **Current and Overdue balances** — two boxes at the top show the customer's Current and Overdue amounts at a glance. Both are calculated from the customer's **invoices**, the same way Sawfish calculates them, so they match what the customer sees: Current is invoiced amounts not yet due, Overdue is invoiced amounts past their due date. Orders that haven't been invoiced yet aren't counted — un-billed work isn't money owed.
- **Unbilled** — a third box: the total of the customer's orders with a delivery date from the Sawfish cutover onwards that have no invoice yet — including confirmed orders whose delivery date is still to come. Quotes, Pending and Lost orders aren't counted. It's shown separately because un-billed work isn't money owed; it never counts towards Current or Overdue. If the work *was* invoiced directly in Sawfish, [link that invoice to the order](../order-management/creating-and-managing-an-order.md#generate-invoice) and it moves out of Unbilled into the balance. An invoice still in Draft in Sawfish counts in none of the three boxes until it's approved (the order's row still shows it under Due). A paid order that has grown since it was invoiced isn't counted in Unbilled either: the extra shows on the order's banner, with **Send balance invoice** (see [Changing a paid order](../../payments-accounting/changing-a-paid-order.md#balance-invoice)).
- **Orders table** — the customer's orders (Lost orders are left out), line by line: order number, invoice number, PO / reference, suburb, status, date (the delivery date), due date, paid and due. Click the order number to open that order. Each row totals all of the order's invoices, deposit and balance invoices included and voided ones left out:
    - **Invoice No** lists every invoice number on the order, for example *51234-D, 51234, 51234-2*.
    - **Paid** is what has been paid across them.
    - **Due** is what is still owing across them. A cancelled invoice counts as $0. Due shows *Unknown* if Sawfish hasn't reported the amount owing on an open invoice.
    - **Due Date** is the earliest due date of the invoices still owing, or the latest invoice's due date when nothing is owing.
    - The status column is the order's status (**Order Status**).
- **Money in and out over last 12 months** — a bar chart under the table: the value of the customer's fully paid orders (Paid and Paid - Shopify), by delivery month. A part-paid order joins the chart once it's fully paid.
- **Account Status and Sale Terms** — down the right, alongside the search, the customer's account status and payment terms (for example *15 days after bill date*), read from their Sawfish client. They're set in Sawfish and can't be changed in Turfware.
- **Search** — find an order by order number, invoice number (including deposit and balance invoice numbers such as 51234-D or 51234-2) or PO / reference.

![Billing — current and overdue balances, and every order](../../assets/customer-billing.png)

!!! note "The balances follow the invoice, not the order"
    The figures track the invoice's real state in Sawfish. If an invoice is reopened there — a reversed payment or a credit — the customer's balance here updates to match, rather than the order staying marked as paid.

!!! tip "Chasing payment"
    The Overdue box plus the per-order due date column make this the quickest place to see what a customer owes and follow it up.
