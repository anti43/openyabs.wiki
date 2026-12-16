# Warehouse

Deutsch: [Lager](Lager) · Overview: [Documentation (EN)](Openyabs-documentation-(EN))

The **warehouse** is the stock management of YaBS: stock per product and per **storage location** (warehouse, van 1, van 2 …), stock in and out with a barcode scanner or the keyboard, and the **history of every change**: which product, how much, who, when and for which order. Open it in the navigation under **Products › Stock management**.

![Warehouse: figures, booking form, stock per location and details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-stock-en.png)

## No migration

- The stock of a product stays where it always was: in the product (*stock*). Existing stock does not need to be taken over.
- There is always a **main location** (*Main warehouse* at first, can be renamed). It holds all stock that is not at another location.
- **Every change** of the stock is recorded as a movement of the main location, also without the warehouse: invoice positions linked to a product (*withdrawal*, with the document, billed; see *Stock is reduced by*), the stock manager (*stock in*, *withdrawal*, stocktaking as *correction*) and editing the product (*correction*).
- **With one location** the warehouse is a stock list with history: no location columns, no transfers. Locations and transfers show up as soon as a second one is added under **Locations ▾**.

## The view

- **Tiles** on top: products in stock, *below minimum*, *material not billed* and *bookings today*. A click filters the list.
- **New booking** (right of the list): *withdrawal*, *stock in* or *transfer* (Alt+1/2/3). The product is found by number, EAN, manufacturer number or name, with suggestions while typing. Optionally an order or customer: the suggestions show the documents, orders first.
- **Scan mode**: a scan (code + Enter) books the quantity at once. Off, Enter moves on to the quantity.
- Taking more than is at the location asks first. **Undo** takes the last booking back.
- A booking switches **stock tracking** on for the product; the minimum stock and its warning work as in the products list.
- **One click** on a row fills *New booking* with the product and the location (the kind of booking stays) and shows the **details** below it, in the same card: stock per location, recent movements and the actions (open product or document, show movements, book again, cancel and **Create ▾**: a new offer, order or invoice with the product).
- **Double click** opens the product (in the movements: the document).
- **Stock**: one row per product, one column per location, *total* and *minimum*; products below their minimum are tinted red.
- **Movements**: filters *stock in*, *withdrawal*, *transfer*, *correction* and *not billed*, search, location filter. Right click shows the actions.
- **Sales statistics** (top right): sales per product, compared with the warehouse, see [Sales statistics](Sales-statistics-(EN)).
- **Export**: the list as shown as a CSV file.
- **Locations ▾**: add, rename, delete (not the main location, only without movements) and **open the warehouse when YaBS starts** (user setting, off).
- **Stocktaking & lists** opens the stock manager: book many products at once (list, CSV), stocktaking with export.
- Keys: F2 product, Ctrl+F search, Ctrl+Enter book, F5 refresh.

![Withdrawal for an order](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-order-en.png)

## Stock is reduced by

The first start asks for it when a new database is set up (page *Your business*), later **Locations ▾ › Stock is reduced by**. It sets for all users which documents reduce the stock with their product positions:

- **Invoices** (default): every new position linked to a product on an invoice books it out. Offers, orders and credit notes book nothing out, so an invoice made from an offer books out only once.
- **Orders (delivery notes)**: for businesses that deliver with the order. The order books out, the invoice made from it does not.
- **Manually (when preparing the delivery)**: no document books out. The goods are booked out in the warehouse when the delivery is put together (*withdrawal* or *Book material …* for the document).

**Product orders** (orders to a supplier) no longer change the stock; before, they wrongly reduced it. Goods received are booked in the warehouse as *stock in*.

The stock is booked out when a position is added. Changing the quantity of a saved position or deleting it does not change the stock: correct it in the warehouse. Material booked for an order in the warehouse and put on the invoice is not booked out a second time.

## Edit stock and minimum stock

**✎ Edit** (above the stock list) switches the edit mode on: the cells *stock per location* (with one location: *total*) and *minimum* are tinted blue. Double click or just type, **Enter** saves, Esc cancels; *1,5* and *1.5* both work.

- A new stock is booked as a **correction** (note *Stock edited*): the difference to the old stock is in the movements, with user and date. Every stocktaking stays traceable.
- An empty minimum is 0: no warning.

![Edit mode](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-edit-en.png)

## Several products at once

- **Select several rows** (Ctrl+click, Shift+click): the right side shows *n products selected* with the actions for all of them; so does the right-click menu.
- **Create ▾** puts all selected products as positions into a new offer, order or invoice, or under *Into open document* into a document that is open (check and save it afterwards). This also works on the products page.
- **Book out …** books all selected products out in one step (see below).

![Several products selected](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-multi-en.png)

## Booking material for an order

The dialog **Book material** books several products out of the warehouse at once, for a document or without one. It opens

- in a document via **Create ▾ › Book material from the warehouse …**,
- in the trades plugin via **More ▾ › Book material for this order …** and in the time sheets via **Book material …**,
- in the warehouse via **Book out …** with the selected products.

On top: the document (filled in when opened from a document, else search the order number or customer; empty = only book out of the stock) and a note. Below: the products. Search or scan them (each scan adds 1), change quantity and, with several locations, the location in the list, take them out with **Remove** or Del. If less is in stock than taken, YaBS asks once for all. With **Then add them as positions to this document** the material (and material booked earlier and not billed yet) goes into the document right away; otherwise later via *Take material from the warehouse*.

![Booking material for an order](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-material-en.png)

## Billing material

Open the order or the invoice made from it and choose **Create ▾ › Take material from the warehouse**. All withdrawals for the order not billed yet become positions (price, VAT rate and unit of the product) and are marked as billed. The positions are not linked to the product, so the invoice does not book the stock out a second time.

With the [skilled trades plugin](Skilled-trades-plugin-(EN)) the open material is also shown in the banner of the document and in the time sheets.

![Movements with details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-moves-en.png)

## Tables

`warehouselocations` (locations; the one with the lowest id is the main location) and `warehousemoves` (movements: product, location, signed quantity, kind `IN`/`OUT`/`TRANSFER`/`CORRECTION`, document, user, date, note, billed; transfers point to each other with `pairids`). The stock of a location is the sum of its movements, the stock of the main location is the stock of the product less the other locations. Database version 1.1996.
