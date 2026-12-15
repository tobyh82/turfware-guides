---
title: "Delivery"
---

# Delivery

The Deliveries screen (Logistics → Deliveries) lists your deliveries for a date range. Switch between the Pending and Confirmed tabs. There is one row per turf line, with these columns: Order No., Delivery Date, Status, Customer, Delivery Address, Farm, Turf Type, SQM, # (pallet code), Pallet Count, Supply/Lay, Freight and Layer.

## Filters {#filters}

The two filters sit at the top right:

- **Delivery date** — the date range to list.
- **Freight** — show just one truck's deliveries.

![The Deliveries screen — the list and its filters](../../assets/delivery-list.png)

## Print and export {#print-and-export}

The **Print and export** menu shows once you've set a date range and the list has rows. It has two items.

### Deliveries — CSV {#export-to-csv}

A spreadsheet of the list downloads to your machine as a CSV file, with the same columns as the screen.

- The export uses only the date range and the Freight filter. It ignores the Pending/Confirmed tabs and the search box, so it holds every delivery line in the range.
- It isn't the file you send to your carrier. For the carrier's freight booking file, or a **per-carrier run sheet** (one row per leg, as Excel or PDF), use **Dockets and reports** on the [Routing](scheduling/how-to-use-the-routing-feature.md#dockets-and-reports) screen.

### Dockets — PDF {#print-dockets}

The delivery dockets for the date range are generated as a PDF, which opens in a new tab ready to print.

Only orders that are on a truck run in [Routing](scheduling/how-to-use-the-routing-feature.md) for that date range get a docket. An order that hasn't been put on a truck yet isn't included. To print one carrier's dockets for a day, with a warning about any order not yet on a truck, use **Day docket — PDF** on [Routing](scheduling/how-to-use-the-routing-feature.md#day-docket).
