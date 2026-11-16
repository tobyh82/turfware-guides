---
title: "Editing a notification"
---

# Editing a notification

Click any template on the [Notifications](index.md) list to open its editor. The left side is the configuration; the right side is a live preview of what the customer receives.

![Editing a notification — configuration on the left, live preview on the right](../../assets/ss-notification-edit.png)

## Configuration

- **How is this notification sent?** — a plain-English note of when the message fires.
- **Who will receive this notification?** — the Email and SMS recipients for this message (for example, Email = the customer's email address; SMS = the order's site-contact phone).
- **Template Status** — Active, Inactive or Testing. Set it Inactive to stop this message sending without losing its content. Set it to **Testing** to try a message out: it then goes only to the Testing email and phone in Company Information → [Notifications](../turfware-setup/farm-setup/company-information.md#notifications), never to the real recipient, and an info panel in the editor shows where test messages will go.

## Email

- **Send Email** — toggle the email on or off.
- **Email subject** — the subject line; you can insert [variables](variables.md) here too.
- **Email body** — a rich-text editor (bold, italic, heading sizes, text and background colour, alignment, links). Click **Variables** to insert a merge field — see [Variables](variables.md).
- **Email attachments** — attach JPG, PNG or PDF files under 2MB (a PDF of terms, a brochure). They're sent with every email from this template. This section only shows while Send Email is on.

## SMS

- **Send SMS** — toggle the SMS on or off. The SMS is its own short message — check it under SMS Preview.
- **SMS body** — appears when Send SMS is on. Type the text message here; it has its own **Variables** dropdown.

## Preview

The right panel shows a live **Email Preview** and **SMS Preview** — the layout of what the customer will see, with your header, footer and branding. Variables show as their placeholders (for example `[FIRST_NAME]`), not real values; the SMS Preview is the SMS text as typed. Click **Update preview** / **Refresh preview** after editing to refresh it.

## Branding

**Edit email design** (under the Email Preview in the editor, or top right on the Notifications list) opens the shared header, footer and colours applied to every email — your logo, contact details and sign-off.

## Save

Click **Save changes**.
