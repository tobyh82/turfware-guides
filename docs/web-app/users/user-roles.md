---
title: "User Roles"
---

# User Roles

A user's access is built from three parts on their user record: **Web Portal Access** (their level in the web app), **App Access** (which field apps they can use), and **Tags** (their function). See [How access works](how-to-give-access-to-each-user-group.md) for the concept.

## Web Portal Access

Controls access to the web app (the admin portal). Choose **one** — or leave all unselected for someone who only needs a field app.

| Level | Access |
|---|---|
| **Admin** | Full access to all settings, users, reports, and the driver and harvester apps. |
| **Super User** | All operational access and the driver and harvester apps, no system settings. |
| **User** | Day-to-day access to customers, orders, operations, pickups and deliveries — but not Scheduling, Reports or any settings. |
| **Carrier** | An external freight provider, linked to a carrier account (see below). |

![Web Portal Access — Admin, Super User, User and Carrier](../../assets/user-web-portal-access.png)

### What each level sees

The menus are fixed to each level:

| Menu | Admin | Super User | User | Carrier |
|---|:-:|:-:|:-:|:-:|
| Customers | ✓ | ✓ | ✓ | |
| Order Management | ✓ | ✓ | ✓ | |
| Operations | ✓ | ✓ | ✓ | |
| Logistics → Pickups and Deliveries | ✓ | ✓ | ✓ | |
| Logistics → Scheduling | ✓ | ✓ | | ✓ |
| Cut Sheet and Forecast (top bar) | ✓ | ✓ | ✓ | |
| Sales dashboard (top bar) | ✓ | | | |
| Reports | ✓ | | | |
| Deleted | ✓ | ✓ | | |
| Users | ✓ | ✓ * | | |
| Farm Settings, System Settings and Notifications | ✓ | | | |
| Sawfish Payments | ✓ | ✓ | ✓ | |
| Settings (their own carrier record) | | | | ✓ |

\* Super Users can open User Management, but only Admins can create or save a user.

Planner, Search and Create Order sit in the top bar for Admin, Super User and User. Carrier logins don't have them.

## App Access

The field apps. Tick **any** that apply — a user can have more than one.

| App | Access |
|---|---|
| **Delivery App** | Drivers view their assigned deliveries. |
| **Harvesting App** | Turf harvesting access. |
| **Preparation App** | Coming soon. |
| **Installation App** | Coming soon. |

![App Access — Delivery and Harvesting apps, with Preparation and Installation coming soon](../../assets/user-app-access.png)

### Who can sign in to the apps {#app-sign-in}

- **Admins and Super Users** can sign in to both the Delivery App and the Harvesting App without ticking App Access.
- **Users** can only sign in to an app that's ticked under App Access.
- **Field-only logins.** For someone who only works in the field, tick their app and leave Web Portal Access unselected. A harvester with only **Harvesting App** ticked can sign in to the Harvesting App and do everything in it; they need no web access.

## Carrier Account

When a user is given **Carrier** web portal access or the **Delivery App**, link them to their carrier account (this is required for both) — for example *Bobs Trucking*. That ties the user to their carrier's drivers, trucks and runs.

### What a Carrier user sees {#carrier-user}

A Carrier user is someone from an external freight company. They land on Routing. Their left-hand menu has:

- **Logistics → Scheduling** — opens Routing for their own company only: the jobs you've allocated to them, their trucks and their drivers. They don't see the Scheduling board.
- **Settings** — their own carrier record, where they keep their details, depot, trucks and drivers up to date, invite their drivers to the Delivery App, and set [Truck Overrides](../turfware-setup/farm-settings/carrier-settings.md#truck-overrides) for a date (a truck off the road, or a hire truck in). Their overrides feed your delivery-day capacity.
- **Help Centre** and **Logout**.

Their top bar has only their name menu (2FA Settings and Logout).

- **Hidden from them:** Farm Group, Send Communications and Active on their carrier record are set by you, and don't show on their page.
- **Locked out:** customers, orders, quotes, reports and your settings aren't in their menu. They can't use the Planner, Cut Sheet, Forecast, Global Search or Create Order. Typing the Planner, Cut Sheet or Forecast address takes them back to Routing.

See [Third-party carriers](../logistics/third-party-carriers.md) for setting one up.

## Tags

Tags mark a user's function without changing their access level — for example **Sales Rep** flags a user as a rep. Apply tags in the Tags section of the user record.
