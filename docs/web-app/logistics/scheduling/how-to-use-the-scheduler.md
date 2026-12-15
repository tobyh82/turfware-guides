---
title: "How to use the scheduler"
---

# How to use the scheduler

The Scheduling board is where the day's confirmed deliveries are assigned to carriers. Switch between **Daily** and **7 Days** at the top.

Logistics → Scheduling is shown to Admin, Super User and Carrier logins only, not the standard User role.

## Daily {#daily}

Pick the delivery date. Tick a carrier at the top to show it as a column; the **Unassigned** column lists every order for that date not yet given to a carrier. Drag an order from Unassigned into a carrier's column to assign it.

- The Unassigned column shows the **Unassigned pallets** total, and a **Filter by farm group** dropdown that narrows Unassigned to orders from one group of farms.
- Each carrier column shows three pallet figures:
    - **Designated** — the pallet spaces the carrier's trucks offer that day, including any [truck overrides](../../turfware-setup/farm-settings/carrier-settings.md#truck-overrides) for the date.
    - **Assigned** — the pallets you've put in that column.
    - **Available** — Designated less Assigned. It turns red when the column holds more pallets than the carrier has spaces.
- The **Group orders** icon at the top of a carrier column combines orders for the same customer at the same address into one drop. Multi-leg tiles are never combined.
- The **Refresh** button (circling arrows), beside Confirm Orders, reloads the board with the latest jobs and truck capacity, including truck overrides saved since you opened the page.
- Click **Confirm Orders** when the day is allocated. After a warning prompt, it confirms every carrier's unconfirmed orders for that date in one go, and emails each of those carriers their order confirmation.
- A confirmed order shows a lock icon. If you move a confirmed order to a different carrier, Turfware asks for a note, which is emailed to the carriers about the change.

![The Daily scheduler — carrier columns with drag-and-drop assignment](../../../assets/scheduler-daily.png)

## 7 Days {#7-days}

A read-only *Orders / Pallets* table for the seven days from the selected date. There is one row per carrier, plus one for Unassigned, and each cell shows *orders / pallets* for that carrier on that day.

If you use [Turfware Trade](../../turfware-trade/index.md), each connected supplier also gets a row (*Supplier name · Turfware Trade*) with your orders and pallets on its runs, and on the Daily board its runs show beside your carriers, read only.

## Legs on the board {#legs-on-the-board}

An order booked as [multi-leg freight](../../order-management/creating-and-managing-an-order.md#multi-leg-freight) puts one tile on the board **per leg**, each already in its carrier's column on its own date: *Leg 1 → Northgate Depot* on the collecting carrier for the leg date, and *Final → 12 Sample Street* on the delivering carrier for the delivery date. Each shows the order number, turf, m² and pallets.

Leg tiles carry a lock and the line *Set on order #27728 — change it there*: they can't be dragged, never sit in Unassigned, and are moved by editing the leg on the order. Confirm them with **Confirm Orders** like any other tile. The Planner's pallet totals count the order once, not once per leg.

![The Daily board with a two-leg order — Leg 1 → Test Depo locked on the collecting carrier, and Final → the customer address locked on the delivering carrier](../../../assets/scheduler-legs.png)

## Dockets and the transport report {#transport-report}

The day docket, the transport report (the day's run sheet for one carrier, as Excel or PDF) and the freight booking CSV for your carrier are on the Routing tab, under [Dockets and reports](how-to-use-the-routing-feature.md#dockets-and-reports). Only runs confirmed here with **Confirm Orders** are in the transport report and CSV.
