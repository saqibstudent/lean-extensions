![Lean Invoices](../assets/lean-invoices.png)

# Lean Invoices for WooCommerce

PDF invoices, packing slips, credit notes, VAT, accountant exports and tracking.

Invoices, proformas, packing slips and credit notes with numbering that never repeats, VAT handling, exports for your accountant and shipment tracking with carrier links.

**[Get Lean Invoices](https://leanextensions.com/plugins/invoices/)** · [Full documentation](https://leanextensions.com/docs/invoices/) · [Compare with Print Invoices & Packing Lists](https://leanextensions.com/compare/print-invoices-packing-lists/)

## Features

- Numbering from one atomic counter: no duplicates
- Prefixes with year and month, yearly reset
- Continue the numbers of your old invoice plugin
- EU VAT numbers checked with VIES; UK numbers checked too
- EU reverse charge with the legal note
- E-invoices: Peppol-ready UBL, XRechnung, CII and Factur-X/ZUGFeRD
- CSV, one-PDF and e-invoice ZIP exports for any period
- Automatic weekly or monthly email to your accountant
- Customers download from My Account
- Print many documents at once from the orders list
- Text stays readable on any brand colour

## Requirements

- Version 1.4.2
- WordPress 6.4 or later
- PHP 7.4 or later
- WooCommerce 8.0 or later
- Block and classic checkout, HPOS compatible

## Page builders

Works with Works with any theme or builder.

- Invoices run in the admin, in emails and in My Account, so they work the same whatever theme or page builder you use.

## Setting up

1. Go to **Lean > Invoices > Settings**. Under **Business**, add your logo, address, footer and bank details.
2. Under **Design**, pick a layout, your colours, font and logo size, and click **Preview invoice with these settings** to check it before you save.
3. Under **Numbering**, choose when invoices are created (paid or completed), and under **Emails**, which customer emails get the PDF attached.
4. Also under **Numbering**, set the number format: prefix and suffix with {Y}, {y} and {m}, padding, a yearly reset, and the next number if you are moving from another invoice plugin.
5. Optional: turn on the VAT number field, number checks and reverse charge under **VAT**, the e-invoice format under **E-invoices**, and the accountant email under **Accountant**.

## Documents

- Invoices, created automatically or by hand
- Proforma invoices for orders waiting for payment
- Packing slips
- Credit notes for every refund, linked to the original invoice
Numbers come from one atomic database counter, so two orders paid at the same moment never share a number.


## For you and your accountant

The **Documents** tab of **Lean > Invoices** lists invoices, credit notes and proformas, with a period filter, search by document, order or customer, and net, VAT and total figures. The buttons at the top download a CSV, every document of the period as one PDF, or a ZIP of the e-invoices, following the view and period you chose; or send them automatically to your accountant each week or month. E-invoices: choose UBL, XRechnung, CII or Factur-X/ZUGFeRD under **Lean > Invoices > Settings > E-invoices**. All follow the EN 16931 data model and cover invoices and credit notes. Factur-X puts the CII XML inside the PDF invoice, so customers get one file that people and accounting software can both read. The XML can be downloaded from the order screen and My Account, or attached to the invoice email. Set your VAT number first: the dashboard warns you if it is missing. Not included: sending over the Peppol network (see Peppol below).


## Shipment tracking

Add tracking numbers on the order screen (Royal Mail, DPD, Evri, DHL, UPS, FedEx, USPS and more). One tick completes the order and emails the customer a Track link. Import many from a CSV, with several parcels per order. The **Tracking** tab lists orders with tracking numbers and paid orders still waiting for one.


## Design that matches your brand

- **Classic**: a table header in your main colour
- **Band**: your logo and details on a coloured band, with the total highlighted in your accent colour
- **Minimal**: thin lines and no filled areas, kind to printers
Set a main colour, an accent colour for the title, total and headings, and a text colour. Text on coloured areas switches between black and white automatically, so it stays readable with any brand colour. Choose a small, medium or large logo.


## Fonts and languages

Choose DejaVu Sans, Helvetica, Times or Courier, or upload your own TrueType font (.ttf) under **Design**. DejaVu Sans prints accents, Greek, Cyrillic and other scripts; Helvetica, Times and Courier cover Western European languages. Developers can copy the template to their theme or add CSS with the `linv_css` filter.


## Peppol and XRechnung (1.4.0)

Under **Lean > Invoices > Settings > E-invoices**, choose **Your Peppol ID scheme** and enter **Your Peppol ID** (your access point or e-invoicing provider gives you this); without one, your VAT number is used with its country scheme, for example 9932:GB123456789. Tick **Buyer Peppol ID** and **Buyer reference** to add optional fields at checkout (classic and block); staff can add or correct both on the order screen. UBL files then carry both electronic addresses and the buyer reference Peppol requires. Choose **XRechnung** for German public bodies: the buyer reference holds their Leitweg-ID, and XRechnung needs a contact name, phone and email in your business details.

Sample UBL and XRechnung files made with test data passed the official Peppol BIS 3 and XRechnung rule sets. Check your own with a validator before you go live, using a test order with made-up details. Lean Invoices makes the files; sending them over the Peppol network needs an access point from an e-invoicing provider.


## E-invoices for your accountant (1.4.0)

Under **Lean > Invoices > Settings > Accountant**, tick **E-invoices** to attach a ZIP of the XML files to the weekly or monthly email, in the format chosen under E-invoices (CII for Factur-X). The **Documents** tab also has a **Download e-invoices (ZIP)** button at the top, for any period.


## UK VAT numbers (1.4.0)

UK numbers entered at checkout are always checked for the right format and check digits. To have HMRC confirm them too, register an application on the HMRC Developer Hub, subscribe it to the "Check a UK VAT number" API, and enter its client ID and secret in the **UK VAT numbers (HMRC)** card under **Settings > VAT**. Reverse charge still applies to EU numbers only.


## Fonts and logos (1.4.0)

Upload your own TrueType font under Settings > Design; it is embedded, so it is used in every PDF. A CMYK JPEG logo is converted to RGB for Factur-X files.


## Questions

**Does it change existing orders?**  
No. Invoices are only created for new orders, or when you click Create on an older one.

**Where are PDFs stored?**  
They are made when needed and not kept on the server. Email attachments are removed once the email has gone.

**Which external services does it use?**  
The EU VIES service, only when "Check numbers" is on and a customer enters an EU VAT number. HMRC's "Check a UK VAT number" API, only if you add your own HMRC application credentials and a customer enters a UK VAT number.

**Where do I find my licence key?**  
On your order confirmation, in the order email, and under My account > Licences on leanextensions.com.

**How do I move a licence to another site?**  
Deactivate it in Lean > Dashboard on the old site (or remove the site from My account), then activate it on the new one.

**What happens if I cancel a yearly plan?**  
Yearly plans renew automatically. If you cancel, your licence runs to the end of the year you paid for, and after that the plugin keeps working exactly as before; you just stop getting updates and support.

## Pricing

£27 a year, or £68 once with lifetime updates, for one site. 10 and 50 site plans are on the [pricing page](https://leanextensions.com/pricing/). The official Print Invoices & Packing Lists costs £108 a year.
