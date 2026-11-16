---
title: "Creating & Managing an Order"
---

# Creating & Managing an Order

The Order page is where an order is built, saved, moved through your workflow, and invoiced. It has four tabs — Order Summary, Timeline, Documents and Invoicing — and a Status control and ⋯ actions menu in the top right.

This guide follows the full flow: building the order on the Order Summary tab, saving it, moving it through the workflow, and the key actions.

![Order page — tabs, Status control, ⋯ menu and Customer Account Status](../../assets/order-page-header.png)

## The Order Summary tab

### Customer Account Status

Shows the customer's account position at a glance in four figures — Credit Limit, Balance (currently owing), Available (credit remaining) and Overdue — with a Utilisation bar showing how much of the credit limit is used, and a View Invoices in Customer link. It becomes active once a customer has been entered in Order Details (below).

### Order Details

- **Customer** — search across *all* customers in Turfware. The search returns the customer / business name and address, so you can tell two "John Smith"s apart. If the customer doesn’t exist yet, you can create a new Turfware customer directly from the order without leaving the page. And if they aren’t a Sawfish client yet, you can create/link that from here too, so their invoices sync to your accounts.

  Type a name that isn't already in Turfware and a Create new customer? option appears; click it to open the Create Customer form (email, name, segment, organisation type, contacts and billing/delivery addresses), then Save — the new customer is attached to the order.

  ![Typing a new name reveals the “Create new customer?” prompt](../../assets/order-create-customer-1.png)

  ![The Create Customer form opened from the order](../../assets/order-create-customer-2.png)

  If the customer you pick has overdue invoices, an **Outstanding Balance** popup shows how much is overdue before you carry on.
