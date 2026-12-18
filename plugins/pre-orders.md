![Lean Pre-Orders](../assets/lean-pre-orders.png)

# Lean Pre-Orders for WooCommerce

Take pre-orders before release and email customers when sold-out products return.

Take pre-orders with a release date, paid now or paid at release. When something sells out, customers leave their email and get one message the moment it is back.

**[Get Lean Pre-Orders](https://leanextensions.com/plugins/pre-orders/)** · [Full documentation](https://leanextensions.com/docs/pre-orders/) · [Compare with WooCommerce Pre-Orders](https://leanextensions.com/compare/woocommerce-pre-orders/)

## Features

- Pay-at-release works with any payment method
- Deposits: part now, the balance by pay link at release
- Customers switch between deposit and full payment in the basket
- Optional maximum pre-orders, with "Only X places left"
- Optional countdown to the release
- Optional pre-order fee per product
- Email everyone who pre-ordered, change the release date or cancel all at once
- Keep pre-orders in their own checkout if you prefer
- Customers can cancel only unpaid pre-orders
- Orders with two pre-orders wait for the later one
- See who is waiting for what, and email them by hand
- Download each waiting list as a CSV
- Works with the block checkout and the classic checkout

## Requirements

- Version 1.3.1
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor.

- The "Pre-order now" button, release date and back-in-stock form use WooCommerce's standard add-to-cart area, so they appear in Elementor, Bricks and block-theme product templates that include the add-to-cart element.

## Setting up

1. Edit a product, open the **Inventory** tab and tick **Pre-order**.
2. Set a **Release date** and an optional **Release time** (your shop's time zone), or leave the date empty to release by hand. Optionally set **Maximum pre-orders**.
3. Optional: edit the "Pre-order now" button and the "Available from {date}" message under **Lean > Pre-Orders > Settings**.
4. Back in stock emails work straight away on out-of-stock products.

## Pre-orders

- Customers pay now, or choose **Pay when it is released**: nothing is charged today, and at release they get an email with a link to pay with any of your payment methods
- Orders wait in a **Pre-ordered** status, separate from orders you can ship now
- On the release date, or when you click **Release now**, paid orders move to Processing and the customer is told it is on its way
- Optional: keep pre-orders in their own checkout, so nothing waits for them
- Works with the block checkout and the classic checkout

## Deposits

Take part of the price now and the rest at release. Set a shop default under **Lean > Pre-Orders > Settings**, in the **Deposits** card, and override it on each product in the Inventory tab: no deposit, deposit required, or let customers choose **Pay deposit** or **Pay in full**. The deposit is a percentage or a fixed amount per item; shipping and any pre-order fee are paid with it. The basket and both checkouts show **Due at release** under the totals. At release the order goes on hold and the customer is emailed a link to pay the balance with any payment method you offer, with a reminder after a few days (you choose) and hourly retries if the email cannot be sent. The order screen shows the deposit, the balance and its status, with buttons to resend the link or mark the balance as paid, and My Account shows a **Pay balance** button.


## Back in stock

- An "Email me when it is back" form on out-of-stock products and out-of-stock variations
- One email when it is back, sent in small batches in the background
- A one-click "remove me" link in every email, and a **My alerts** page in My Account
- Optional double opt-in: people confirm by email before they are on the list
- See who is waiting for what on the **Back in stock** tab, email them by hand, or download a CSV
- Spam protection without a captcha

## Pre-order fee (1.1.0)

Set an optional **Pre-order fee** in the product's Inventory tab. It is added once per product as a "Pre-order fee" line, and shown on the product page.


## Email, release date and cancel (1.1.0)

On the **Pre-orders** tab of **Lean > Pre-Orders**, each product has row actions (**Manage**, **Email**, **Change date**, **Release now**, **Cancel all**) to email everyone who pre-ordered it, change the release date (optionally emailing customers), or cancel all its pre-orders with optional refunds through your payment method. Pay-at-release customers are never charged when you cancel.


## Pre-order limits (1.3.0)

Set **Maximum pre-orders** in the product's Inventory tab, or **Maximum pre-orders for this option** on a variation. Leave it empty for no limit. When it is reached the product shows "Pre-orders full" and can't be added. In the **Pre-order limits** card of **Lean > Pre-Orders > Settings**, **Places left** shows "Only 3 pre-order places left", and **When full** shows the sign-up form and emails people when places open up or the product is released.


## Release time and countdown (1.3.0)

Add a **Release time** next to the release date (your shop's time zone, Settings > General); with no time, release happens at the start of the day. Releases run through WooCommerce's scheduled actions, usually within a minute. Tick **Countdown** in Lean > Pre-Orders > Settings to show the time left on the product page; it is printed by the server so nothing jumps, and drops the seconds for visitors who prefer reduced motion.


## Deposits and paying at release (1.3.0)

**Change in the basket** (on by default) lets customers switch between "Pay deposit" and "Pay in full" in the classic and block basket, for products where they choose. Fixed coupons on deposit pre-orders are now shared between today and the balance in proportion, so their full value is given. "Pay when it is released" emails are tried again every hour if they can't be sent, and an optional **Pay-at-release reminder** (off by default) follows if the order is still unpaid.


## Back in stock (1.3.0)

New options in the **Back in stock** card of **Lean > Pre-Orders > Settings**: **Double opt-in** emails a confirm link first; **On backorder** also emails people when a product goes on backorder (otherwise only when it is in stock); **Place the form** adds the form automatically in classic themes, block themes and the Elementor and Bricks add-to-cart elements. To place it yourself, use `[lean_back_in_stock]` (or `[lean_back_in_stock product="123"]`) or the **Back in stock form** block, and untick Place the form. Customers see and remove their alerts under **My alerts** in My Account.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_back_in_stock]` | The back in stock form for the current product (add product="123" to use it anywhere) |

## Questions

**Does "Pay when it is released" need a special gateway?**  
No. The customer pays through your normal checkout payment page, so any gateway works.

**What if one order has two pre-orders with different dates?**  
It moves on when the last of them is released.

**How does the pre-order limit count?**  
Units on pre-order orders that are Pending payment, Pre-ordered or On hold count until release; cancelled, failed and refunded orders give their places back. The limit is checked in the basket and again at checkout, but two checkouts in the very same second are not locked against each other, so in rare cases a limit can be passed by one. A Pending payment order holds its place until it is paid, cancelled or deleted.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£46 a year, or £115 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official WooCommerce Pre-Orders costs £185 a year.
