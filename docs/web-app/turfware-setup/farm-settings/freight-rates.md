---
title: "Freight Rate"
---

# Freight Rate

Freight Rates are your delivery zones and their prices. You define each zone by the postcodes it covers. Turfware reads the postcode from the order's delivery address, and when that postcode is in a zone, it auto-fills the freight price on the order.

## Where to find it

Left-hand navigation → Farm Settings → Freight Rate. The list is headed Freight Rates. Click Create Freight Rate to add a zone, or click a row to edit.

## Zone details

- **Name** — the zone name, e.g. *North Brisbane*.
- **Postcodes** — the postcodes this zone covers, added as chips. Click + Add Postcode and type one postcode, or paste a list separated by commas or new lines. This is how Turfware matches a delivery address to the zone. Keep each postcode in one zone only: if a postcode is in two zones, Turfware uses the first one it finds.
- **Freight Pricing Mode** — price the zone Per Square Metre ($/sqm) or Per pallet ($/Pallet).

## Segment rates

Set the price for each [segment](segment.md) (Retail, Trade, Resellers, Wholesale…). Each segment has:

- a **$/sqm** rate (**$/Pallet** in Per pallet mode), and
- **Flat Rate Tiers** — a flat freight price by order-size band (e.g. 0–2000 m² = $200, 2000–50000 m² = $280). Each band has a **Flat Rate**, **Flat Rate Min Sqm** and **Flat Rate Max Sqm** (Min Pallet and Max Pallet in Per pallet mode). Click Add another flat rate for more bands.

Above the highest band, the freight is the order's m² × the $/sqm rate (or pallets × the $/Pallet rate).

To change a segment's rates, edit the figures in the segment table and click Save. On an order, the matching zone plus the customer's segment set the Delivery Rates, which you can still override per order. If the customer has their own freight rate set, it's used instead of the zone's segment rate.

## Postcodes that aren't in a zone

If an order's delivery postcode isn't in any zone, the order form prompts you to add it to a zone there and then, or to use a custom price. See [Sale Type](../../order-management/creating-and-managing-an-order.md#sale-type) on the order page.

## Archiving

Turn on the **Archive** switch on a zone to retire it. Archived zones aren't used on orders. The **Delete** button at the top of the form removes the zone completely.

![Freight Rate — zone, postcodes, pricing mode and per-segment rates](../../../assets/fs-freight-rate.png)
