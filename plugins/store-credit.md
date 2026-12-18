![Lean Store Credit](../assets/lean-store-credit.png)

# Lean Store Credit for WooCommerce

Gift cards, a customer wallet, smarter coupons and points that turn into credit.

Four extensions shops usually buy separately. Every change of credit is written to a ledger with the balance after it, so two orders paid at the same moment can never spend the same money.

**[Get Lean Store Credit](https://leanextensions.com/plugins/store-credit/)** · [Full documentation](https://leanextensions.com/docs/store-credit/) · [Compare with Gift Cards](https://leanextensions.com/compare/gift-cards/)

## Features

- Printable PDF gift cards with a QR code
- Coupon links for emails, adverts and QR codes
- Gift-with-purchase coupons
- New-customers-only coupons
- Coupons for chosen roles
- Gift card balance checker
- Cashback taken back if an order is refunded
- Points taken back on refunds, in proportion
- Gift cards can't buy more gift cards

## Requirements

- Version 1.2.0
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor.

- Gift card amount and recipient fields appear inside the standard add-to-cart form in builder templates.
- Add the balance checker to any page with `[lean_gift_card_balance]`.

## Setting up

1. Gift cards: edit a simple product, tick **Gift card**, and set the **Gift card amounts**. Optionally allow a **Custom amount** with a minimum and maximum, and set **Expires after (months)**.
2. Wallet top-ups: set **Delivered as** to "Store credit added to the buyer's account".
3. Cashback, coupon links and other options are under **Lean > Store Credit**.
4. Add the balance checker to a page with the shortcode below.

## Gift cards

Customers choose an amount, add the recipient's name and email, a message, and send now or on a date. When the order is paid each card gets a unique code and the recipient gets an email. Codes are entered in the normal coupon box, in the classic and the block checkout, and can be used over several orders until the balance runs out.


## Printable PDF gift cards

Each gift card email carries a PDF of the card: your logo and colours, the amount, the code, the expiry date, the names and message, and a QR code that opens your shop with the card applied (or shows the code, if coupon links are off). Choose a card-sized PDF or an A4 sheet to print and cut out, and set the logo, colours and footer under **Lean > Store Credit > Settings**, with a sample preview. Buyers can download the PDF from the order in My Account, and you can from the admin screen of each card. The PDF is made on your own server.


## Customer wallet

- Store credit is taken off the next order automatically; customers can remove it to keep it for later
- Refund any amount to store credit from the order screen instead of the card
- Cashback: a percentage back as credit on completed orders, taken back if the order is refunded
- Customers see every change under **My Account > Store credit**
- Every change is written to a ledger, one at a time per customer, so two orders can never spend the same credit

## Smart coupons

- Coupon links: add `?coupon=CODE` to any link
- Gift product: a product added at no cost while the coupon is applied
- **New customers only** and coupons for chosen roles
- Bulk codes: up to 1,000 single-use codes with a CSV

## Shortcodes

| Shortcode | What it does |
|---|---|
| `[lean_gift_card_balance]` | A form where customers check a gift card balance (rate-limited) |

## Questions

**Are gift cards taxed?**  
Gift card products are set to no tax, because tax is charged when the card is spent.

**Can store credit buy gift cards?**  
No. Gift cards and store credit are both money, so neither can buy more of either.

**Do gift cards expire?**  
Only if you set months on the product. In many places (for example the UK, the EU and several US states) gift cards must last at least 12 months, so check the rules where you sell.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£87 a year, or £218 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Gift Cards costs £347 a year.
