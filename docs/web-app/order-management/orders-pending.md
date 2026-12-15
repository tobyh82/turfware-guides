---
title: "Orders Pending"
---

# Orders Pending

Orders Pending are orders that have been created but not yet confirmed. They're captured and saved, but they sit outside the operational workflow — they do not appear in preparation, harvesting/cut sheets, laying or delivery until they're confirmed.

## Where to find it

Left-hand navigation → Order Management → Orders Pending.

## Moving an order out of Pending

An Administrator or super user changes the order's Status from Pending → Confirmed (top-right of the order) and clicks Save changes. Other users confirm an order by recording a payment with the Received Payment button. A payment doesn't confirm an order onto a full day or past the farm cut-off: the payment is taken, the order stays Pending and a manager confirms it (see [Recording a payment](creating-and-managing-an-order.md#recording-a-payment)).

Depending on your admin settings there may be a payment blocker. Confirming is also stopped if a turf line has no farm, if the farm cut-off has passed (only an Administrator can override it), or if the delivery day is full. Confirming raises the order's invoice and locks the order. See [Creating & Managing an Order](creating-and-managing-an-order.md#moving-the-order-through-the-workflow) for the *Require Payment Before Confirmation* rule and how confirmation works.

!!! tip "Why Pending matters"
    Holding new orders as Pending means only finalised orders reach the farm and trucks — you don't harvest turf for an order that isn't locked in.
