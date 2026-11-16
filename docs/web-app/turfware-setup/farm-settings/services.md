---
title: "Services"
---

# Services

Services are the labour and offerings you charge for — turf installation, ground prep, delivery add-ons, call-outs. Each holds its names, pricing, accounting links and (optionally) a Shopify link.

## Where to set them up

Go to Farm Settings → Services. Click Create Service to add a new one, or click any row to edit an existing one.

Services only appear under Farm Settings when Services is turned on in [Company Information → Order Settings](../farm-setup/company-information.md#order-settings).

![Service create/edit form](../../../assets/fs-services.png)

## 1. Naming

- **Name** — the name shown on orders, quotes, the docket and the order PDF.
- **Full Name** — what the customer sees on the invoice line. If Full Name is blank, the Name is used instead. When the two differ, order emails to the customer show both (*Name - Full Name*). Changing the Name alone doesn't change the invoice, so keep the Full Name customer-ready. See [What goes on the invoice](../../../payments-accounting/what-goes-on-the-invoice.md).

!!! note "Freight, laying and pickup are not services here"
    The *Freight Cost*, *Laying Cost* and *Pickup Cost* lines on an invoice come from the order's freight, laying and pickup settings, not from a service record. Services set up here are the extra items you sell — call-outs, add-ons — and they invoice as their own line, by Full Name (or Name if Full Name is blank).

## 2. Description

Internal notes about the service — for your team only; not shown to customers.

## 3. Price settings

- **Retail Price** — full retail rate (shown as Price on the Services list). The baseline other segments discount from.
- **Cost Price** — your cost to deliver the service (e.g. labour cost). Used for margin reporting.

Both labels say whether you're entering the figure Inc. or Ex. GST (set under Company Information → Pricing Settings).

- **Image** — optionally upload a photo for the service (jpg or png).

## 4. Status

- **Draft** — not shown on orders.
- **Published** — live and available to sell.
- **Disabled** — hidden from new orders but kept on record.
- **Deleted** — hides the service without removing it.

To remove a service completely, use the red Delete button at the top of the form.

## 5. Sawfish settings (required for invoicing)

!!! warning "Required for invoicing"
    Set both the Sawfish Item Code (the item in your accounting system) and the Sawfish Account Code (the revenue chart-of-accounts code). Turfware lets you save without them, but Sawfish will reject an invoice line that has no account code.

Create the matching item and account in Sawfish first, then enter their codes here — Turfware syncs the invoice to Sawfish (see [Sawfish Configuration](../farm-setup/sawfish-configuration.md)).

## 6. Shopify

If the service is sold online, link it to its matching Shopify item. See [Shopify Pending](../../order-management/shopify-pending.md).

!!! note "No volume pricing on services"
    Volume pricing applies to turf and products only — services are priced per the rate above.

## Save

Click Save. If the status is Published, the service is immediately available on new orders.

## Archiving

Retire a service you no longer use by Archiving it — it's hidden from the list and no longer available to select on new orders, but kept (not deleted). Flip Show Archived on the list to see archived records, and Unarchive to bring one back.
