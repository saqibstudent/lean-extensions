![Lean Product Bundles](../assets/lean-product-bundles.png)

# Lean Product Bundles for WooCommerce

Sell several products together at a bundle price, with optional extras.

Pick the products in a bundle, how many of each, and a fixed price or a percentage off. Each item is added as its own line, so stock, shipping and packing all use the real products.

**[Get Lean Product Bundles](https://leanextensions.com/plugins/product-bundles/)** · [Full documentation](https://leanextensions.com/docs/product-bundles/) · [Compare with Product Bundles](https://leanextensions.com/compare/product-bundles/)

## Features

- Customers choose quantities within a range, or pick and mix a set number of items
- Variable products inside bundles, with the customer choosing the option
- Assembled products: one line, stock taken from the components
- Stock goes down on the real products
- Shipping uses the real products
- Contents follow the bundle in the cart
- Works in the classic cart and the block cart
- Bundles list with contents, price and stock
- Dashboard warning when a bundle can't be bought
- Add-on fields priced on the bundle line

## Requirements

- Version 1.2.0
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Elementor, Bricks and the block editor.

- Bundles use the standard WooCommerce add-to-cart, so they work in builder product templates.
- Show the bundle's contents anywhere in a template with `[lean_bundle_items]`.

## Setting up

1. Add a new product and choose the **Bundle** product type.
2. In the **Bundle** tab add the products inside it and how many of each. Tick **Optional** on extras customers can choose.
3. Choose the **Bundle price**: a fixed price, or the items' prices minus a percentage.
4. Publish. The product page lists what's included and how much customers save.

## In the basket

The bundle is one line with the bundle price. Each product inside it is added as its own line marked "Included", so stock goes down on the real products, shipping uses the real products, and orders show exactly what to pick and pack.

Contents follow the bundle: change the bundle quantity and the contents change with it; remove the bundle and its contents go too. This works in the classic cart and the block cart and checkout.


## Managing bundles

**Lean > Bundles** lists every bundle with its contents, pricing, price and stock. The Lean dashboard warns you when a published bundle can't be bought because an item is out of stock.


## Quantities and pick and mix (1.1.0)

Give a bundle item a Min and Max and customers choose how many, within the range. Set **Least items in total** and **Most items in total** for a pick-and-mix box such as "choose any 6"; the page counts as they choose. Existing bundles keep their fixed quantities.


## Variable products in bundles (1.1.0)

Add a variable product to a bundle and customers choose the option, such as the size, on the bundle page. The choice is checked on the server and stock goes down on that exact variation.


## Assembled products (1.2.0)

Tick **Sell as one assembled product** in the Bundle tab. The bundle goes into the basket and order as one line listing what it contains; stock comes off each component when the order reduces stock, and goes back on cancellation or a restocked refund. The bundle shows how many can be assembled from component stock, and ships with its own weight and size, or the total weight of the components. Lean > Bundles warns when a component limits how many you can assemble.


## Questions

**Can a bundle contain variable products?**  
Yes. Pick a specific variation, for example "T-shirt – Large", or let the customer choose the option when they buy the bundle.

**Can a bundle contain another bundle?**  
No, to keep stock and pricing clear.

**What happens to stock?**  
Each item's stock goes down when the order is placed. The bundle itself doesn't track stock.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£16 a year, or £40 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Product Bundles costs £62 a year.
