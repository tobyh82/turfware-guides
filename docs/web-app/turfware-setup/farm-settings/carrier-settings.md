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

![Carrier details — Short Name for the Harvesting App, and Show Driver Names in the Harvesting App](../../../assets/carrier-admin.png)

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
- **Max Drops** *(required, at least 1)* — the maximum unique delivery stops the truck can make per day. The Routing board won't let more drops onto the truck once the limit is reached.
- **Max Pallets** *(required, at least 1)* — the most the truck can carry in a day. No day's capacity, and no [truck override](#truck-overrides), can be set above it. Max Pallets doesn't block bookings by itself.
- Archive a truck to hide it; flip Show Archived to see and reactivate archived trucks.

The order form checks a delivery day's pallet spaces: the sum of the trucks' numbers for that date, overrides included. How a full day blocks a booking, and whether drops block it too, is set in [Company Information → Order Workflow](../farm-setup/company-information.md#order-workflow). On the Routing board, going over a truck's pallets only warns.

### Truck Overrides {#truck-overrides}

A truck override changes one truck's pallets and drops for one date, for example when a driver is off, a truck is already part loaded, or you hire an extra truck for a busy day. The weekday numbers in the Trucks table stay as they are. The Planner, the order form and the Routing board use the override for that truck on that date.

The **Truck Overrides** card sits under Trucks on the Administration tab. It shows once the carrier is saved. Each row saves on its own: you don't need the page's Save.

![Carrier — the Trucks table with a hire truck tagged Date only, and the Truck Overrides card with two overrides](../../../assets/carrier-settings-truck-overrides.png)

**To add an override:**

1. Click **Add override**.
2. Pick the date and the truck. Pallets and Drops start at what that truck normally carries on that day.
3. Change **Pallets** and **Drops**, and add a **Note** if you want to say why.
4. Click **Save**.

The rules:

- The date must be today or later.
- One override per truck per date. If the truck already has one, edit it instead.
- Pallets can go up to the truck's Max Pallets. Drops can go up to its Max Drops, which is also its normal number, so an override can only lower drops.
- Set Pallets to 0 to take the truck off for the day. If that leaves the day with no pallet spaces, the order form treats the day as full. The truck is also left out of the Routing board's **Add Truck** list for that date.

Each row shows the normal and new numbers (green when higher, red when lower), the **Day total** for the carrier, and who set it and when. Overrides are listed latest date first, from today on. Switch on **Show past dates** to see older ones.

- **Edit** — change the pallets, drops and note. To move an override to another truck or date, remove it and add a new one.
- **Remove** — the truck goes back to its weekday numbers for that date.

#### Hire trucks

To add a truck for one day only, pick **+ New hire truck** in the Truck list and give it a name. A hire truck needs at least 1 pallet and 1 drop. It's added to the Trucks table tagged **Date only**, and it only counts on the dates you give it an override for. Reload the page to see it in the Trucks table.

On the [Planner](../../dashboard/planner.md), a day with an override is tagged **Overridden**.

## Drivers tab

A separate tab for the carrier's drivers. Click Add Driver and enter First name, Last name, Phone and Email — all four are required. The phone and email are where that driver's communications are sent.

The phone number is also the driver's Delivery App login, so it must be unique: it can't already belong to another user in Turfware.

Each driver row has an Actions menu:

- **Save** — saves that driver.
- **Send delivery app invitation** — sends the invitation straight away, and a message confirms it. See [Driver invitations](#driver-invitations).
- **Archive / Restore** — archive a driver who no longer drives (flip Show Archived to see and restore them).

![Carrier — Drivers tab](../../../assets/fs-carrier-drivers.png)

### Driver invitations {#driver-invitations}

**Send delivery app invitation** shows on a driver's Actions menu once the driver is saved. It sends the driver their Delivery App invitation by email and text, as the *Delivery app invitation* template is set up in [Notifications](../../notifications/index.md#users). A message at the top of the screen says *Delivery app invitation sent.*

- If the template is switched off, nothing is sent and the message says the invitation is not active.
- If the template is set to Testing, the invitation goes to your testing email and phone instead.

Administrators, super users and the carrier's own login can send it. A carrier can only invite its own drivers.

![A driver's Actions menu with Send delivery app invitation](../../../assets/carrier-drivers.png)

## Details tab

Holds the carrier's **Active** switch (shown to administrators only). The Carrier Settings list shows each carrier as Active or Inactive.

Switch Active off and the carrier's trucks stop counting towards capacity: on the Planner, on the order form and on the Routing board.

## What a carrier login sees {#carrier-login}

A carrier with its own login opens its carrier record from Settings in its left menu. It sees only its own record. It can:

- change its details, depot, trucks and drivers;
- add, edit and remove [Truck Overrides](#truck-overrides) on its own trucks;
- send its own drivers their [Delivery App invitation](#driver-invitations).

Farm Group, Send Communications, Active and Archive are your settings, so they're hidden from the carrier. See [Third-party carriers](../../logistics/third-party-carriers.md) for the rest of what a carrier login can do.

## Archiving

Retire a carrier you no longer use with the Archive link at the top of its page (administrators only). Turfware warns you first, because archiving unlinks all of the carrier's trucks. Flip Show Archived on the list to see archived carriers.
