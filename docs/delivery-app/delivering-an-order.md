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

## Getting directions

Tap **Get Directions** in the order details to open the Maps app with a route to the delivery address.

## Completing the delivery

At the bottom of an order, the **Verification of Delivery** section is where the driver confirms the drop. It only appears once the order has been picked up.

![Verification of Delivery — photo, customer signature and Mark as Delivered](../assets/da-completing-delivery.png){ width="300" }

- Add at least one photo as verification of delivery, using **Take Photo…** or **Choose from Library…**. You can add up to 5 photos, each up to 2 MB.
- Ask the customer to sign by tapping the **Tap to sign** box under **Customer Signature**.
- If the customer was not present, tick **Customer was not present to sign**.
- Then tap **Mark as Delivered**. The button stays greyed out until there's a photo and either a signature or the *not present* tick. The delivery time is logged automatically.

The completed order moves to the completed orders section. To see it, tap **Complete** in the bottom navigation bar. To carry on, return to the **Delivery** tab and open the next order.

![The Complete tab — finished orders for the day](../assets/da-complete.png){ width="300" }

## What happens when you mark it delivered

Tapping **Mark as Delivered** does three things at once — the driver doesn't have to do anything else.

**The proof is attached to the order.** The photo and the customer's signature are saved against the order the moment the driver taps the button, before the truck has left the site. In the web app, open the order and go to its **Documents** tab: the proof-of-delivery photo is listed under the category *delivery_verification* and the signature under *delivery_signature*, each with the time it was captured, and **View** opens it so you can save or forward it. They sit alongside any other documents on the order.

![A proof-of-delivery photo as a driver takes it — the pallets dropped at the site, taken from the cab](../assets/da-pod-photo.jpg){ width="320" }

**The order is marked delivered.** Each item on the order is stamped with its delivery time. Once every item is delivered the order's status changes to **Delivered**, and it appears that way on the web app's order lists and reports. If the order came from your Shopify store, it is also marked fulfilled in Shopify.

**The customer is told.** Turfware sends the customer the *Order Delivered Email - request feedback* notification: a confirmation of what was delivered, with the delivery photo and signature embedded in the email, and a button inviting them to leave a review. It can go by SMS as well as email, and each send is recorded on the order's Timeline. See [Notifications](../web-app/notifications/index.md) to edit the wording or switch it off.

!!! note "When the customer wasn't there to sign"
    Ticking **Customer was not present to sign** lets the driver complete the delivery without a signature. The photo is still captured and attached, the order still moves to Delivered, and the customer still receives the delivery email — it just carries the photo without a signature.
