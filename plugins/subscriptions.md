![Lean Subscriptions](../assets/lean-subscriptions.png)

# Lean Subscriptions for WooCommerce

Recurring payments through Stripe, with a real WooCommerce order for every renewal.

Turn any product into a monthly or yearly subscription. Stripe handles the schedule, retries and card updates; WooCommerce keeps a renewal order for every payment, so emails, reports and invoices keep working.

**[Get Lean Subscriptions](https://leanextensions.com/plugins/subscriptions/)** · [Full documentation](https://leanextensions.com/docs/subscriptions/) · [Compare with WooCommerce Subscriptions](https://leanextensions.com/compare/woocommerce-subscriptions/)

## Features

- A renewal order in WooCommerce for every payment
- Customers switch monthly/yearly, cancel, resume and update their card in My Account
- Subscriptions list with status views, search and "Cancel now"
- Subscribe buttons anywhere with a shortcode or a link
- Developer hooks for every lifecycle event
- Works with Lean Product Add-Ons and Lean Memberships
- Card details never touch your site

## Requirements

- Version 1.6.1
- WordPress 6.2 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor (shortcode and links).

- Put Subscribe buttons on any Elementor, Bricks or block editor page or pricing table with `[lsub_subscribe product="123"]`.
- Or link any button straight to checkout: `?lsub_subscribe=123` (add `&billing=year` for yearly).

## Setting up

1. Make sure you have a Stripe account. If the WooCommerce Stripe Payment Gateway plugin is set up, its keys are used automatically.
2. Go to **Lean > Subscriptions > Settings**. Under **Stripe connection**, if no key was found, paste your Stripe secret key.
3. In the same section click **Connect webhook**, so renewals, failed payments and cancellations sync on their own.
4. Edit a simple product, open the **General** tab and tick **Subscription**. The regular price is the monthly price.
5. Optional: add a **Yearly price**, a **Minimum term**, a trial period, a **Sign-up fee** charged with the first payment, or **Bill on day of month** for monthly plans. Customers can switch between monthly and yearly in My Account, with proration.
6. In the Stripe Dashboard open **Settings > Billing > Customer portal** and press Save once, so customers can update their card.

## How billing works

Stripe Billing runs the schedule, the retries and card updates. Lean Subscriptions creates a normal WooCommerce renewal order for every payment, so emails, reports and invoice plugins keep working.

- Billing periods: monthly, yearly, weekly or daily, or monthly and yearly on the same product
- Failed payments put the subscription on hold while Stripe retries
- A daily check compares every subscription with Stripe and creates any renewal order a missed webhook would have created
- Price changes apply to new subscribers; existing subscribers keep the price they signed up at

## Customers and My Account

Customers see every subscription under **My Account > Subscriptions**, where they can cancel, resume and update their card. Card details are stored by Stripe and never reach your site.


## Skip and pause

Turn these on under **Lean > Subscriptions > Settings**, in the **Pause and skip** section (both are off until you do). **Skip next payment** moves the next renewal on by one period, with a limit per 12 months. **Pause** stops payments for up to the number of billing periods you allow, or until the customer resumes if you permit that. Customers see "Paused until" with a **Resume now** button, and you can skip, pause or resume any subscription with the row actions on the Subscriptions tab. With Stripe renewals Lean uses the pause collection feature in Stripe, so no payment is taken and no renewal order is created for those periods; with invoice renewals no invoice is sent. A minimum term is extended by the time skipped or paused, and members of a Lean Memberships plan keep their access while paused. Emails go to the customer and to you, and can be edited in WooCommerce > Settings > Emails.

With invoice renewals, customers can also skip a renewal invoice that is waiting to be paid: the unpaid renewal order is cancelled and the next payment moves on one period. Turn on **Early renewal** (Settings, **Renewals** section) to let customers on invoice renewals pay their next renewal early with **Renew now**; the schedule then moves on from the original date, so no time is lost. Renew now is not available for Stripe renewals, because Stripe cannot renew early without changing the billing day.


## Managing subscriptions

The **Subscriptions** tab under **Lean > Subscriptions** lists every subscription with status views and counts, search by email, ID or Stripe ID, and sorting by status or next payment. Hover over a row for **Skip next payment**, **Pause…**, **Resume** and **Cancel now**; pausing and cancelling ask you to confirm first, and Cancel now also works on several subscriptions at once.


## Testing

In **Lean > Subscriptions > Settings** switch **Mode** to **Test**, paste a test secret key (sk_test_…), click **Connect webhook**, and subscribe with the card 4242 4242 4242 4242.


## Subscribe buttons anywhere

Use the shortcode below in page builders and pricing tables, or link straight to checkout with `?lsub_subscribe=123` (add `&billing=year` for yearly). Normal add-to-cart links for subscription products are redirected automatically.


## Subscribe and save (1.4.0)

On a subscription product tick **Also sell as a one-off purchase** and set a **Subscription discount %**. The product page offers a one-time purchase through your normal checkout, or a subscription at the discounted price. The discount applies to the monthly and yearly prices, not the sign-up fee. Without the tick, the product stays subscription only.


## Invoice renewals with any payment method (1.4.0)

Set **Renewal payments** to **Invoice by email** to use any payment method. The first purchase goes through your WooCommerce checkout; when it is paid, the subscription starts. On each renewal date a pending renewal order is created and the customer gets an email with a pay link. A reminder goes after 3 days and the subscription goes on hold after 7 days if unpaid (both adjustable); paying reactivates it. Customers see Pay now, Cancel and Resume in My Account. The billing day setting works with Stripe renewals only, and invoice subscriptions are for one item.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lsub_subscribe product="123"]` | Monthly and yearly buttons for product 123 |
| `[lsub_subscribe product="123" billing="month"]` | Monthly only |
| `[lsub_subscribe product="123" billing="year" label="Go yearly"]` | Yearly only, with your own button text |

## Developer hooks

| Action | When |
|---|---|
| `lsub_subscription_activated( $subscription, $order )` | A new subscription is paid |
| `lsub_subscription_renewed( $subscription, $order )` | A renewal payment succeeded |
| `lsub_subscription_payment_failed( $subscription, $invoice )` | A payment failed |
| `lsub_subscription_status_changed( $subscription, $old, $new )` | Any status change |

## Questions

**Which payment methods work?**  
Anything Stripe Checkout supports for recurring payments in your country: cards, Apple Pay, Google Pay, Link and some bank debits.

**Do I need the WooCommerce Stripe Payment Gateway plugin?**  
No. If it is installed, its keys are reused. Otherwise paste your secret key in Lean > Subscriptions > Settings.

**How do I stop licence keys or accounts being created twice?**  
Renewal orders carry the meta `_lsub_renewal = yes`, so fulfilment code can skip them.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£54 a year, or £135 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official WooCommerce Subscriptions costs £216 a year.
