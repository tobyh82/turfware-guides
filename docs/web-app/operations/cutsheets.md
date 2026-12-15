---
title: "Cutsheets"
---

# Cutsheets

The Cutsheet report is a printable list of what the harvest team needs to cut.

!!! note "Not the same as the Dashboard Cut Sheet"
    This is the Operations **report**. The Dashboard [Cut Sheet](../dashboard/cut-sheet.md) is the on-screen view of harvest progress. Same source, different job: this report goes by harvest date, and the dashboard by delivery date.

## Where to find it

Left-hand navigation → Operations → Cutsheets.

## Cut Sheet Summary

Across the top, a card for each turf variety in the range shows its order count and total SQM. Click a variety card to filter the list below to just that variety.

- The count on each card is the number of turf lines loaded in the list below (up to 100 a page), not every order in the range.
- A card turns orange while that variety is being harvested and green once it's all harvested.
- To clear a variety filter, reload the page.

## Filters

- **Harvest date** — the date (or range) to report on. It opens on tomorrow.
- **Farm** — optionally narrow to a single farm.
- **Search** — find a row by order number, customer, and so on.

## The list

Each row is one turf line on one order. Columns: Order no., Harvest Date, Delivery Date, Order Status, Customer, Delivery Address (the suburb), Variety, Farm, SQM, **Est. kg**, Pallets, **m² / pallet**, **Units** (for example *179 rolls*), **Units / pallet**, Pallet Type, Cutsheet notes and Pallet Code.

These columns come from the turf item's [Cutting settings](../turfware-setup/farm-settings/turf-varieties.md#4-cutting): the unit count is m² × units per m², the estimated weight is m² × weight per m², and the per-pallet figures divide those by the number of pallets. The table scrolls sideways inside its own frame on a narrow screen.

If **Show per-pallet split on cutsheets and labels** is off in [Company Information → Order Workflow](../turfware-setup/farm-setup/company-information.md#pallet-split), the list leaves out m² / pallet and Units / pallet, so the farm decides the split on the day. The PDF leaves out m² / pallet and Per pallet, and the Excel leaves out the same two columns.

You can change a line's **Farm** (pick from the dropdown) or **Pallet Code** straight from the table. A pallet code that's already used on another line in the list is rejected.

![The Operations Cutsheet — variety summary, harvest-date and farm filters, the list with Est. kg, m² / pallet, Units and Units / pallet, and the Dockets and labels menu open](../../assets/operations-cutsheet.png)

## Dockets and labels

The **Dockets and labels** button (top right, same date and farm filter as the list) appears once a harvest date is set, and opens three choices:

- **Farm cutsheet — PDF** — the printable cut sheet. One page per farm per harvest date, with your business name, address, ABN, phone and PDF logo at the top, a totals line (m², pallets, Est. kg) and the Turfware footer. Columns match the list: Order no., Turf, Qty (m²), m² / pallet, Qty (rolls/slabs), Per pallet, Pallets, Pallet type, Est. kg, Notes. A *Cut by* and *Date / time* sign-off line sits at the bottom.
- **Farm cutsheet — Excel** — the same rows as a workbook, one sheet per farm, with Customer, Delivery date and Pallet code added at the end. The file is named for the farm and date, for example `Farm_cutsheet_HomeFarmMiddle_16-10-2026.xlsx`. With no farm picked it reads `AllFarms`, and a range of dates reads like `16-10-2026_to_18-10-2026`.
- **Pallet labels — A5** — one A5 landscape label per pallet for every order in the list, in the same order as the cut sheet. A preview opens first; click **Download PDF** to get the PDF (`Pallet_labels_<date>.pdf`). Nothing is saved on the order.

!!! note "Screen and paperwork agree"
    All three use the **harvest date** you've filtered on — the same as the list — so what you see on screen is what prints. An order with no harvest date doesn't appear on any of them.

## Pallet labels {#pallet-labels}

Each label is for one pallet and is meant to be read by whoever is loading or receiving it. Here's one as it prints:

![A pallet label — deliver-to details on the left, pallet 1 of 4 with the turf and quantities on the right, the perishable notice and your contact number below](../../assets/op-pallet-label.png)

Reading it, from the top:

- **Carrier band** — the carrier's name across the top. It prints once the order is on a run. On a multi-leg delivery it lists each leg's carrier, joined by *c/o —*.
- **Deliver to** (left) — the customer's name and street, then the suburb in large capitals and the postcode on its own line, so the drop can be read from across the yard. Phone (the site contact's, or the customer's), delivery date and any delivery notes under **Comments** sit at the bottom of the panel.
- **Pallets** (right) — the pallet number in large type, for example *3 of 8*. Pallets are numbered across the whole order, so a part drop is obvious. Under it: the order number, the [pallet type](../turfware-setup/farm-settings/pallet-types.md) as *Pallet: Steel* when the order has one, and the turf.
- **This pallet** or **Order total** — depends on **Show per-pallet split on cutsheets and labels**:
    - On: *This pallet: 60 rolls · 27.5 m²*, the quantity on this pallet.
    - Off: *Order total: …*, the whole order. On an order with more than one turf, a *This turf: …* line comes first. The total shows rolls or slabs as well as m² only when **Show units and pallets on the invoice line** is on, every line has a count and all lines use the same unit. Otherwise it's m² only.
- **Multi-leg delivery** — each hand-over gets its own *Deliver to · leg 1 of 2* block above the final address: the depot name and address, the leg date and the carrier for that leg. The final address and its carrier follow. The address lines step down in size to make room. See [Multi-leg freight](../order-management/creating-and-managing-an-order.md#multi-leg-freight).
- **Forward to** — when the customer's own freight takes the turf on from the drop, the drop is the freight depot and a boxed *Forward to* block names the final customer. See [Forward to](../order-management/creating-and-managing-an-order.md#forward-to).
- **Notice** — a reminder that turf is perishable and must be laid immediately, and your contact number.

### Changing what's printed on the label

These things on the label come from your settings, under System Settings → [Company Information](../turfware-setup/farm-setup/company-information.md):

- **Your logo** — the **PDF Logo** under *Logo & Theme*, printed in the bottom corner. This is the same logo used on invoices and dockets.
- **Your name and number** — the **Display Name** and **Office / Main Phone Number** from *Company Details*, printed beside the logo as *Name · Phone*.
- **The Contact line** — the same **Office / Main Phone Number**, printed under the perishable notice as *Contact: …*, so whoever is handling the pallet knows who to ring.
- **Per-pallet or total** — **Show per-pallet split on cutsheets and labels** under *Order Workflow* (see [above](#pallet-labels)).
- **Rolls or slabs in the total** — **Show units and pallets on the invoice line** under *Pricing Settings*. It only matters when the split is off.

Everything else on the label comes from the order — the customer, address, date, carrier, pallet type, pallet count, turf and quantities — and can't be edited on the label itself; change it on the order and regenerate. The perishable notice and the *Generated by www.turfware.com.au* line are fixed.
