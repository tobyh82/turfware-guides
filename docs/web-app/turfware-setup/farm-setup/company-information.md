---
title: "Company Information"
---

# Company Information

Company Information (headed Company settings in the app) is your central control panel — your business details plus the settings that govern the order workflow, pricing, invoicing, accounting mapping, notifications and branding. Each setting is a section below; change what you need and click Save changes (top right).

## Where to find it

Left-hand navigation → System Settings → Company Information.

## Company Details

- **Company Name and Display Name** — your legal name and the name shown to customers.
- ABN, Main company email, and Office / Main Phone Number. The main email and phone are also used as the **sender contact** on the freight booking CSV from Logistics → Routing → [Dockets and reports](../../logistics/scheduling/how-to-use-the-routing-feature.md#dockets-and-reports), so keep them current.
- **Business Address and Postal Address** — select from the dropdown so they geocode; tick Same as business address to reuse the one address.
- **Deposit Payment Sawfish Account Code** — the account that deposits post to when you split an invoice into a deposit + final (see [Quotes](../../order-management/quotes.md)). It's also the account for the "Less deposit" credit on the final invoice, and it must be set before you can raise a deposit invoice from the order screen (on a quote or pending order) — without it, Turfware refuses the deposit invoice.

![Company settings — Company Details, Sending Invoice Automation and List View Default Date, Farm Details with the Cutting-style notice, and the Order Workflow card with Pre-fill harvest date and Blocking orders](../../../assets/ss-company-details.png)

## Sending Invoice Automation

Turfware can automatically send invoices for confirmed orders around their delivery date, so you don't have to send each one by hand.

1. Toggle Sending Invoice Automation Activate ON.
2. Set the timing — whether the invoice sends Before or After the delivery date, the number of days, and the time of day the automation runs.
3. Click Save changes.

Once a day, at the set time, Turfware looks at the confirmed orders with a matching delivery date and emails each one the invoice it still owes:

- **An order with no invoice yet** gets one, and it's sent. If the order only has a deposit invoice, the new invoice takes off what the deposit billed.
- **An order with an unpaid invoice** gets its latest unpaid invoice emailed, even if it was emailed before. If nothing has been paid on it yet, it's updated to match the order first.
- **Paid and voided invoices** are never sent again. If every invoice on the order is paid, nothing is sent. If the order has gone up since, raise the difference yourself with Send Balance Invoice (see [Changing a paid order](../../../payments-accounting/changing-a-paid-order.md#balance-invoice)).

Some more things to know:

- **Send today's invoices** — set the number of days to 0 to send invoices for today's deliveries.
- **Pre-requisites** — make sure your Sawfish item and account codes are set on your turf, products and services first, so invoices can generate.
- **Customer email** — a customer with no email on their Sawfish contact isn't sent the invoice. Send it from Sawfish instead.

## List View Default Date

Sets the date range your list screens open on, relative to today:

- **Starts with current day [+/-]** — how many days before or after today the default range begins.
- **Ends with current day [+/-]** — how many days after or before today it ends.

For example, starts −1 and ends +1 opens your lists showing yesterday through tomorrow. Set it to match how far ahead or behind your team usually works.

## Farm Details

- Home Farm Address — tick Same as business address to reuse it.
- Cutting style — unit (roll or slab), units per m², SQM per pallet and weight are set on each turf item: see [Turf](../farm-settings/turf-varieties.md#4-cutting). The company-wide value is kept only as a fallback for varieties that haven't been given their own.
- **Automatic Pallet Codeing** (spelt that way in the app) — Activate to auto-assign pallet codes, and choose the Pallet Code System: Numeric *1, 2, 3, 4* (the default) or Alphabetical *A, B, C*.

## Order Workflow {#order-workflow}

- **Pre-fill harvest date** — *Same as delivery date* or *Day prior to delivery date*. When a delivery date is set on an order, the harvest date fills in to match this rule, with a note under it saying which. It's a normal field — anyone can change it — but a harvest date typed by hand is only kept until the delivery date changes: every change of delivery date fills the harvest date to this rule again, replacing the hand-typed one. If *Day prior* would land in the past, it fills as today for staff who can't set past dates. Changing this setting affects new pre-fills only, not existing orders.

### Delivery capacity {#delivery-capacity}

Four settings decide when a delivery day is full on the order form. Pallet spaces per day come from each carrier and truck in [Carrier Settings](../farm-settings/carrier-settings.md), [Truck Overrides](../farm-settings/carrier-settings.md#truck-overrides) included, as the [Planner](../../dashboard/planner.md) shows them. Only deliveries, and pickups that need freight, take truck space. A day with no pallet spaces set up is never full, but a day that truck overrides brought down to 0 is.

- **Blocking orders: what counts against capacity**
    - *Confirmed orders only* — a pending order takes no space, so anyone can save one on a full day. The block lands when the order is confirmed: only an Admin or Super User can confirm it onto a full day, the same as the farm cut-off, and no one can if **Nobody books over capacity** is on.
    - *Pending and confirmed orders* — a pending order takes a space the moment it's saved, so full days are closed at the point of picking the date: struck through in the calendar and can't be chosen. An Admin or Super User can still book them, unless **Nobody books over capacity** is on. The override is logged against the order as *Admin override: capacity*.
- **Count capacity**
    - *For the whole day (all carriers)* — every carrier's spaces against every order, as the Planner's *All farm groups* shows them. This is the default.
    - *Per farm group* — each farm group's carriers are a separate pool, checked against the order lines whose turf comes from that group's farms. One group can be full while another has room. Turf with no farm, or from a farm with no group, counts against carriers with no group. See [Capacity per farm group](../farm-settings/farm-groups.md#capacity-per-farm-group).
- **Block bookings when drops are full** — off by default. Off: only pallet spaces block a booking, and drops are enforced later on the Routing board. On: a day is also full on the order form when its drops are used up. Each order counts as one drop. The same people can override it.
- **Nobody books over capacity** — off by default. Off: administrators and super users can book a full day, and it's logged. On: no one can, administrators and super users included. The order form shows the next day with room, and you pick another date.

A payment recorded on a pending order is always taken, but it doesn't confirm the order onto a full day or past its farm group's cut-off. The order stays Pending, a *Payment taken* message says why, and a manager confirms it later. See [Recording payments](../../../payments-accounting/recording-payments.md).

See [Full delivery days](../../order-management/creating-and-managing-an-order.md#full-delivery-days) for what the order screen shows.

![Order Workflow — Count capacity, Block bookings when drops are full, Nobody books over capacity, Show per-pallet split on cutsheets and labels, and Require Payment Before Confirmation](../../../assets/ss-company-order-workflow.png)

### Show per-pallet split on cutsheets and labels {#pallet-split}

On by default.

- **On** — the cut sheet shows m² and rolls or slabs per pallet, and each pallet label shows *This pallet: 55 slabs · 27.5 m²*.
- **Off** — the farm decides the split on the day. The cut sheet keeps the totals, pallets and Est. kg, and each label shows the order total.

See [Pallet labels](../../operations/cutsheets.md#pallet-labels).

### Require Payment Before Confirmation

Controls whether an order can be confirmed before it's paid — an important control for protecting the farm from harvesting turf for orders that won't be paid.

- **Require Payment Before Confirmation** — Activate to hard-stop an order moving Pending → Confirmed unless payment criteria are met. An order may be confirmed when *any* of these is true: it's marked Paid; a payment is recorded via Receive Payment (Manual); or the customer has active Account Terms *and* the order is within their credit limit (total outstanding invoices &lt; credit limit). Account terms and credit limits come from the customer's record in Sawfish: set them there, not in Turfware.
- **Administrator Override** — only an Administrator can force-confirm an unpaid order; this triggers an *"Order Not Paid"* popup, and the override is logged against the order with the administrator's name.

## Pricing Settings

- **Price Input Settings** — whether the rates you enter are Inclusive of GST (rates already include GST) or Exclusive of GST (GST added on top by the system). This is chosen once when your company settings are first set up; after that it's greyed out and can't be changed.
- **Lock Pricing Fields** — when enabled, only Administrators can edit pricing on orders.
- **Show units and pallets on the invoice line** — when enabled, each turf line on the Sawfish invoice gets a second line under the turf name, for example *715 slabs on 8 pallets · 500 m²*. Off by default.

![Pricing Settings — Inclusive or Exclusive of GST, Lock Pricing Fields — and Logo & Theme](../../../assets/ss-company-workflow.png)

## Logo & Theme

- Upload your Site Logo, PDF Logo and Favicon (square). The PDF Logo prints on dockets, cut sheets, transport and schedule reports, the quote acceptance page and [pallet labels](../../operations/cutsheets.md#changing-whats-printed-on-the-label), alongside your Display Name and Office / Main Phone Number.
- **Set your Colours** — Primary, Secondary, Menu Background, Menu Hover, Menu Active and Button.

## Notifications

- **Delivery Time-Range Communications** — the delivery window told to customers: N hours before to N hours after the scheduled delivery time. An Earliest delivery time communicated can override the start — e.g. a 7:00am delivery with a 2-hour buffer would read *5–9am*, but an earliest time of 6:00am makes it *6–9am*. The window goes out when you [send the delivery confirmation from Routing](../../logistics/scheduling/how-to-use-the-routing-feature.md#tell-customers-their-delivery-window).
- Default Email and Phone for System Notifications — the Admin, Accounts, Reply-to and Test email addresses and phone numbers that system notifications use.
    - **Admin email and phone** — fill `[ADMIN_EMAIL]` and `[ADMIN_PHONE_NUMBER]` in the footer of your shared [email design](../../notifications/editing-a-notification.md#branding).
    - **Accounts email and phone** — fill the `[ACCOUNTS_EMAIL]` and `[ACCOUNTS_PHONE]` [variables](../../notifications/variables.md).
    - **Testing email and phone** — receive every notification whose status is set to *Testing*, instead of the real recipient (see [Editing a notification](../../notifications/editing-a-notification.md#configuration)).

![Notifications — Delivery Time-Range Communications and the default Admin, Accounts, Reply-To and Test contacts](../../../assets/ss-company-notifications.png)

## Order Settings

Controls which products and services appear when creating orders, and how installation charges map to your accounts. Each offering has an On / Off switch, and all are On to start with.

### Order / Quote — Products & Services

Toggle which offerings appear on orders and quotes. Turf, Products and Services are set up at the item level in Farm Settings; Installation is order-level only. Switching Turf, Products or Services off also hides its page from the Farm Settings menu.

- **Turf** — turf varieties, paddocks and the harvest workflow — the core offering for turf farms. (Set up in [Farm Settings → Turf](../farm-settings/turf-varieties.md).)
- **Products** — physical stock items sold alongside or instead of turf (fertiliser, levies, accessories). (Set up in [Products](../farm-settings/products.md).)
- **Installation** — turf laying / installation as a line item on orders. There's no Farm Settings page — it's order-level only, and its accounting is mapped below.
- **Services** — service offerings (e.g. maintenance, call-outs). Account mapping is configured on each service in [Farm Settings → Services](../farm-settings/services.md).

### Installation account mapping

A chart-of-account line for installation, so charges map to invoices via Sawfish. Set the Sawfish Account Code and Sawfish Item (e.g. *203 – Installation Sales* and *105 – Turf Laying*).

## Delivery / Freight

*(Admin only.)* This card sits below Order Settings. It sets how delivery & freight charges map to invoices via Sawfish — lifted out of the old Chart of Accounts window so it lives in one place. Set the Sawfish Account Code and Sawfish Item (e.g. *202 – Freight Sales* and *100 – Turf Delivery*).

![Order Settings — Turf, Products, Installation and Services toggles with the Installation account mapping; Delivery / Freight account mapping; Google Review URL](../../../assets/ss-order-settings.png)

!!! note "Ties into the order page"
    What you enable here is exactly what shows in the Products & Services section when [creating an order](../../order-management/creating-and-managing-an-order.md).

## Miscellaneous

- **Google Review URL** — the link used to invite customers to leave a Google review.
