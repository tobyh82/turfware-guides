---
title: "Adding a customer"
---

# Adding a customer

## Create a new customer

On the Customers page, click the green New Contact button (top right).

!!! tip "Bulk import"
    Click the dropdown arrow next to New Contact and choose Import Contacts - CSV to bulk-import customers from a spreadsheet. The dropdown (with Import and Export Contacts - CSV) shows for Administrators only.

Complete the customer's details. You must fill in First Name, Last Name, Email, Segment and Organisation Type, plus Business Name for a Company. The email can't already belong to another Turfware customer, and a business name can't be used twice.

Three fields matter most:

- **Market Channel** — where the customer came from (Web Enquiry, Referral, and so on), set once here beside Segment and recorded on the customer. The list of channels is managed under System Settings → [Market Channels](../turfware-setup/farm-setup/market-channels.md). *New orders will pick this up automatically in a coming update.*
- **Organisation Type** — Company or Individual. This dictates how the customer is set up in your accounting system (Sawfish) and how you search for them in Turfware (business name vs a person's name).
- Segment. This dictates the pricing the customer receives, as per your segment pricing controls (e.g. Wholesale, Retail, Trade).

![The customer form — ABN, Segment and Market Channel (highlighted), Organisation Type, primary person, Sawfish link, site contact and addresses](../../assets/customer-add-new.png)

## The duplicate check — Confirm Sawfish Link {#link-to-sawfish}

When you press Save, Turfware checks the new customer against the Sawfish clients that aren't linked to a Turfware customer yet, to make sure you're not creating a duplicate.

If it finds a possible match, the **Confirm Sawfish Link** window appears, listing the Sawfish clients that look similar, with green ticks showing which details match (name, first name, last name, email).

- **Closest match first.** A client with the same email is listed first, then one whose name matches the customer's full name or business name, then the same phone, then the same last name, then the rest.
- **Show more.** The window shows 15 clients at a time. When there are more, it says, for example, *Showing 15 of 21 matches*, and a **Show more** button under the list loads the next ones.
- **Search.** Type in the search box (*Search Sawfish clients by name, email or phone*) to look for a client yourself. Clear the search to go back to the matched list.

Then:

- If one of them is this customer, click **Link this Sawfish client** on that row. The Turfware customer is linked to the existing Sawfish client, so invoices sync to the right account.
- If it's genuinely a new customer, click **Create new Sawfish client**.
- **Cancel** backs out without saving.

Sawfish clients already linked to another Turfware customer are never listed: one Sawfish client links to one Turfware customer. If Sawfish rejects the details you've entered (typically an email that already belongs to another customer), the save doesn't go through and the message tells you which customer is using them. Fix the details, or link to that customer instead.

!!! tip "Linking an existing customer"
    A customer saved without a Sawfish link shows *Cannot find Sawfish client? Try create a new Sawfish client.* under **Sawfish Client** when you edit them. Click it to open the same window and link or create the client.

![Confirm Sawfish Link — link an existing client or create a new one](../../assets/customer-sawfish-link.png)

!!! warning "Why this matters"
    Linking to the correct Sawfish client keeps one clean customer record across Turfware and your accounts — no duplicate invoices, no split payment history.
