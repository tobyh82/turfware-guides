---
title: "Managing users"
---

# Managing users

Once a user exists, everything you can do to their account — reset their password, sign them out, send an app invitation, deactivate or delete them — sits in the **More** menu on their user record. (To add someone new, see [Create a user](create-a-user.md).)

## Where to find it

Left-hand navigation → Users → User Management → open a user. **More** is at the top right, next to Update User.

## The More menu

| Action | What it does |
|---|---|
| **Clear Session** | Signs the user out of Turfware, so they have to sign in again. |
| **Login As** | Signs you in as that user, so you can see Turfware exactly as they do. A yellow banner at the top reads *You are currently logged in as …* — click **Re-Login as** your name in that banner to switch back to yourself. |
| **Change Password** | Opens a screen to set a new password for them. |
| **Deactivate** | Stops the user signing in, without deleting them (see below). On a deactivated user this reads **Activate**. |
| **Resend Confirmation E-mail** | Sends the account confirmation email again. Only shows while the user hasn't confirmed their account. |
| **Send cutting app invitation** | Invites a Harvesting App user to the app. Only shows for Harvesting App users. |
| **Send delivery app invitation** | Invites a Delivery App user to the app. Only shows for Delivery App users. |
| **Delete** | Removes the user (see below). |

Clear Session, Login As, Deactivate and Delete don't appear on your own record.

## Sending app invitations {#sending-app-invitations}

Field-app users need an invitation to get started. Open the user, click **More** and choose **Send delivery app invitation** or **Send cutting app invitation**. A message at the top of the screen confirms it was sent.

- The invitation goes to the user's email and/or phone, depending on how the *Delivery app invitation* or *Cutting app invitation* template is set up in [Notifications](../notifications/index.md#users).
- If the template is Inactive, nothing is sent and the message says so. If it's set to Testing, the invitation goes to your testing email and phone instead.
- The cutting app invitation carries an *Update Password* button, so the user can set their own password, and a link to download the Harvesting App.
- The Delivery App signs in with the user's Mobile (Login Phone) and a one-time code, sent using the *Delivery app code* template. Make sure their Mobile (Login Phone) is right on their record.

You can send an invitation again at any time — for example when someone gets a new phone.

A driver's Delivery App invitation can also be sent from their carrier's record: open the carrier's **Drivers** tab and choose **Send delivery app invitation** from the driver's **Actions** menu. A carrier with its own login can send it to its own drivers the same way. See [Driver invitations](../turfware-setup/farm-settings/carrier-settings.md#driver-invitations) and [Third-party carriers](../logistics/third-party-carriers.md).

## Deactivating a user

Deactivate someone who should no longer sign in but whose history you want to keep — a seasonal worker, say. They're told their account has been deactivated if they try to sign in. A deactivated user stays in the User Management list; to let them back in, open them and choose **More → Activate**.

## Deleting a user

**More → Delete** removes the user from User Management. Deleted users aren't gone for good: they move to Left-hand navigation → Deleted → Deleted Users, which lists each one with the date they were deleted. Click **Restore** to bring a user back.

!!! tip "Deactivate rather than delete"
    If someone might come back, or you just want to stop them signing in, deactivate them instead — it's a single click to reverse from their record.
