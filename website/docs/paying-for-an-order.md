---
id: paying-for-an-order
title: Placing and Paying for an Order
sidebar_label: Placing and Paying
sidebar_position: 1.6
---

# Placing and Paying for an Order

This guide follows a customer through checkout in the **Shop (mobile) app**: choosing delivery or takeaway, placing the order, paying in cash or by card, and what happens if the customer changes their mind or a payment fails. After the order is placed, see [Live Tracking](./live-tracking.md) for the delivery stages.

:::note
Everything on this page is taken from the Shop app screens shown in the screenshots. The screenshots come from an earlier release, so layout, wording and styling may differ slightly in the version you run. Which payment options are available to your customers depends on how your platform is set up; this page does not describe server-side payment configuration.
:::

## Overview

| Step | What the customer does | What they see |
| --- | --- | --- |
| 1. Choose how to receive the order | Flips the **Takeout / Delivery** switch at the top of the product list | Products available for that mode, each with a **Buy for** button showing the price |
| 2. Place the order | Taps **Buy for …** on a product, or opens **Details** first | An order pop-up that starts with **We're preparing the order!** |
| 3. Pay | Pays **in cash** to the carrier or the store, or taps **Pay with Card** | A cash reminder, or a card form with the amount to pay |
| 4. Confirm | Receives the goods and taps **Got It!** (takeaway) or follows the delivery to **Order Completed!** | A green **The order is paid …!** banner after a card payment |
| 5. Change of mind | Taps **Undo** | An **Are you sure?** confirmation |

## Choose delivery or takeaway

The product list has a **Takeout / Delivery** switch in the top bar. The switch is hidden while the customer has an order in progress.

![Product list in delivery mode](/shop/mobile/products/products_list_delivery.png)

Open **Details** on a product to see its images and description. The **Buy for** button at the bottom shows the price and places the order.

![Product details with the Buy button](/shop/mobile/products/product_details.png)

## Place the order

After the customer taps **Buy for …**, an order pop-up opens with the message **We're preparing the order!** and an estimated time, for example *You will get it in 30-60 minutes.* An **Elapsed time** counter starts running.

The pop-up differs by mode:

- **Delivery.** It shows the **We → Carrier → You** progress indicator. The cash reminder tells the customer how much to have ready, for example *Prepare your wallet (95.00$ in cash).* The buttons are **Undo** and **Pay with Card**. **Pay with Card** appears only when the store has card payments enabled.

  ![Delivery order pop-up](/shop/mobile/order/delivery_popup1.png)

- **Takeaway.** It shows the store name, the store address and the store phone number. It also shows a map from the customer to the store. The buttons are **Undo**, **I'm here** (the customer has arrived at the store) and, when the store has card payments enabled, **Pay with Card**.

  ![Takeaway order pop-up](/shop/mobile/order/takeaway_popup.png)

After **I'm here**, the screen shows the ordered product with a QR code and the order number (for example `#01282019-9`). In the pop-up layout, **Show Products** and **Show QR Code** switch between the two. The customer shows the code at the store to identify the order. Orders placed inside a store show **Got It!** instead of **I'm here**.

![Takeaway pop-up with the QR code and order number](/shop/mobile/order/takeaway_popup_barcode.png)

## Pay in cash

If the customer does not pay in the app, the pop-up tells them what to prepare: **Prepare your wallet (… in cash).** The amount in this message is the amount due. For a delivery, the carrier's screen also shows the amount the customer has to pay (see [Live Tracking](./live-tracking.md)).

## Pay by card

Tap **Pay with Card** in the order pop-up. A card form opens with:

- the product name and description;
- an **Email** field;
- a **Card** field, where the customer enters the card number, expiry date (MM / YY) and CVC;
- a **Pay** button that shows the amount to charge, for example *Pay $10.00*, and a **Cancel** button.

If the customer has a saved card, the button reads **Pay with \*1234** (the last four digits) and charges that card. Once a delivery order is paid, the button shows **Paid**. On a takeaway order it disappears.

![Card payment form](/shop/mobile/order/pay_cc_stripe.png)

The screenshot shows the older, Stripe-hosted form of an earlier release, with a yellow **TEST MODE** badge from a test payment setup. The current app shows its own form with the fields listed above.

When the payment succeeds, a green banner appears at the top of the order pop-up, for example **The order is paid $63!**, and the cash reminder is no longer shown.

![Takeaway order after a successful card payment](/shop/mobile/order/takeaway_popup_paid.png)

Orders placed inside a store (a store picked on the **Merchants** screen) show the same banner, together with the store name and phone number.

![Paid order opened from the order info screen](/shop/mobile/in-store/order_info_paid.png)

### If the payment fails

If the card is declined or the charge fails, the app shows **Payment failed. Please try again.** The order stays open, so the customer can tap **Pay with Card** again or pay in cash. Other messages the customer may see:

- **Card payment is not available in this app.** Card payments are not set up for this app.
- **The card form could not load. Check your connection and try again.**
- **We could not save your email, so your card was not charged.** The customer checks the email or uses another one, then tries again.
- **This order is already paid. You do not need to pay again.**

### If the store cannot process the order

**Processing Went Wrong! Please try again.** is not a payment error. It appears when the store could not prepare the order. The pop-up then shows only an **Ok** button. **Ok** closes the pop-up and cancels the order, and a card payment is refunded.

![Processing went wrong message](/shop/mobile/order/failed.png)

## Change your mind: Undo

**Undo** in the order pop-up opens an **Are you sure?** confirmation:

> Undo will return you the money, but you will **lose** the order!

- **No** closes the message and keeps the order.
- **Yes** cancels the order.

![Undo confirmation](/shop/mobile/order/cancel.png)

## Finish the order

- **Takeaway.** When the order is ready and the customer has the goods, tap **Got It!** to finish the order.
- **Delivery.** The last stage is **Order Completed!** with the message *Thanks for using Ever* and a **Bon appetit!** button. See the stages in [Live Tracking](./live-tracking.md).

![Delivery order completed](/shop/mobile/order/delivery_popup4.png)

## Review past orders

The **Order history** screen lists each order with the store, the delivery address, the date and time, the total and the ordered products. A coloured label next to the date shows the state: **Pending** while the order is being prepared or delivered, then the delivery time in minutes (or **In Delivery**, **Canceled** or **Failed**) for a delivery, and **Completed** for a takeaway order.

![Order history](/shop/mobile/orders/orders_history.png)

## What this page does not cover

The Shop app screens do not show how payments are configured for a deployment (payment provider account, keys, supported currencies, or refunds beyond the **Undo** message above). Those are set up on the platform side and are not described here.
