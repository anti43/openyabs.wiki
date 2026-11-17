# Contact list

The contact list shows all contacts (customers, suppliers, manufacturers) in a table. Contacts can be filtered, exported, edited in place and checked for missing e-invoice data.

*Deutsch: [Kontaktliste](Kontaktliste)*

## Layout

- **Search** (card at the top): filter text, the kinds of contacts, *Search* / *Clear*. On the far right the green buttons to create a **Customer**, **Supplier** or **Manufacturer**.
- **Table**: the columns use the full width; if they do not fit, the table scrolls horizontally. Changed column widths are remembered. Click a column header to sort.
- **Below the table**: the **export** (printer, VCF, CSV, XML) on the left, the **Edit mode** switch on the right.

## Columns

| Column | Meaning |
|---|---|
| Customer number | Number of the contact (formerly "ID"). The internal id is no longer shown. |
| Country | Country of the contact |
| VAT ID / tax number | Field *VAT ID* of the contact |
| IBAN | Bank account of the contact |
| Pays to your account | Your account this contact transfers to. Shown in the templates (`item.paymentiban`, `item.paymentbic`, `item.paymentbank`, `item.paymentaccountname`) and in e-invoices. *Default* = the account of the company info. |
| Tax rate | Tax rate of the contact, for the templates: fields `taxrate` (e.g. `19`) and `taxname` of the contact. Documents calculate as before, with the tax rate of their positions. |
| E-invoice valid | Result of the check: **yes**, **check** or **no**. Sort by this column to find incomplete contacts; the tooltip tells the reason. |

*Pays to your account* and *Tax rate* can also be set in the contact itself (card *Terms*).

## Edit mode

With the **Edit mode** switch (bottom right) contacts are changed directly in the table:

- Double click a cell, change the value, press Enter. **Every change is saved immediately.**
- Country, *Pays to your account* and tax rate are selected from a list.
- The customer number can only be changed in the contact itself.
- While the mode is on, a double click does not open the contact; switch the mode off for that.

## E-invoice check

In the edit mode rows are colored if data for an e-invoice ([E-Rechnung](E-Rechnung), German) is missing or invalid. The cell to fix is colored stronger, the tooltip tells the reason.

| Color | Column "E-invoice valid" | Reason |
|---|---|---|
| red | no | Name/company, street, zip, city or email missing; unknown country; invalid IBAN |
| yellow | check | The VAT ID field does not contain a valid VAT ID (e.g. a tax number – it is left out of the e-invoice); contact abroad (another country than in the company info) without a valid VAT ID |

The main data of the contact is checked, not a differing invoice address.
