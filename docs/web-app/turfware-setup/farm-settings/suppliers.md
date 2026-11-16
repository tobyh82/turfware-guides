---
title: "Suppliers"
---

# Suppliers

Suppliers are the businesses that provide turf, products, installation or services to you. Setting a supplier up lets you attach them to an order (for example, the installation supplier on a job) and — soon — generate a purchase order (PO) from Turfware that maps straight into your accounting system.

![Supplier setup — details, supply categories, and a per-category supply-rates tab](../../../assets/supplier-setup.png)

## Where to set them up

Go to Farm Settings → Suppliers. Click Create Supplier to add a new one, or click any row to edit an existing one.

## 1. Details

Complete the supplier's details — Company name, Contact person, Phone, Email address — and switch Active on.

Then tick the Supply categories the supplier provides to your business: Turf, Products, Installation and/or Services. Ticking a category reveals its matching tab lower down the page.

## 2. Supply rates — one tab per category

For the Turf, Products and Services categories you ticked, the tab shows a Supply Rates table. Complete a line for each item the supplier provides:

- **Item** — pick it from the dropdown. These are your existing Turf varieties, Products and Services, so set those up first. See [Turf Varieties](turf-varieties.md), [Products](products.md) and [Services](services.md).
- **Price** — the supplier's rate: Unit Price (ex-GST and inc-GST), or Price / SQM on the Turf tab.
- Sawfish Item Code and Sawfish Account Code — the accounting mapping for that line, so a PO generated from Turfware posts to the right item and account. *(PO generation is a feature coming soon.)*

Use Add item for more lines. Each item can be added once per supplier. On a supplier that's already saved, a line saves as soon as you pick its item.

!!! warning "Use expense codes"
    These are supplier expense lines, not revenue — so the Sawfish item and account codes should be expense codes, not your sales/income accounts.

### Installation tab

The Installation tab isn't a table. It holds the supplier's installation rates:

- **Installation min flat rate/sqm** — for orders below the minimum threshold.
- **Minimum threshold** — the m² where the standard rate takes over.
- **Standard installation rate/sqm** — for orders above the threshold.
- **Sawfish Item Code** and **Sawfish Account Code**.

These rates are recorded for reference; they aren't used to price orders.

The Installation supplier you set up here is the one you then select in an order's Installation section — see [Creating & Managing an Order](../../order-management/creating-and-managing-an-order.md). Only suppliers that are Active, have Installation ticked and aren't archived appear in that dropdown.

## Save

Click Save. The supplier is now available to attach to orders (and to future POs) for the categories you set up.

!!! tip "Set the catalogue up first"
    Because the tabs pull from your Turf, Products and Services, create those first — otherwise the dropdowns will be empty.

## Archiving

Retire a supplier you no longer use with the Archive button at the top of its form — it's hidden from the list and from the order's Supplier dropdown, but kept (not deleted). Flip Show Archived on the list to see archived suppliers, and Unarchive to bring one back. The Delete button removes the supplier completely.

The Suppliers list also has Turf, Products, Services and Installation filters, so you can show only the suppliers for one category.
