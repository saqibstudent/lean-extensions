![Lean Bulk Prices](../assets/lean-bulk-prices.png)

# Lean Bulk Prices for WooCommerce

Raise or lower prices across the shop in safe batches, with preview and undo.

Every product a change will touch is saved with its old and new price first. Changes run in small batches in the background, carry on after an interruption, and can be undone weeks later.

**[Get Lean Bulk Prices](https://leanextensions.com/plugins/bulk-prices/)** · [Full documentation](https://leanextensions.com/docs/bulk-prices/) · [Compare with Bulk Edit Products, Prices & Attributes](https://leanextensions.com/compare/bulk-edit-products-prices-attributes/)

## Features

- Increase or decrease by a percentage or an amount, or set a price
- Regular price, sale price, or both
- Start and end sales
- Rounding to .99, .95, .50 or whole numbers, up, down or to the nearest
- A floor price it will never go below
- Start now or at a date and time
- Put old prices back automatically (weekend sales)
- Repeat every day or every week
- Pause, resume and cancel
- Import new prices from a CSV by SKU or ID
- Optionally change the Lean Subscriptions yearly price too
- History with a CSV of every old and new price
- Running it twice never adds 10% twice

## Requirements

- Version 1.1.1
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Works with any theme or builder.

- Bulk Prices runs in the admin only, so it works the same whatever theme or page builder you use.

## Setting up

1. Go to **Lean > Bulk Prices** and open the **New price change** tab.
2. Choose what to change: up or down by a percentage or amount, set an exact price, or put products on sale.
3. Choose which products: categories, tags, name or SKU contains, attribute values, chosen products, product type, a price range, stock status, on sale or on sale right now.
4. Click **Preview** to see the first 50 changes and the total, then start now or schedule it.

## Safe on big shops

Prices change in small batches in the background with WooCommerce's Action Scheduler, so you can leave the page. Every product is saved with its old and new price before anything changes, and a product is only changed if its price is still the old one. Running a change again never adds 10% twice.


## Rounding and limits

End prices in .99 or .95, or round to .50 or whole numbers. Choose **To the nearest** (the default, so 10.40 becomes 9.99), **Always up** (10.99) or **Always down** (9.99). Set a lowest price it will never go below. Variable products change every variation and keep the parent price range in sync.


## Schedule and undo

Start at a date and time, and put the old prices back automatically later (weekend sales). Pause, resume or cancel. Every change can be undone in one click, even weeks later; a price you edited by hand afterwards is kept.


## History

The **History** tab lists every change with status views, search and live progress, and who made it. Hover over a change to pause, resume, undo or cancel it, or download a CSV of each product's old and new prices. Undo and Cancel ask you to confirm first.


## More product types (1.1.0)

External (affiliate) and grouped products can be changed as well as simple and variable ones. A grouped product has no price of its own, so changing it changes its child products and keeps the group's price range in sync. For Lean Subscriptions products, use the filter to change only them or leave them alone, and tick **Also change the Lean Subscriptions yearly price** to apply the change to the yearly price too. Existing subscribers keep the price they signed up at.


## Repeating changes (1.1.0)

Set a start time, a time to put the old prices back, and **Repeat**: every day or every week. For example, every weekend: start Friday 18:00, put prices back Monday 00:00, repeat every week. Each run works from the prices at that moment, so a 20% sale never becomes 40%. The **Stop repeating** row action on the History tab ends the series after the current run.


## CSV import (1.1.0)

Open the **Import CSV** tab and upload a CSV of SKU or product/variation ID with new regular and/or sale prices. An empty cell leaves that price alone; a sale price of - removes it. The preview lists every change and every row it will skip (unknown SKU, not a number, a duplicate, or a sale price not below the regular price). The import can be started now, scheduled, repeated and undone like any other change. The history CSV has a Price type column, so it can be edited and imported again.


## Questions

**What if my server goes down during a change?**  
Nothing is lost. When it's back, the change carries on from the first product not yet done.

**What if someone edits a product while a change runs?**  
That product is left alone and listed as skipped.

**Does it work without WP-Cron?**  
Yes. While the History screen is open it also moves things along itself.

**Does "on sale" look at sale dates?**  
"Only products on sale" means a sale price is set. Choose "On sale right now" to also respect scheduled sale dates, so a sale that starts next week or ended last week does not count.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£16 a year, or £40 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Bulk Edit Products, Prices & Attributes costs £62 a year.
