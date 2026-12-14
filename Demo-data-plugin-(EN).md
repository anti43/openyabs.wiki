# Demo data plugin

Deutsch: [Demodaten-Plugin (DE)](Demodaten-Plugin)

The **Demo data** plugin (`demodaten.jar`) fills an empty YaBS database with realistic sample data. You can try YaBS without first entering your own customers and products. It is also handy for training, screenshots and videos; the demo video on the [website](https://anti43.github.io/openyabs/#demo) was made with it.

> **Use it only in a test or demo database.** The data is written into the database that is currently open and cannot be removed automatically. Create a separate demo database with the database wizard (see [Database](Database-(EN))).

## Usage

1. Install the plugin: **Settings › Plugins › Import Java plugin…**, then pick `demodaten.jar` (included in the release asset `openyabs-plugins-<version>.zip`).
2. In the **Plugins** menu run **Create demo data** and confirm the question.
3. After a few seconds the sample invoice to Muster GmbH opens.

If the demo data already exists in the database (detected by the product `ART-1001`), the plugin asks before creating it again.

The language of the data (texts, product names, mail template) follows the YaBS language setting, German or English.

## What is created

| Area | Content |
| --- | --- |
| Company info | Nordlicht Messtechnik GmbH, Hamburg, with tax number, IBAN and BIC. Set **only** if no company info has been entered yet. |
| Customers | Muster GmbH (Berlin), Helvetia Precision AG (Zurich), Alpen Metallbau GmbH (Munich), Stadtwerke Lüneburg and Brauhaus Elbtal GmbH (Dresden). Muster GmbH receives invoices by email as a **ZUGFeRD e-invoice**. |
| Supplier | Elektro Großhandel Nord, Hamburg |
| Products | Industrial Sensor Pro X2, black printer cartridge XL and the service Consulting & commissioning, each with a **product image**, cost and sales price, EAN and supplier |
| Invoices | One paid invoice per month for the last eleven months plus three current invoices, so the journal shows a full year right away |
| Offer | One open offer to Muster GmbH |
| Expenses | Monthly warehouse rent plus office supplies, calibration and technical literature |
| Mail template | "Your invoice [item.cnumber]" mentioning the ZUGFeRD e-invoice |

All dates are relative to today, so the data always looks current.

See also: [Plugins (Overview)](Plugins-(EN))
