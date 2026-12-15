---
title: "Create a user"
---

# Create a user

Users are your staff — the people who log in to Turfware and its apps. (Your customers are managed separately under [Customers](../customers/index.md), not here.)

## Where to find it

Left-hand navigation → Users → User Management. This lists your users; click Create User to add one, or open a user to edit them. Only Admins can create or save a user — Super Users can open the list, but saving is refused.

![The Create / Edit User screen — details, access and tags](../../assets/user-management-form.png)

## User details

- First Name (required) and Last Name.
- Email Address (required) — this is their login.
- Business Name.
- Phone, and Mobile (Login Phone) — the mobile number used to sign in and receive login verification.

## Password

When creating a user, enter a Password and Confirm Password (at least 6 characters). These fields only appear on create — to change a password later, see [Managing users](managing-users.md).

## Notifications

Turn on Send system notifications to have this user receive order updates, schedule changes and alerts.

## Set their access

Access is made up of three parts — see [User Roles](user-roles.md) for what each option means:

- **Web Portal Access** — choose one level of access to the web app: Admin, Super User, User or Carrier. Leave all four unselected if the person only needs a field app.
- **App Access** — tick any field apps they need (Delivery App, Harvesting App; Preparation and Installation apps are coming soon). Admins and Super Users can sign in to both apps without a tick. See [Who can sign in to the apps](user-roles.md#app-sign-in).
- **Carrier Account** — if you chose Carrier access or ticked Delivery App, link the user to their carrier account here (required for both).
- **Tags** — apply a tag such as Sales Rep to mark the user's function.

Click Create User (or Update User) to save. The user can now sign in to the web app with their email and password.

## Send the app invitation

Field-app users need an invitation to get started. Once the user is saved, open their record, click **More** (top right) and choose:

- **Send delivery app invitation** — for a Delivery App user. The Delivery App signs in with the user's Mobile (Login Phone) and a one-time code sent to them.
- **Send cutting app invitation** — for a Harvesting App user.

The invitation goes by email and/or SMS, depending on how the matching template is set up in [Notifications](../notifications/index.md#users). See [Managing users](managing-users.md) for the rest of the More menu.

A carrier's drivers can also be invited from the carrier record's **Drivers** tab, by you or by the carrier's own login. See [Driver invitations](../turfware-setup/farm-settings/carrier-settings.md#driver-invitations).

!!! note "Two-factor authentication"
    Two-factor authentication (2FA) is optional, and each user turns it on for themselves: click your name (top right) → **2FA Settings** → **Activate 2FA**, then scan the QR code with an authenticator app (for example Google Authenticator) and enter a code to validate it. The same screen has **Disable 2FA** to turn it off. There's no 2FA reset on the user record, so an administrator can't clear it for someone else — if a user loses the phone with their authenticator app, contact Turfware support.
