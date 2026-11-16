---
title: "Products"
---

# Products

Products are the physical stock items you sell alongside or instead of turf — fertiliser, top dressing, tools, levies. Each one holds its names, pricing, inventory, accounting links and volume pricing.

## Where to set them up

Go to Farm Settings → Products. Click Create Product to add a new one, or click any row to edit an existing one. Click Export Inventory on the list to download your stock levels.

Products only appear under Farm Settings when Products is turned on in [Company Information → Order Settings](../farm-setup/company-information.md#order-settings).

![Product create/edit form](../../../assets/fs-products.png)

## 1. Naming

- **Name** — the name shown on orders, quotes, the docket and the order PDF.
- **Full Name** — what the customer sees on the invoice line. If Full Name is blank, the Name is used instead. When the two differ, order emails to the customer show both (*Name - Full Name*). Changing the Name alone doesn't change the invoice, so keep the Full Name customer-ready. See [What goes on the invoice](../../../payments-accounting/what-goes-on-the-invoice.md).

## 2. Description

Internal notes about the product — for your team only; not shown to customers.

## 3. Price settings

- **Retail Price** — full retail sell price (shown as RRP on the Products list). The baseline other segments discount from.
- **Cost Price** — what the product costs you (purchase / wholesale cost). Used for margin reporting.

Both labels say whether you're entering the figure Inc. or Ex. GST (set under Company Information → Pricing Settings).

- **Image** — optionally upload a photo of the product (jpg or png).

## 4. Inventory (Track quantity)

The Inventory panel appears once the product has been saved. Tick **Track quantity** to manage stock for the product. You can then fill in:

- **SKU** and **Barcode** — the product's stock code and barcode.
- **Stock by location** — a table with one row per [Pick Up Location](pickup-location.md), showing Unavailable, Committed, Available and On hand, with a Total row. You can edit Available and On hand. Committed is stock already reserved for orders.

Inventory changes are automatically synced with Shopify. Use the **Shopify Sync** button to sync straight away.

!!! tip "Recommended: turn this on to manage inventory through Shopify"
    With Track Quantity enabled, Turfware keeps this product's stock level in sync — so what's available online and what you have on hand stay aligned, and you don't oversell. We recommend enabling it for any product you sell on Shopify.

## 5. Status

- **Draft** — not shown on orders.
- **Published** — live and available to sell.
- **Disabled** — hidden from new orders but kept on record.
- **Deleted** — hides the product without removing it.

To remove a product completely, use the red Delete button at the top of the form.

## 6. Sawfish settings (required for invoicing)

!!! warning "Required for invoicing"
    Set both the Sawfish Item Code (the item in your accounting system) and the Sawfish Account Code (the revenue chart-of-accounts code). Turfware lets you save without them, but Sawfish will reject an invoice line that has no account code.

Create the matching item and account in Sawfish first, then enter their codes here — Turfware syncs the invoice to Sawfish (see [Sawfish Configuration](../farm-setup/sawfish-configuration.md)).

## 7. Shopify

Link the product to its matching Shopify item. With Track quantity on (above), stock stays in sync between Turfware and Shopify. See [Shopify Pending](../../order-management/shopify-pending.md).

## 8. Volume pricing

A discount on larger orders, for the customer segments you choose. The Volume Pricing panel appears once the product has been saved. Click Add Rule and set the **Min Units** the discount starts at, the **Discount** (a percentage or a dollar amount) and the **Segments** it applies to. Turfware applies it automatically on orders based on the quantity ordered.

## Save

Click Save. If the status is Published, the product is immediately available on new orders.

## Archiving

Retire a product you no longer use by Archiving it — it's hidden from the list and no longer available to select on new orders, but kept (not deleted). Flip Show Archived on the list to see archived records, and Unarchive to bring one back.
