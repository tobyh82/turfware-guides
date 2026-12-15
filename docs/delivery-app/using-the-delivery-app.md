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

## Run order {#run-order}

Your runs are listed in the order you work them that day. The office sets this order for each driver on the [Routing](../web-app/logistics/scheduling/how-to-use-the-routing-feature.md#run-order) board.

- Runs are numbered **Run 1**, **Run 2** and so on, in your own order for the day. The number isn't the truck's run number, so if you drive two trucks, your first run is Run 1 whichever truck it's on.
- A run the office hasn't put in order yet shows as **Unsequenced**, after all the numbered runs.
- **Show route** labels the map with the run's place in your day, for example *Run 2 of 3*.
- An order that's split across two of your runs is listed once, under the earlier run.
- Within a run, drops are listed in the order they sit on the truck in Routing.

If the office changes the order during the day, pull down on the list to refresh it.

!!! note "Multi-leg deliveries"
    On a delivery that goes through a depot, you only see your own leg. If you take the load to the depot, your stop is the depot, not the customer. If you collect from the depot, your pickup location is the depot. See [Depot drops](delivering-an-order.md#depot-drops).

## Changing the date

Use the arrows either side of the date to move day by day. For a bigger jump, tap the date to open a date picker and scroll through months or years. Tap **Today** in the top-left of the picker to jump back to the current day.

## Viewing the route

Tap **Show route** on a run to plot its stops on a map.

![The run plotted on a map — each stop numbered in route order](../assets/da-route-map.png){ width="300" }

The map shows the run's pickup locations (the farms) as well as its drops. The stops are numbered in the route order Google Maps suggests, which may not match the run order set in the office. Tap **Hide route** to collapse the map again.

## Picking up

**Tick the square on the left of each order**, then tap **MARK AS PICKED UP**. The button stays grey until every order is ticked. This short video shows how:

<video controls playsinline preload="metadata" width="360" poster="../../assets/da-pickup-how-to-poster.jpg">
  <source src="../../assets/da-pickup-how-to.mp4" type="video/mp4">
  Your browser can't play this video. <a href="../../assets/da-pickup-how-to.mp4">Download the video</a>.
</video>

A run opens on two tabs, **PICKUP** and **DELIVERY**. Pick up first.

The **PICKUP** tab groups the run's turf by **pickup location**: the farm each line is cut from. Each location shows the farm name and its pallet total. Tap a location to see every order line to collect there, then tap an order to open its details. For each line you'll see:

- **Pallets** — the number of pallets.
- **Pallet #** — the pallet code.

Lines that are Ready To Dispatch are highlighted. Tick each line as it goes on the truck, then tap **MARK AS PICKED UP**. The button stays greyed out until every line at that location is ticked.

### Collecting from a depot {#collecting-from-a-depot}

On a delivery that goes through a depot, the second leg starts at the depot. The depot is listed on the **PICKUP** tab like a farm, with its name and address.

You can't collect the load until the driver on the leg before yours has marked it dropped at the depot. Until then the depot shows *Waiting for the previous leg to drop this load at the depot.* and **MARK AS PICKED UP** stays greyed out. If you try anyway, the app tells you the previous leg hasn't been dropped at the depot yet.

Once an order is picked up, it moves to the **DELIVERY** tab, ready to deliver. See [Delivering an order](delivering-an-order.md).

!!! note "Work your runs in order"
    If you have more than one run, finish the earlier run first. Opening a later run shows *Complete Run X before proceeding to Run Y*, and you can't pick it up until the earlier run is done.

## Automatic customer emails {#automatic-customer-emails}

Once an order is confirmed as delivered, up to two messages go out automatically:

- To the **customer** — the delivery verification photo, their signature (if they were present to sign), and a request for feedback.
- To the **next customer** on the run — an estimated time of arrival (ETA), worked out from the drive time between the drop just completed and the next one. This only goes out if the *Order delivery ETA* notification is switched on, and only to an order that has already been picked up. The customer gets it by email and the site contact by SMS.

Only a drop at the customer sends these. A [depot drop](delivering-an-order.md#depot-drops) sends the customer nothing, and no ETA goes to a depot. When a depot drop comes before a customer drop, the customer's ETA goes out after the depot drop, worked out from the depot.
