---
title: "What goes on the invoice"
---

# What goes on the invoice

When Turfware raises an invoice for an order, it builds the invoice line by line from the order and sends it to Sawfish. This page shows exactly which field ends up where — so you know what the customer will read, and which record to fix if a line looks wrong.

## The invoice header

| On the invoice | Comes from |
| --- | --- |
| Template | The Sawfish invoice template chosen on [Generate invoice](../web-app/order-management/creating-and-managing-an-order.md#generate-invoice) or when the quote was sent; otherwise your organisation default |
| Invoice number | The order number plus 50,000 — order 1234 is invoice 51234. A deposit invoice adds *-D* (51234-D). Any later invoice on the same order, such as a [balance invoice](changing-a-paid-order.md#balance-invoice), adds *-2*, then *-3*, and so on (51234-2). Voided invoices still count, so a number is never used twice. The same happens if an invoice linked to the order already holds the plain number (for example one raised directly in Sawfish or your accounting system) |
| Reference | The customer's PO number if one was entered on the order, otherwise the order number |
| Invoice date | The day the invoice is raised, unless a custom issue date is chosen |
| Due date | The customer's sales terms, read from their Sawfish client (see [Due dates](#due-dates)), unless a custom due date is chosen |
| GST | Lines are tax-inclusive or tax-exclusive according to the order's *rate includes GST* setting |
| Tracking category | The order's Segment (copied from the customer when the order is created), on each turf line |

## The lines, in the order they appear

**1. Turf — one line per turf item on the order.**

- **Description** — the variety's **Full Name** (Short Name if blank; *N/A* if the variety can't be found). By default that's all the description holds.
- **Units and pallets (optional)** — switch on *Show units and pallets on the invoice line* under [Pricing Settings](../web-app/turfware-setup/farm-setup/company-information.md#pricing-settings) in Company Information to add a second line with the count and area: *715 rolls on 8 pallets · 500 m²*. The unit word comes from the variety's [Cutting unit](../web-app/turfware-setup/farm-settings/turf-varieties.md#4-cutting). If the line has no unit count, only the pallets show (*8 pallets · 500 m²*); if it has no pallets, only the units show; if it has neither, the description is the name alone.
- **Quantity** — the line's square metres. **Unit price** — the line's rate. So a line reads, for example, *Sir Walter DNA Certified Buffalo Grass · 500 m² · $12.32*.
- **Discount** — the line's own percentage or dollar discount, if any.

**2. Products and services — one line per item.** Products and services are the same kind of record in Turfware, and they invoice the same way.

- **Description** — the item's **Full Name** (Short Name if the Full Name is blank; *N/A* if the item can't be found).
- **Quantity** — the quantity ordered. **Unit price** — the line's rate. **Discount** — the line's own discount.

**3. Freight** — only when the order has a freight price. The line reads *Freight Cost*. If freight is shown as a total, it's one line at the total; if shown per square metre, it's the freight quantity at the per-m² rate. The order's freight discount applies.

**4. Laying** — only when the order includes Preparation or Installation and has a laying price. The line reads *Laying Cost*, shown as a total or per m² the same way as freight, with the order's laying discount.

**5. Pickup** — only for pickup orders where the pickup location has a rate. The line reads *Pickup Cost*, one unit at the location's rate, with the order's pickup discount.

**6. Delivery details** — a description-only line: the delivery date and the delivery address, for example *14/10/2026 - 12 Sample Street, Brisbane QLD 4000 Australia*. For a pickup order it reads *Pick up location:* followed by the location's name and address, with the pickup date.

**7. Invoice notes** — a description-only line carrying the order's Invoice Notes, if any were entered.

**Less deposit Paid** — on the final invoice of an order that had a deposit invoice, only. A line reading *Less deposit Paid*, quantity 1, at the deposit amount as a negative, posted to the Deposit Payment Account Code, so the final invoice charges only the balance.

<span id="balance-invoice-lines"></span>**Less invoice {number}** — on a balance invoice only. One line for each earlier invoice on the order, oldest first, reading for example *Less invoice 51234*, quantity 1, at minus what that invoice billed, posted to the Deposit Payment Account Code. A deposit invoice is taken off as *Less deposit Paid* instead.

So a balance invoice lists the whole order as it is now, then takes off everything already invoiced, and charges only the difference. See [Changing a paid order](changing-a-paid-order.md#balance-invoice). If an earlier invoice on the order has no lines stored in Turfware (for example one linked from Sawfish), Turfware can't work out the balance and refuses with "An invoice on this order has no line items in Turfware; raise the balance in Sawfish."

!!! note "Freight, laying and pickup always print those fixed names"
    The words *Freight Cost*, *Laying Cost* and *Pickup Cost* are fixed. Naming a service in Farm Settings does not change them — those lines come from the freight, laying and pickup settings on the order, not from a service record.

## Which accounting codes each line posts to

Every line carries a Sawfish item code and account code. Turfware resolves them in a fixed order and uses the first one it finds.

| Line | 1st | 2nd | 3rd |
| --- | --- | --- | --- |
| Turf | The supplier's per-turf override (set on the [supplier](../web-app/turfware-setup/farm-settings/suppliers.md)) | The variety's own Sawfish Item Code and Account Code ([Turf](../web-app/turfware-setup/farm-settings/turf-varieties.md)) | The supplier's default codes |
| Product or service | The supplier's per-item override | The item's own Sawfish codes ([Products](../web-app/turfware-setup/farm-settings/products.md), [Services](../web-app/turfware-setup/farm-settings/services.md)) | The supplier's default codes |
| Freight and pickup | The delivery mapping in Order Settings ([Company Information](../web-app/turfware-setup/farm-setup/company-information.md)) | The Chart of Accounts freight/service mapping | — |
| Laying | The installer's installation item and account | The installer's Chart of Accounts mapping | The installation mapping in Order Settings, then a legacy fallback item code (105) |

If a turf, product or service has no Sawfish codes of its own and the supplier has none either, the invoice can't be generated — which is why those fields are marked *required for invoicing* on each record.

## The deposit invoice {#the-deposit-invoice}

A deposit invoice is numbered with *-D* on the end of the order's invoice number (for example 51234-D). It has a single line, quantity 1, posted to the Deposit Payment Account Code set in [Company Information](../web-app/turfware-setup/farm-setup/company-information.md). The line's description lists the order's service type (for example *Delivery* or *Delivery and Installation*), then the Short Name of each product and service on the order, then *Total $X including GST*, then *Deposit Payment - X%*.

A deposit invoice is raised when the customer accepts a quote that asks for a deposit, or from the order screen with **Send Deposit Invoice** on a Quote, Quote Accepted or Pending order that has no invoice yet. For the steps, see [Deposit invoice](../web-app/order-management/creating-and-managing-an-order.md#deposit-invoice).

- While only the deposit is paid, the order shows **Partial**.
- If a deposit invoice is voided, the order no longer counts as deposited, so you can raise a new deposit invoice or a full invoice.
- The balance is invoiced later with **Send Balance Invoice** (see [Changing a paid order](changing-a-paid-order.md#pending-orders)), when you record a manual payment, or on its scheduled day if Sending Invoice Automation is on. That final invoice carries the *Less deposit Paid* line above.

## Due dates {#due-dates}

Sales terms are set on the customer's client in Sawfish, and Turfware only reads them (see [Customer summary](../web-app/customers/customer-summary.md#customer-details)). An invoice's due date follows them:

- **On Generate Invoice**, the due date starts at the customer's sales terms counted from the invoice date. You can change both dates before you save.
- **On an invoice Turfware raises itself** (when an order is confirmed, a balance invoice, or the invoice automation):
    - terms of 0 days after the invoice date, or no terms: due on the invoice date;
    - longer terms: counted from the delivery date, by the terms type (for example 30 days after a 22 December delivery is due 21 January).

When the invoice automation sends an invoice that already exists, it keeps the invoice's own dates.

## Where each name shows up

The three names on a turf variety, and the two on a product or service, each appear in different places. Use this to decide what to type in each field.

| Record | Field | Where it appears |
| --- | --- | --- |
| Turf | **Short Name** | Order screens (Orders, On Hold, Lost, Delivery list), quotes, the delivery docket and coversheet, the order PDF, and the Harvesting App cut sheet |
| Turf | **Abbreviation** | The web Cut Sheet dashboard, where space is tight |
| Turf | **Full Name** | The invoice, the customer's order confirmation email, and the customer's order view |
| Product / Service | **Short Name** | Order and quote screens, the order PDF, the delivery docket, the deposit invoice description, and the invoice if the Full Name is blank |
| Product / Service | **Full Name** | The invoice, and the customer's order confirmation email (shown after the Short Name, as *Short Name - Full Name*, when the two differ) |

So for turf, products and services alike, write the Short Name for staff and the Full Name for the customer — the Full Name is what the customer reads on the invoice.

See also [How the sync works](how-the-sync-works.md) for what happens after the invoice reaches Sawfish.
