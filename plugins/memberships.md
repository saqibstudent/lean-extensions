![Lean Memberships](../assets/lean-memberships.png)

# Lean Memberships for WooCommerce

Members-only content, products and prices, joined by buying or subscribing.

Create a plan, choose what joins people to it, and decide what members get. Memberships follow orders and subscriptions automatically, so nobody keeps access they stopped paying for.

**[Get Lean Memberships](https://leanextensions.com/plugins/memberships/)** · [Full documentation](https://leanextensions.com/docs/memberships/) · [Compare with WooCommerce Memberships](https://leanextensions.com/compare/woocommerce-memberships/)

## Features

- Members-only posts, pages, products and whole categories
- Non-members see an excerpt and a Join button
- Drip content: release posts a number of days after joining
- Member shipping at no charge, with an optional minimum basket
- Import and export members as CSV
- Teams: sell seats, owners invite and manage members
- Hide members-only products from the shop
- Member prices: a percentage off everything or chosen categories
- Partial content with a shortcode in any editor or builder
- My Account > Memberships with status, end date and perks
- Pause, cancel or reactivate any member in one click
- Dashboard warning for plans nobody can buy yet

## Requirements

- Version 1.3.1
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor (shortcode).

- Restrict whole posts, pages, products or categories from their edit screen, whatever builder made them.
- Hide part of a page by wrapping it in `[lean_members_only plan="12"]…[/lean_members_only]` in an Elementor or Bricks shortcode element or a block editor Shortcode block.

## Setting up

1. Go to **Lean > Memberships > Plans** and add a plan, for example "Gold".
2. Choose how people join: buying a product you pick, subscribing with Lean Subscriptions, or being added by hand.
3. Choose the perks: members-only content, members-only products, and a member discount.
4. Mark posts, pages, products or whole categories as members-only in their edit screen.

## How people join

- **Buy a product**: for example "Gold membership – 1 year". Buying again adds more time.
- **Subscribe** with Lean Subscriptions: active while the subscription is active, paused if a payment fails, ended when it ends. Each plan chooses what happens while a customer has paused their subscription (see below).
- **By hand** with the **Add member** button at the top of Lean > Memberships.
Refunded or cancelled orders end the membership. Memberships with an end date expire automatically.


## What members get

- **Members-only content**: non-members see a short excerpt and a "Join" button
- **Members-only products**: non-members can't buy them, and you can hide them from the shop
- **Member prices**: a percentage off all products or chosen categories, shown as "Member price" and applied in the basket
- **Partial content**: wrap anything in the shortcode below

## Managing members

The **Members** tab of **Lean > Memberships** lists every member with status views, a plan filter, search and sorting. Pause, Reactivate and Cancel are row actions, and also work on several members at once; cancelling asks you to confirm first. Customers see their memberships, status, end date and perks under **My Account > Memberships**.


## Drip content (1.1.0)

Set **Release content after (days)** on a plan, or override it on a single post in the Members only box ("Available N days after joining"). Until then members see the excerpt and the date it opens; products can't be bought before that date. If someone has several memberships, the earliest date wins.


## Member shipping (1.1.0)

Tick **Members get shipping at no charge** on a plan, with an optional minimum basket. Every shipping rate costs nothing for active members, in the block and the classic checkout; rate names stay the same.


## Import and export members (1.1.0)

At the top of **Lean > Memberships**, **Export CSV** downloads the current list of members. **Import CSV** takes a CSV with email, plan (title or ID) and ends (YYYY-MM-DD or empty), and adds memberships for existing customers only; every skipped row is listed with the reason.


## Teams (1.2.0)

On a product that sells a plan, open the **Team seats** tab and tick **Sells team seats**: a fixed number of seats per item, or a number the customer chooses. When the order is paid the buyer becomes the team owner (and takes a seat, unless you turn that off).

In My Account > Team the owner sees seats used, invites people by email (single-use links that expire after 14 days), removes members, renames the team and buys more seats. Members see their team and can leave. Team access follows the owner's order or subscription: a refund or cancellation ends it, a failed subscription payment pauses it. Lean > Memberships > Teams lists every team, and you can change seats, end dates and members there.


## Paused subscriptions (1.3.0)

Needs Lean Subscriptions 1.5.0 or later. Edit a plan and choose **While the subscription is paused**: **Keep access** (the default, as before) leaves the membership active during the pause; **Pause access** pauses it, or every membership in a team bought by subscription, and brings it back as soon as the subscription is active again. Skipping a single payment never changes access.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_members_only plan="12"]…[/lean_members_only]` | Shows the content inside only to members of plan 12 |

## Questions

**Do shop managers see members-only content?**  
Yes. Administrators and shop managers always see everything, so you can check pages while logged in.

**Does the member discount apply to subscriptions?**  
Member prices apply to products bought through the basket. Lean Subscriptions products are billed at their own price.

**What about guest orders?**  
A membership needs an account. If a guest buys a membership product, the order gets a note and you can add the membership once they have an account.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£39 a year, or £98 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official WooCommerce Memberships costs £155 a year.
