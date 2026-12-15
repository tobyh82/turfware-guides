---
title: "Turfware Trade"
---

# Turfware Trade

Turfware Trade connects two businesses that both use Turfware, so one can fill the other's wholesale orders. The buyer places an order and it is pushed to the supplier to fulfil, with no purchase orders, emails or back and forth.

Client information is never shared. The supplier only gets the order to fulfil and the delivery details.

This page covers both sides. For what the supplier does with an order once it arrives, see [Supplying through Turfware Trade](supplier-side.md).

## How it works {#how-it-works}

1. The supplier shares turf and agreed prices with the buyer, and makes a one-time connection code.
2. The buyer enters the code. The supplier is added to its Farms list.
3. The buyer matches each of the supplier's turf to one of its own.
4. On an order, the buyer picks the supplier as the farm on a turf line. When it saves, it sends those lines to the supplier.
5. The lines arrive in the supplier's Turfware as a Pending order. From then on, changes go both ways when either side saves.
6. The supplier's run, ETA and proof of delivery come back to the buyer.

A mixed order is normal. Some lines can come from your own farm and some from a supplier. Only the supplier's lines are sent.

## Switch it on {#switch-on}

Turfware Trade is switched on per business. Both the buyer and the supplier need it on. Ask Turfware support to switch it on for your business.

When it is on, an admin or super user sets up the agreement:

- In the supplier's Turfware: a **Turfware Trade** tab on the customer record.
- In the buyer's Turfware: a **Turfware Trade** button on Farm Settings → Farms.

Other users don't see these. Anyone who can edit orders can send lines to a connected supplier.

!!! note
    Both Turfware accounts must run on their public https address. If one doesn't, the connection is refused with "The Turfware address must start with https." Turfware support can check this when they switch Turfware Trade on.

## Agreed prices {#agreed-prices}

The supplier sets the prices. The buyer can't set or change a price on the supplier's order.

In the supplier's Turfware:

1. Open the customer record for the buyer. Create one first if you need to (see [Adding a customer](../customers/adding-a-customer.md)).
2. Open the **Turfware Trade** tab.
3. Under **Turf you share**, tick **Share** for each turf you will supply.
4. Check the price columns:

    | Column | What it shows |
    |---|---|
    | **Default price** | The turf's own rate. |
    | Segment price | The price for this customer's segment. The column is named after the segment. |
    | **Special price** | Empty by default. Type a price here to override the segment price for one turf. |
    | **They pay** | What the buyer pays per m²: the special price if you typed one, else the segment price. |

5. Click **Save turf and prices**.

A special price typed on this tab is saved as the customer's [Special Pricing](../customers/special-pricing.md). That means one price per turf for this customer, whether they order through Turfware Trade or over the phone. Saving the tab switches special pricing on for the customer. Clear the box to go back to the segment price.

!!! warning
    If the customer already has special prices while special pricing is switched off, the tab shows **Special pricing is switched off for this customer**. Saving the tab switches it on, so those special prices start to apply. Check them before you save.

Price changes reach the buyer on their own. This includes a change to the turf's rate, the segment, or the customer's special prices, made anywhere in Turfware. If an update doesn't get through, the tab shows **The last update did not reach them**. It is tried again automatically.

Volume pricing rules are not part of the agreed price.

