![Lean Bookings](../assets/lean-bookings.png)

# Lean Bookings for WooCommerce

Appointments, classes and rentals with a calendar and no double bookings.

Tick "Bookable" on a product and customers pick a date and time before adding it to the basket. Places are held at checkout and confirmed on payment, so two people never get the same slot.

**[Get Lean Bookings](https://leanextensions.com/plugins/bookings/)** · [Full documentation](https://leanextensions.com/docs/bookings/) · [Compare with WooCommerce Bookings](https://leanextensions.com/compare/woocommerce-bookings/)

## Features

- Person types with their own prices, such as adult and child
- Resources such as boats, rooms or staff, each with its own places
- Calendar feed for Google, Apple and Outlook, and a month and week calendar
- Deposits with the balance requested before the booking
- Reminder email before each booking, with an "Add to calendar" file
- Resources shared across products
- Import busy times from Google, Apple, Outlook or Airbnb calendars
- Opening hours per weekday, with breaks
- Minimum notice, booking window and closed dates
- Availability checked in the basket and again at checkout
- Cancelled, failed or refunded orders release the place
- My Account > Bookings for customers
- Bookings list with Upcoming, Today, Past and Cancelled views, and confirm, cancel and done
- Booking time in order emails
- Calendar in the add-to-cart form, or anywhere with a shortcode
- Add bookings by hand for phone and walk-in customers
- Optional time slots in each customer's own time zone

## Requirements

- Version 1.4.1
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

The **Bookings** tab of **Lean > Bookings** lists bookings grouped by day, with **Upcoming**, **Today**, **Past**, **Cancelled** and **All** views, search and a product filter. Hover over a row to confirm, mark done or cancel it (cancelling asks you to confirm), or select several to mark done or cancel at once. Use the **Add booking** button at the top to take a booking by phone or in person (see below). Customers see theirs under **My Account > Bookings**, and order emails show the booking time.


## Reminders and calendar files

Customers get a reminder email a set number of hours before a confirmed booking: 24 by default under **Lean > Bookings > Settings > Booking reminders**, with an override on each product (0 turns it off). It is a WooCommerce email, so you can change the subject and text or turn it off in WooCommerce > Settings > Emails. It is sent once, moves if the booking time changes, and is not sent for cancelled or refunded bookings. The order confirmation emails and the reminder carry an "Add to calendar" file for Google, Apple or Outlook, and a **Location** set on the product appears in both.


## Page builders

The calendar appears inside the add-to-cart form automatically, with a fallback for builders that don't use the standard hook. You can also place it with the shortcode below.


## Person types (1.1.0)

In the Booking tab add person types such as Adult £20 and Child £10, with a minimum and maximum per booking. Customers choose how many of each; each person uses one place and the price is the total.


## Resources (1.1.0)

Add resources such as "Kayak A" or "Sam (instructor)", each with its own places, and rename the label customers see. Customers pick one or "Any available"; availability is counted per resource and the resource shows on the order and in emails. Resources belong to one product.


## Calendar feed and calendar view (1.1.0)

The **Calendar sync** tab of **Lean > Bookings** gives a private link for all bookings or one product. Add it to Google Calendar, Apple Calendar or Outlook as a subscribed calendar (one way; calendar apps refresh it every few hours). Customers get an Add to calendar link on their order. The Calendar tab shows bookings by month or week.


## Deposits (1.2.0)

In the Booking tab tick **Take a deposit** and choose a percentage or a fixed amount. Customers pay the deposit at checkout; the basket shows what is due later. When the booking is a set number of days away (7 by default, in the **Deposits** card of Lean > Bookings > Settings) the customer is emailed a balance order with a pay link for any payment method, with a reminder closer to the date. You can also send the request or mark the balance paid with the row actions in the bookings list. Bookings made closer than the balance-due days are paid in full.


## Shared resources (1.2.0)

Add resources used by several products in Lean > Bookings > Resources, then tick them on each product's Booking tab. A booking of a shared resource on one product blocks it on every product that uses it.


## Calendar import (1.2.0)

Paste calendar addresses (for example Google Calendar's secret address in iCal format, Apple, Outlook, Airbnb or Booking.com) on a product or a shared resource. Busy times are imported every hour, or straight away with Sync now, and block those times. With the outgoing calendar feed this keeps both calendars in step. Imported times are never sent back out, and the last good copy is kept if a calendar can't be reached. Events shown as available (not busy) don't block. Public holiday calendars mark every day that way, so add holidays to **Closed dates** instead; the **Calendar sync** tab tells you how many events were shown as available.


## Manual bookings (1.4.0)

Go to **Lean > Bookings** and click **Add booking** at the top. Choose the product, then the date and time (or days), persons and resource, and the customer's email: an existing customer gets it in their account, anyone else is a guest. Then choose **No order** (confirmed at once, no emails), **Order awaiting payment** (the customer is emailed a pay link and the place is held until it is paid or you cancel it) or **Order marked as paid** (sends the usual confirmation and reminder). The price comes from the product, or enter your own. Availability is checked as for customers, apart from the minimum notice; tick **Ignore availability** only when you mean to overbook. Deposits are not used for bookings added here.


## Customer time zones (1.4.0)

Off by default. Tick **Show time slots in the customer's own time zone** under **Lean > Bookings > Settings > Customer time zones**. The product page then shows each slot in the time zone of the customer's browser, with the shop time on hover and in the summary. Bookings are still stored in your shop's time zone, so your admin, calendar and feeds don't change. The basket, order and reminder emails show the time zone with each time, plus the customer's own time when it is different.


## Reminder retries (1.4.0)

If a reminder can't be sent (for example the mail server is down), it is tried again an hour later, up to 3 more times, and never sent twice. The order notes say what happened.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_booking_form]` | The booking calendar for the current product |

## Questions

**Which time zone is used?**  
Your site's time zone under Settings > General. With customer time zones turned on, customers see time slots in their own time zone on the product page and emails show both, but the booking itself is always kept in your time zone.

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
