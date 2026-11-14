# SEPA direct debit (EN)

YaBS creates a **SEPA direct debit file** (XML, pain.008.001.08, CORE) from unpaid invoices. You upload it in your online banking; your bank collects the amounts from your customers.

## Requirements

- **Your bank**: a direct debit agreement (SEPA Core) and online banking that accepts SEPA XML batch files.
- **Creditor identifier** (e.g. `DE98ZZZ09999999999`); in Germany from the Deutsche Bundesbank.
- **Company Info** (*Control Panel › Company Info*, card *Bank account and payment*): business (or first name and name), **IBAN**, **Creditor ID (SEPA)**; BIC optional.
- **Contacts**: **IBAN** of the customer (BIC optional). Invoices of customers without a valid IBAN are skipped and listed.
- **Mandate**: every customer has signed a SEPA direct debit mandate. The **mandate reference is the customer number**, the **mandate date is the date the contact was created** in YaBS. Inform the customer before each collection (pre-notification, usually 14 days, or as agreed).

## How to

1. Open the **journal**, select the **unpaid invoices** to collect.
2. Right click › **Create SEPA direct debit file**, choose where to save it.
3. YaBS lists the invoices in the file and those skipped.
4. **Upload** the file in your online banking.
5. When the money has arrived, set the invoices to paid (right click › *Set to status: 'Paid'*).

The collection date is the next working day; the amount is the gross amount of the invoice; the reference is type and number of the invoice. Paid invoices are not included.

---

*Deutsch: [SEPA-Lastschrift](SEPA-Lastschrift)*
