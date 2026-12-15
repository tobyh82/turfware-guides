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
- **Payment Status** — shows whether the order is paid (for example PAID, UNPAID or PARTIAL), with *Paid $X · Owing $Y* under it once the order has an invoice. It holds the **Received Payment** button (see [Recording a payment](#recording-a-payment) below).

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
    - **Customer's own freight from this address** — switch this on when you deliver to a freight depot and the customer's own freight company takes the turf on from there. See [Customer's own freight from a depot](#forward-to).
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
- **Managers.** Administrators and super users can book a full day in either mode, but never silently: a **Manager permission required** popup shows the numbers and offers *Book it anyway* or *Pick another date*. Booking it anyway is logged against the order as a manager override, with your name.
- **Nobody books over capacity.** If this setting is on in Company Information, no one can book a full day, administrators included. The popup then only offers to pick another date.

Two more settings in [Company Information](../turfware-setup/farm-setup/company-information.md#order-workflow) change what "full" means:

- **Count capacity** — *For the whole day (all carriers)*, or *Per farm group*. Per farm group, each farm group's carriers are their own pool, and the order is checked only against the pools its turf lines come from. The message names the pool: *10/12/2026 is full: 34 of 30 pallet spaces (Riverside). Confirmed 28 + this order 6.* Turf with no farm, or from a farm with no group, counts against carriers with no group.
- **Block bookings when drops are full** — when on, a day is also full once its drops are used up. The order counts as one drop: *12/10/2026 is full. 3 of 2 drops once this order is added.*

### Multi-leg freight

A delivery can be booked as more than one leg — a farm truck to a transport company's depot, and that carrier to the customer — so each carrier sees only its own leg on the Scheduling board and the transport report. Switch on **Multi-leg freight** under Delivery Rates and the **Freight legs** panel appears.

- **Leg 1** — the collecting carrier. *From* is read-only: the farm (or farms) on the order's turf lines. *To* is the hand-over depot — the list offers each carrier that has a [depot](../turfware-setup/farm-settings/carrier-settings.md#depot) set up. Pick the leg's date and add notes for that leg.
- **Final** — the delivering carrier. *From* is the previous depot and *To* is the delivery address, both locked. Its date is **the order's delivery date** (marked *= order delivery date*) — change the delivery date and the final leg moves with it.
- **+ Add leg** inserts another hand-over before the final leg. Leg dates must run in order and can't be later than the delivery date.

![Freight legs — Leg 1 from the farm to a depot on its own date, and the Final leg from the depot to the customer, locked to the order delivery date](../../assets/order-freight-legs.png)

Freight pricing is unchanged — the Delivery Rates and freight price still price the delivery to the customer; legs are about routing. Switching **Multi-leg freight** off removes the legs and brings back the single Delivery Notes box. Pickup and in-store orders never show the panel.

Once legs are saved, the Order Summary's freight line reads *Freight · 2 legs*, every leg change is written to the Timeline (*Leg 1 changed: carrier X to Y; date 11/10 to 12/10*), and editing legs on a confirmed order asks you to confirm first. Each leg becomes its own locked tile on the [Scheduling board](../logistics/scheduling/how-to-use-the-scheduler.md#legs-on-the-board) and appears on that carrier's [transport report](../logistics/scheduling/how-to-use-the-routing-feature.md#dockets-and-reports).

### Customer's own freight from a depot {#forward-to}

Some country customers book their own freight. You deliver to that freight company's depot, and their freight company takes the turf on from there. For this, use one ordinary delivery to the depot and record where the turf goes next. Don't use multi-leg freight: the customer's freight company isn't one of your carriers.

1. Put the depot's address in **Delivery Address**.
2. Under the map, switch on **Customer's own freight from this address**.
3. Fill in the fields:
    - **Freight company at this address** — the customer's freight company, for example *Border Express Wingfield*.
    - **Forward to (name)** — who the turf is finally for. Leave it blank to use the customer's name.
    - **Forward to (address)** — where the customer's freight takes it. It's required as soon as you fill in any of the other fields.
    - **Forward to (phone)** — optional. It must be a valid phone number.
4. Click **Save changes**.

Where it shows:

- **Pallet labels** — *Deliver to* names the freight company over the depot address. A boxed *Forward to · customer's own freight* panel shows the final name, address and phone.
- **Transport report** — the customer column shows the freight company, and a last column, *Forward to*, carries the final name, address and phone. This is in the CSV, Excel and PDF.

Nothing else changes. The driver's docket, the Delivery App and the customer's emails and texts treat it as a normal delivery to the depot address. When the driver marks the drop at the depot delivered, the order is Delivered.

The switch is hidden while **Multi-leg freight** is on, and switching Multi-leg freight on clears the forward-to fields. Switching it off also clears them.

![Customer's own freight from this address — the freight company, and who, where and which phone it is forwarded to](../../assets/order-forward-to.png)

### Products & Services

What's available here is set by System Settings → Company Information → [Order Settings](../turfware-setup/farm-setup/company-information.md#order-settings) — only the products and services you've enabled appear.

=== "Turf"
    A Harvest date is required — the date the turf appears in the Harvesting App to be cut for this order. **You usually won't need to type it**: when you set the delivery date, the harvest date fills in automatically — either the same day or the day before, whichever your business has chosen under System Settings → [Company Information → Order Workflow](../turfware-setup/farm-setup/company-information.md#order-workflow) (*Pre-fill harvest date*). A small note under the field shows which rule applied.

    It doesn't have to stay that way: change it if the cut is on another day (a Friday cut for a Monday delivery, say). A harvest date you've set by hand is kept even if the delivery date later moves, and the pre-fill never lands on a past day.

    Opens the Turf section, where you select the turf varieties for the order. Turfware handles multiple varieties per order — the workflow splits for the harvesters but the order always keeps one unique order number. For each variety, select the farm it's harvested from and the SQM; the rest pre-fills from your Turf settings and the customer's segment. Select the harvesting pallet type.

    If the turf has a default farm (set on the turf in Farm Settings), it fills in when you pick the variety, with the note *Default farm, filled in*. Change it if this cut comes from somewhere else. A farm already on a line is never changed.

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

### The same item on several lines {#same-item-several-lines}

You can add the same turf, product or service on more than one line, for example the same product at two prices, or one variety cut from two farms. Each line keeps its own quantity, price and discount. The Order Summary shows every line, the totals add them all up, and each line goes on the invoice as its own line. Deleting one of the lines removes only that line. This works the same on quotes.

![The same turf on two lines, each from a different farm](../../assets/order-same-item.png)

### Order Summary

The order value, calculated line by line, replicating the invoice values. Apply a discount as a field on any line item — the same way Xero, MYOB and Shopify do it (e.g. 25% off a product). The discount shows on the invoice, so the customer can see it applied.

If **Lock Pricing Fields** is on in [Company Information](../turfware-setup/farm-setup/company-information.md#pricing-settings), only Administrators can change prices, rates, freight and installation prices or discounts on an order; for everyone else those fields are greyed out with the tooltip *Pricing locked by Administrator*.

![Order Summary — line-by-line category, quantity, unit price, discount, GST and totals](../../assets/order-summary-table.png)

## Saving the order

!!! warning "An order must be saved to be captured"
    Click Save changes. On save, the order defaults to Pending (an in-store sale saves as Confirmed). Pending orders don't appear in any workflow (harvest, delivery) yet.

## Moving the order through the workflow

To move an order into the workflow, change the order Status in the top-right of the order (Pending → Confirmed) and click Save changes. Only Administrators and super users can change the Status — it's greyed out for everyone else. Other users confirm an order by recording a payment (see [Recording a payment](#recording-a-payment) below).

The Status list doesn't offer On loading bay or Quote Accepted: the Harvesting App and the customer's online acceptance set those.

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
    - a payment has been recorded with **Received Payment** (a part payment counts), or
    - the customer has active Account Terms *and* the order is within their credit limit (total outstanding invoices &lt; credit limit).

    Administrator override — only an Administrator can force-confirm an unpaid order. This triggers an *"Order Not Paid"* confirmation popup, and the override is logged against the order with their name.

### Status gates once harvested {#status-gates}

Once an order is Harvested, it only moves forward through the rest of the workflow (On loading bay, RTD, Delivered, Picked up). From Harvested or any later status:

- **Forward, or staying where it is** — allowed.
- **Lost** — allowed. An order can be marked Lost from any status.
- **One step back** — allowed, for example when a pallet was marked RTD too early. The step back from each status is:

    | From | Back to |
    |---|---|
    | On loading bay | Harvested |
    | RTD | On loading bay or Harvested |
    | Delivered | RTD |
    | Picked up | RTD or Delivered |

- **Further back** — Administrators only. That includes two steps back (Delivered → Harvested) and any move out of the workflow, such as back to Confirmed, Pending or Quote. Super users can't.

The Status list only offers the moves you're allowed to make. The rule holds however the status is changed, not just on this screen. If a blocked move is tried, a **Status change not allowed** popup explains it, for example *This order is Delivered. Once harvested, an order can't go back to Pending. Only an administrator can do that.*

### Recording a payment {#recording-a-payment}

Anyone with a User, super user or Administrator login can record a payment at any time with the **Received Payment** button under *Payment Status*. There's no cut-off-time restriction, so you don't need manager permission. It's how you log payments taken outside Sawfish, for example cash or bank transfer.

1. Click **Received Payment**. The **Payment Status Manual Change** popup opens.
2. Choose **Pay in full**, or **Part payment** and enter the amount (up to what's owing).
3. Enter the payment method, date, reference and any notes, and save.

What happens to the order's status:

- **An order that isn't confirmed yet** (for example Pending) is confirmed by the payment.
- **But not onto a full day or past the farm cut-off.** The payment is still taken, and the invoice raised for it stays, but the order keeps its status. A **Payment taken** popup says why, for example *Order not confirmed: 17/03/2027 is full: 116 of 104 pallet spaces (All farm groups). A manager must confirm it.* The same note goes on the Timeline. A manager then confirms the order; that doesn't raise a second invoice.
- **An order that's already Confirmed or further along, or Lost,** keeps its status.

The button disappears once the order is Paid or a payment has been recorded this way. If the order has more than one open invoice, the popup asks you to record each invoice's payment on the Invoicing tab instead. Record later payments with **Record payment** on the [Invoicing tab](#invoicing-tab). For part payments and what the customer's balance shows, see [Recording payments](../../payments-accounting/recording-payments.md#part-payments).

![Payment Status with what has been paid and what is still owing, and the Received Payment button](../../assets/pa-received-payment.png)

### Mark as lost

If an order isn't going ahead, an Administrator or super user changes its Status to **Lost** and clicks Save changes — it's closed and archived but kept for reporting and marketing. A Lost order is never billed again: **Send Balance Invoice** and the balance and credit-note banners don't appear on it. See [Lost](lost.md).

## Order actions (the ⋯ menu)

The key actions live in the ⋯ menu in the top-right of the order: Send (or Resend) Confirmation, Put on Hold / Remove from Hold, Generate Invoice, Send Deposit Invoice, Send Balance Invoice and Delete order. Each one only shows when it applies, as described below. On a quote, the menu only appears when Send Deposit Invoice applies, and holds just that.

### Send confirmation

Shown on orders from Pending through to Delivered — not on Quote Accepted or Lost orders, and not if the Order Confirmation template is switched off. Sends an email confirmation of the order to the customer. We recommend sending it — it provides a validation of the order confirmation. It uses the *Order Confirmation – delivery* or *Order Confirmation – pick up* template, which you can customise under [Notifications](../notifications/index.md#orders). A popup appears, pre-filled with that order's information; add email addresses and adjust the wording to suit. Once sent, the menu item reads **Resend Confirmation** and the send is written to the Timeline.

!!! note "Template set to Testing"
    If the order's confirmation template is set to [Testing](../notifications/editing-a-notification.md#testing-mode), a yellow **Testing mode** banner at the top of the popup names your test email. The confirmation goes only to that address, never to the addresses in the popup, so the customer isn't emailed. The order isn't marked as confirmation sent, and the Timeline records it as a test send. If no test email is set in Company Information, nothing is sent and the popup says so.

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
3. **Generation option** — Draft, Approve Only, or Approve & Send (matching Sawfish). Only Approve & Send emails the invoice to the customer now. Draft and Approve Only generate the invoice without sending — send it later from the [Invoicing tab](#invoicing-tab), where you can also view and print it.

![Generate invoice — invoice date, due date, and Draft / Approve Only / Approve & Send](../../assets/order-generate-invoice.png)

A **Template** picker on the Generate Invoice dialog lets you choose which Sawfish invoice template the invoice uses (default: *Organisation default template*). It lists your Sawfish templates grouped by layout — Detailed, Simple or Consolidated — and the same choice is offered when you [send a quote](quotes.md#send-a-quote), so the quote the customer saw and the invoice they receive match. Then choose **Draft Invoice**, **Approve Only** or **Approve and Send**.

### Send deposit invoice {#deposit-invoice}

Raises a deposit invoice for part of the order before the job goes ahead, without the customer going through the online quote. It's offered on a Quote, Quote Accepted or Pending order that has no invoice and no deposit yet. On a quote it's the only item in the ⋯ menu.

1. Choose **Send Deposit Invoice**. The **Send deposit invoice** popup opens.
2. Set the **Deposit %**. It starts at the order's deposit %, or else the deposit % on your quote email, or else 30%. **Deposit (inc GST, estimate)** shows the amount beside it.
3. Set the **Invoice date**, **Invoice due date** and **Template**.
4. Choose **Draft Invoice**, **Approve Only** or **Approve and Send**.

What happens next:

- The deposit invoice carries the order number with *-D* on the end, for example *12345-D*. It's listed on the [Invoicing tab](#invoicing-tab).
- The order's status doesn't change. A quote stays a quote until the customer accepts it or you convert it.
- If the customer later clicks the accept button in the quote email, they go straight to this invoice to pay it, and no second deposit is raised. A draft can't be paid, so approve the invoice first.
- **Approve and Send** needs an email address on the customer's Sawfish client. Without one you see *Invoice cannot be sent as the customer does not have an email. Add one, or choose Approve Only.* If the invoice is created but the email doesn't go, a **Not sent** message asks you to send it from the Invoicing tab.
- The **Deposit Payment Sawfish Account Code** must be set in Company Information first (see [Quotes → Deposit + balance invoice](quotes.md#deposit-final-invoice-splitting-the-invoice)).
- If you void the deposit invoice, the deposit is cleared, and Generate Invoice and Send Deposit Invoice come back.

The balance is invoiced later with [Send Balance Invoice](#send-balance-invoice).

![Send deposit invoice — the deposit amount and the email before it is sent](../../assets/order-deposit-invoice.png)

### Send balance invoice {#send-balance-invoice}

Bills what's left on an order that has already been part-invoiced: the balance after a deposit, or the extra when a paid order grows. It's shown when all of these are true:

- the order is Confirmed or further along (On loading bay included), or Pending and not on hold;
- the order is now worth more than its invoices;
- the latest invoice has a payment, or the order's only invoice is its deposit invoice;
- the order isn't Lost.

Choose **Send Balance Invoice**. The **Balance Invoice** popup asks *The order is now $X + GST more than what was invoiced. Send balance invoice for $X + GST?* Click **Send**, or **Later** to leave it for now. Send raises the balance invoice, approves it and emails it to the customer straight away, with the deposit and earlier invoices taken off. For what the balance invoice looks like and how it's numbered, see [Changing a paid order → Balance invoice](../../payments-accounting/changing-a-paid-order.md#balance-invoice); for a Pending order with a deposit in, see [Pending orders](../../payments-accounting/changing-a-paid-order.md#pending-orders).

If the latest invoice has no payment yet, you don't need a new invoice: update that one instead (see below).

### When the order and its invoice don't match {#invoice-banners}

When you save a change to an order that has an invoice, Turfware compares the order with its latest invoice. If they differ, a yellow banner shows at the top of the order until it's sorted, and the matching popup opens straight after you click Save changes. Choosing **Later** or **Cancel** in the popup leaves the banner there.

| Banner | When | What to do |
|---|---|---|
| *The invoice no longer matches this order.* | The invoice has no payment yet. | Click **Update invoice**. The **Invoice Out of Date** popup asks *The order no longer matches its invoice. Update the invoice?* If the invoice was already emailed, it asks whether to send the new version. Check the **Issue Date** and **Due Date**, then click **Update Invoice**, or **Update and Send** to email the new version too. |
| *The order is $X + GST more than what was invoiced.* | The invoice has a payment and the order has grown. | Click **Send balance invoice** — see [Send balance invoice](#send-balance-invoice). |
| *The order is $X + GST lower than what was invoiced. A paid invoice can't be changed: raise a credit note in your accounting system for the difference.* | The invoice has a payment and the order has dropped below what was invoiced. | Raise a credit note in your accounting system — see [Refunds & credits](../../payments-accounting/refunds-and-credits.md). |
| *This invoice has a payment recorded, so it can't be changed. Raise a credit note in your accounting system for the difference.* | The invoice has a payment and no longer matches the order. | As above. |

On a GST-inclusive setup the amounts read *$X (inc GST)* instead of *$X + GST*.

If **Update and Send** updates the invoice but the email doesn't go, you see *The invoice was updated but not sent* with the reason; send it from the Invoicing tab.

**Order Lower Than Invoiced.** If the order has a paid invoice and your change takes it below what was invoiced, this popup shows before the order saves: *This order will be $X + GST less than what was invoiced. A paid invoice can't be changed: raise a credit note in your accounting system for the difference. No balance invoice is needed.* Click **Continue** to save, or **Cancel** to throw the changes away (*Order changes discarded*) and lock the order again.

A Lost order never shows the balance or credit-note banners.

### Delete order

Deletes the order. If any of its invoices has a payment against it, the order can't be deleted — void that invoice in Sawfish first. If it has open, unpaid Sawfish invoices, Turfware lists them and voids them when you confirm the delete.

## Flag or lock an order

Two controls sit beside the order number at the top of the order:

- **Flag** — click the flag icon to flag the order for attention (for example, something needs checking before it proceeds).
- **Lock** — the lock icon freezes the order so key details can't be changed by accident. It shows on saved orders only, never on quotes, and an order locks itself automatically when it's confirmed. While an order is locked, these are disabled: customer, segment, sales person, services, pallet type, purchase order, delivery location, freight price and deliveries, the installation price, and every turf, product and service line (variety, farm, size and price) along with the Products/Services ticks. The installation Supplier stays editable. Click the icon again to unlock and edit.

**Unlocking a paid order.** On an order whose payment status is Paid, Administrators, super users and users can unlock it. First a **Paid Order** popup reminds you: *This order is paid. If the total goes up, you'll be offered a balance invoice. If it goes below what was invoiced, a credit note is needed in your accounting system. Unlock the order?* Click **Unlock** to go on. See [Changing a paid order](../../payments-accounting/changing-a-paid-order.md) for the whole process.

![The Paid Order reminder shown before a paid order unlocks](../../assets/order-paid-unlock.png)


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

It also records payments recorded in Turfware, a payment that didn't confirm the order (*Payment held*), changes to freight legs and test sends of a quote or order confirmation.

## The Documents tab

Store files against the order — purchase orders, site plans, anything relevant. Open the Documents tab, click Upload (top right), choose the document type and file, and upload. All the order's documents are listed on this tab.

This is also where the **proof of delivery** lands. When the driver marks the order delivered in the [Delivery App](../../delivery-app/delivering-an-order.md#what-happens-when-you-mark-it-delivered), the delivery photo and the customer's signature are attached here automatically — listed as *delivery_verification* and *delivery_signature* with the time they were captured. Click **View** to open either.

When you upload, you'll see an **Attached in Invoice** checkbox.

!!! tip "Send a document with the invoice"
    Tick **Attached in Invoice** and that file is sent to the customer together with their invoice — no need to email it separately. Ideal for site plans, compliance or warranty certificates, delivery dockets, or a signed copy of the quote. It's sent once, with the invoice; leave the box unticked to keep a file on the order for your own reference only.

## The Invoicing tab {#invoicing-tab}

Every invoice for the order is listed here, deposit and balance invoices included, with the columns Invoice #, Amount, Sawfish Status, Invoice Status, Paid At, Amount Paid, Amount Due and Action. **Amount** is the invoice's full amount (paid plus due). Under **Amount Paid**, each payment recorded in Turfware has its own line: the date, the amount and its reference. Payments made straight in Sawfish count in Amount Paid but aren't listed line by line.

The Action button reads **Approve and Send** on a draft, **Send** if the invoice hasn't gone out, or **Resend** if it has. Its menu offers:

- **Approve Only** — on a draft: approves it in Sawfish without emailing it.
- **View Invoice** and **Print**.
- **Tap to Pay** — on an invoice that has been sent.
- **Record payment** — on any approved invoice with something still owing (never on a draft). See [Recording payments](../../payments-accounting/recording-payments.md#part-payments).
- **Void Invoice** — only once the order is Lost.

![Record payment on one invoice — the amount owing, method, date and reference](../../assets/order-record-payment.png)

A paid invoice shows only **View Invoice** and **Print**.

**Print** opens the invoice PDF in a new tab. Sawfish remakes the PDF after each sync with your accounting system, so the tab may show *Preparing the invoice PDF…* for a few seconds first. If it still isn't ready, you see *Sawfish is still preparing the invoice PDF. Try Print again in a minute.* If your browser blocks the new tab, a message gives you an **Open the invoice PDF** link instead.

![Invoicing tab — the invoice, its payments, and the Resend menu with View Invoice, Print, Tap to Pay and Record payment](../../assets/order-invoicing-tab.png)

**Link an existing Sawfish invoice.** If an invoice for this order was raised directly in Sawfish — a deposit or completion invoice done by hand — the order shows *No Invoice Created*. Click **Link Sawfish Invoice** (top of the tab) and search by invoice number, reference or client name to attach it. Turfware keeps a nightly snapshot of Sawfish invoices that aren't linked to any order, so the one you want is there to pick. Once linked it behaves like an invoice Turfware generated: it's on the customer's Billing tab and in their balance.
