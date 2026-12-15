---
title: "Guide for carriers"
---

# Guide for carriers

This guide is for transport companies that deliver for a farm using Turfware. It covers signing in, setting up your trucks and drivers, seeing the jobs the farm gives you, and how your drivers use the Delivery App.

Your login only shows your own company and the jobs allocated to you.

## Signing in {#signing-in}

Sign in to the farm's Turfware web address with the email and password the farm gave you. The farm will give you the address, usually something like *portal.yourfarm.com.au*.

You land on **Routing**, where your jobs are. Your left-hand menu has **Logistics → Scheduling** (which opens Routing), **Settings**, **Help Centre** and **Logout**. The top bar has only your name menu, with **2FA Settings** and **Logout**.

## Set up your trucks and drivers {#set-up}

Open **Settings**. It's your own company's record.

- **Administration tab:** your contact details and, if you run a depot, your depot details.
  - **Trucks:** add each truck with:
    - the pallet spaces it offers each day of the week;
    - **Max Pallets**: the most it can carry in a day. No day's number can be higher;
    - **Max Drops**: the most delivery stops it can make in a day. Routing won't let more drops onto the truck.

    Both Max Pallets and Max Drops are required.
  - **Truck Overrides:** if a truck can carry more or less on one date, add an override for that truck and date. Set Pallets to 0 when a truck is off the road. For a truck you hire for one day, choose **+ New hire truck**: it only works on the dates you give it. See [Truck Overrides](../turfware-setup/farm-settings/carrier-settings.md#truck-overrides).
- **Drivers tab:** click Add Driver and enter First name, Last name, Phone and Email. All four are required.
  - The phone number is the driver's login for the Delivery App, so use their own mobile. It can't already be in use by another Turfware user.
  - Save the driver. Then, from the row's **Actions** menu, choose **Send delivery app invitation**. The driver gets an email and a text with the download links. See [Driver invitations](../turfware-setup/farm-settings/carrier-settings.md#driver-invitations).

Some settings on your record, such as Farm Group and Send Communications, belong to the farm and don't show on your page.

See [Carrier Settings](../turfware-setup/farm-settings/carrier-settings.md) for every field.

## See and route your jobs {#route-your-jobs}

Open **Logistics → Scheduling**. It opens Routing for your company, on the date you pick. You see only the jobs the farm has allocated to you. When the farm confirms a day, you also get the *Order confirmation carrier* email.

If the farm has agreed that you do your own routing:

1. Click **Add Truck** and choose the truck and its driver. Only trucks working that day are listed. You need a truck on the board before you can give it jobs.
2. Drag each job from Unassigned onto one of your trucks.
3. Set the Leave Depot time and the ETDs, and put each driver's runs in order (see [Run order](scheduling/how-to-use-the-routing-feature.md#run-order)).
4. Use **Send Confirmation** in the truck's **Save** menu to text and email each customer their delivery window.
5. Use **Generate Docket** in the same menu, or **Day docket — PDF** in **Dockets and reports**, to print the run.

A truck can't take more drops than its maximum for the day. It can go over its pallets, but Routing warns you. Click **Refresh** to pick up changes made since you opened the page.

[How to use the routing feature](scheduling/how-to-use-the-routing-feature.md) covers every control.

## Your drivers on the road {#drivers}

Your drivers use the [Delivery App](../../delivery-app/index.md).

- **Logging in.** They sign in with their mobile number and the code sent to them. If the app asks for an organisation PIN first, ask the farm for it.
- **On the day.** They see only the runs assigned to them, in the run order you set for each driver. They mark each job picked up, deliver it, and capture a photo and the customer's signature as proof of delivery. See [Using the Delivery App](../../delivery-app/using-the-delivery-app.md) and [Delivering an order](../../delivery-app/delivering-an-order.md).
- **Depots.** If a delivery goes through a depot, each driver sees only their own leg. See [Depot drops](../../delivery-app/delivering-an-order.md#depot-drops).
