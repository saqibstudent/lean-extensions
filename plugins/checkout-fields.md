![Lean Checkout Fields](../assets/lean-checkout-fields.png)

# Lean Checkout Fields for WooCommerce

Your own checkout fields in the block checkout and the classic checkout.

Add a gift message, a delivery date, a PO number or "How did you hear about us?". Each field works in the block checkout and the classic checkout, and the answers follow the order everywhere.

**[Get Lean Checkout Fields](https://leanextensions.com/plugins/checkout-fields/)** · [Full documentation](https://leanextensions.com/docs/checkout-fields/) · [Compare with Checkout Field Editor](https://leanextensions.com/compare/checkout-field-editor/)

## Features

- Uses WooCommerce's own fields API for the block checkout
- Rename, reorder, require or hide the standard fields
- Show a field only for chosen shipping methods, products, categories, basket totals, countries or roles
- Required dropdowns never pre-select an answer
- Answers on the order screen, thank-you page and My Account
- Answers in order emails
- Hide or make optional company, address line 2 and phone
- Both checkouts save to the same place

## Requirements

- Version 1.2.1
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.9 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Block and classic checkout, any builder.

- Fields are added to both the block checkout and the classic checkout, so they work whether your checkout page is built with the block editor, Elementor or Bricks.

## Setting up

1. Go to **Lean > Checkout Fields** and click **Add field**. Each field opens on its own screen.
2. Choose the type (short text, long text, dropdown, radio buttons, tick box, date or file upload) and where it goes: contact details, billing or shipping address, or order notes.
3. Mark it required or optional and add a placeholder and help text. Back on the **Your fields** tab, drag a row by its handle (or use Move up and Move down) to change the order.
4. Optional: on the **Standard fields** tab, hide or make optional the company name, address line 2 and phone number.

## Both checkouts

Each field is added to the block checkout with WooCommerce's own fields API, and to the classic checkout with the classic hooks. The answer is saved in the same place either way.


## Where answers show

- The order screen in the admin
- Order emails to you and the customer
- The thank-you page and My Account > Orders

## Standard fields (1.1.0)

On the **Standard fields** tab, rename, reorder, make required, optional or hidden the standard billing and shipping fields, in the block and the classic checkout. Email is always required, and country, state and postcode always follow each country's rules, because tax and shipping depend on them. In the block checkout, placeholders and the email field can't be changed.


## Show a field only when it matters (1.1.0)

Under **Show only when** on a custom field, choose shipping methods, product categories, or both. The field is shown, required and saved only when they match, in both checkouts.


## Radio buttons and file uploads (1.2.0)

Radio buttons work in both checkouts; the block checkout shows them as a dropdown with the same choices. File upload fields work in the classic checkout only: choose the allowed types (images, PDF, office documents, text, CSV, zip) and a size limit up to 20 MB. The file is uploaded when the customer picks it, checked by its content, and stored privately under a random name; only shop staff can download it from the order screen. Files picked but never ordered are cleared after two days.


## More conditions (1.2.0)

Under **Show only when** you can also choose products, a basket total above or below an amount, billing countries and customer roles (or guests only). With several set, all must match. In the block checkout WooCommerce's own rules show and hide the field as the basket, shipping method or country change; customer roles are checked when the checkout loads.


## Questions

**What happens to answers if I delete a field?**  
Answers already saved on orders stay on those orders.

**Does a long text field work in the block checkout?**  
The block checkout has no multi-line box, so it shows as a single line there.

**What does the block checkout support?**  
Radio buttons show as a dropdown with the same choices, and file uploads appear in the classic checkout only, because WooCommerce's block checkout has no file field yet. Help text shows under fields in both checkouts.

**My WooCommerce has no date field in the block checkout. What happens?**  
The date field shows as a text box asking for a date as YYYY-MM-DD, the date is checked when the order is placed, and a notice in the admin explains this. Updating WooCommerce brings the date picker back.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£10 a year, or £25 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Checkout Field Editor costs £38 a year.
