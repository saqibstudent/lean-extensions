![Lean Product Add-Ons](../assets/lean-product-add-ons.png)

# Lean Product Add-Ons for WooCommerce

Extra fields and paid options on product pages, plus name-your-price products.

Engraving text, a choice of font, gift wrap, a logo upload, a size that sets the price, or an amount the customer chooses. Prices are always worked out again on the server.

**[Get Lean Product Add-Ons](https://leanextensions.com/plugins/product-add-ons/)** · [Full documentation](https://leanextensions.com/docs/product-add-ons/) · [Compare with Product Add-Ons](https://leanextensions.com/compare/product-add-ons/)

## Features

- Conditional logic on other answers or the chosen variation
- One group of fields for every product, categories or chosen products
- Live price breakdown under the fields
- One-time charges on their own line
- Choices in the cart, checkout, emails and order screen
- Block, Bricks and Elementor elements plus a shortcode
- "Order again" restores the same choices
- Uploads checked by content; scripts are never accepted

## Requirements

- Version 1.2.1
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor (native widget, element and block).

- **Elementor**: drag the "Product Add-Ons" widget into your single product template.
- **Bricks**: add the "Product Add-Ons" element to your product template.
- **Block editor and block themes**: add the "Product Add-Ons" block, or let the fields appear in the add-to-cart form automatically.
- Any other builder: `[lean_product_addons]`. If a template never prints the standard add-to-cart hook, the fields are added to the add-to-cart form automatically.

## Setting up

1. Go to **Lean > Product Add-Ons** and click **Add group** at the top of the **Field groups** tab.
2. Add fields: text, number, date, dropdown, radio, checkboxes, swatches, file upload, "customer sets the price", headings and notes.
3. Set a price on each option if it costs extra.
4. Choose where the group applies: every product, categories, or chosen products. Then publish.

## Pricing options

- No charge, a fixed amount, or a percentage of the product price
- Per character for engraving (spaces are not counted)
- Per unit entered for number fields
- Formulas such as `{width} * {height} * 0.05`, with min, max, round, ceil, floor and abs
- Charge for each item in the quantity, or once per order line
A live breakdown of product, options, one-time charges and total shows under the fields. Prices are always worked out again on the server, so changing a price in the browser has no effect.


## Conditional logic

Show or hide any field when other fields match: is, is not, has any value, is empty, contains, greater than, less than. Combine rules with all or any.

Rules can also check the variation the customer picks (choose an attribute such as Size and a value), so a field appears only for some sizes or colours. On simple products, rules can check the product's own attributes, so one shared group can behave differently per product. The server applies the same rules when pricing the basket.


## Name your price

Donations, pay what you want and tips: a suggested price, a minimum and maximum, quick amount buttons, and the exact amount kept. Works on simple and variable products, and each variation can have its own suggested, minimum and maximum amount (left empty, the product's amounts apply). Express pay buttons are hidden on these products, because they would charge the stored price.

On Lean Subscriptions products billed through Stripe, the customer's amount becomes the recurring price, and the Subscribe button shows it. It is not available on subscriptions renewed by invoice or with a separate yearly price, because renewals and billing switches there use the product's stored price.


## Where fields appear

Inside the add-to-cart form automatically in classic and block themes. In builders use the **Product Add-Ons** block, the Bricks element, the Elementor widget, or the shortcode below.


## Uploads

Uploaded files go to `wp-content/uploads/lean-product-addons/` with a random prefix and folder listing turned off. Files are checked by content and extension; script files are never accepted.


## Text rules (1.2.0)

On a short or long text field, choose a rule: letters only, numbers only, email, phone, or your own pattern (a regular expression) with your own message. The check runs in the browser and again on the server. A pattern that does not work is ignored rather than blocking every customer.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_product_addons]` | The fields for the current product |
| `[lean_product_addons product="123"]` | The fields for product 123 |

## Questions

**What happens if I edit a group after someone has ordered?**  
Orders and baskets keep a copy of the fields as they were, so a customer's price never changes after they add the product.

**Do shop pages still show "Add to cart"?**  
Products with required options show "Select options" and link to the product page.

**Does it work with Lean Subscriptions?**  
Yes, from Lean Subscriptions 1.2.0: per-item charges join the subscription and one-time charges are added to the first payment.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£27 a year, or £68 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Product Add-Ons costs £108 a year.
