![Lean B2B](../assets/lean-b2b.png)

# Lean B2B for WooCommerce

Wholesale prices, quantity rules and tiers, and request a quote.

Wholesale prices and a wholesale role, trade account applications you approve, quantity rules and price tiers, a minimum order, trade-only mode and a full request-a-quote flow that ends with an "Accept and pay" link.

**[Get Lean B2B](https://leanextensions.com/plugins/b2b/)** · [Full documentation](https://leanextensions.com/docs/b2b/) · [Compare with Wholesale Prices](https://leanextensions.com/compare/wholesale-prices/)

## Features

- "Add to quote" next to Add to cart, or quote-only products
- Each request becomes an order with the status "Quote requested"
- Set prices in the normal order editor, then "Send quote"
- Customers accept and pay from the email, or decline
- Quotes expire on the date you set
- A Quotes list: needs a price, waiting, accepted, declined
- Minimum basket value for everyone

## Requirements

- Version 1.3.2
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor.

- Quantity rules and price tiers follow the standard add-to-cart form, the cart and the block cart, so builder templates are covered.
- Build the quote basket page in any builder with `[lean_quote]`.

## Setting up

1. For quantity rules and price tiers, edit a product and open the **Quantity & pricing** tab: **Minimum quantity**, **Maximum quantity**, **Sold in multiples of**, and tiers such as "10+ save 10%".
2. For wholesale, set a store-wide discount or a **Wholesale price** per product or variation. Customers get wholesale prices once they have the **Wholesale customer** role: approve their trade application, or give them the role on their user profile.
3. To let customers apply, open **Lean > B2B and Quotes > Settings > Trade accounts**, tick **Let customers apply for a trade account** and save. A page with the `[lean_wholesale_register]` form is made for you.
4. Store-wide options are on the **Settings** tab of **Lean > B2B and Quotes**: minimum orders and trade-only mode under **General**, quotes under **Quotes**.

## Quantity rules and tiers

The quantity box on product pages, the cart and the block cart follows the rules, and they are checked again at checkout. Variations of the same product count together for tiers, and a "Buy more, pay less" table shows on the product page.


## Wholesale

Wholesale customers see "Wholesale" prices, tiers apply on top, and you can set a separate minimum order value for them. Trade-only mode hides prices and buying from visitors who aren't logged in.


## Trade groups and customer prices

Add groups such as Trade and Distributor on the **Trade groups** tab of **Lean > B2B and Quotes**, each with a store-wide discount, a minimum order and prices on each product or variation. Choose a customer’s group when you approve them, or on their user profile. To give one customer their own price, use **Trade pricing** on their user profile or **Customer prices** on the product: a fixed price or a percentage off one product, one variation or everything. The price used is the customer price, then the group price, then the wholesale price, then the normal price, with quantity tiers on top. Tiers and quantity rules can also be set on a product category, and products without their own rules use the category’s.


## Trade accounts

Visitors apply with their company, VAT or tax number, phone, website and a message, and get an account; logged-in customers apply without the account fields. You approve or decline each application on the **Trade accounts** tab (one at a time or several at once), and approved customers see wholesale prices straight away. Emails go to you and the customer at each step and can be edited in WooCommerce > Settings > Emails. Options, under **Settings > Trade accounts**: approve automatically, and make the VAT number required. There are no file uploads on the form.


## Request a quote

- An **Add to quote** button on chosen products or every product
- Quote-only products and categories show "Price on request"
- Each request becomes a WooCommerce order with the status **Quote requested**, so you set prices, shipping and fees in the normal order editor
- **Send quote** emails the customer the quote, a valid-until date and an **Accept and pay** button
- The **Quotes** tab shows what needs a price, what is waiting, accepted, declined and expired

## Price order with other Lean plugins

Bundles first, then member prices, then wholesale and tiers, then add-on charges. Gift cards are never discounted.


## Questions

**Does a quote reserve stock?**  
Stock is reduced when the quote is accepted and paid, like any order.

**Can quotes expire?**  
Yes. Each quote has a valid-until date; expired quotes can no longer be paid.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£42 a year, or £105 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Wholesale Prices costs £169 a year.
