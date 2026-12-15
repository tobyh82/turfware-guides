---
title: Using the Harvesting App
---

# Using the Harvesting App

## Logging in and choosing a role

After signing in, choose the role you're working as:

![Choosing a role — Harvester or Forklift](../assets/ha-role-select.png)

- **Harvester** — cutting the turf and marking it harvested.
- **Forklift** — moving the cut pallets and marking them ready to dispatch.

Pick one and tap **Continue to Dashboard**. Both roles work from the same cut sheet, but each can only set the statuses that belong to its part of the job (see below). To switch roles later, tap **Logged in as [role]** at the top right of the dashboard.

## The dashboard

The **Daily Orders** dashboard shows the day's cutting at a glance, broken down by turf variety.

![The Daily Orders dashboard — the day's cut list by variety](../assets/ha-dashboard.png)

- Use the arrows next to the date to change day. The top right shows who's logged in and their role.
- The **left panel** is an overall snapshot of the day:
  - Under **Total**: **Orders** (harvested orders against the total for the day), **SQM** (harvested area against the total) and two **Pallets** rows, marked **W** and **S**, for harvested Wood and Steel pallets against their totals. Only pallet types named Wood or Steel are counted.
  - Under **Completed**: **Meters Harvest** and **Meters RTD** (Ready To Dispatch) — progress bars for how much is cut and how much is ready to dispatch.
- The **right panel** breaks the same figures down per grass variety (for example Empire and Winter Green), so you can track each one. Tap a card to open the cut sheet showing just that variety.
- Toggle to the **5 Day Forecast** tab at the top to see the square metres of confirmed orders per variety for the next five days, starting today, by delivery date.
- Tap **Add Lead** to record a sales enquiry taken in the paddock (see [Adding a lead](#adding-a-lead)).

## Seeing the harvest list

Tap the green **View Cut Sheet** button at the top right to open the day's cut sheet — every order line for the day, with its truck, customer, farm, variety and SQM. (This also clears any variety filter you set on the dashboard.)

The iPad cut sheet lists the order lines to be harvested on the date shown, by each order's **harvest date**. The dashboard counts the same lines. Only the **5 Day Forecast** goes by delivery date. The columns are **TRUCK**, **CUSTOMER**, **FARM**, **TYPE**, **SQM**, **PALLETS**, **FREIGHT**, **DROP** (harvesters only) and **NOTES**. Tap a column heading to sort by it, and tap the notes icon on a row to read the order's cut-sheet notes.

![The cut sheet — every order to be cut, by truck, customer, farm and variety](../assets/ha-cut-sheet.png)

Tap an order to expand it. The expanded row shows a **status bar** across the bottom and an **Edit** button.

## Completing an order

You complete an order by moving it along its status: **Pending → In-Progress → Harvested → On Loading Bay → Ready To Dispatch**. Expand the order and tap the status you want to set. Each role can only set the statuses for its part of the job — tapping one that isn't yours shows a *not authorized* message.

The truck icon on each row is coloured by status: amber for In-Progress, blue for On Loading Bay, and green for Harvested or Ready To Dispatch. When every line on an order reaches the same status (Harvested, On Loading Bay or Ready To Dispatch), the order's own status in the web app changes to match. An order that's already Delivered or Picked up stays that way: changing its lines in the app doesn't move it back.

![The status bar on an expanded order — tap a status to move the order along](../assets/ha-status.png)

### As a harvester

Work the order up to **Harvested**:

- **Pending** → **In-Progress** as you start cutting.
- **Harvested** once the turf is cut. When you mark an item Harvested, the app automatically stamps it with a **harvest tag** for the day (shown on the truck icon), so each cut can be traced back.

![An order marked Harvested — the truck icon shows the harvest tag](../assets/ha-harvested.png)

The dashboard's **Meters Harvest** bar moves up as orders are marked Harvested.

### As a forklift operator

Once the turf is cut, the forklift operator takes it through to dispatch:

- **On Loading Bay** when the pallets are moved to the bay.
- **Ready To Dispatch (RTD)** once they're staged and ready to go out. The order row turns green to show it's RTD.

![An order set to Ready To Dispatch — the row highlights green](../assets/ha-rtd.png)

The dashboard's **Meters RTD** bar moves up as orders are marked Ready To Dispatch.

## Editing an order

Expand an order and tap **Edit** to correct its details (you need an internet connection to edit). The **Update Order** form shows the order's Customer, Town/City, Segment, Freight and Type for reference, and lets you update:

![The Update Order form — Farm, Pallet Type, SQM, Pallets and more](../assets/ha-edit-order.png){ width="420" }

- **Farm** — tap **Farm** and select the farm the turf is cut from.
- **Pallet Type** — Wood or Steel.
- **SQM** — the square metres cut.
- **Pallets** and **#** — the pallet count and pallet code.
- **Notes** — any cut-sheet notes for the order.

Harvesters also get a **Drop** field for recording the drop against the cut. Save your changes when you're done.

!!! note "Pallet Type and Notes apply to the whole order"
    Pallet Type and Notes belong to the order, not the line. Changing them on one line changes them for every line on the order, and the notes replace the Cutsheet Notes the office entered on the order.

## Merging lines

To group two or more lines for the same customer, tap **Merge** at the top right of the cut sheet, tick the lines and tap **Merge Selected**. You can only tick lines for the same customer as the first one you pick. Tap **Cancel** to leave without merging. To split a group again, tap the un-merge icon on the row.

## Working without signal

If the iPad loses its internet connection, you can keep setting statuses. The changes are saved on the iPad and a **Submit N items** link appears at the top of the cut sheet. Once you're back in signal, tap it to send the changes to Turfware. Editing an order and adding a lead need a connection.

## Adding a lead

Tap **Add Lead** on the dashboard to record an enquiry: name, phone, email, Pickup or Delivery, date, variety, SQM and notes. Leads aren't listed anywhere in the web app at the moment, so pass the enquiry on to the office as well.
