---
title: "Notifications"
---

# Notifications

Notifications are the emails and SMS messages Turfware sends automatically as orders move through your workflow — confirmations, delivery ETAs, quotes, carrier notices and more. The Notifications area is where you manage what each message says, whether it goes by email or SMS, and who receives it.

## Where to find it

Left-hand navigation → Notifications.

## The Notification Templates list

Every message the system can send, grouped by area — Orders, Quotes, Operations, Logistics, Users and Accounts. Each row shows a short description, whether it's Email, SMS or both, and its status (Active, Inactive or Testing). Click a template to open its [editor](editing-a-notification.md). Edit email design (top right) sets the shared header, footer and colours applied across every email.

![The Notification Templates list, grouped by area](../../assets/ss-notifications-list.png)

!!! note "Templates can be edited, not created"
    You can edit any existing template — its subject, body, SMS and status (the name can't be changed) — but the set of templates is fixed. New templates can't be created and existing ones can't be deleted; set a template to Inactive to stop it sending instead.


## What each notification is, and who it goes to

### Orders

| Notification | Channel | Goes to | When |
|---|---|---|---|
| **Delivery Confirmation** | Email + SMS (one template, with its own Send Email and Send SMS switches) | Customer (email); order site contact (SMS) | Someone clicks **Send Confirmation** on a truck in [Routing](../logistics/scheduling/how-to-use-the-routing-feature.md#tell-customers-their-delivery-window) — tells each customer on that truck their delivery window. Not sent automatically |
| **Order Confirmation – delivery** | Email | Customer | An admin clicks Send confirmation on a delivery order |
| **Order Confirmation – pick up** | Email | Customer | An admin clicks Send confirmation on a pickup order |
| **Order delivery ETA** | Email + SMS | Customer | The order is next to be delivered (driver on the way) |
| **Order Delivered Email – request feedback** | Email (+ SMS if enabled) | Customer | The driver marks the order delivered — carries the delivery photo and signature (`[DELIVERY_IMAGES]`, `[DELIVERY_SIGNATURE]`) and a review button. The review button only appears once a **Google Review URL** is set under Company Information → [Miscellaneous](../turfware-setup/farm-setup/company-information.md#miscellaneous) |
| **On Hold Orders** | Email + SMS | Customer (email); order site contact (SMS, when Send SMS is on) | An order is placed on hold |

### Quotes

| Notification | Channel | Goes to | When |
|---|---|---|---|
| **Customer Quote** | Email | Customer | An admin clicks Send Quote on a quote |
| **Customer accepted quote** | Email | The staff member who created the quote, plus your main company email (internal) | A customer accepts a quote and Sawfish reports the deposit paid |

### Operations

| Notification | Channel | Goes to | When |
|---|---|---|---|
| **Payment Captured** | Email | Your company email (internal) | A manual payment is captured |

### Logistics

| Notification | Channel | Goes to | When |
|---|---|---|---|
| **Order confirmation carrier** | Email + SMS | Carrier | Someone clicks **Confirm Orders** on the scheduling board — tells the delivery company |
| **Remove Order Carrier** | Email | Carrier | An admin removes an order from their schedule |
| **Depot Handover** | Email | The depot | Someone sends the truck's notice in [Routing](../logistics/scheduling/how-to-use-the-routing-feature.md) on a truck carrying a leg that ends at a depot — tells the depot what's coming. On a truck where every drop is a depot, the menu item reads **Send depot notice**; on a mixed truck, **Send Confirmation** tells each depot and each customer. The customer only hears about the leg that reaches them |

### Users

| Notification | Channel | Goes to | When |
|---|---|---|---|
| **Customer portal invitation** | Email | The invited user | An admin invites them to the Customer Portal |
| **Cutting app invitation** | Email + SMS | The staff member | An admin clicks **More → Send cutting app invitation** on a Harvesting App user's record — see [Managing users](../users/managing-users.md#sending-app-invitations) |
| **Delivery app invitation** | Email + SMS | The driver | An admin clicks **More → Send delivery app invitation** on a Delivery App user's record. A carrier sends its own drivers theirs from the driver's row on its carrier record (see [Carrier guide](../logistics/carrier-guide.md)) |
| **Delivery app code** | Email + SMS | The staff member | A user asks for a sign-in code in the Delivery App — carries their one-time code |

### Accounts

| Notification | Channel | Goes to | When |
|---|---|---|---|
| **Invoices** | — | — | Never sends — Sawfish sends your invoices (see [Sawfish Configuration](../turfware-setup/farm-setup/sawfish-configuration.md#how-sawfish-sends-invoices)). It exists so a customer's business contacts can be ticked to receive Sawfish invoice emails in their communication preferences (see [Business contacts](../customers/customer-summary.md#business-contacts-who-at-the-customer-gets-what)) |

!!! note "Testing a template"
    Set a template to **Testing** and it goes only to the test email and phone in Company Information, never to the customer. That includes **Send Quote** and **Send Confirmation**, which show a **Testing mode** banner before you send. See [Testing mode](editing-a-notification.md#testing-mode).

!!! tip "Turn one off without deleting it"
    Set a template's status to Inactive to stop it sending while keeping its content — see [Editing a notification](editing-a-notification.md).
