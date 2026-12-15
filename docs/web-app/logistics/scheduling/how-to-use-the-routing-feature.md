---
title: "How to use the routing Feature"
---

# How to use the routing Feature

Routing is where you build each carrier's truck runs for a day and let Turfware map the route.

## Open Routing {#open-routing}

Switch to the blue Routing button (top left) to open the Routing page. Pick the date, then choose the carrier you're routing from the **Carrier** dropdown (top right). Routing shows one carrier at a time and opens on your first active carrier; the trucks, drivers and paperwork all follow the carrier you pick.

Carrier logins open straight onto Routing, with no Scheduling tab.

If you use [Turfware Trade](../../turfware-trade/index.md), the **Carrier** dropdown also lists each connected supplier as *Supplier name · Turfware Trade*. Picking one shows that supplier's runs that carry your orders. They're read only.

### Refresh {#refresh}

The **Refresh** button (circling arrows) sits between the Carrier dropdown and Add Truck. Click it to reload the board with the latest jobs and truck capacity, including any [truck overrides](../../turfware-setup/farm-settings/carrier-settings.md#truck-overrides) saved since you opened the page.

## Assign orders to trucks {#assign-orders}

- The Unassigned column (left) lists every order for that date and carrier that isn't yet on a truck.
- Click **Add Truck** to add a truck run — choose the truck and driver. Only trucks working that day are listed: a truck with a truck override of 0 pallets for that date is left out, and a hire truck only shows on the dates it has an override for.
- Drag an order from Unassigned onto a truck to assign it, and set each drop's ETD as needed.
- To put one order line on more than one truck, click the split icon on the order card (Admin and Super User logins), add a split for each part, set its pallets and click **Split**.

![Routing — unassigned orders ready to allocate to trucks](../../../assets/routing1.png)

## Route and save {#route-and-save}

- Once orders are on a truck, Turfware calculates the run and shows the route on the map (each stop lettered A, B, C…). Each truck shows its **Run #**, and the **Capacity** used: the pallets on the truck against what it can carry that day. If the truck has a maximum number of drops, it also shows **Drops** used against that maximum.
- Capacity and Drops follow any [truck override](../../turfware-setup/farm-settings/carrier-settings.md#truck-overrides) for that truck on that date. Otherwise they use the truck's number for that weekday.
- A drop is one delivery address. Two orders going to the same address count as one drop.
- **Drops are a hard limit.** Once a truck has reached its maximum, Turfware won't let another drop onto it: *This truck has reached its max drops (N). Remove a drop before adding another.*
- **Pallets only warn.** You can load a truck past its capacity. The Capacity figure turns red and Turfware shows *This delivery is over capacity*.
- Changes save automatically. Every drag, driver change and ETD change is saved as you make it, so there's nothing to click to save.
- **ETDs and Leave Depot.** You set the first drop's ETD and Turfware works out the rest from the route. Turn on the truck's **Manual** switch to set the Leave Depot time and every drop's ETD yourself.
- **Delete.** Open the arrow next to the truck's **Save** button and click **Delete**. This removes the truck run and sends its orders back to Unassigned.

![Routing — orders allocated to a truck, with the calculated route](../../../assets/routing2.png)

## Run order {#run-order}

Each truck's runs for the day are numbered 1, 2, 3 and so on (**Run #**). The board lists runs by truck, then by run number.

- Use the up and down arrows beside a truck's **Run #** to move a run earlier or later for that truck. The other runs renumber to fill the gap.
- Turn on **By driver** (above the trucks) to list runs by driver instead. The arrows then set the order each driver works their runs that day. Each truck shows this as **Driver #** beside the driver.
- The Delivery App shows each driver their runs in **Driver #** order, as Run 1, Run 2 and so on. See [Run order in the Delivery App](../../../delivery-app/using-the-delivery-app.md#run-order).
- When you give a driver a run, it joins their day by its Leave Depot time. A run with no Leave Depot time goes last. After that, only the arrows change the order.
- If one driver has two runs that overlap in time, Turfware warns you, for example *Driver also has Truck 2 run 1 leaving 06:00.* The change is still saved.

## Delivery dockets {#delivery-dockets}

To print one truck's docket, open the arrow next to the truck's **Save** button and click **Generate Docket**. The delivery docket for that truck opens as a PDF.

The truck needs its Leave Depot time and an ETD on every drop first. If one is missing, Turfware says so (*Please enter the pick up time.* or *Please enter the est time of delivery for each order.*) and doesn't open the docket.

To print every truck's docket for the carrier and date at once, use **Day docket — PDF** in [Dockets and reports](#dockets-and-reports).

On a [multi-leg](../../order-management/creating-and-managing-an-order.md#multi-leg-freight) order, each docket shows that truck's leg only. A leg that ends at a depot shows the depot's name, address and contact as the drop. A leg that starts at a depot shows the depot as the pickup.

## Tell customers their delivery window {#tell-customers-their-delivery-window}

Once a truck's run is set, open the arrow next to that truck's **Save** button and click **Send Confirmation**. Every customer with an order on that truck gets the *Delivery Confirmation* email (and SMS to the site contact, if switched on), telling them the window their turf is due in. It isn't sent automatically — this click is what sends it.

- The window is the drop's ETD with your buffers either side, set under Company Information → [Notifications](../../turfware-setup/farm-setup/company-information.md#notifications) (for example *5–9am* for a 7:00am drop with a 2-hour buffer).
- After sending, the item reads **Resend Confirmation** — use it if the run changes.
- If every drop on the truck is a depot hand-over (a leg of [multi-leg freight](../../order-management/creating-and-managing-an-order.md#multi-leg-freight)), the item reads **Send depot notice** instead. It emails the depot the *Depot Handover* notice; the customer hears from the truck that does the final delivery. See [Depot handover notice](../../../delivery-app/delivering-an-order.md#depot-handover).
- Edit the wording under [Notifications](../../notifications/index.md#orders) → *Delivery Confirmation*.

## Dockets and reports {#dockets-and-reports}

Next to Add Truck, the **Dockets and reports** menu produces paperwork for the selected carrier and date:

- **Day docket — PDF** — the delivery dockets for every truck run that carrier has that day, in one PDF.
- **Transport report — Excel**
- **Transport report — PDF**
- **Freight booking CSV** — the file you import into your carrier's booking system.

![Routing — the Dockets and reports menu: Day docket, Transport report (Excel or PDF) and Freight booking CSV](../../../assets/routing-dockets-menu.png)

### Day docket {#day-docket}

The day docket only holds orders that are on a truck. Like **Generate Docket**, it needs every truck's Leave Depot time and every drop's ETD first.

If any order for that day is still in the Unassigned column, Turfware warns you before it prints, for example *1 order for this day is not on a truck and won't be on the docket: #12345 Sample Landscaping.* It names up to five orders, then "and N more".

- **Go back** — closes the warning so you can put those orders on a truck.
- **Print anyway** — opens the docket without them.

The old Deliveries board page now opens Logistics → Scheduling on the same date, so a bookmark to it still works. Print the day docket from Routing.

### Transport report and freight booking CSV {#transport-report}

The files are named *Transport_report_<carrier>_<date>*. Only **confirmed** runs are included (confirm them with **Confirm Orders** on the [Scheduling board](how-to-use-the-scheduler.md#daily)).

The Excel and PDF transport report has one row per turf line per leg: Order no., Delivery date, Pickup from, Customer, Address, Suburb, State, Post code, Site contact, Site phone, Customer email, Delivery instructions, Turf, Qty m², Pallets, Pallet type, Pallet code, Est. kg, Via depot, Depot address and Forward to.

- For a multi-leg order, the linehaul carrier's report for the leg date shows the depot as the destination; the delivering carrier's report for the delivery date shows the depot as the pickup. *Via depot* and *Depot address* are blank on a single-leg order.
- *Est. kg* comes from each turf variety's weight per m² ([Farm Settings → Turf](../../turfware-setup/farm-settings/turf-varieties.md#4-cutting)); *Via depot* and *Depot address* from the carrier's [depot](../../turfware-setup/farm-settings/carrier-settings.md#depot).
- *Pickup from* is the farm's address on the Excel and the farm's name on the PDF.
- On an order where the customer's own freight takes it on from a depot ([Forward to](../../order-management/creating-and-managing-an-order.md#forward-to)), *Customer* is that freight company and *Forward to* is where it's going. *Forward to* is blank on any other order.

The **Freight booking CSV** uses the column layout carrier systems import: the delivery date, sender details (the farm, or the depot on a later leg), receiver details (the customer and delivery address), special instructions, quantity and pallet code, then Turf, Qty m², Pallet Type, Est. kg, Via Depot, Depot Address and Forward To on the end. The **sender contact** on the file — the email and phone your carrier will use to reach you — comes from your own Company Details (System Settings → [Company Information](../../turfware-setup/farm-setup/company-information.md)), so check those are your business's details, not a placeholder.
