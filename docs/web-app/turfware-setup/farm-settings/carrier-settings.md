---
title: "Carrier Settings"
---

# Carrier Settings

Carriers are your delivery companies — your own fleet or third-party freight providers. A carrier record sets up who they are, their trucks (which drive delivery capacity), and their drivers. Each carrier page has three tabs: Administration, Drivers and Details.

## Where to find it

Left-hand navigation → Farm Settings → Carrier Settings. Click Create to add a carrier, or click a row to edit.

!!! note "Save the carrier first"
    A new carrier (shown as *Create Carrier*) has to be saved before you can add its trucks or drivers. After that, Save saves the tab you're on.

## Administration tab

The carrier's details and its trucks.

### Details

- Name *(required)*, Email, Phone.
- **Business Address** — with a Google map; drag the pin to set the exact location.
- **Primary Contact** — the contact's name and role.
- **Send Communications** — when on, Turfware emails the carrier (at the email above) whenever you assign orders to them for delivery, and those orders flow onto their delivery schedule and route.
- **Farm Group** — the farm group this carrier belongs to. A carrier belongs to one farm group only; you can set it here or from [Farm Groups](farm-groups.md). On a new carrier, set the Farm Group after the first Save, as a group picked before then isn't kept.

![Carrier — Administration tab: details, the Depot block with its map pin, and the Trucks capacity table](../../../assets/fs-carrier-administration.png)

### Depot

!!! warning "Only fill this in if orders are dropped at this carrier's yard to be delivered from there"
    A depot is a yard where your turf is unloaded by one carrier and picked up by this one to finish the delivery — a [multi-leg delivery](../../order-management/creating-and-managing-an-order.md#multi-leg-freight). If this carrier just collects from the farm and delivers to the customer, **leave the Depot block empty**. A carrier with a depot filled in is offered as a hand-over point on every multi-leg order, so an unneeded one will confuse whoever is booking freight.

Leaving it blank doesn't limit the carrier: they can still run any delivery or any leg of a multi-leg one. They just can't be a hand-over point. A carrier only counts as a hand-over depot when **Depot name** is filled in.

If the carrier does have a depot:

- **Depot name**, **Depot contact**, **Depot email**, **Depot phone** — who to call at the yard. The Depot Handover notice email goes to the Depot email, or to the carrier's Email if Depot email is blank.
- **Depot address** — type the address and drag the map pin to the exact gate. The pin's location is what the [Scheduling board](../../logistics/scheduling/how-to-use-the-scheduler.md#legs-on-the-board) uses to place the hand-over.

A carrier with two yards is set up as two carriers.

### Trucks

Add the carrier's trucks — this is what drives delivery-scheduling capacity. Click Add Truck, name each truck, and set:

- **Per-day capacity (Mon–Sun)** — the pallet spaces that truck offers each day. If it doesn't run on a day, leave that day at 0 and it won't offer pallet spaces for scheduling. The Total Capacity row sums all trucks per day.
- **Max Drops** *(required, at least 1)* — the maximum unique delivery stops the truck can make per day. The Routing Scheduler blocks more orders once the limit is reached.
- **Max Pallets** *(required, at least 1)* — the maximum pallet load per day. Whichever limit is reached first — drops or pallets — blocks more orders that day (a popup warns the operator). A day's capacity can't exceed Max Pallets.
- Archive a truck to hide it; flip Show Archived to see and reactivate archived trucks.

## Drivers tab

A separate tab for the carrier's drivers. Click Add Driver and enter First name, Last name, Phone and Email — all four are required. The phone and email are where that driver's communications are sent.

The phone number is also the driver's Delivery App login, so it must be unique: it can't already belong to another user in Turfware.

Each driver row has an Actions menu:

- **Save** — saves that driver.
- **Send delivery app invitation** — sends the driver their invitation to the Delivery App.
- **Archive / Restore** — archive a driver who no longer drives (flip Show Archived to see and restore them).

![Carrier — Drivers tab](../../../assets/fs-carrier-drivers.png)

## Details tab

Holds the carrier's **Active** switch (shown to administrators only). The Carrier Settings list shows each carrier as Active or Inactive.

## Archiving

Retire a carrier you no longer use with the Archive link at the top of its page (administrators only). Turfware warns you first, because archiving unlinks all of the carrier's trucks. Flip Show Archived on the list to see archived carriers.
