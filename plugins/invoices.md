![Lean Invoices](../assets/lean-invoices.png)

# Lean Invoices for WooCommerce

PDF invoices, packing slips, credit notes, VAT, accountant exports and tracking.

Invoices, proformas, packing slips and credit notes with numbering that never repeats, VAT handling, exports for your accountant and shipment tracking with carrier links.

**[Get Lean Invoices](https://leanextensions.com/plugins/invoices/)** · [Full documentation](https://leanextensions.com/docs/invoices/) · [Compare with Print Invoices & Packing Lists](https://leanextensions.com/compare/print-invoices-packing-lists/)

## Features

- Numbering from one atomic counter: no duplicates
- Prefixes with year and month, yearly reset
- Continue the numbers of your old invoice plugin
- VAT number field checked with VIES
- EU reverse charge with the legal note
- E-invoices: UBL, CII and Factur-X/ZUGFeRD (EN 16931)
- CSV and one-PDF exports for any period
- Automatic weekly or monthly email to your accountant
- Customers download from My Account
- Print many documents at once from the orders list
- Text stays readable on any brand colour

## Requirements

- Version 1.3.0
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Works with any theme or builder.

- Invoices run in the admin, in emails and in My Account, so they work the same whatever theme or page builder you use.

## Setting up

1. Go to **Lean > Invoices > Settings**, add your logo, address, footer and bank details.
2. Under **Design**, pick a layout, your colours, font and logo size, and click **Preview invoice with these settings** to check it before you save.
3. Choose when invoices are created (paid or completed) and which customer emails get the PDF attached.
4. Set the number format: prefix and suffix with {Y}, {y} and {m}, padding, a yearly reset, and the next number if you are moving from another invoice plugin.
5. Optional: turn on the VAT number field, VIES checks and reverse charge, and the accountant email.

## Documents

- Invoices, created automatically or by hand
- Proforma invoices for orders waiting for payment
- Packing slips
- Credit notes for every refund, linked to the original invoice
Numbers come from one atomic database counter, so two orders paid at the same moment never share a number.


## For you and your accountant

The Invoices list has period filters and net, VAT and total figures. Download a CSV, or every document of a period as one PDF, or send them automatically to your accountant each week or month. E-invoices: choose UBL, CII or Factur-X/ZUGFeRD under **Lean > Invoices > E-invoices**. All three follow the EN 16931 data model and cover invoices and credit notes. Factur-X puts the CII XML inside the PDF invoice, so customers get one file that people and accounting software can both read. The XML can be downloaded from the order screen and My Account, or attached to the invoice email. Set your VAT number first: the dashboard warns you if it is missing. Not included: Peppol network sending and XRechnung.


## Shipment tracking

Add tracking numbers on the order screen (Royal Mail, DPD, Evri, DHL, UPS, FedEx, USPS and more). One tick completes the order and emails the customer a Track link. Import many from a CSV, with several parcels per order.


## Design that matches your brand

- **Classic**: a table header in your main colour
- **Band**: your logo and details on a coloured band, with the total highlighted in your accent colour
- **Minimal**: thin lines and no filled areas, kind to printers
Set a main colour, an accent colour for the title, total and headings, and a text colour. Text on coloured areas switches between black and white automatically, so it stays readable with any brand colour. Choose a small, medium or large logo.


## Fonts and languages

Choose DejaVu Sans, Helvetica, Times or Courier. DejaVu Sans prints accents, Greek, Cyrillic and other scripts; the other three cover Western European languages. Developers can copy the template to their theme or add CSS with the `linv_css` filter.


## Questions

**Does it change existing orders?**  
No. Invoices are only created for new orders, or when you click Create on an older one.

**Where are PDFs stored?**  
They are made when needed and not kept on the server. Email attachments are removed once the email has gone.

**Which external services does it use?**  
Only the EU VIES service, and only when "Check numbers" is on and a customer enters an EU VAT number.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£27 a year, or £68 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Print Invoices & Packing Lists costs £108 a year.
