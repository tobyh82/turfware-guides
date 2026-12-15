---
title: "Orders Confirmed"
---

# Orders Confirmed

Orders Confirmed are orders that have passed the confirmation step. Confirming an order is the moment it becomes a real job.

## Where to find it

Left-hand navigation → Order Management → Orders Confirmed.

The list holds every order from Confirmed onwards — Confirmed, Harvested, RTD, On loading bay, Picked up and Delivered. It shows each one at a glance — order number, delivery date, customer, suburb, order status, turf, type, m², pallets, total, invoice status and payment due date. Filter by invoice status or a date range, or search to find a specific order.

![The Confirmed Orders list, with invoice-status and date filters](../../assets/om-orders-confirmed-list.png)

## What confirming triggers

Confirming an order raises its Sawfish invoice automatically (as a Draft) if it doesn't have one yet, and locks the order so key details can't be changed by accident — see [Creating & Managing an Order](creating-and-managing-an-order.md#moving-the-order-through-the-workflow).

## Once it's harvested

From Harvested on, an order moves forward or to Lost. Anyone who can change the status can move it back one step (say Delivered → RTD). Anything further back is for Administrators only. See [Status gates once harvested](creating-and-managing-an-order.md#status-gates).

On loading bay isn't offered in the Status list: the Harvesting App sets it.

Once an order is confirmed, the operational workflow starts and the order becomes visible across all the connected apps:

- the Admin web app (planner, cut sheets, delivery runs),
- the Cutting / Harvest app, and
- the Delivery app.

This is what keeps operations and data in sync — harvest knows what to cut, drivers know what to deliver.
