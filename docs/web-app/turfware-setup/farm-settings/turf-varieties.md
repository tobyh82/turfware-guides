---
title: "Turf Varieties"
---

# Turf Varieties

A turf variety is a grass you sell. Each one holds its names, pricing, cutting and pallet figures, accounting links and volume pricing — so that once it's set up, it flows correctly through orders, cut sheets, delivery and invoicing.

![The turf form — names, description, Cutting, prices and status on the left; Sawfish codes, Shopify link and Volume Pricing on the right](../../../assets/fs-turf-form.png)

## Where to set them up

Go to Farm Settings → Turf. Click Create Grass to add a new variety, or click any row to edit an existing one.

Turf only appears under Farm Settings when Turf is turned on in [Company Information → Order Settings](../farm-setup/company-information.md#order-settings).

![The Turf (Grasses) list — name, full name, retail rate and status](../../../assets/fs-turf-varieties.png)

## 1. Naming

A variety has three names, each used in a different place — so it reads clearly for staff, for drivers, and for customers. Short Name and Abbreviation are required:

- **Short Name** — what staff see: order screens, quotes, the delivery docket and coversheet, the order PDF and the Harvesting App cut sheet. Keep it short (e.g. *Sir Walter*).
- **Abbreviation** — a short code for the variety. Turfware's search also finds the variety by it.
- **Full Name** — what the customer sees: the invoice line, the order confirmation email and their order view (e.g. *Sir Walter DNA Certified Buffalo Grass*). If it's blank, the Short Name is used on the invoice instead.

For the full picture of which field lands where — on the invoice and everywhere else — see [What goes on the invoice](../../../payments-accounting/what-goes-on-the-invoice.md).

## 2. Description

Internal notes about the turf — characteristics, care, ideal use. For your team only; not shown to customers.

## 3. Price settings

- **Retail price/unit** — your full retail sell price per m². The baseline every other segment is discounted from. The label says whether you're entering it Inc. or Ex. GST (set under Company Information → Pricing Settings), and the other figure is shown underneath.
- **Cost price/unit** — what the turf costs you per m² (production cost, or wholesale purchase price if bought in). Used for margin reporting.
- **Image** — optionally upload a photo of the variety (jpg or png).

## 4. Cutting

How this variety is cut, and how a square-metre quantity turns into a count the yard can work with. They're set per turf item so that *Sir Walter – Small Roll* and *Sir Walter – Slab* each count correctly.

- **Unit** — Roll or Slab. Shows on the [cut sheet and pallet labels](../../operations/cutsheets.md). It also shows on the customer's [invoice](../../../payments-accounting/what-goes-on-the-invoice.md) ("715 rolls on 8 pallets · 500 m²") when **Show units and pallets on the invoice line** is turned on under [Company Information → Pricing Settings](../farm-setup/company-information.md#pricing-settings).
- **Units per m²** — how many rolls or slabs make up one square metre (for example 1.43 for a small roll, 1.39 for a slab). Turfware multiplies the order's m² by this to get the unit count, and the helper text under the field shows the sum for a 500 m² order as you type — *slabs per m² · 500 m² = 695 slabs*.
- **SQM per pallet** — how many square metres fit on a pallet. Drives the pallet count on every order.
- **Weight kg per m²** — average weight of one square metre. Used for the estimated weight on cut sheets and the transport report, so trucks can be planned.

Whether the cut sheet and pallet labels split these figures per pallet is set by **Show per-pallet split on cutsheets and labels** in [Company Information → Order Workflow](../farm-setup/company-information.md#order-workflow).

!!! note "A variety with no Units per m²"
    A variety with no Units per m² of its own falls back to the company-wide Cutting style setting.

### Default farm {#default-farm}

**Default farm** is the farm that fills in on a new order line when this turf is picked. It also fills lines that come in from Shopify or from an accepted quote with no farm. The list shows your published farms as *Farm (Farm group)*. Leave it blank for no default.

- The farm can still be changed on the order. A farm picked on the line before the turf is kept.
- Existing orders aren't changed.
- With [Turfware Trade](../../turfware-trade/index.md#match-turf) switched on, the default farm can be a connected supplier.
- Set it so that farm group cut-offs and [capacity per farm group](farm-groups.md#capacity-per-farm-group) apply to lines nobody gave a farm.

![The turf form with a Default farm picked under Cutting](../../../assets/turf-default-farm.png)

## 5. Status

- **Draft** — still being set up; does not appear on orders.
- **Published** — live and available to sell.
- **Disabled** — hidden from new orders but kept on record.
- **Deleted** — hides the variety without removing it.

To remove a variety completely, use the red Delete button at the top of the form.

## 6. Sawfish settings (required for invoicing)

!!! warning "Required for invoicing"
    These fields link the variety to your accounting system. Turfware lets you save without them, but Sawfish will reject an invoice line that has no account code, so the invoice won't go through. Complete both before publishing.

- **Sawfish Item Code** — the item this variety maps to in your accounting system. Create the matching item there first, then select it here.
- **Sawfish Account Code** — the chart-of-accounts code revenue from this variety posts to.

Create the matching item and account in Sawfish first, then enter their codes here — Turfware syncs the invoice to Sawfish (see [Sawfish Configuration](../farm-setup/sawfish-configuration.md)).

## 7. Shopify

If you sell this variety online, link it in the Shopify panel on the right-hand side of the page (next to Sawfish): in the Shopify Item field, search for and select the matching item from your Shopify catalogue (only Shopify products of type Turf are listed). Without the link, the online order can't be invoiced. See [Shopify Pending](../../order-management/shopify-pending.md) for the full flow.

## 8. Volume pricing

Volume pricing lets you offer a discount on larger orders, for the customer segments you choose. The Volume Pricing panel appears once the variety has been saved. Click Add Rule and set:

- **Min Square Metres** — the order size the discount starts at.
- **Discount** — a percentage or a dollar amount.
- **Segments** — one or more segments the rule applies to.

Add more rules for bigger order sizes. Turfware automatically applies the right discount on an order based on the quantity ordered.

## Save

Click Save. If the status is Published, the variety is immediately available on new orders, apps, cut sheets and invoicing.

## Archiving

Retire a turf variety you no longer use by Archiving it — it's hidden from the list and no longer available to select on new orders, but kept (not deleted). Flip Show Archived on the list to see archived records, and Unarchive to bring one back.

The Archive action and Show Archived toggle work the same across all these records — see [Archiving a customer](../../customers/customer-summary.md#archiving-a-customer) for a picture.
