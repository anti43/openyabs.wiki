# Sales statistics

Deutsch: [Verkaufsstatistik](Verkaufsstatistik) · Overview: [Documentation (EN)](Openyabs-documentation-(EN))

The **sales statistics** show per product what was sold in a period and compare it with the [warehouse](Warehouse-(EN)): was what was sold also booked out of stock? Differences show up before the **stocktaking**, not during it. Open them in the navigation under **Products › Sales** or in the warehouse with **Sales statistics**.

![Sales statistics](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/sales-statistics-en.png)

## What is counted

- **Sold**: the quantity of the positions linked to a product on **invoices** minus **credit notes**, by document date. Cancelled documents do not count (as in the journal).
- **Revenue net**: the positions after their discount, credit notes subtracted.
- **Invoices**, **customers**, **last sale** per product.
- From the warehouse, by booking date: **Out: sales** (by the documents that reduce the stock as [set](Warehouse-(EN)#stock-is-reduced-by), and material put on an invoice; with *manually* every withdrawal for a document), **Out: other documents** (for other documents), **Out: manual** (no document), **In**, **Corrections** (stocktaking, edit mode) and **Stock now**.
- **Difference** = sold minus out: sales. Above 0: sold but not booked out, the stock in YaBS is too high. Below 0: booked out more than sold.

Stock movements exist since the warehouse is in YaBS. Sales before the first movement are counted but not compared (note at the bottom right).

## Audit

The **Audit** column and the filters on top:

- **Negative stock**: the stock is below zero. Count it and correct it in the warehouse with **✎ Edit**.
- **Sold ≠ booked out**: the quantity on invoices differs from what was booked out, e.g. because the product was switched to stock tracking later, or a credit note brought no goods back.
- **Out for other documents**: stock was booked out for documents that do not reduce the stock as set, e.g. an offer. When it becomes an invoice, the goods are booked out twice.
- **Stocktaking difference**: the stock was corrected by hand: shrinkage, breakage or booking errors.
- **No stock tracking**: sold, but the product is not kept in stock (not an error).

**To check** shows every product with negative stock, a difference, stock out for other documents or a stocktaking difference. Double click opens the product, **Export** saves the list as a CSV file.

## Period

This month, last month, this year (default), last year, last 12 months or since the first stock movement.