![The customer's Turfware Trade tab — the turf you share, the segment price, a special price, and what they pay](../../assets/customer-trade-tab.png)

## Connect the buyer and supplier {#connect}

### In the supplier's Turfware: make the code {#make-code}

1. On the customer's **Turfware Trade** tab, save your turf and prices first.
2. Under **Connection code**, click **Make connection code**.
3. Click **Copy** and give the code to the buyer, by phone or email.

The code includes your Turfware address, for example `farm.turfware.com.au/TW-7K4F-92QD`. It works once and expires after 7 days. The tab shows the expiry date.

The code is shown only once. If it is lost, click **Make a new code**. The old code then stops working. While a code is waiting, the tab shows **Code not used yet**.

![A connection code made on the Turfware Trade tab, with Copy and the date it expires](../../assets/trade-make-code.png)

### In the buyer's Turfware: enter the code {#enter-code}

1. Go to Farm Settings → [Farms](../turfware-setup/farm-settings/farms.md).
2. Click **Turfware Trade**.
3. Paste the whole code under **Connection code**, including the address before the slash.
4. Click **Connect**.

Turfware opens the supplier's page so you can match the turf. In the Farms list, the **Type** column shows **Turfware Trade · Connected** and how many turf are matched, for example "4 of 4 turf matched". Your own farms show **Own farm**.

In the supplier's Turfware, the customer's tab now shows **Connected**.

A connected supplier is not one of your farms. It has no address, paddocks or farm group. It stays off your cut sheet, scheduling lists, farm groups and the Harvesting App.

![Entering the supplier's connection code under Farms → Turfware Trade](../../assets/trade-enter-code.png)

![The Farms list — the connected supplier shows Turfware Trade · Connected and how many turf are matched](../../assets/trade-farms-list.png)

## Match the turf {#match-turf}

Only turf you have matched can be ordered from the supplier.

1. Go to Farm Settings → Farms and open the supplier.
2. Under **Turf from** the supplier, each row shows the supplier's turf (**THEIR TURF**) and your cost per m² (**YOUR COST**, with GST shown as the supplier sets it).
3. Under **YOUR TURF**, pick the matching turf of yours. Each of your turf can stand for one of the supplier's turf only.
4. Click **Save matches**.

Each row shows **Matched**, **Not matched**, or **No longer shared** if the supplier has stopped sharing that turf.

Your cost updates on its own when the supplier changes a price. To fetch the latest turf and prices straight away, click **Update turf and prices now**.

The right-hand **Turfware Trade** card shows the supplier's Turfware address, when you connected, when turf and prices were last updated, and how many turf are matched.

!!! tip
    A turf's **Default farm** can be a connected supplier, for a turf you have matched to that supplier. Set it on the turf (Farm Settings → [Turf](../turfware-setup/farm-settings/turf-varieties.md)). A line filled in this way still waits for you to send it.

![Matching the supplier's turf to yours, with your cost per m² and Matched / Not matched](../../assets/trade-match-turf.png)

![The Turfware Trade card — the supplier's Turfware address, when you connected, and turf matched](../../assets/trade-supplier-card.png)

## Send an order to the supplier {#send-order}

1. On the order, add the turf line as usual. Under the farm, pick the supplier. It shows as the supplier's name followed by **· Turfware Trade**.
2. The line shows your cost (**Cost** $/m²) and **Not sent yet**.
3. Click **Save changes**.
4. Turfware saves the order, then asks **Send … to** the supplier. It lists each line with the supplier's turf name and your cost, and the total cost.
5. Under **Where does it go?**, choose one:
    - **Deliver to my customer's site.** The supplier delivers straight to your customer (drop-ship), to the order's delivery address on the order's delivery date.
    - **Deliver to my farm or depot.** Choose one of your farms or depots, and the delivery date. You deliver it on to your customer yourself.
    - **I'll pick up from** the supplier. Choose the supplier's **Pick-up location**, **Pickup date**, **Pickup time**, **Who's collecting** and **Contact number**.
6. Click **Send to** the supplier. Or click **Send later** to keep the order and send the lines another time.

Once sent, the line shows **In sync with** the supplier and the time.

What stops a send:

| Situation | What happens |
|---|---|
| The order is a quote | Nothing is sent. The line shows **Sent once this is an order**. You are asked to send it once the quote becomes an order. |
| A turf is not matched | The line shows **Turf not matched**. Match it on the supplier's page in Farms, or pick another farm. |
| Drop-ship with no delivery address and postcode on the order | Refused: add the address to the order, save, then send. |
| Drop-ship on a pickup order | **Deliver to my customer's site** is greyed out. Choose **Deliver to my farm or depot** or **I'll pick up**. |
| The farm or depot you chose has no address with a postcode | Refused before anything is sent. Add the address under Farm Settings → Farms, or under Carrier Settings for a depot. |
| Delivery to your farm or depot, or a pickup, on a day your trucks are full | Needs manager permission, the same as any other overbooking. |

### What the supplier receives {#what-the-supplier-receives}

| Sent | Never sent |
|---|---|
| Your order number | Your customer's email |
| Each line: the supplier's turf, m² and pallets | Your sell price |
| The date | Your margin |
| For a drop-ship: the site address, site contact name and phone, delivery notes, and your customer's name | Any price, status or farm for the supplier's order |
| For a delivery to your farm or depot: its address and name | |
| For a pickup: the pick-up location, time, and who is collecting with their number | |

The supplier prices each line from the agreed prices.

### Truck space {#truck-space}

Turf the supplier delivers to your customer takes none of your truck capacity. A supplier's line counts on your trucks only once it is sent as a delivery to your farm or depot, or as a pickup. Supplier lines are also off your cut sheet, because you don't harvest them.

### Change where it goes {#change-where-it-goes}

Until the supplier has harvested, you can change where the lines go. Open the order's **Connected Suppliers** tab and click **Change where it goes**. The supplier's order is updated straight away.

## Changes both ways {#sync}

After the first send, every **Save changes** on your order sends what changed for the supplier's lines: m², pallets, the date, the address or site contact. If nothing changed for the supplier, nothing is sent. Removing a supplier's line tells the supplier. Removing the last one, or moving the order to Lost, cancels the supplier's order.

If the supplier can't be reached, your save still goes through. The line shows **Not synced, retrying** and Turfware keeps trying.

The supplier's status, date and prices come back to your order. Every change on either side is written on the order's Timeline, starting "Turfware Trade".

The line tags on your order:

| Tag | Meaning |
|---|---|
| **Not sent yet** | Saved, not sent. Save changes to send. |
| **Sends on save** | Changed since the last send. |
| **In sync with** supplier | The supplier has your latest. |
| **Not synced, retrying** | The last send didn't get through. |
| Supplier **changed this to** … m² | The supplier changed the quantity. Answer it in the banner. |
| **Removed by** supplier | The supplier removed the line from its order. Remove it here, or choose another farm. |
| **Locked by** supplier | The supplier has harvested. See [Lines lock at Harvested](#lock-at-harvested). |
| **Disconnected** | The supplier is no longer connected. |

### When the supplier changes a quantity {#supplier-changes-a-quantity}

Nothing on your order moves on its own. A banner at the top of the order shows the old and new quantity.

- **Accept**: your line takes the supplier's quantity. Your sell price stays and the total is recalculated.
- **Keep ours**: the supplier is sent your quantity again.

Typing a new quantity on the line and saving is also an answer. Once the supplier has harvested, you can only accept. Call them if it is wrong.

### Your order's status {#status}

Your order's status is your own. The supplier confirming its order does not confirm yours.

Your order follows the supplier only when all of these are true:

- every turf line on your order comes from that supplier,
- the lines go straight to your customer (**Deliver to my customer's site**), and
- your order is already confirmed.

Then your order moves forward with the supplier's Harvested, On loading bay, RTD and Delivered, and takes the supplier's delivery date. It never moves back.

### On Hold {#on-hold}

When the supplier puts its order On Hold, your order shows a banner and a Timeline entry. Contact the supplier to work out next steps.

On an order that follows the supplier (see above), your order goes On Hold too, and your own On Hold message goes to your customer. It comes off hold when the supplier takes its hold off. A hold you put on yourself stays.

## Run, ETA and delivery {#delivery-updates}

On a delivery, the supplier's run comes back to you. You see only your own orders on it and their times, never the supplier's other stops.

- **Logistics → Scheduling**: on any day the supplier has one of your orders on a run, a read-only column shows the supplier's name and **supplier run**, the truck, your orders and **Est. delivery** times. The 7 Days view shows a row for the supplier.
- **Routing**: the supplier appears in the carrier list. You see its run, when it leaves, your orders and pallets, and whether the supplier has confirmed the run. The map shows markers for your stops only, with no route line.

These runs can't be moved or edited in your Turfware.

On a drop-ship, your customer hears only from you. The supplier never messages your customer.

- When the supplier confirms its run, your own Delivery Confirmation goes to your customer, with your own time window.
- When the supplier's driver sends an ETA, your own ETA message goes to your customer.
- When the supplier delivers, its delivery photos and signature are copied into your order's Documents.
- If every line on the order is the supplier's, your feedback request goes to your customer after delivery.

On a mixed order, you still get the photos and signature. The feedback request goes after your own delivery.

## Connected Suppliers tab {#connected-suppliers}

An order with lines for a connected supplier has a **Connected Suppliers** tab. For each supplier it shows:

- the supplier's order number and status, and when it last updated,
- each line: your turf, the supplier's turf, m², **Sell (ex GST)**, **Cost (ex GST)**, **GM $** and **GM %**, with a total,
- a **Delivery** box: where it goes, the supplier's run, when your Delivery Confirmation and ETA went, and when it was delivered,
- **Change where it goes**, until the supplier has harvested,
- what has happened so far, newest first.

Sell is your price to your customer on those lines. Cost is the agreed price. It covers turf only: freight and laying stay on your order as usual. Freight from the supplier is not part of Turfware Trade.

## Orders that need you {#orders-need-you}

On Orders Pending and Orders Confirmed, a banner lists the orders where you still need to act for a supplier: **Turfware Trade:** *n* **orders need you**. Click **Show** to see them.

| Tag | What it needs |
|---|---|
| **Not sent** | Lines not sent to the supplier yet |
| **Answer needed** | The supplier changed a quantity: accept or keep yours |
| **Not in sync** | The last send didn't get through |

The Customer column on those lists also shows a tag, for example "Turfware Trade: not sent to supplier yet".

## Lines lock at Harvested {#lock-at-harvested}

Once the supplier's order is Harvested, the supplier's lines on your order lock. They also lock if the supplier's order moves on to On loading bay, RTD, Delivered or Picked up, or is Lost. The lines show **Locked by** the supplier and can't be changed or removed. Your own lines on the same order can.

To change a locked line, call the supplier.

## Disconnect {#disconnect}

Either side can disconnect, and the other side is told.

- **Supplier**: on the customer's **Turfware Trade** tab, click **Disconnect**.
- **Buyer**: open the supplier in Farm Settings → Farms and click **Disconnect**.

After disconnecting, the supplier can't be picked on an order and no more lines are sent. Orders already placed stay as they are and keep their history. In the Farms list the supplier shows **Turfware Trade · Disconnected**.

A connected supplier can't be deleted from Farms. Disconnect first.

To connect again, the supplier makes a new code. The turf it shared before is still ticked.
