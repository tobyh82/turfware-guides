---
title: "Turfware Glossary"
---

# Turfware Glossary

Plain-language definitions of the terms used across Turfware — the web app, the [Delivery App](../delivery-app/using-the-delivery-app.md) and the [Harvesting App](../harvesting-app/using-the-harvesting-app.md). Terms are listed A–Z.

## A

**Archiving** — Hiding a customer or a settings record (such as a carrier or supplier) from active lists while keeping its history. Staff users aren't archived; they're deactivated or deleted instead. Archiving clears clutter without deleting anything; archived items can be restored later.

## C

**Capacity** — The pallet spaces available on a delivery day from your carriers' trucks, after any truck overrides for that date. A day is *full* for an order when the order's pallets won't fit. [Company Information → Order Workflow](../web-app/turfware-setup/farm-setup/company-information.md#order-workflow) sets whether pending orders count, whether capacity is counted for the whole day or per farm group, and whether full drops also block a booking. Administrators and super users can still book a full day unless **Nobody books over capacity** is switched on.

**Carrier** — A transport company that moves orders from farm to customer — your own fleet or a third party. The carrier record holds its details, farm group, depot, trucks (with their pallet spaces per weekday, Max Pallets and Max Drops), any truck overrides for a date, and drivers. A carrier with its own login manages its own trucks, overrides and driver invitations. Freight is priced separately, in [Freight Rates](../web-app/turfware-setup/farm-settings/freight-rates.md). See [Third-party carriers](../web-app/logistics/third-party-carriers.md).

**Confirmed** — An order that has been confirmed and pushed into the harvest, delivery and laying workflow. It shows as *Confirmed* in the order's status dropdown, and as *Order* in some lists' Order Status column. See [Orders Confirmed](../web-app/order-management/orders-confirmed.md) and [Order and payment statuses](order-and-payment-statuses.md).

**Cut sheet** — The day's list of turf to be cut, order by order, that the harvest team works from in the [Harvesting App](../harvesting-app/using-the-harvesting-app.md), where it lists the lines to be harvested on each order's harvest date. In the web app, **Cut Sheet** in the top bar is a [dashboard](../web-app/dashboard/cut-sheet.md) of the day's cutting progress by variety, and Operations › [Cutsheets](../web-app/operations/cutsheets.md) is the printable list.

**Cutting style** — How turf is cut: as rolls or slabs. It's set on each turf item as its **Unit** (Roll or Slab) and **Units per m²**.

## D

