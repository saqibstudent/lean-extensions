![Lean Bookings](../assets/lean-bookings.png)

# Lean Bookings for WooCommerce

Appointments, classes and rentals with a calendar and no double bookings.

Tick "Bookable" on a product and customers pick a date and time before adding it to the basket. Places are held at checkout and confirmed on payment, so two people never get the same slot.

**[Get Lean Bookings](https://leanextensions.com/plugins/bookings/)** · [Full documentation](https://leanextensions.com/docs/bookings/) · [Compare with WooCommerce Bookings](https://leanextensions.com/compare/woocommerce-bookings/)

## Features

- Person types with their own prices, such as adult and child
- Resources such as boats, rooms or staff, each with its own places
- Calendar feed for Google, Apple and Outlook, and a month and week calendar
- Opening hours per weekday, with breaks
- Minimum notice, booking window and closed dates
- Availability checked in the basket and again at checkout
- Cancelled, failed or refunded orders release the place
- My Account > Bookings for customers
- Upcoming and past bookings list with confirm, cancel and done
- Booking time in order emails
- Calendar in the add-to-cart form, or anywhere with a shortcode

## Requirements

- Version 1.1.0
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor.

- The calendar appears inside the add-to-cart form automatically, including Elementor, Bricks and block-theme product templates.
- If a builder template skips WooCommerce's standard hook, a fallback adds the calendar to the form anyway.
- To place it yourself in any builder, use `[lean_booking_form]`.

## Setting up

1. Edit a simple product and tick **Bookable**.
2. Open the **Booking** tab and choose **Customers book**: time slots or whole days.
3. For time slots set the **Slot length (minutes)** and an optional **Gap between slots**. For whole days set **Minimum days** and **Maximum days**; the price is per day.
4. Add opening hours per weekday (with breaks if you need them) and **Places per slot or day**.
5. Set **Minimum notice (hours)**, **Bookable up to (days ahead)** and any **Closed dates**.

## Two ways to book

- **Time slots**: appointments, lessons, classes and tours
- **Whole days**: equipment hire, rooms and vehicles. Customers pick their first and last day
Places per slot: 1 for one-to-one appointments, more for classes or several identical items to hire. The quantity a customer buys uses that many places.


## No double bookings

Availability is checked when a booking is added, when the basket is shown and again at checkout, in the classic and the block checkout. Placing the order holds the place, payment confirms it, and cancelled, failed or refunded orders release it.


## Managing bookings

**Lean > Bookings** lists upcoming and past bookings by day, with filters, and lets you confirm, cancel or mark them done. Customers see theirs under **My Account > Bookings**, and order emails show the booking time.


## Page builders

The calendar appears inside the add-to-cart form automatically, with a fallback for builders that don't use the standard hook. You can also place it with the shortcode below.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_booking_form]` | The booking calendar for the current product |

## Questions

**Which time zone is used?**  
Your site's time zone under Settings > General.

**Can customers book variable products?**  
Bookings work on simple products in this version.

**Do people need an account?**  
No. Guests can book; logged-in customers also see their bookings in My Account.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£48 a year, or £120 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official WooCommerce Bookings costs £193 a year.
