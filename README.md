# Up24 Sale System

A product of Up24 Solutions: a point-of-sale app for small shops in Pakistan: kiryana stores, general
stores, medical stores and the like. It runs on a Windows PC, works fully
**offline**, and keeps all of the shop's data on that PC. No internet, server
or monthly fee is needed to sell.

The screens and the receipt can be in **English or Urdu**, in a light or a **dark** look.

Selling never needs the internet. A shop that wants it can also switch on the optional **Cloud** (Settings > Cloud),
so that the owner can read the shop's sales, udhaar and stock on an **Android phone**. See "Cloud and the owner's phone" below.

**Website:** [pos.up24solutions.com](https://pos.up24solutions.com/) has the full details and features of Up24 Sale System.

## Screenshots

| | |
| --- | --- |
| ![Home: today's sale on a till roll, the week, udhaar and low stock](docs/screenshots/02-home.png) | ![Billing: items, the total and the change](docs/screenshots/03-billing.png) |
| **Home**: today's sale first, compared with yesterday, the last 7 days, low stock | **Billing**: scan or type, the change is shown big |
| ![Products with stock and prices](docs/screenshots/04-products.png) | ![Khata: how old the udhaar is, a customer's payments](docs/screenshots/05-khata.png) |
| **Products**: stock, prices, low-stock warnings | **Khata**: udhaar by age, payments, WhatsApp reminder |
| ![Sales of a day with the receipt](docs/screenshots/06-sales.png) | ![Reports: sales, how it was paid, profit](docs/screenshots/07-reports.png) |
| **Sales**: every bill, reprint, cancel | **Reports**: sales, how it was paid, profit, charts |
| ![Home in the dark look](docs/screenshots/08-home-dark.png) | ![Reports in the dark look](docs/screenshots/09-reports-dark.png) |
| **Dark look**: Settings > Look, "Like Windows", "Light" or "Dark" | The same charts in the dark |

The pictures show a made-up shop (Al-Madina General Store) with made-up sales.

### The bill

A 58 mm or 80 mm thermal bill can be laid out in different ways (Settings > Receipt printer > Bill layout, with a preview).
Every bill shows what the customer handed over and the change, also when it is printed again later from Sales (from version 0.0.16),
and a small "Powered by Up24 Sale System" line at the bottom (it can be switched off). From version 0.0.17 it can also carry a barcode of its number.

| | |
| --- | --- |
| ![Standard bill, with what was received and the change](docs/screenshots/receipt-1-standard.png) | ![Compact bill: one line for an item](docs/screenshots/receipt-2-compact.png) |
| **Standard**: an item on two lines; Received and Change under Paid | **Compact**: an item on one line, less paper |
| ![Table bill with real lines and a bigger total](docs/screenshots/receipt-3-table.png) | ![Urdu bill, drawn as a picture](docs/screenshots/receipt-4-urdu.png) |
| **Table**: real lines (printed as a picture), a bigger total if you want | **Urdu**: the bill in Urdu, printed as a picture |

## New in 0.0.23

**Van trips**
- The load list shows each item's **rate and value**, and what the whole load is worth; the load sheet prints the rate too.
- **Load at a rate**: Retail, Wholesale or any of the shop's rates, kept with the trip (an item with no price in that rate stays at retail).
- **Closing a trip**: what came back is written; what is left is taken as **sold for cash** (changed when something is short), and
  closing makes **one cash bill** for it, so the stock, the sales and the cash expected are right even when no bill was made on the round.

**The owner's phone app (0.0.23)**: today's route, the vans out (loaded, sold, cash), the areas with their udhaar by age,
the open orders and the salesmen's commission; and a "New in this version" card after an update.

Cloud shops: **update the server first** (migration 048).

## New in 0.0.22

**Bills**
- **The new balance big on an udhaar bill**, the total normal; its size is a slider (100% = as before).

**Khata and collections**
- **Area** for each customer. **Reports > Collections**: the customers of an area who owe, a printed **collection sheet**
  (a slip with an empty box for each amount, or an A4 page), and the money received on the round **saved at once**.

**Reports**
- New tabs: **Collections** (each area's sales, payments and udhaar by age), **Money** (udhaar paid back by day and user,
  **profit and loss by month**), **Stock** (what the goods are worth at cost and at sale price).

**Salesmen and van sales** (Settings > Features > Salesmen and routes, off until switched on)
- **Salesmen** with a commission, the **days each area is visited**, today's route on Home, the salesman on a bill,
  and a **Salesmen report** (sales, returns, collected, commission).
- **Order booking**: Save as order in Billing; Sales > Orders makes the bill and shows what to pack.
- **Van trips**: load a salesman's van (from his open orders too) and print the load sheet; his bills go on the trip;
  in the evening write what came back and the cash handed in: what was sold, what is short, the cash difference.

Cloud shops: **update the server first** (migrations 044 to 047).

## New in 0.0.21

**Sales**
- **Edit a bill of today** (owner): "Edit bill" in Sales opens it in Billing; change a rate, a quantity or an item and Save.
  The old bill is cancelled and a new one made in its place, in one go, with the stock and the customer's khata put right.
  Not a bill of an earlier day, nor one with a return. Sales shows the link: "Edited → #5" and "Edit of #4".

## New in 0.0.20

**Bills**
- **Printed as a picture, in bold**: darker and clearer on a thermal printer. Standard, Compact, Columns, Khata and Checklist
  have a new look; a plain text bill is still a switch away (Settings > Receipt printer > Bill layout).
- **Sliders** for the size of the shop name, the customer name and all the text of the bill.
- **"Walk-in"** on a bill without a customer; a line under the shop name ("Wholesale & Retail"); a footer of several lines;
  the unit with the quantity ("2 kg", "3 pcs").
- **COPY** on a bill printed again from Sales, and the customer's balance on a cash bill, ticked in the print window.
- **Less blank paper**: how many lines are fed before the cut (the printer library fed 8).

**Billing**
- **Preview bill (F5)**: print, send on WhatsApp or save as a PDF before the sale, marked PREVIEW, for a customer who asks
  for a price. Nothing is saved, and the bill stays on the screen.

| | |
| --- | --- |
| ![Standard bill as a picture: a line under the shop name, units with the quantities, a footer of two lines](docs/screenshots/receipt-5-standard.png) | ![Columns bill: item, qty, rate and amount in columns](docs/screenshots/receipt-6-columns.png) |
| **Standard**: a line under the name, "1.5 kg", a footer of two lines | **Columns**: item, qty, rate and amount, without the table's lines |
| ![Khata bill: the customer's previous balance, the udhaar of this bill and the new balance](docs/screenshots/receipt-7-khata.png) | ![Checklist bill: a box before every item, to tick with a pen](docs/screenshots/receipt-8-checklist.png) |
| **Khata**: previous balance, + udhaar, new balance | **Checklist**: a box to tick before every item |
| ![A preview of the bill before the sale, marked PREVIEW, with no payment](docs/screenshots/receipt-9-preview.png) | ![A bill printed again, marked COPY, with the customer's balance](docs/screenshots/receipt-10-copy.png) |
| **Preview bill** (F5): before the sale, nothing saved | **Printed again**: COPY, and the customer's balance |

## New in 0.0.19

**Stock**
- **No bill for more than the stock.** A bill that would take more than is in stock is stopped before it is saved, and says what is
  short ("Haldi has 1900 g"); all lines of a product count together (a kg line and a gram line). On for every shop; a shop that sells
  before it enters its goods can switch it off in Settings > Features.
- **A check before saving.** A price of more than Rs 10 for one gram or ml, or more than Rs 50,000 on one line, is asked about first:
  usually a packet's price entered against a gram.
- **Delete a product that was sold.** Its stock must be 0. It is gone from every list, its old bills stay as they were, and it can be
  brought back from Products > More > Deleted products.

**Products and Excel**
- **Export products to Excel**, in the same columns as the import file, so the file can be edited and imported again.
- **Excel import rounds prices** with more than 2 decimals to the paisa (785.55559 becomes 785.56) and says on which rows.

**Bills**
- **The size of the shop name**: normal, large or extra large (Settings > Receipt printer > Bill layout).
- **Seven more layouts**: Columns (item, qty, rate and amount in columns), Khata (the customer's account under an udhaar bill),
  Checklist (a box to tick before each item), and as pictures Modern (the name on a black band, the total in a black box), Elegant,
  Table with tick boxes and Bold table.
- **WhatsApp**: sending a bill also copies its picture; press Ctrl+V in the chat to add it.

| | |
| --- | --- |
| ![Modern bill: the shop name on a black band, the total in a black box](docs/screenshots/receipt-11-modern.png) | ![Elegant bill: a classic font, thin lines, the total between double lines](docs/screenshots/receipt-12-elegant.png) |
| **Modern**: the name on a black band, the total in a box | **Elegant**: a classic font and thin lines |

A cloud shop should update all of its computers: sync waits until each one is on the same version as the server.

## New in 0.0.18

**Printing labels** (Products > Print labels) is easier:
- Search a product by name or barcode, and choose how many labels of each.
- One label is shown large, with its name, barcode and price, next to the first sheet.
- The name and the price print bigger on the bigger labels.

![Print labels: a search, the list of products, one label shown large and the first sheet](docs/screenshots/14-labels.png)

## New in 0.0.17

- **A question before a bill is saved.** Save (or Enter) first shows the total, the cash received and the change; Enter saves, Esc goes back. On by default, switch it off in Settings.
- **Mobile shops: IMEI.** Mark a product as a phone and the bill asks for the 15-digit IMEI of each piece. It is printed under the item, an IMEI already sold is refused, and Sales finds a bill by 6 or more of its digits. (Settings > Features, off until you switch it on.)
- **A name on the bill without making a customer.** Type a name and phone for a walk-in buyer; no khata is made. (Settings > Features, off until you switch it on.) The customer's name can also be left off the printed bill.
- **A barcode of the bill number.** Scan it on the Sales screen and that bill opens, whatever day it is from. (Settings > Receipt printer > Bill layout, off until you switch it on.)

| | |
| --- | --- |
| ![Billing a phone: the IMEI under the item, a name and phone for the buyer](docs/screenshots/10-billing-imei.png) | ![The window that asks before a bill is saved](docs/screenshots/11-confirm.png) |
| **IMEI and buyer's name** on the bill being made | **Before saving**: total, cash received, change |
| ![The receipt with the IMEI and the barcode of the bill number](docs/screenshots/12-print-barcode.png) | ![A bill opened by scanning its barcode on the Sales screen](docs/screenshots/13-sales-scan.png) |
| **Receipt**: IMEI, warranty, barcode | **Scan it on Sales** and the bill opens |

A cloud shop should update all of its computers: sync waits until each one is on the same version as the server.

## Download

Get the latest installer (`Up24-Sale-System-Setup-<version>.exe`) from
[Releases](https://github.com/hassanjavedawan/up24-pos-setup/releases/latest).

1. Run the installer. It needs no admin rights and installs in a few seconds.
2. Windows may say **"Windows protected your PC"** (the installer is not
   code-signed). Click **More info**, then **Run anyway**.
3. On first start, choose the language, the shop name and the owner's PIN.

Needs Windows 10 or 11 (64-bit).

## What it does

**Selling**
- Fast billing by barcode scanner, keyboard or quick buttons
- Sell by quantity, by weight (up to 3 decimals) or by amount ("Rs 100 of sugar")
- Medicines: find a medicine by its formula (salt) and see the other brands with the same one; sell by the tablet or by any unit you make (strip, packet, box, blister...), each at its own price, with one line per medicine and a unit selector (or the keys S, P, B, T); receive stock by the box; expiry dates and batches, with an expiry list on the home screen; patient, doctor and prescription number on the bill
- Put a bill on hold (F3) and serve the next customer; held bills (F7) and the patient details (F10) are a key away; print or send a customer's khata statement (A4, PDF or WhatsApp)
- Discount as rupees or as a percent ("10%"); the owner sets how much discount
  a cashier may give
- Cash or digital payment (JazzCash / Easypaisa, with the shop's own QR), with
  an optional fixed tax added to bills paid digitally
- Wholesale: more than one rate per product, prices per carton, and a credit
  limit for each customer
- Receipts and WhatsApp messages in English or Urdu, with the shop's logo. A 58 mm or 80 mm bill can be standard, compact
  (one line for an item) or a table with real lines and columns (printed as a picture), with the total twice as big, and the cashier, the number of items and the
  customer's phone on or off (Settings > Receipt printer, with a preview). The bill printed after a sale also shows what the customer
  handed over and the change.
  The print window opens after every sale (switch it off in Settings) with the receipt preview shown; choose language, copies and logo, save a PDF
  or print. Receipt paper: 58 mm, 80 mm, A4 page or A5 page. Choose the printer from the list of printers Windows knows (USB
  and paired Bluetooth ones included), receipt printer or a normal page printer.
- Filter the sales list by cash, digital and udhaar
- A window asks before a bill is saved, with the cash received and the change (can be switched off)
- Mobile phones: IMEI for each piece, on the bill and searchable; a buyer's name and phone without making a customer
- A barcode of the bill number on the receipt; scan it on Sales to open the bill
- Preview a bill before the sale (F5), for a customer who asks for a price; edit a bill of today (the owner): it is cancelled and made again
- Bills printed as a picture in bold, with sliders for the size of the names, the text and an udhaar bill's new balance

**Khata (udhaar)**
- Customer accounts, payments received, full history
- Udhaar reminders sent on WhatsApp
- A payment cycle for each customer (7, 15, 30 or your own number of days): Home lists who is due today, with a button to send the reminder
- A wrong payment or old register line can be corrected or cancelled by the owner (it stays in the ledger, marked cancelled); old register lines start on today and the time now
- An area for each customer: a collection sheet for a round of an area, and the money received on the round saved at once

**Stock**
- A short product form: the main fields first; barcode, category, rack, expiry, variants, medicine, supplier, warranty and picture open with a switch
- Products with barcodes, cost and sale price, low-stock warnings, optional
  pictures and a rack for each product
- Any number of units for a product (strip, packet, box, carton...), each with its own pieces and price
- A product can carry a warranty (printed on the receipt), a supplier, and "no discount" (a bill's discount does not come off its price)
- Units with their full names (Kilogram, Dozen...) and your own units
- Expiry dates and batches, for medical stores and others (first expiry sold
  first; expired stock is never sold without the owner)
- Variants: sizes and colors for clothes and shoes, or a list of kinds of one article (flavors, brands), each with its own cost, price, stock and barcode
- Scan goods in from suppliers; scan and count stock
- Print barcode labels with the name and the price on A4 sheets (65, 40 or 24 to a sheet), with a search and a preview
- Import products from Excel

**Money and reports**
- Daily cash closing and expenses
- Returns and refunds
- Suppliers: purchases, purchase orders (sent on WhatsApp or printed, turned
  into a purchase when the goods arrive) and what the shop owes
- Daily, monthly and profit reports, export to Excel, daily summary on WhatsApp
- Charts without extra software: today's sale against yesterday and the last 7 days, how it was paid (cash, digital, udhaar), the busy hours of the day, profit for each day, what to order again (how many days it will last), and what has stopped selling and the money tied up in it
- Khata shows how old each udhaar is (up to 30 days, 31 to 60, 61 to 90, over 90)
- Reports by area (sales, payments, udhaar by age), udhaar paid back by day and user, profit and loss by month, and what the stock is worth

**Salesmen and van sales** (for wholesalers, switched on in Settings > Features)
- Salesmen with a commission, the days each area is visited and today's route on Home
- Order booking: a customer's order kept without moving stock, made into a bill with one click
- Van trips: a load sheet with the rates in the morning (at retail, wholesale or another rate); in the evening what was sold, what came back, what is short and the cash, and goods sold without a bill made into one cash bill
- A report for each salesman: sales, returns, collected and commission

**Easy to start**
- A tour of the screens for a new shop (again from Settings > About), and a "What is new" window after every update
- Settings > Features: switch on only what your shop uses
- Settings > Look: a colour, the shop's logo, larger text, and a light or dark look ("Like Windows" by default; the choice is for each computer)

**More than one computer**
- Counters: other PCs of the shop can sell through the main PC over the shop's own network (Settings > Counters), each with its own login. The main PC keeps the data.

**Safe data**
- Two kinds of users: owner and cashier. Only the owner can cancel sales,
  change prices, see profit or restore a backup.
- Forgot the PIN? A recovery code, written on paper when the shop is set up,
  lets the owner choose a new one.
- Automatic daily backups in `Documents\Up24-Backups`, zipped and checked every
  time. The owner chooses how many days are kept (30 to start with) and can also
  keep one backup per week for older weeks. Restore from Settings.
- Sales are never deleted, only cancelled, so the record stays complete.

Features a shop does not need (wholesale, tax, sizes and colors, suppliers...)
can be switched off in **Settings > Features**.

## Cloud and the owner's phone (optional)

The offline app above is the whole product. A shop can add the **Cloud** from **Settings > Cloud**: the shop's PC then sends its
sales, stock and khata to the shop's own space on the Up24 server, and keeps selling if the internet goes away.
It is the same installer and the same version, switched on or off by the shop. Ask the developer to open a shop space for you.

### Why switch it on

- **See the shop when you are not in it.** The day's sale, how it was paid and the profit are on your phone, so you do not have to phone the cashier at closing time.
- **Know who owes you, and for how long.** Udhaar by age (up to 30 days, 31 to 60, 61 to 90, over 90), customer by customer, and what the shop owes its suppliers.
- **Order before you run out.** What is low, how many days each item will last, how many to order, sent as a list on WhatsApp to your supplier. And what has stopped selling, and what is about to expire.
- **Look at any bill.** Every item, the money, what was returned, and the profit on it.
- **A second copy of your data, away from the shop.** The shop's data is also kept on the server, which copies it every night. The PC's own daily backup stays as it is.
- **More than one shop on one phone**, and the last thing read is kept on the phone, so it still opens with no signal.
- **Private.** The phone asks for a PIN each time it opens (and after a minute away), cannot change a price, and the PDF report never shows the profit.

Selling still happens on the shop's PC, and the PC never needs the internet to sell.

| | | |
| --- | --- | --- |
| ![Today on the phone: the day's sale and how it was paid](docs/screenshots/phone-1-today.png) | ![Udhaar by age on the phone](docs/screenshots/phone-2-udhaar.png) | ![What to order on the phone](docs/screenshots/phone-3-order.png) |
| **Today**: sale, how it was paid, expenses, WhatsApp or PDF | **Udhaar**: who owes, for how many days | **Order**: how long it lasts, how many to order |
| ![One bill in full](docs/screenshots/phone-4-bill.png) | ![The month: profit after expenses](docs/screenshots/phone-5-month.png) | ![Today in the dark look](docs/screenshots/phone-6-dark.png) |
| **Bill**: every item, the money, the profit | **Month**: profit after expenses | **Dark look**, and Urdu with right-to-left screens |

### What the owner phone app does

The app is for Android (an APK that the developer hands out; there is no store). It reads the shop, it does not sell:
- Today: the day's sale, how it compares, a month view with the profit after expenses, the day's report on WhatsApp or as a PDF (English or Urdu, never with the profit)
- Bills in full, udhaar with how old each is, suppliers and what the shop owes them
- Stock: what is low, what to order, what has stopped selling, what is about to expire; a product's prices and how it sold
- Scan a barcode with the camera, and count the stock of a product (asks for the PIN again; the main PC gets the count like any other)
- For wholesalers with salesmen: today's route, the vans out (loaded, sold, the cash expected), the areas with their udhaar by age and a WhatsApp reminder, the open orders, and the salesmen's sales and commission
- More than one shop on one phone, a copy of what was last read (so it opens with no signal), an evening notice with the day's sales, a PIN lock, light or dark, English or Urdu
- The phone is told of a new version by the server and installs it over the old one

## Updates

The app checks this page for a new version by itself. A new version is
downloaded in the background and installed when the app is closed. Before any
update that changes the database, the app saves a copy of the shop's data in
the backup folder.

Every update is signed. The app refuses an update that is not signed by the
publisher.

## License

The app runs free for 10 days (15 for shops that were already using it before the change). After that it needs a license key, entered in
**Settings > License**. Contact the developer for a key.

A key can also carry a last day for updates; releases made after it are not installed (the app keeps working).

When a license ends, selling stops but the shop's data stays fully readable,
and backups keep working.

## Where the data is

| What | Where |
| --- | --- |
| Shop database | `%APPDATA%\up24-sale-system` |
| Backups | `Documents\Up24-Backups` (can be changed in Settings; zipped `.db.gz` files) |

Uninstalling the app does **not** delete the shop's data.
