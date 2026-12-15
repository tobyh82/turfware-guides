---
title: "Farm Groups"
---

# Farm Groups

Farm Groups bundle farms and carriers together under one name, with a daily cutoff time. Grouping lets you organise capacity and logistics — and filter by group on the [Planner](../../dashboard/planner.md).

## Where to find it

Left-hand navigation → Farm Settings → Farm Groups. Click Create Farm Group to add a group, or click the Edit button on a row. The group opens in a pop-up window.

## Setting up a group

- **Farm Group Name** — the group name *(required)*.
- **Cutoff Time (Australia/Brisbane)** — the daily order cutoff for the group. Leave it blank for no cutoff.
- **Assigned Freight Providers** — the [carriers](carrier-settings.md) (delivery companies) assigned to this group.
- **Assigned Farms** — the [farms](farms.md) that belong to this group.

A farm or carrier can belong to only one group. Turfware won't let you add one that's already assigned to another group.

### How the cutoff works

Once the cutoff time passes on the day before delivery (Brisbane time), an order using a farm in this group can't be saved without an administrator override. Staff see the message *"Order is past cut off time, manager permission required."* Adding a payment to the order isn't blocked.

![Farm Group — farms, carriers and cutoff time](../../../assets/fs-farm-groups.png)

### Capacity per farm group {#capacity-per-farm-group}

By default the order form checks a delivery day against every carrier's pallet spaces together. If you set **Count capacity** to **Per farm group** in [Company Information → Order Workflow](../farm-setup/company-information.md#order-workflow), each farm group becomes its own capacity pool instead:

- A group's pool is the pallet spaces of its active carriers. It's checked against the order lines whose farm is in that group. One group can be full while another still has room.
- Turf with no farm, or from a farm that isn't in a group, counts against the carriers with no group (shown as *Ungrouped* in the message on the order form). So does turf from a group that has no active carrier.
- If no carrier is left without a group, nothing checks those lines.

So with **Per farm group**, put every farm in a group, and give every turf a [default farm](turf-varieties.md#default-farm) so new order lines always have a farm.

## Archiving

Retire a farm group you no longer use by Archiving it (the Archive button is inside the group's pop-up window) — it's hidden from the list and from Planner grouping, but kept (not deleted). Flip Show Archived on the list to see archived groups, and Unarchive to bring one back.

The Delete action on a row deletes the group completely and unassigns its farms and carriers.

The Archive action and Show Archived toggle work the same across these records — see [Archiving a customer](../../customers/customer-summary.md#archiving-a-customer) for a picture.
