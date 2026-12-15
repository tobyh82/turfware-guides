---
title: "Planner"
---

# Planner

The Planner (headed Operations Planner in the app) is your forward-looking capacity view. Over four weeks, starting on Monday of the current week, it shows how full each day is — trucks, pallet spaces and drops — alongside how many orders are pending vs confirmed, so you can plan and manage orders against your real capacity.

## Where to find it

Top navigation → Planner.

## The 4-week view

Each day tile shows, at a glance:

- **Trucks** — trucks available that day.
- **Total orders** — total square metres booked.
- **Orders P / Orders C** — orders Pending / Confirmed.
- **Pallet Spaces** — used / capacity (e.g. `45 / 82`), with a fill bar.
- **Drops** — used / capacity (e.g. `11 / 76`), with a fill bar.

- Hover over a Pallet Spaces or Drops bar to see the breakdown: pending, confirmed and available capacity.
- A tile turns orange when the day reaches 75% of its pallet or drop capacity, and red at 100%. Past days are dimmed.
- Click a day to open that day's list: the Confirmed orders list for Delivery, or the Preparation or Installation list when that toggle is on.
- A Delivery tile tagged **Overridden** has a [truck override](../turfware-setup/farm-settings/carrier-settings.md#truck-overrides) that day. A line under the bars names each truck and what changed, for example *Sample Haulage Truck 2: drops 6 → 1*. Hover over the line to see the override's note. Trucks, Pallet Spaces and Drops include the overrides, and a hire truck only counts on its dates. The Planner only shows overrides: you set them in Carrier Settings.

Use Previous 4 Weeks / Next 4 Weeks to move the window, and **Return to current week** to come back; today is highlighted with a blue border. The Legend button (top right) explains the bar colours.

![Planner — four-week capacity view](../../assets/dashboard-planner.png)

![Planner — two Delivery tiles tagged Overridden, with one line per overridden truck](../../assets/planner-overridden.png)

## Filter by operation type

Toggle Delivery / Installation / Preparation (top left) to see capacity and orders for each operation stream on its own. Installation and Preparation tiles show only the number of jobs, pending and confirmed; trucks, pallets and drops apply to Delivery.

## Filter by farm group

Use the Farm Group dropdown (top right) to focus on a single farm group, or leave it on All farm groups.

## Capacity on the order form {#capacity-settings}

The Planner shows capacity; the order form does the blocking. When a day counts as full, and whether it's counted for the whole day or per farm group, is set in [Company Information → Order Workflow](../turfware-setup/farm-setup/company-information.md#delivery-capacity): **Blocking orders: what counts against capacity**, **Count capacity**, **Block bookings when drops are full** and **Nobody books over capacity**. With **Count capacity** set to *Per farm group*, filter by farm group here to see each group's capacity. Carriers with no farm group are a pool of their own on the order form, but the Farm Group dropdown doesn't offer them.

## Why use it

It gives you a forward flow of truck capacity, square metres, and pending vs confirmed orders in one place — so you can balance load across days and manage orders against what you can actually deliver.

!!! note "Calendar layout — across all of Turfware"
    Every calendar in Turfware uses a clean Monday–Sunday layout, with weekends lightly greyed so they're easy to pick out at a glance.
