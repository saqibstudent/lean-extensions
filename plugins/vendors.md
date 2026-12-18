![Lean Vendors](../assets/lean-vendors.png)

# Lean Vendors for WooCommerce

Let other sellers open stores in your shop, with commission and payouts.

Sellers apply, add products and ship orders from their own dashboard in My Account. You set the commission, review products and record payouts. Earnings live in their own fast table.

**[Get Lean Vendors](https://leanextensions.com/plugins/vendors/)** · [Full documentation](https://leanextensions.com/docs/vendors/) · [Compare with Product Vendors](https://leanextensions.com/compare/product-vendors/)

## Features

- Application form on any page
- Approve, decline, pause and reactivate vendors
- New products can wait for review: approve, or send back with a note
- Store pages at /vendor/store-name/
- "Sold by" on products, in the shop and in the cart
- Orders complete when every vendor has shipped
- Built for High-Performance Order Storage

## Requirements

- Version 1.1.2
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor (shortcode).

- Build the "Sell with us" page in any builder and add `[lean_vendor_apply]`.
- The vendor dashboard lives in My Account, and store pages are normal shop pages, so your theme or builder styles them.

## Setting up

1. Create a page called "Sell with us" and add the shortcode below.
2. In **Lean > Vendors > Settings** set the shop commission (a percentage, a fixed amount per item, or both), whether new vendor products need your review, and how many days after completion earnings become due.
3. Approve applications on the **Applications** tab as they come in.
4. Record payouts on the **Payouts** tab when you pay vendors (bank transfer, PayPal, or however you agreed). The **Ledger** tab shows every entry.

## For vendors

- A dashboard inside My Account, with no wp-admin access
- Add and edit simple and variable products: name, price, sale price, stock, SKU, descriptions, categories, a main photo and a gallery
- Orders with only their items and the address to send to; mark them shipped (with tracking if Lean Invoices is active)
- Earnings: sales, commission, what is due and what has been paid
- A store page at yourshop.com/vendor/store-name/

## For you

- Approve, decline, pause and reactivate vendors
- Commission for the shop, per vendor (the **Edit commission** row action) or per product, as a percentage, a fixed amount per item, or both
- Refunds and cancellations take the vendor's share back automatically
- Orders complete when every vendor has shipped
- "Sold by" on products, in the shop and in the cart

## Products with options (1.1.0)

In the vendor dashboard, vendors choose **With options**, name each option (for example Size: Small, Medium, Large), press **Save options and add every combination**, then set a price, sale price, stock, SKU and photo for each. A product with no priced combination stays a draft. Vendors can also add a gallery (up to 10 extra photos, JPG, PNG or WebP up to 5 MB), weight, sizes and shipping class, or make a product virtual or downloadable with their own files (PDF, ZIP, EPUB, MP3, JPG or PNG up to 50 MB). They only see and use their own uploads.


## Commission levels (1.1.0)

Each level is a percentage plus an optional fixed amount per item: the shop's in Lean > Vendors > Settings, the vendor's with the **Edit commission** row action on the Vendors tab, and the product's in the Vendor box when editing it. The product's commission comes first, then the vendor's, then the shop's. Commission never exceeds what the customer paid for the item, and each sale keeps the commission that applied at the time.


## Reviewing products (1.1.0)

With review turned on, new vendor products appear on the **Products to review** tab with **Approve** and **Send back** (with a note for the vendor). Your dashboard reminds you when products are waiting, and the vendor is emailed when their product goes online. Stripe Connect or other automatic payouts are not included: you still pay vendors yourself and record the payout.


## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_vendor_apply]` | The vendor application form |

## Questions

**Does it pay vendors automatically?**  
No. You pay vendors the way you agreed and record the payout. The plugin keeps an exact record of what is due.

**What does commission apply to?**  
The price the customer paid for the vendor's items, after discounts and before tax. Shipping and tax stay with the shop.

**What about partial refunds?**  
Refund by item and the vendor's share of those items is taken back.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£23 a year, or £58 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Product Vendors costs £93 a year.
