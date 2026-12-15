---
title: Delivering an order
---

# Delivering an order

## Opening an order

Once a run is open, the **Delivery** tab lists every drop that has been picked up and not yet delivered — the order number, the number of pallets, and the delivery suburb. An order only appears here after you've marked it picked up on the **PICKUP** tab (see [Picking up](using-the-delivery-app.md#picking-up)).

![The Delivery tab — the drops on this run](../assets/da-delivery-list.png){ width="300" }

Tap any order to view its full details:

![Order details — status, site contact, delivery address and items](../assets/da-order-detail.png){ width="300" }

- **Status** — where the order is up to (for example, *Delivery in progress*).
- **Customer Name**.
- **Contact Name / Contact No** — the on-site contact. The number is tap-to-dial, so you can call the site with one touch.
- **Delivery Notes** — any delivery instructions on the order.
- **Date of Delivery** and the **Deliver To** address.
- **Delivery Time** — when the drop was completed. It reads *Not yet delivered* until you mark the order delivered; it isn't a booked time.
- The **Order** section lists each item under its **Pickup Location** (the farm it's cut from) — turf variety, quantity, pallets, pallet code, and whether it has been picked up.
- A **Turf Care** section, if the order includes turf care products.

!!! note "On a multi-leg order"
    If your leg ends at a depot, the Delivery tab shows **DROP AT DEPOT** and the depot's name instead of the suburb. The order details show **Leg:** (for example *1 of 2*), **Drop at:** and **Depot Address:**, and the contact is the depot's contact. **Delivery Notes** and **Date of Delivery** are your leg's own. If your leg starts at a depot, the **Pickup Location** is the depot.

## Getting directions

Tap **Get Directions** in the order details to open the Maps app with a route to the delivery address. On a depot drop, it routes you to the depot.

## Completing the delivery

At the bottom of an order, the **Verification of Delivery** section is where the driver confirms the drop. It only appears once the order has been picked up.

![Verification of Delivery — photo, customer signature and MARK AS DELIVERED](../assets/da-completing-delivery.png){ width="300" }

- Add at least one photo as verification of delivery, using **Take Photo…** or **Choose from Library…**. You can add up to 5 photos, each up to 2 MB.
- Ask the customer to sign by tapping the **Tap to sign** box under **Customer Signature**.
- If the customer was not present, tick **Customer was not present to sign**.
- Then tap **MARK AS DELIVERED**. The button stays greyed out until there's a photo and either a signature or the *not present* tick. The delivery time is logged automatically.

The completed order moves to the completed orders section. To see it, tap **Complete** in the bottom navigation bar. To carry on, return to the **Delivery** tab and open the next order.

![The Complete tab — finished orders for the day](../assets/da-complete.png){ width="300" }

## Depot drops {#depot-drops}

Some deliveries go through a depot: one carrier takes the load from the farm to a depot, and another carrier collects it there and delivers it to the customer. Each carrier's driver sees only their own leg. The leg to the depot is a depot drop.

On a depot drop, the bottom of the order reads **Verification of Depot Handover** instead of Verification of Delivery:

- Add at least one photo of the load at the depot.
- Ask the depot staff to sign under **Depot Signature**. If nobody is there, tick **Depot staff were not present to sign**.
- Tap **MARK AS DROPPED AT DEPOT**. The button stays greyed out until there's a photo and either a signature or the *not present* tick.

A depot drop records the handover. It doesn't mark the order Delivered, doesn't email the customer and doesn't send anyone an ETA. The photo and signature are saved on the order with the time, as the depot handover.

The order then moves to your **Complete** tab and shows *Delivered* in your app, because your leg is done. In the web app it stays at its current status until the last leg reaches the customer.

The driver on the next leg can now collect the load from the depot (see [Collecting from a depot](using-the-delivery-app.md#collecting-from-a-depot)). When that driver marks it delivered at the customer, everything in [What happens when you mark it delivered](#what-happens-when-you-mark-it-delivered) happens then, with that driver's photo and signature.

### Depot handover notice {#depot-handover}

The depot hears about the load from the office, not from the app. In [Routing](../web-app/logistics/scheduling/how-to-use-the-routing-feature.md#tell-customers-their-delivery-window), when every drop on a truck is a depot drop, the truck's menu has **Send depot notice** in place of Send Confirmation. It emails the depot the *Depot Handover* notice: the leg date, the drop window and the number of pallets for each order. It goes to the depot's email, or to the carrier's email if the depot has none. On a truck with both depot drops and customer drops, **Send Confirmation** sends both: the depot notice for each depot drop and the delivery confirmation for each customer.

## What happens when you mark it delivered {#what-happens-when-you-mark-it-delivered}

Tapping **MARK AS DELIVERED** does three things at once — the driver doesn't have to do anything else.

**The proof is attached to the order.** The photo and the customer's signature are saved against the order the moment the driver taps the button, before the truck has left the site. In the web app, open the order and go to its **Documents** tab: the proof-of-delivery photo is listed under the category *delivery_verification* and the signature under *delivery_signature*, each with the time it was captured, and **View** opens it so you can save or forward it. They sit alongside any other documents on the order.

![A proof-of-delivery photo as a driver takes it — the pallets dropped at the site, taken from the cab](../assets/da-pod-photo.jpg){ width="320" }

**The order is marked delivered.** Each item on the order is stamped with its delivery time. Once every item is delivered the order's status changes to **Delivered** (on a multi-leg order, when the last leg is delivered to the customer), and it appears that way on the web app's order lists and reports. If the order came from your Shopify store, it is also marked fulfilled in Shopify.

**The customer is told.** Turfware sends the customer the *Order Delivered Email - request feedback* notification: a confirmation of what was delivered, with the delivery photo and signature embedded in the email, and a button inviting them to leave a review. It can go by SMS as well as email, and each send is recorded on the order's Timeline. See [Notifications](../web-app/notifications/index.md) to edit the wording or switch it off.

!!! note "When the customer wasn't there to sign"
    Ticking **Customer was not present to sign** lets the driver complete the delivery without a signature. The photo is still captured and attached, the order still moves to Delivered, and the customer still receives the delivery email — it just carries the photo without a signature.
