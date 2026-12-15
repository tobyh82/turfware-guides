---
title: "Quotes"
---

# Quotes

A quote is a priced proposal you send a customer before it becomes an order. Quotes live on their own list and don't enter any operational workflow until they're accepted and converted.

## Where to find it

Left-hand navigation → Order Management → Quotes. The menu item shows a red count of quotes that haven't been sent yet.

The list shows Quote No., Customer, Delivery Address, Size m2, Pallets, Created Date, Delivery Date and Quote Email Sent.

## Create a quote

Click the green Create Quote button (top left). Build it exactly like an order — customer, turf, products, delivery — see [Creating & Managing an Order](creating-and-managing-an-order.md). You can put the same turf, product or service on more than one line, as on an order (see [The same item on several lines](creating-and-managing-an-order.md#same-item-several-lines)).

![Quotes list with the Create Quote button](../../assets/om-quotes-list.png)

!!! tip "Decimal quantities on products & services"
    Products and services now accept decimal quantities — up to two places, e.g. 2.5 — where the item is sold by measure, so you can quote part-loads or fractional units. Whole-unit items stay whole numbers, and every total, including GST and any deposit, recalculates to the cent. (This applies on orders too, since quotes are built the same way.)

## Send a quote

Open the quote and click Send Quote. You can review or edit the email subject, content and recipient, add attachments (up to 3 files — PDF, JPG or PNG, 5MB each), and set a deposit percentage. Untick **Deposit Required** if the customer doesn't need to pay a deposit.

Only Administrators and super users can send a quote — anyone else gets an error. The Deposit Payment Sawfish Account Code must also be set in Company Information (see step 1 under [Deposit + balance invoice](#deposit-final-invoice-splitting-the-invoice)), even if you're not taking a deposit.

![Send Quote — with the Preview button](../../assets/om-quote-send.png)

Click Preview to check the quote email before it goes — the preview is like-for-like with what the customer receives. The quote itemises every line — turf, products, installation, delivery and services — and shows GST correctly for your pricing setup (whether your prices are GST-inclusive or exclusive).

![Quote preview — the like-for-like email the customer receives, itemised with GST](../../assets/om-quote-preview.png)

Click Send, then confirm the recipient's email address before the quote goes out. **Save Template & Send** does the same and also saves your wording as the template for next time.

!!! note "Customer Quote template set to Testing"
    If the Customer Quote template is set to [Testing](../notifications/editing-a-notification.md#testing-mode), a yellow **Testing mode** banner at the top of Send Quote names your test email. The quote goes only to that address, not to the customer, and isn't marked as sent. If no test email is set in Company Information, nothing is sent and the popup says so.

**Choose the layout.** The **Template** picker on the Send Quote dialog lists your Sawfish invoice templates, grouped by how they lay out line items:

- **Detailed** — Description · Qty · Unit price · Amount.
- **Simple** — Description · Qty · Amount, no unit price.
- **Consolidated** — Description and Qty only, then one total — for a customer who wants the job price, not the breakdown.

Lines are a flat list without Turf / Installation / Delivery headings, and GST is correct in every layout. Leave it on *Organisation default template* to use your default. The templates themselves — their layout, logo and wording — are managed in Sawfish under Settings → Invoice Templates (see the [Sawfish help centre](https://help.sawfish.com.au/)); Turfware lists whatever is set up there. The same template is offered when you [generate the invoice](creating-and-managing-an-order.md#generate-invoice), so quote and invoice match to the cent; the **Preview** reflects the template you've chosen.

## Convert a quote to an order

When the customer says yes, an Administrator or super user opens the quote, changes its Status from Quote to **Pending** (or straight to Confirmed) and clicks Save changes. It's the same record, so it keeps its number — it now sits on [Orders Pending](orders-pending.md), ready to move through the order workflow. (If the customer accepts online, the quote moves to [Quotes Accepted](quotes-accepted.md) instead, and staff move it on from there the same way.)

Once an order has been invoiced, scheduled or cut, it can't be changed back to a Quote.

## Deposit + balance invoice (splitting the invoice) {#deposit-final-invoice-splitting-the-invoice}

For a job where you take a deposit up front and the balance later:

1. **Set the deposit account** — go to System Settings → Company Information and set the Deposit Payment Sawfish Account Code to the right Chart-of-Accounts code in your accounting system (Sawfish).
2. **Create and send the quote** — on Send Quote, enter the deposit percentage the customer needs to pay, then Send.
3. **Customer accepts and pays the deposit** — they click **ACCEPT QUOTE & PAY DEPOSIT** in the quote email (the button reads **ACCEPT QUOTE** when no deposit is required). Turfware raises the deposit invoice and takes them straight to the payment page, and the quote moves to [Quotes Accepted](quotes-accepted.md). No new order is created — it's the same record, and staff move it on to Pending or Confirmed when ready.

    Prefer to raise the deposit yourself? Choose **Send Deposit Invoice** from the quote's ⋯ menu (it's the only item there on a quote) — see [Send deposit invoice](creating-and-managing-an-order.md#deposit-invoice). It also works on a Quote Accepted or Pending order that has no invoice yet. If you've already raised it, the customer's accept button takes them to pay that invoice, so approve it rather than leaving it as a draft.
4. **Send the balance invoice** — once the order is confirmed (or while it's Pending, if it isn't on hold), open it, choose **Send Balance Invoice** from the ⋯ menu and click **Send**. The customer is emailed the invoice for the balance, with the deposit already deducted. See [Send balance invoice](creating-and-managing-an-order.md#send-balance-invoice).
