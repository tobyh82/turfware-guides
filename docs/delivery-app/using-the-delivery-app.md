---
title: Using the Delivery App
---

# Using the Delivery App

## The front screen

When a driver logs in, they land on the front screen for the day.

![The Delivery App front screen — the day's runs](../assets/da-home.png){ width="300" }

- **Welcome, [name]** and the delivery date sit at the top.
- **Each run** shows its number of pick ups, its number of orders, and how much of the run is completed.
- Tap the green arrow on a run to open it and work through its **Pickup** and **Delivery** stops.
- The bottom tabs switch between **Open** (all of the day's runs, each with how much of it is complete), **Complete** (finished orders) and **Settings**.

Runs and drops are listed in the run order the office sets for each driver in [Routing](../web-app/logistics/scheduling/how-to-use-the-routing-feature.md).

## Changing the date

Use the arrows either side of the date to move day by day. For a bigger jump, tap the date to open a date picker and scroll through months or years. Tap **Today** in the top-left of the picker to jump back to the current day.

## Viewing the route

Tap **Show route** on a run to plot its stops on a map.

![The run plotted on a map — each stop numbered in route order](../assets/da-route-map.png){ width="300" }

The map shows the run's pickup locations (the farms) as well as its drops. The stops are numbered in the route order Google Maps suggests, which may not match the run order set in the office. Tap **Hide route** to collapse the map again.

## Picking up

A run opens on two tabs, **PICKUP** and **DELIVERY**. Pick up first.

The **PICKUP** tab groups the run's turf by **pickup location**: the farm each line is cut from. Each location shows the farm name and its pallet total. Tap a location to see every order line to collect there, then tap an order to open its details. For each line you'll see:

- **Pallets** — the number of pallets.
- **Pallet #** — the pallet code.

Lines that are Ready To Dispatch are highlighted. Tick each line as it goes on the truck, then tap **MARK AS PICKED UP**. The button stays greyed out until every line at that location is ticked.

Once an order is picked up, it moves to the **DELIVERY** tab, ready to deliver. See [Delivering an order](delivering-an-order.md).

!!! note "Work your runs in order"
    If you have more than one run, finish the earlier run first. Opening a later run shows *Complete Run X before proceeding to Run Y*, and you can't pick it up until the earlier run is done.

## Automatic customer emails

Once an order is confirmed as delivered, up to two messages go out automatically:

- To the **customer** — the delivery verification photo, their signature (if they were present to sign), and a request for feedback.
- To the **next customer** on the run — an estimated time of arrival (ETA), worked out from the drive time between the drop just completed and the next one. This only goes out if the *Order delivery ETA* notification is switched on, and only to an order that has already been picked up. The customer gets it by email and the site contact by SMS.
