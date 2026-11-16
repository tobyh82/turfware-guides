---
title: "Variables"
---

# Variables (merge fields)

A variable is a placeholder you drop into an email or SMS — like `[FIRST_NAME]` or `[ORDER_NUMBER]` — that Turfware swaps for the real value when the message sends. In the Email body or SMS body, click the **Variables** dropdown and choose one to insert it.

Each template offers the variables that make sense for it, so the list you see changes from one notification to the next. The Variables dropdown always shows the full list of fields available for the template you're editing — it's the best source of truth, and clicking one inserts it for you. The lists below cover the common ones.

![The Variables dropdown in a notification — customer name split into First / Last / Business, alongside payment and order-detail fields](../../assets/om-notification-variables.png)

## Customer name

Greet customers naturally and show the business name where you need it:

- `[FIRST_NAME]` — the customer's first name (e.g. "Hi Sarah,").
- `[LAST_NAME]` — their last name.
- `[BUSINESS_NAME]` — the business name on its own.
- `[CONTACT_NAME]` — first and last name together (a person, never the business).
- `[CUSTOMER_NAME]` — the customer's display name (kept for existing templates).
- `[CUSTOMER_EMAIL]` — the customer's email address.
- `[CUSTOMER_PHONE]` — the customer's phone number.

## Order & delivery

- `[ORDER_NUMBER]` — the order number. The Order Confirmation templates (delivery and pick up) offer `[ORDER_NO]` instead — use whichever the dropdown shows.
- `[DELIVERY_DATE]` — the scheduled delivery date.
- `[DELIVERY_START_TIME]` / `[DELIVERY_END_TIME]` — the delivery window.
- `[ETA_FROM]` / `[ETA_TO]` — the live "on the way" ETA window.
- `[DELIVERY_ADDRESS]` — the delivery address. Some templates offer `[ADDRESS]` and `[SUBURB]` instead.
- `[PICK_UP_LOCATION]` — where a pick-up order is collected from (Order Confirmation – pick up).
- `[SITE_CONTACT]` / `[SITE_CONTACT_NO]` — the on-site contact name and phone.
- `[GRASS_NAMES]` — the turf varieties on the order.
- `[SIZE_SQM]` — total square metres ordered (`[QTY_M2]` in the quote and on-hold templates).
- `[NUMBER_OF_PALLETS]` — pallet count.
- `[PO_NUMBER]` — the customer's purchase-order number.
- `[DELIVERY_INSTRUCTIONS]` — the delivery notes for the customer.
- `[ITEMS]` — the itemised order lines. In the Customer Quote it also carries the *Accept quote & pay deposit* button.
- `[DELIVERY_IMAGES]` / `[DELIVERY_SIGNATURE]` — the driver's delivery photos and the customer's signature (Order Delivered Email).

## Money & payment

- `[ORDER_TOTAL]` / `[GRAND_TOTAL]` — the order total (inc GST). Both give the same figure.
- `[BALANCE_OWING]` — how much is still owed.
- `[AMOUNT_PAID]` / `[AMOUNT_DUE]` — amounts paid and due.
- `[INVOICE_NUMBER]` — the invoice number.
- `[PAYMENT_LINK]` — a click-to-pay link for the invoice.
- `[DEPOSIT_PERCENT]` / `[DEPOSIT_AMOUNT]` — deposit as a percentage or a dollar amount.
- `[PAYMENT_TERMS]` — in the Customer Quote only: a fixed sentence saying what deposit is due when the quote is accepted. It isn't the customer's payment terms.

## Quotes

- `[QUOTE_ID]` / `[QUOTE_DATE]` — the quote number and date.
- `[CUSTOMER_ADDRESS]` / `[QUOTE_ADDRESS]` — the customer's address and the address the quote is for.
- The accept-and-pay-deposit button has no variable of its own — it comes with `[ITEMS]`.

## Delivery & logistics

- `[DRIVER_PHONE]` — the driver's phone.
- `[CARRIER_NAME]` — the carrier (delivery company).
- `[SCHEDULE_LINK]` — a *Schedule* button for the carrier (carrier notices).
- `[NOTES]` — the note added when an order is taken off a carrier's schedule (Remove Order Carrier).
- `[DEPOT_NAME]` / `[DEPOT_CONTACT_NAME]`, `[PALLET_COUNT]` and `[DROP_START_TIME]` / `[DROP_END_TIME]` — the depot, its contact, the pallets coming and the drop window (Depot Handover).

## Your business

- `[ORG_NAME]` — your business name.
- `[ORG_CONTACT_NO]` — your business phone.
- `[ORG_ABN]` — your ABN.
- `[ACCOUNTS_EMAIL]` / `[ACCOUNTS_PHONE]` — your accounts-team email and phone.
- `[GOOGLE_URL]` — your Google review link (as a button).

## Staff app invitations

- `[USER_FIRST_NAME]` — the staff member's first name.
- `[OTP_CODE]` — the one-time sign-in code (Delivery app code).
- `[PASSWORD_BUTTON]` / `[DOWNLOAD CUTTING APP]` — an *Update Password* button and a link to download the Harvesting App (Cutting app invitation).

!!! tip "Preview before you save"
    After inserting variables, use the Email / SMS Preview on the right to check the layout and branding. The preview shows variables as their placeholders (for example `[FIRST_NAME]`), not real values — to see a message with real details, set the template to Testing and trigger it (see [Editing a notification](editing-a-notification.md#configuration)).