**Default farm** — The farm set on a turf variety that fills in the farm on new order lines for that turf, including lines from Shopify and accepted quotes. You can change it on the order. Set in Farm Settings › [Turf](../web-app/turfware-setup/farm-settings/turf-varieties.md#default-farm).

**Delivered** — The order status once every line has been delivered, set when the driver taps **MARK AS DELIVERED** in the Delivery App. On a multi-leg order it's set when the last leg reaches the customer, not at the depot. See [Delivering an order](../delivery-app/delivering-an-order.md#what-happens-when-you-mark-it-delivered).

**Depot** — A carrier's yard where another carrier hands over a load in a multi-leg delivery. Set on the carrier record. The depot is emailed the *Depot Handover* notice when the office clicks **Send depot notice** in Routing, and the driver marks the load **dropped at depot** in the Delivery App. See [Depot drops](../delivery-app/delivering-an-order.md#depot-drops).

**Deposit invoice / balance invoice** — When an invoice is split, the **deposit** is billed up front (often when a quote is accepted) and the invoice that follows covers the rest. If a paid order goes up, **Send Balance Invoice** on the order bills the difference as a new invoice. It can be used again after each increase, but not on a Lost order. Scheduled invoice sending sends the invoice still owed, but doesn't raise a balance invoice. If the order drops below what was invoiced, raise a credit note in your accounting system. See [Changing a paid order](../payments-accounting/changing-a-paid-order.md#balance-invoice).

**Docket** — A printed run or delivery sheet the team can carry. Print it from **Print and export** on the Deliveries, Pickups, Preparation and Installation lists, **Generate Docket** on a truck in Routing, or **Day docket — PDF** in Routing's **Dockets and reports** for every truck that day.

**Driver** — The field user who works deliveries in the [Delivery App](../delivery-app/using-the-delivery-app.md).

**Drop** — One delivery address on a truck run. Two orders for the same address on one truck are one drop. A truck's **Max Drops** limits how many it can take in a day.

## F

**Farm** — A property where your turf is grown and harvested. Each farm holds its location and its paddocks.

**Farm group** — A bundle of farms and carriers under one name, with a daily cutoff time. Grouping helps you organise capacity and logistics, and filter the Planner by group.

**Forecast (5 Day Forecast)** — A forward look at cutting orders. On the Harvesting App dashboard, the **5 Day Forecast** tab shows the square metres of confirmed orders per variety for the next five days, starting today, by delivery date. The web app's top bar also has a [Forecast](../web-app/dashboard/forecast.md) screen.

**Forklift operator** — The [Harvesting App](../harvesting-app/using-the-harvesting-app.md) role that moves and dispatches cut pallets, taking an order **On Loading Bay** then **Ready To Dispatch**.

**Forward to** — On an order, the customer's own freight company collects the turf from a depot and takes it on. You deliver to the depot; the pallet labels and transport report show both the freight company and where it's going. See [Customer's own freight from a depot](../web-app/order-management/creating-and-managing-an-order.md#forward-to).

**Freight** — The charge for delivering an order. Freight rates and freight/account mapping control how it's priced and posted to your accounts.

**Freight rate / zone** — A delivery zone, defined by the postcodes it covers, with a freight price per segment. When a delivery address falls in a zone, Turfware fills in the freight on the order. Set in Farm Settings › [Freight Rate](../web-app/turfware-setup/farm-settings/freight-rates.md).

## G

**Global Search** — The quick jump-to search that finds customers, orders and more from anywhere in the web app. See [Global Search](../web-app/global-search.md).

**Grass / turf variety** — A type of turf, such as Empire, Winter Green or Sir Walter. Each turf can have a default farm, filled in on new order lines (see Default farm).

## H

**Harvester** — The [Harvesting App](../harvesting-app/using-the-harvesting-app.md) role that cuts the turf and marks each order **Harvested**.

**Harvesting App** — The iPad app the harvest and forklift team use to work through the day's cutting. See [Using the Harvesting App](../harvesting-app/using-the-harvesting-app.md).

**Harvest tag** — A tag the Harvesting App automatically stamps on an item when it's marked Harvested, so each cut can be traced back.

## L

**Leg / multi-leg freight (freight leg)** — one carrier's part of a delivery. A multi-leg delivery runs farm → depot → customer with a carrier and date for each leg.

**Lead** — A sales enquiry captured with **Add Lead** in the Harvesting App. Leads aren't listed anywhere in the web app at the moment.

**Lock** — Freezing an order so key details — customer, segment, pricing, freight, deliveries and more — can't be changed by accident. Turfware also locks an order automatically when a save moves it past Pending, and when a discount approval is requested. Click the lock again to unlock and edit. Any staff user (Admin, Super User or User) can unlock a paid order, after confirming the **Paid Order** message. A higher total is then billed with Send Balance Invoice; a lower one needs a credit note in your accounting system. See [Changing a paid order](../payments-accounting/changing-a-paid-order.md#unlock).

**Lost** — An order that's been cancelled or abandoned; closed but kept for reporting. See [Lost](../web-app/order-management/lost.md).

## M

**Market channel** — Where a customer came from. Helps you see which marketing channels are working.

**Meters Harvested / Meters RTD** — Progress figures on the Harvesting App dashboard: how much turf has been cut (Harvested) and how much is ready to dispatch (RTD).

## N

**Notification** — An automated email or SMS sent to customers or staff at points in the workflow (for example, a delivery confirmation). Managed under Notifications.

## O

**On Hold** — An order paused and pulled out of the cut sheets and delivery runs — typically for rain or site delays — and saved to its own list to resume later. On Hold is a flag, not a status: the order keeps its status while it's held. A pause icon (*Order is on hold*) shows on the order, and taking it off hold resets its delivery date to tomorrow. See [On Hold](../web-app/order-management/on-hold.md).

**Order** — A job to supply turf that moves through the workflow from creation to harvest, delivery and invoicing.

**Order type** — How the turf gets to the customer: **Deliver**, **Pickup** or **In-Store Sale**. Chosen as the order's **Sale Type** (only the types switched on in your Order Settings are offered). See [Creating & managing an order](../web-app/order-management/creating-and-managing-an-order.md#sale-type).

**Order workflow** — The statuses an order passes through: [Quote](../web-app/order-management/quotes.md) → Quote Accepted → Pending → Confirmed → Harvested → On loading bay → RTD → Delivered (or Picked up). **Lost** is the status for a cancelled order. **On Hold** is a flag that can be put on an order at any status, and **Shopify Pending** is a Pending order that came from Shopify. Once an order is harvested, its status only moves forward or one step back (administrators excepted); see [Status gates](../web-app/order-management/creating-and-managing-an-order.md#status-gates). The order's payment status is tracked separately. See [Order and payment statuses](order-and-payment-statuses.md).

## P

**Pallet label** — An A5 label per pallet, generated from Cutsheets: the carrier, customer, address (with the suburb in large letters), phone, delivery date, any depot legs, comments, order number, "Pallets X of Y", the pallet type, and the turf on that pallet (or the order total, if the per-pallet split is switched off). See [Pallet labels](../web-app/operations/cutsheets.md#pallet-labels).

**Paddock** — A block within a farm where a particular turf variety is grown and recorded.

**Pallet (Wood / Steel)** — How turf is stacked for transport. **W** is a wooden pallet and **S** is a steel pallet; counts show as harvested against total.

**Pallet code** — A short code identifying an order's pallet, shown as "Pallet #".

**Partial** — The payment status of an order that has had some money paid but still has some owing: a part payment, a paid deposit with the rest to pay, or an unpaid balance invoice. See [Order and payment statuses](order-and-payment-statuses.md).

**Payment status** — Where an order's payment is up to: **Unpaid**, **Terms**, **Partial**, **Paid** or **PAID-SHOPIFY**. Separate from the order status. See [Order and payment statuses](order-and-payment-statuses.md).

**Pending** — An order that's been created but not yet confirmed. It isn't harvested or delivered until it's confirmed, but it does show on the Planner, and it can count towards capacity if Company Information is set to count pending orders. See [Orders Pending](../web-app/order-management/orders-pending.md).

**Pick list** — The driver's list of what to collect for a run, on the Delivery App's **PICKUP** tab, grouped by pickup location (the farm each line is cut from).

**Pickup / pickup location** — A collection point where a customer picks turf up instead of having it delivered. In the Delivery App, **PICKUP** means the driver collecting the turf from the farm before delivering it, and the pickup location is that farm.

**Planner (Operations Planner)** — A four-week capacity calendar for Delivery, Installation and Preparation, which you can filter by farm group. It's for seeing how full each day is; the day's runs are built in Logistics › Scheduling and Routing. A day with a truck override is tagged **Overridden**. See [Planner](../web-app/dashboard/planner.md).

## Q

**Quote** — A priced proposal you send a customer before it becomes an order. Quotes live on their own list and don't enter the operational workflow until they're accepted and converted. See [Quotes](../web-app/order-management/quotes.md).

## R

**Ready To Dispatch (RTD)** — The final harvest status: the cut pallets are staged and ready to go out. The dashboard's **Meters RTD** tracks progress. Set by the forklift operator.

**Route (Delivery App)** — A run's pickups and drops plotted on a map in the Delivery App, numbered in the route order Google Maps suggests. See [Using the Delivery App](../delivery-app/using-the-delivery-app.md#viewing-the-route).

**Routing** — The web app board where you build each carrier's truck runs for a day, drag order lines onto trucks and set the run order for each truck and each driver. See [How to use the routing feature](../web-app/logistics/scheduling/how-to-use-the-routing-feature.md).

**Run order** — The order a driver works their runs in a day, set with **By driver** in Routing. The Delivery App lists the driver's runs as Run 1, Run 2 and so on, in this order. See [Run order](../delivery-app/using-the-delivery-app.md#run-order).

## S

**Sawfish** — The payments and accounting system Turfware links to. Linking a customer to their Sawfish client keeps one clean record — and one payment history — across Turfware and your accounts.

**Segment** — The customer's pricing group (for example Wholesale, Retail or Trade). A customer's segment dictates the pricing they receive.

**Shopify** — The online-store integration. Orders placed on your Shopify store are confirmed automatically when the Turfware price matches the Shopify total. Any that don't match stay as **Shopify Pending** for you to check.

**Site contact** — The on-site person for a delivery, shown in the order details with a tap-to-dial phone number. See [Delivering an order](../delivery-app/delivering-an-order.md).

**Slabs** — A cutting style where turf is cut as slabs (as opposed to rolls). Set on the turf item as its Unit, with **Units per m²** for how many slabs make a square metre.

**SQM** — Square metres — the unit turf is measured, cut and priced in.

**Suppliers** — The businesses that provide turf, products, installation or services to you, set up in Farm Settings › [Suppliers](../web-app/turfware-setup/farm-settings/suppliers.md).

**Supply rate** — The rate a supplier charges for an item, set per category in the supplier's settings.

## T

**Transport report** — the per-carrier, per-day run sheet, from **Dockets and reports** on the Routing board as **Transport report — Excel** or **Transport report — PDF**. The **Freight booking CSV** sits alongside it. See [How to use the routing feature](../web-app/logistics/scheduling/how-to-use-the-routing-feature.md).

**Truck** — A delivery vehicle, set up on its carrier with its pallet spaces for each weekday, its Max Pallets and its Max Drops. Order lines and their pallets are dragged onto a truck's run to build the day's runs.

**Truck override** — A change to one truck's pallets and drops for one date, for example a truck off the road (0 pallets) or a hire truck in for the day. The Planner, the order form and Routing use the override for that date. See [Truck Overrides](../web-app/turfware-setup/farm-settings/carrier-settings.md#truck-overrides).

**Turfware** — The turf-management platform this manual covers, spanning orders, customers, harvesting, delivery, logistics, reporting and payments.

**Turfware Trade** — Connects two Turfware businesses for wholesale orders: the buyer places an order and it is pushed to the supplier to fulfil. See [Turfware Trade](../web-app/turfware-trade/index.md).

## U

**Unbilled** — confirmed orders with no invoice yet, including ones not yet delivered; shown on the Billing tab, never part of the balance.

**Units per m²** — on a turf item, how many rolls or slabs make one square metre; turns an order's m² into a unit count.

## V

**Volume pricing** — Tiered pricing where the unit price changes with the quantity ordered.