- **Segment & Sales Person** — if these are set on the customer's profile they're pre-filled; otherwise fill them in. Sales Person is required to save.
- **Sales Terms and contact number** — read-only, from the customer's record. Sales Terms shows *COD* if the customer has no terms.
- **Purchase Order #** — a free-text field. If you complete it, it becomes the reference field on the invoice, so the customer can match the invoice to their PO. If the customer supplied a PO document, attach it under the Documents tab for reference.
- **Market Channel** — set on the customer's record, not here (see [Adding a customer](../customers/adding-a-customer.md)). Existing orders keep the channel they had.
- **General Notes** — internal notes about the order.
- **Invoice Notes** — printed on the customer's invoice.
- **Payment Status** — shows whether the order is paid, and holds the Received Payment button (see [Recording a payment](#moving-the-order-through-the-workflow) below).

### Sale Type

How the order is fulfilled: Deliver, Pickup or In-Store Sale (only the types switched on in your Order Settings are offered). Choosing a type reveals the matching section.

=== "In-store sale"
    A walk-in sale of stock on hand — e.g. fertiliser off the shelf, turf on display. Choosing In-Store Sale sets the status to Confirmed and the date to today, and removes Installation and Services. The order saves straight to Confirmed and shows on [Orders Confirmed](orders-confirmed.md).

=== "Pickup"
    The order is collected at a location (set up in Farm Settings → Pick Up Locations). Depending on how that location is configured, the order may or may not enter your logistics flow.

    Selecting Pickup reveals the Pickup section — complete Contact Name, Contact Number, Pick Up Location, Pickup Time and Pickup Date. This generates the pickup on the Pickup list (Logistics → Pickups).

    ![Pickup Details — contact, pickup location, time and date](../../assets/order-pickup.png)

=== "Delivery"
    A Delivery date is required — the date the order is to be delivered. The Delivery section appears:

    - **Site Contact Name & Number** — important: the site contact receives an SMS with the delivery time once runs are locked in, and appears on the driver app for drivers to call if needed.
    - **Delivery Address** — click **Copy Customer Address** or enter it manually. It's linked to Google Maps — drag the pin to set the exact delivery location.
    - **Delivery Rates** — choose the **Delivery Method** (Freight, Postal Services or In person) and the **Freight Type**: *Standard Rate* (auto-filled from your Freight Rate settings in Farm Settings → Freight Rates, by postcode — the rate's name shows read-only), *Custom Rate* to set your own price, or *Free*. A custom rate of $0 won't save — choose Free instead. Use the Freight price toggle to show freight on the invoice as a flat rate or a $/m² rate.
    - **Postcode not in any freight zone** — if the delivery postcode isn't in any of your [freight zones](../turfware-setup/farm-settings/freight-rates.md), a **New Post Code** popup says so and offers two ways forward: choose a zone under **Add postcode … to Zone** to add the postcode to that zone on the spot (it then prices from that zone, on this order and future ones), or switch on **Use Custom Price** to price this order by hand. Then click **Add**.
    - **Delivery Notes** — a heads-up for the driver, e.g. *"Call Shawn on arrival, long driveway and he'll meet you out front."* Shows on the driver app.

    ![Delivery Address and Delivery Rates on the order](../../assets/order-delivery-address.png)

### Dates you can pick

- **Past dates are off.** In every date picker on the order — delivery, pickup, service (preparation) and harvest — days before today are greyed out and can't be chosen, and a note under the Delivery Date says *Only an administrator can pick a date before [today]*. Only Administrators (see [User Roles](../users/user-roles.md)) see the whole calendar and can back-date an order when they're fixing one — super users can't. Turfware checks this on save too, so it holds even if the calendar is bypassed; existing orders with past dates still open and save.
- **The harvest date fills in for you.** When you set or change the delivery date, the harvest date pre-fills to match the rule in [Company Information](../turfware-setup/farm-setup/company-information.md#order-workflow) — *Same as delivery date* or *Day prior to delivery date* — with a small note saying which. It's an ordinary field: change it if the cut is on another day, and a date you've typed by hand is never overwritten when the delivery date moves. The pre-fill won't land on a past day.

### Full delivery days

How full a day can get is set by **Blocking orders: what counts against capacity** in [Company Information](../turfware-setup/farm-setup/company-information.md#order-workflow); pallet spaces per day come from your carriers and trucks.

- **Pending and confirmed orders** (the usual setting): a day that can't fit this order's pallets is **struck through** in the Delivery Date calendar and can't be picked. The legend under the field reads *Struck-through days are full for this order's 8 pallets and cannot be picked. A manager can still book them.* Because the strike-through is for *this* order, a day with 3 spaces left is open to a 2-pallet order and struck for an 8-pallet one. If the order grows after the date was chosen, a red panel appears — *12/10/2026 is full: 55 of 50 pallet spaces. Confirmed 38 + Pending 9 + this order 8* — with the next day that has room. Pick another date.
- **Confirmed orders only**: full days stay selectable and the order saves as Pending. The block lands when the order is **confirmed**: *Manager permission required*, exactly like the farm cut-off.
- **Managers.** Administrators and super users can book a full day in either mode, but never silently: a **Manager permission required** popup shows the numbers and offers *Book it anyway* or *Pick another date*. Booking it anyway is logged on the order's Timeline as an admin override with your name.

### Multi-leg freight

A delivery can be booked as more than one leg — a farm truck to a transport company's depot, and that carrier to the customer — so each carrier sees only its own leg on the Scheduling board and the transport report. Switch on **Multi-leg freight** under Delivery Rates and the **Freight legs** panel appears.

- **Leg 1** — the collecting carrier. *From* is read-only: the farm (or farms) on the order's turf lines. *To* is the hand-over depot — the list offers each carrier that has a [depot](../turfware-setup/farm-settings/carrier-settings.md#depot) set up. Pick the leg's date and add notes for that leg.
- **Final** — the delivering carrier. *From* is the previous depot and *To* is the delivery address, both locked. Its date is **the order's delivery date** (marked *= order delivery date*) — change the delivery date and the final leg moves with it.
- **+ Add leg** inserts another hand-over before the final leg. Leg dates must run in order and can't be later than the delivery date.

![Freight legs — Leg 1 from the farm to a depot on its own date, and the Final leg from the depot to the customer, locked to the order delivery date](../../assets/order-freight-legs.png)

Freight pricing is unchanged — the Delivery Rates and freight price still price the delivery to the customer; legs are about routing. Switching **Multi-leg freight** off removes the legs and brings back the single Delivery Notes box. Pickup and in-store orders never show the panel.

Once legs are saved, the Order Summary's freight line reads *Freight · 2 legs*, every leg change is written to the Timeline (*Leg 1 changed: carrier X to Y; date 11/10 to 12/10*), and editing legs on a confirmed order asks you to confirm first. Each leg becomes its own locked tile on the [Scheduling board](../logistics/scheduling/how-to-use-the-scheduler.md#legs-on-the-board) and appears on that carrier's [transport report](../logistics/scheduling/how-to-use-the-routing-feature.md#dockets-and-reports).

### Products & Services

What's available here is set by System Settings → Company Information → [Order Settings](../turfware-setup/farm-setup/company-information.md#order-settings) — only the products and services you've enabled appear.

=== "Turf"
    A Harvest date is required — the date the turf appears in the Harvesting App to be cut for this order. **You usually won't need to type it**: when you set the delivery date, the harvest date fills in automatically — either the same day or the day before, whichever your business has chosen under System Settings → [Company Information → Order Workflow](../turfware-setup/farm-setup/company-information.md#order-workflow) (*Pre-fill harvest date*). A small note under the field shows which rule applied.

    It doesn't have to stay that way: change it if the cut is on another day (a Friday cut for a Monday delivery, say). A harvest date you've set by hand is kept even if the delivery date later moves, and the pre-fill never lands on a past day.

    Opens the Turf section, where you select the turf varieties for the order. Turfware handles multiple varieties per order — the workflow splits for the harvesters but the order always keeps one unique order number. For each variety, select the farm it's harvested from and the SQM; the rest pre-fills from your Turf settings and the customer's segment. Select the harvesting pallet type.

    Cut sheet notes — notes for the harvest team, e.g. *"display home order."*

    ![Turf lines and Harvesting — variety, farm, size, pallets, pallet type and cutsheet notes](../../assets/order-turf-harvesting.png)

=== "Product"
    Select the product, the stock location (if the product is linked to Shopify for inventory management) and the units. The rest pre-fills from the product's setup.

    Products and services sold by measure now accept **decimal units — up to two places** (e.g. 2.5), so you can order part-loads or fractional quantities; whole-unit items stay whole numbers, and every total recalculates to the cent.

    ![Products — product, stock location, units and price](../../assets/order-products.png)

=== "Installation"
    Pre-calculates from the laying rates on the customer's segment. You can also set a custom installation price. As with freight, choose how it appears on the invoice — flat rate or $/m².

    The key difference from other services: you select the installation **Supplier** (set up in Farm Settings → Suppliers), with **Supplier Notes** for them.

    ![Installation — rate, Total/$Sqm toggle and installation supplier](../../assets/order-installation.png)

=== "Services"
    Services you provide that may happen on a different date to the turf or product delivery — e.g. preparation or maintenance. Because of that, a service has its own date, which triggers its own workflow: setting a service date populates it on Operations → Preparation. Otherwise it works like a product, pulling from Farm Settings → Services.

### Order Summary

The order value, calculated line by line, replicating the invoice values. Apply a discount as a field on any line item — the same way Xero, MYOB and Shopify do it (e.g. 25% off a product). The discount shows on the invoice, so the customer can see it applied.

If **Lock Pricing Fields** is on in [Company Information](../turfware-setup/farm-setup/company-information.md#pricing-settings), only Administrators can change prices, rates, freight and installation prices or discounts on an order; for everyone else those fields are greyed out with the tooltip *Pricing locked by Administrator*.

![Order Summary — line-by-line category, quantity, unit price, discount, GST and totals](../../assets/order-summary-table.png)

## Saving the order

!!! warning "An order must be saved to be captured"
    Click Save changes. On save, the order defaults to Pending (an in-store sale saves as Confirmed). Pending orders don't appear in any workflow (harvest, delivery) yet.

## Moving the order through the workflow

To move an order into the workflow, change the order Status in the top-right of the order (Pending → Confirmed) and click Save changes. Only Administrators and super users can change the Status — it's greyed out for everyone else. Other users confirm an order by recording a payment (see *Recording a payment* below).

When an order is confirmed, two things happen automatically:

- **The invoice is raised.** If the order has no invoice yet, Turfware creates its Sawfish invoice as a Draft.
- **The order is locked.** Moving an order past Pending locks it (see [Flag or lock an order](#flag-or-lock-an-order)).

Depending on your admin settings, there may be a blocker. Confirming is also stopped if:

- **a turf line has no farm** — *Farm selection required*: pick a farm for each turf variety first;
- **the farm cut-off has passed** — only an Administrator can override it (super users can't);
- **the delivery day is full** — see [Full delivery days](#full-delivery-days).

!!! note "Require Payment Before Confirmation"
    Set under System Settings → Company Information → [Order Workflow](../turfware-setup/farm-setup/company-information.md#require-payment-before-confirmation). It's off until an administrator switches it on. When enabled, it's a hard-stop preventing Pending → Confirmed unless payment criteria are met — protecting you from harvesting turf for orders that won't be paid.

    An order may be confirmed when any of these is true:

    - the order is marked Paid, or
    - a payment has been recorded via Receive Payment (Manual), or
    - the customer has active Account Terms *and* the order is within their credit limit (total outstanding invoices &lt; credit limit).

    Administrator override — only an Administrator can force-confirm an unpaid order. This triggers an *"Order Not Paid"* confirmation popup, and the override is recorded in the order Timeline.

!!! tip "Recording a payment"
    Any user or super-user can record a payment on an order at any time via the Received Payment button (under *Payment Status*) — there's no cut-off-time restriction, so you don't need manager permission. Enter the payment method, date, reference and any notes. Recording a payment sets the order to Confirmed — even an order that's already further along (Harvested, RTD, Picked up or Delivered) goes back to Confirmed, so check the status afterwards. It's how you log payments taken outside Sawfish — e.g. cash or bank transfer. The button disappears once the order is Paid or a manual payment has been recorded.

### Mark as lost

If an order isn't going ahead, an Administrator or super user changes its Status to **Lost** and clicks Save changes — it's closed and archived but kept for reporting and marketing. See [Lost](lost.md).

## Order actions (the ⋯ menu)

The key actions live in the ⋯ menu in the top-right of the order: Send (or Resend) Confirmation, Put on Hold / Remove from Hold, Generate Invoice, Send Deposit Invoice, Send Final Invoice and Delete order. Each one only shows when it applies, as described below. On a quote, the menu holds Send Deposit Invoice only.

### Send confirmation

Shown on orders from Pending through to Delivered — not on Quote Accepted or Lost orders, and not if the Order Confirmation template is switched off. Sends an email confirmation of the order to the customer. We recommend sending it — it provides a validation of the order confirmation. It uses the *Order Confirmation – delivery* or *Order Confirmation – pick up* template, which you can customise under [Notifications](../notifications/index.md#orders). A popup appears, pre-filled with that order's information; add email addresses and adjust the wording to suit. Once sent, the menu item reads **Resend Confirmation** and the send is written to the Timeline.

!!! note "Two different confirmations"
    Customers can get two confirmations, and neither goes automatically — someone sends each one.

    - **Order confirmation** (this one) — confirms the order itself: what's coming and the date. Sent from the order's ⋯ menu.
    - **Delivery confirmation** — tells the customer their delivery window once the order is on a truck. Sent per truck from [Routing](../logistics/scheduling/how-to-use-the-routing-feature.md#tell-customers-their-delivery-window), so every customer on that run gets theirs at once.

![Confirm Order — email recipients, subject and body before sending](../../assets/order-send-confirmation.png)

### Put on hold

Takes the order out of the workflow, saves all its information, and stores it on its own list (Orders → On Hold) to come back to. Typically used for rain delays, site delays, etc. — the order may even be paid, but is on hold operationally.

On hold is a flag on the order, not a status — the order keeps whatever status it had. Putting an order on hold:

- removes it from the Scheduling board (its scheduled items are deleted, so it will need scheduling again);
- blanks the delivery or pickup date on the order and greys it out while it's held;
- sends the customer the *On Hold Orders* email/SMS, if that [notification](../notifications/index.md) is switched on.

While an order is on hold, an orange pause icon shows beside the lock icon (hover over it for *Order is on hold*), so it's clear at a glance.

When it's ready, choose **Remove from Hold** in the ⋯ menu. The order keeps its status, and its delivery date is set to tomorrow — so update the harvest and delivery dates straight away. Changing the Status to Pending, Confirmed or Lost also takes an order off hold.

### Generate invoice

Shown only when the order has no invoice yet and no deposit has been taken. Because confirming an order raises its invoice automatically, you'll mostly use this to invoice before confirming, or when an order has no invoice (for example after one was voided).

Generate and send the customer's invoice. There are three decisions:

1. **Invoice date** — defaults to today's date; adjust if required.
2. **Due date** — auto-populates from the customer's payment terms. No terms → due date = invoice date; 14-day terms → due date = invoice date + 14. You can also set it manually.
3. **Generation option** — Draft, Approve Only, or Approve & Send (matching Sawfish). Only Approve & Send emails the invoice to the customer now. Draft and Approve Only generate the invoice without sending — send it later from the Invoicing tab, where you can also view and print it.

![Generate invoice — invoice date, due date, and Draft / Approve Only / Approve & Send](../../assets/order-generate-invoice.png)

![Invoicing tab — Sawfish status, invoice status, amounts, and Resend / View / Print](../../assets/order-invoicing-tab.png)

!!! tip "Where invoices live"
    Every invoice for an order is listed on its Invoicing tab, with columns Invoice #, Sawfish Status, Invoice Status, Paid At, Amount Paid, Amount Due and Action. The main action button reads **Approve and Send** on a draft, **Send** if the invoice hasn't gone out, or **Resend** if it has; a paid invoice shows only View Invoice and Print. The button's menu also offers Tap to Pay (on sent invoices) and Void Invoice (only once the order is Lost). A **Link Sawfish Invoice** button sits at the top of the tab.


A **Template** picker on the Generate Invoice dialog lets you choose which Sawfish invoice template the invoice uses (default: *Organisation default template*). It lists your Sawfish templates grouped by layout — Detailed, Simple or Consolidated — and the same choice is offered when you [send a quote](quotes.md#send-a-quote), so the quote the customer saw and the invoice they receive match. Then choose **Draft Invoice**, **Approve Only** or **Approve and Send**.

**Link an existing Sawfish invoice.** If an invoice for this order was raised directly in Sawfish — a deposit or completion invoice done by hand — the order shows *No Invoice Created*. Click **Link Sawfish Invoice** and search by invoice number, reference or client name to attach it. Turfware keeps a nightly snapshot of Sawfish invoices that aren't linked to any order, so the one you want is there to pick. Once linked it behaves like an invoice Turfware generated: it's on the customer's Billing tab and in their balance.

### Send deposit invoice

Raises a deposit invoice for part of the order before the job goes ahead. It's offered on a Quote, Quote Accepted or Pending order that has no invoice yet. Set the **Deposit %** (the estimated deposit, inc GST, shows beside it), the invoice and due dates and the Template, then choose Draft Invoice, Approve Only or Approve and Send. The balance is invoiced later with Send Final Invoice. See also [Quotes → Deposit + final invoice](quotes.md#deposit-final-invoice-splitting-the-invoice).

### Send final invoice

Shown once a deposited order is confirmed (or further along) and has fewer than two invoices. It raises the balance invoice, with the deposit already deducted, and emails it to the customer.

### Delete order

Deletes the order. If any of its invoices has a payment against it, the order can't be deleted — void that invoice in Sawfish first. If it has open, unpaid Sawfish invoices, Turfware lists them and voids them when you confirm the delete.

## Flag or lock an order

Two controls sit beside the order number at the top of the order:

- **Flag** — click the flag icon to flag the order for attention (for example, something needs checking before it proceeds).
- **Lock** — the lock icon freezes the order so key details can't be changed by accident. It shows on saved orders only, never on quotes, and an order locks itself automatically when it's confirmed. While an order is locked, these are disabled: customer, segment, sales person, services, pallet type, purchase order, delivery location, freight price and deliveries, the installation price, and every turf, product and service line (variety, farm, size and price) along with the Products/Services ticks. The installation Supplier stays editable. Click the icon again to unlock and edit — on a paid order, only an Administrator or super user can unlock it.


!!! tip "Looking for the proof of delivery?"
    Once a driver has marked the order delivered, the delivery photo and the customer's signature are on the **Documents** tab (listed as *delivery_verification* and *delivery_signature*), and the status at the top right reads **Delivered**. See [what happens when an order is marked delivered](../../delivery-app/delivering-an-order.md#what-happens-when-you-mark-it-delivered).

## The Timeline tab

The Timeline tracks every change to the order — what changed, who changed it, and when. Open it from the order's Timeline tab. It has two sections you can expand or collapse:

- **Communication History** — emails and messages sent about the order, such as confirmations.
- **Order Activity** — changes to the order itself.

Each section lists entries with the same columns:

- **#** — the entry's reference number.
- **Event** — what happened or changed.
- **User** — who did it, or System for an automated update.
- **Date** — when it happened.

Administrator overrides — like force-confirming an unpaid order — are recorded here too.

## The Documents tab

Store files against the order — purchase orders, site plans, anything relevant. Open the Documents tab, click Upload (top right), choose the document type and file, and upload. All the order's documents are listed on this tab.

This is also where the **proof of delivery** lands. When the driver marks the order delivered in the [Delivery App](../../delivery-app/delivering-an-order.md#what-happens-when-you-mark-it-delivered), the delivery photo and the customer's signature are attached here automatically — listed as *delivery_verification* and *delivery_signature* with the time they were captured. Click **View** to open either.

When you upload, you'll see an **Attached in Invoice** checkbox.

!!! tip "Send a document with the invoice"
    Tick **Attached in Invoice** and that file is sent to the customer together with their invoice — no need to email it separately. Ideal for site plans, compliance or warranty certificates, delivery dockets, or a signed copy of the quote. It's sent once, with the invoice; leave the box unticked to keep a file on the order for your own reference only.
