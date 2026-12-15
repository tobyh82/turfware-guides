---
title: Order and payment statuses
---

# Order and payment statuses

Every order carries two statuses:

- an **order status**, which says where the job is up to (quote, confirmed, harvested, delivered and so on), and
- a **payment status**, which says where the money is up to.

The two are separate. An order can be Delivered and still Unpaid, or Paid before it's harvested.

## Order statuses

| Status | What it means | Where you'll see it |
|---|---|---|
| **Quote** | A priced proposal that hasn't been accepted yet. | [Quotes](../web-app/order-management/quotes.md) |
| **Quote Accepted** | The customer has accepted the quote online. It waits there for you to convert it into an order. | [Quotes Accepted](../web-app/order-management/quotes-accepted.md) |
| **Pending** | An order that's been created but not yet confirmed. | [Orders Pending](../web-app/order-management/orders-pending.md) |
| **Shopify Pending** | Not a status of its own: a Pending order that came from your Shopify store. Shopify orders confirm themselves when the Turfware price matches the Shopify total, so the ones left here need checking. | [Shopify Pending](../web-app/order-management/shopify-pending.md), and also Orders Pending |
| **Confirmed** | Confirmed and in the harvest and delivery workflow. It shows as *Confirmed* in the order's status dropdown, but some lists show it as *Order* in the Order Status column. | [Orders Confirmed](../web-app/order-management/orders-confirmed.md) |
| **Harvested** | Every line on the order has been cut and marked Harvested in the Harvesting App. | Orders Confirmed |
| **On loading bay** | Every line has been moved to the loading bay. Set from the Harvesting App, not the order's dropdown. | Orders Confirmed |
| **RTD** | Ready To Dispatch: every line is staged and ready to go out. | Orders Confirmed |
| **Picked up** | A pick-up order the customer has collected. | Orders Confirmed |
| **Delivered** | Every line has been delivered, usually marked by the driver in the Delivery App. | Orders Confirmed |
| **Lost** | Cancelled or abandoned. Closed, but kept for reporting. | [Lost](../web-app/order-management/lost.md) |

Harvested, On loading bay and RTD follow the lines: the order changes to one of these when every line on it reaches that status in the [Harvesting App](../harvesting-app/using-the-harvesting-app.md).

Once an order is harvested, its status only moves forward, one step back, or to Lost. Moving it further back is for administrators only. A payment never moves an order back either. See [Status gates](../web-app/order-management/creating-and-managing-an-order.md#status-gates).

In-store sales show *In Store* in a list's Order Status column instead of their status name.

!!! note "On Hold is a flag, not a status"
    Putting an order [On Hold](../web-app/order-management/on-hold.md) doesn't change its status. The order keeps its status, drops off its usual list and moves to the On Hold list. When you take it off hold, its delivery date is reset to tomorrow.

## Payment statuses

| Status | What it means |
|---|---|
| **Unpaid** | Nothing has been paid yet on the order's invoices. An order confirmed for a customer without account payment terms starts here. A Paid order goes back to Unpaid if its invoice is reopened in Sawfish with nothing paid on it. |
| **Terms** | The order was confirmed for a customer who has account payment terms, so payment is due on their terms rather than up front. A part payment or a balance invoice doesn't change it. |
| **Partial** | Some money has been paid but some is still owing: a part payment on an invoice, a paid deposit with the balance still to come, or a paid invoice with a balance invoice still owing. Shows as *PARTIAL* (*PARTIAL - MANUAL* when the payment was recorded in Turfware). See [Part payments](../payments-accounting/recording-payments.md#part-payments). |
| **Paid** | Nothing is owing on any of the order's invoices. Shows as *PAID - MANUAL* when the payment was recorded in Turfware. |
| **PAID-SHOPIFY** | The customer paid through your Shopify store's checkout. |

The **Payment Status** column shows on the Quotes Accepted, On Hold and Lost lists, and on the [Pickup](../web-app/logistics/pickup.md), [Preparation](../web-app/operations/preparation.md) and [Installation](../web-app/operations/installation.md) lists. Orders Pending, Shopify Pending and Orders Confirmed show an **Invoice Status** column instead, which follows the order's invoice (for example *Paid - Shopify* or *Paid - Manual*).
