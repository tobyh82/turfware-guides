---
title: "Third-party carriers"
---

# Third-party carriers

A third-party carrier is an outside transport company that delivers some of your orders. They can have their own Turfware login to manage their trucks and drivers and route the jobs you give them. Their drivers deliver with the [Delivery App](../../delivery-app/index.md), the same as your own drivers.

Send the carrier the [Guide for carriers](carrier-guide.md). It walks them through signing in, adding their trucks and drivers, and routing their jobs.

A carrier's login is deliberately narrow. They only ever see their own company and the orders you've allocated to them.

## What a carrier can and can't see {#carrier-access}

A carrier login lands on Routing. Its left-hand menu has **Logistics → Scheduling** (which opens Routing), **Settings**, **Help Centre** and **Logout**, and its top bar has only the carrier's name menu.

| A carrier login can | A carrier login can't |
|---|---|
| Keep their company details, depot, trucks and drivers up to date (**Settings**) | See your customers, orders or quotes |
| Change one truck's pallets and drops for one date, or add a hire truck for a day ([Truck Overrides](../turfware-setup/farm-settings/carrier-settings.md#truck-overrides)) | Change their own Farm Group, Send Communications or Active setting. These are hidden from them |
| Send their drivers the Delivery App invitation ([Driver invitations](../turfware-setup/farm-settings/carrier-settings.md#driver-invitations)) | Create users. Their drivers are added on their Drivers tab instead |
| See the jobs you've allocated to them, by date, and put them on their trucks (**Logistics → Scheduling**, which opens Routing) | See the Scheduling board, other carriers' jobs, reports or your settings |
| Set ETDs and each driver's run order, send customers their delivery window, and print dockets and the transport report | Use the Planner, Cut Sheet, Forecast, Global Search or Create Order |
| | Change an order's price, freight or status, or split an order line across trucks |

Truck overrides a carrier saves change your delivery-day capacity, the same as one you save. The Planner tags the day **Overridden**.

## Setting up a carrier (for the farm)

### 1. Add the carrier

In Farm Settings → [Carrier Settings](../turfware-setup/farm-settings/carrier-settings.md), create the carrier with their name, email and phone. That email and phone receive the *Order confirmation carrier* notice when you confirm their jobs. Save first, then set their Farm Group and reopen the carrier to check it stuck.

You can add their trucks and drivers yourself, or leave that to the carrier once they can log in.

### 2. Give them a login

An administrator creates the login in Users → [Create a user](../users/create-a-user.md):

- Use the carrier's office email.
- Under **Web Portal Access**, choose **Carrier**.
- Under **Carrier Account**, link it to the carrier you just added. This is required, and it's what limits the login to that carrier.
- Set a password and send it to them separately from the email with their login details, for example by text or phone. Ask them to change it once they're in.

### 3. Decide who does the routing

Either way, the jobs reach the carrier the same way. On the [Scheduling board](scheduling/how-to-use-the-scheduler.md) you allocate the day's orders to the carrier. Then **Confirm Orders** sends them the confirmation notice.

Confirm Orders confirms every carrier's allocations for that day at once, and emails each carrier. Only click it when the whole day is ready.

After that, the [routing](scheduling/how-to-use-the-routing-feature.md) — which truck, which driver, the run order and the ETD — can be done by either side:

- **You route for them.** Pick their company in the Routing **Carrier** dropdown, put the jobs on their trucks and choose their drivers. The jobs then appear in their drivers' Delivery App. The carrier only needs to keep their trucks and drivers up to date.
- **They route their own.** Once you've allocated and confirmed the day, the carrier opens Routing, puts the jobs on their trucks, assigns their drivers and sets ETDs.

Agree which way it works before their first run, so a day isn't routed twice or not at all.

### 4. Multi-leg deliveries

If the carrier collects from another carrier's depot, or other carriers drop at theirs, fill in their [depot](../turfware-setup/farm-settings/carrier-settings.md#depot). A carrier only counts as a hand-over point when it has a depot name.
