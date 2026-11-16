---
title: "How to use the routing Feature"
---

# How to use the routing Feature

Routing is where you build each carrier's truck runs for a day and let Turfware map the route.

## Open Routing

Switch to the blue Routing button (top left) to open the Routing page. Pick the date, then choose the carrier you're routing from the **Carrier** dropdown (top right). Routing shows one carrier at a time and opens on your first active carrier; the trucks, drivers and paperwork all follow the carrier you pick.

Carrier logins open straight onto Routing, with no Scheduling tab.

## Assign orders to trucks

- The Unassigned column (left) lists every order for that date and carrier that isn't yet on a truck.
- Click Add Truck to add a truck run — choose the truck and driver.
- Drag an order from Unassigned onto a truck to assign it, and set each drop's ETD as needed.
- To put one order line on more than one truck, click the split icon on the order card (Admin and Super User logins), add a split for each part, set its pallets and click **Split**.

![Routing — unassigned orders ready to allocate to trucks](../../../assets/routing1.png)

## Route and save

- Once orders are on a truck, Turfware calculates the run and shows the route on the map (each stop lettered A, B, C…). Each truck shows its Run number and the Capacity used (pallets on the truck against its capacity). If the truck has a maximum number of drops set, it also shows **Drops** used against that maximum.
- Changes save automatically. Every drag, driver change and ETD change is saved as you make it, so there's nothing to click to save.
- **ETDs and Leave Depot.** You set the first drop's ETD and Turfware works out the rest from the route. Turn on the truck's **Manual** switch to set the Leave Depot time and every drop's ETD yourself.
- **Run order.** Use the up and down arrows beside a truck's Run number to change its run order. Turn on **By driver** (above the trucks) to list runs by driver instead; the arrows then set the order each driver works their runs (*Driver #*), which is the order the driver app shows them.
- **Docket.** Open the arrow next to the truck's **Save** button and click **Generate Docket**. The delivery docket for that truck opens as a PDF.
- **Delete.** The same menu has **Delete**, which removes the truck run and sends its orders back to Unassigned.

![Routing — orders allocated to a truck, with the calculated route](../../../assets/routing2.png)

## Tell customers their delivery window

Once a truck's run is set, open the arrow next to that truck's **Save** button and click **Send Confirmation**. Every customer with an order on that truck gets the *Delivery Confirmation* email (and SMS to the site contact, if switched on), telling them the window their turf is due in. It isn't sent automatically — this click is what sends it.

- The window is the drop's ETD with your buffers either side, set under Company Information → [Notifications](../../turfware-setup/farm-setup/company-information.md#notifications) (for example *5–9am* for a 7:00am drop with a 2-hour buffer).
- After sending, the item reads **Resend Confirmation** — use it if the run changes.
- If every drop on the truck is a depot hand-over (a leg of [multi-leg freight](../../order-management/creating-and-managing-an-order.md#multi-leg-freight)), the item reads **Send depot notice** instead. It tells the depot the hand-over is coming; the customer hears from the truck that does the final delivery.
- Edit the wording under [Notifications](../../notifications/index.md#orders) → *Delivery Confirmation*.

## Dockets and reports

Next to Add Truck, the **Dockets and reports** menu produces paperwork for the selected carrier and date:

- **Transport report — Excel**
- **Transport report — PDF**
- **Freight booking CSV** — the file you import into your carrier's booking system.

The files are named *Transport_report_<carrier>_<date>*. Only **confirmed** runs are included (confirm them with **Confirm Orders** on the [Scheduling board](how-to-use-the-scheduler.md#daily)).

The Excel and PDF transport report has one row per turf line per leg: Order no., Delivery date, Pickup from, Customer, Address, Suburb, State, Post code, Site contact, Site phone, Customer email, Delivery instructions, Turf, Qty m², Pallets, Pallet type, Pallet code, Est. kg, Via depot and Depot address.

- For a multi-leg order, the linehaul carrier's report for the leg date shows the depot as the destination; the delivering carrier's report for the delivery date shows the depot as the pickup. *Via depot* and *Depot address* are blank on a single-leg order.
- *Est. kg* comes from each turf variety's weight per m² ([Farm Settings → Turf](../../turfware-setup/farm-settings/turf-varieties.md#4-cutting)); *Via depot* and *Depot address* from the carrier's [depot](../../turfware-setup/farm-settings/carrier-settings.md#depot).
- *Pickup from* is the farm's address on the Excel and the farm's name on the PDF.

The **Freight booking CSV** uses the column layout carrier systems import: the delivery date, sender details (the farm, or the depot on a later leg), receiver details (the customer and delivery address), special instructions, quantity and pallet code, then Turf, Qty m², Pallet Type, Est. kg, Via Depot and Depot Address on the end. The **sender contact** on the file — the email and phone your carrier will use to reach you — comes from your own Company Details (System Settings → [Company Information](../../turfware-setup/farm-setup/company-information.md)), so check those are your business's details, not a placeholder.
