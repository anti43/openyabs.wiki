# Skilled Trades and Construction Plugin (`handwerk.jar`)

Deutsch: [Handwerker-Plugin (DE)](Handwerker-Plugin) · Overview: [Plugins (EN)](Plugins-(EN))

The **Skilled Trades and Construction plugin** (`handwerk.jar`) extends OpenYaBS with construction site management, German and European trades compliance (§ 35a EStG, § 14b UStG, § 13b UStG, § 48b EStG, VOB/B and BGB), a format-neutral Bill of Quantities (BoQ) engine (GAEB DA XML, GAEB 90, CSV), DATANORM 4.0/5.0 catalog import, a site measurement formula evaluator, time and material sheets, and 7 ready-to-use `.fodt` templates. It adapts automatically to **English and German** (`ExtensionContext.tr`) while keeping all industry logic strictly outside OpenYaBS core.

![Trades start page: projects with stage, customer, documents and open hours, deadlines and details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-handwerk.png)

## Getting started: from project to invoice

After installation the menu **Plugins › Skilled Trades & Construction** has the entry **Projects & deadlines**. It opens the *Trades* start page. As long as there is no project it explains the four steps and offers **Create the first project …**:

![Start page without projects](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-start-en.png)

1. **Create a project:** **New project …** (on the start page, in the contact banner or in the *Plugins* menu) starts the assistant with three steps:
   - *Customer:* search an existing contact (name, company, city or customer number) or create a **New customer**. The **kind of customer** (private, commercial, construction business with reverse charge, public client) sets the defaults.
   - *Site:* project no. (suggested per year, e.g. `2026-004`), name, address (optionally the customer's), contract BGB or VOB/B, retention.
   - *First document:* offer, order, invoice or *Only create the site*; subject and options (§ 35a labor share and § 14b notice for private customers, reverse charge for construction businesses are preset). A summary shows what will be created.
2. **Write the offer:** the document opens with customer and assigned site; enter the items as usual or import a bill of quantities (GAEB) via **More ▾ › BoQ / GAEB**.
3. **On site:** in the order, the *Trades* bar on top: **Measurements**, **Time Sheets** (hours, travel) and material from the [warehouse](Warehouse-(EN)).
4. **Invoice:** create the invoice via *Create* in the document or on the start page (**New document ▾**); take over open time sheets and material. The plugin computes labor share, reverse charge and retention.

![Assistant “New project”: choose the customer](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-wizard-1-en.png)

![Assistant “New project”: first document with summary](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-wizard-3-en.png)

### The start page

- The start page opens **when YaBS starts** (switch it off with *Open on start* at the top right).
- **Tiles:** running projects (offered / ordered), open time-sheet hours, maintenance due and expired or soon expiring certificates. A click shows the list.
- **Projects:** project no., site, customer, city, **stage** (New, Offer, Ordered, Invoice open, Paid), number of documents and open hours; switch *Running* / *Archived* and search. A click shows the details on the right: customer (link), documents (links), site data and the actions **New document ▾** (offer, order, invoice with the site assigned), **Edit site …** and **Archive** / **Resume**. Double click opens the newest document, right click shows the actions.
- **Warranty & retention**, **Maintenance**, **Certificates:** the deadlines; double click opens site, document or contact.

![Start page with projects and details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-hub-en.png)

## Features

- **Construction Site Management (1-to-many per contact):** Project number, site name, site address, contract type (**BGB** or **VOB/B**), retention percentage and basis (`GROSS`/`NET`), acceptance date, automatic warranty calculation (**4 years** under VOB/B § 13 Abs. 4 or **5 years** under BGB § 634a), maintenance due date, and Active/Archived status. Documents capture an immutable site address snapshot.
- **§ 35a EStG Labor vs. Material Split:** Automatic classification of labor, travel, and machine lines vs. material, plus per-line overrides (including partial labor share percentages for bundled packages). Computes net, VAT, gross, and estimated 20% income tax credit (capped at EUR 1,200/year) and warns on cash payments.
- **§ 14b Abs. 1 S. 5 UStG Retention Notice:** Automatic 2-year invoice retention notice for private property work with pre-save compliance checks.
- **§ 13b UStG Reverse Charge:** Tracks customer **USt 1 TG** certificates and expiry dates, creates the standard `0% AE / VATEX-EU-AE` tax rate for ZUGFeRD/XRechnung, and warns on expired certificates or unintended positive VAT.
- **§ 48b EStG Construction Withholding Tax Exemption:** Stores your own *Freistellungsbescheinigung* (tax number, security number, validity) as well as customer certificates, warning on commercial/public invoices exceeding EUR 5,000 when your certificate is missing or expired.
- **VOB/B and BGB § 650m Retention:** Computes retention (*Sicherheitseinbehalt*), automatically enforcing a net basis under § 13b Reverse Charge (VOB/B § 17 Abs. 6), checks statutory caps (5% consumer cap under BGB § 650m, 10% single partial-payment cap under VOB/B), and tracks release dates and warranty bonds.
- **Format-Neutral BoQ and GAEB Engine (`BoqCodec`):**
  - **GAEB DA XML 3.1 / 3.2 / 3.3:** Lossless import (`.X81`, `.X83`, `.X86`) with category hierarchy, normal/optional/alternative positions, and long texts, plus priced bid export (`.X84`) switching the namespace to `DA84`, regenerating `<GAEBInfo>`, updating `<UP>`/`<IT>`, and preserving bidder texts.
  - **GAEB 90:** Legacy fixed-width import (`.D81`, `.D83`, `.D86`) and bid export (`.D84`).
  - **Pan-European CSV BoQ:** Generic semicolon/comma CSV BoQ import and bid export (supporting German decimal commas) for spreadsheet-based tenders across Europe (e.g. France DPGF/BPU, UK NRM 2, Italy Computo Metrico).
- **DATANORM 4.0 and 5.0 Wholesaler Import:** Parses `DATANORM.001`–`.999`, `DATPREIS.001`, `.RAB`, and `.WRG` (`V`, `A`, `B`, `T`, `P`, `R`, `S` records), including cent-integer price decoding, price-unit divisors (`0`=/1 through `3`=/1000), discount groups, and configurable sales markup into OpenYaBS Products.
- **Site Measurements (Aufmaß) and Time Sheets (Stundenzettel):** Safe arithmetic formula evaluator (e.g. `2 * (4,50 + 3,20) * 2,60 - 1,20 * 2,10`) with quantity transfer to the document positions and a printable measurement sheet (see [Measurements](#measurements-aufmaß)), plus worker time/travel logging with one-click transfer of unbilled sheets to invoice lines.
- **Start page, assistant, search and GDPR:** start page with projects (stage, documents, open hours) and the *New project* assistant; deadlines for tax certificates, warranties and retentions, maintenance; **Search anything** (`Shift Shift`) integration, and GDPR `PrivacyContributor` support (Art. 15/20 JSON export and cascade deletion).

## Installation

1. Import `handwerk.jar` from the `plugins/` folder of the OpenYaBS distribution (or `openyabs-plugins-<version>.zip`) via **Settings › Plugins › Import Java plugin…**.
2. On startup, the plugin automatically creates its cross-database tables (`trades_schema_version`, `trades_contact_meta`, `trades_sites`, `trades_item_meta`, `trades_line_cost_type`, `trades_boq_documents`, `trades_boq_positions`, `trades_measurements`, `trades_time_sheets`) on H2, Derby, MySQL/MariaDB, or PostgreSQL.
3. On its first start on a database, the plugin also sets up everything it needs, once and in the background: the 7 document templates (with the measurement sheet), the 0 % tax rate for § 13b (`AE / VATEX-EU-AE`) and the standard services (`HW-MEISTER`, `HW-GESELLE`, `HW-AZUBI`, `HW-ANFAHRT`, `HW-MASCHINE`, `HW-WARTUNG`, `HW-KLEINMAT`) the § 35a split recognises. Anything that exists stays as it is. Then the plugin asks once whether the invoice template *Trades - Invoice (EN)* (German interface: *Handwerk - Rechnung (DE)*) should **replace** your current invoice template:
   - **Replace:** invoices are made with the trades template from now on; the previous invoice templates are kept but no longer assigned to the user (assign them again under **Settings › Templates**).
   - **In addition:** all trades templates (except the measurement sheet) are assigned; YaBS asks on every export which template to use.
   - **Not now:** change nothing. The question can be asked again at any time in the plugin setup with **Use the trades invoice template …**.

   ![Use the trades templates?](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-vorlagen-frage-en.png)

## Settings

Configured per database under **Settings › Plugins › Skilled Trades & Construction**:

- **Chamber of Crafts and Registration Number:** Exposed via `[hw.chamberName]` and `[hw.chamberNumber]`.
- **Own Tax Certificates:** § 48b exemption tax number, security number, validity date, and own USt 1 TG validity date.
- **Hourly Rates and Markup:** Master, journeyman, apprentice rates, travel flat fee, and DATANORM sales markup (%).
- **Contract and Retention Defaults:** `BGB` (5-year warranty) or `VOB_B` (4-year warranty), default retention %, and basis (`GROSS`/`NET`).
- **Lead Time and Pre-Save Check:** Certificate expiry warning lead days (default `30`) and pre-save compliance confirmation dialog.

## Commands and Workflow

These commands, among others, are available under the **Plugins** menu:

1. **Trades: Import BoQ / GAEB (.X83, .D83, .CSV)** – imports a Bill of Quantities as positions into the open offer, order, or invoice.
2. **Trades: Export Priced BoQ / GAEB Bid (.X84, .D84, .CSV)** – exports updated unit prices and bidder texts as a priced bid file.
3. **Trades: Import DATANORM 4.0 / 5.0 Catalog** – imports one or more wholesaler DATANORM files into Products.
4. **Trades: Projects & deadlines** – opens the start page (projects, warranty/retention, maintenance, certificates); **Trades: New project …** starts the assistant (see [Getting started](#getting-started-from-project-to-invoice)).
5. **Trades: Import Starter Services & § 13b Tax Rate** – creates starter trades services (`HW-MEISTER`, `HW-GESELLE`, `HW-AZUBI`, `HW-ANFAHRT`, `HW-MASCHINE`, `HW-WARTUNG`, `HW-KLEINMAT`) and the `0% AE / VATEX-EU-AE` Reverse Charge tax rate.
6. **Trades: Validate Current Document** – runs all compliance and BoQ completeness checks on the open document.
7. **Trades: Export Document Templates (.fodt)** – exports all 7 bundled LibreOffice templates (trades invoice DE/EN, final invoice DE, acceptance protocol DE, time sheet DE, measurement sheet DE/EN).

Contact views display a banner with **New project …**, **Sites & Tax Certificates** and **Trades overview**; offer/order/invoice views display a banner with the site, key figures and open material; there **Site & Options**, **Time Sheets**, **Measurements** and under **More ▾** **BoQ / GAEB**, **Labor/Material Split**, **Check** and **Book material for this order**.

## Measurements (Aufmaß)

The measurement records what was measured on site and turns it into the quantities of the document positions. Open it in the document via **Measurements** in the *Trades* bar.

- **Left:** the positions of the document with unit, quantity *In document*, *Measured* total and *Difference* (green ✓ = matches, orange = differs).
- **Right:** the measured places of the selected position. A new line: *Place / part* (e.g. “living room north wall”) and *Formula*, e.g. `2*(4.50+3.20)*2.60 - 1.20*2.10` (wall minus door). The result shows while typing; **Enter** or **Add** saves the line. Unit and position number come from the position.
- Allowed: numbers, `+ - * /` and brackets, comma or point; `×` and `·` work too.
- Double-click *Place* or *Formula* to change it; **Delete** (or Del) removes the selected lines, **Assign ▾** moves them to another position. Lines from older versions without a position are listed under *Without position* and can be assigned this way.
- **Apply quantities** lists all changed quantities (old → new) and, after confirming, writes the measured totals into the positions; the document totals are recalculated.
- **Measurement sheet …** fills the YaBS template **Trades - Measurement sheet (EN)** (with a German interface **Handwerk - Aufmaßblatt (DE)**) and opens it as PDF to print, save or send: company header, client, site, per position the lines with formula and result and the total, then signature lines for contractor and client.
- The template is created with the other trades templates in the plugin setup under **Import document templates** (if it is missing, *Measurement sheet …* creates it the first time). It is assigned to no user, so exporting an order doesn't ask for the template. Change it like any template under **Settings › Templates** in LibreOffice; its table `xtable1` has the columns *Pos. · Place / part · Formula · Result* (format `1,2,3,4`).
- Without LibreOffice, or when the template can't be filled, the sheet is printed directly.

![Measurements](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-aufmass-en.png)

![Measurement sheet from the template](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-aufmassblatt-en.png)

## Site & options

**Site & Options** in the document sets the site the document belongs to (its address is copied into the document), the notes it carries (§ 35a labour share, cash payment, § 14b retention notice, § 13b reverse charge) and the retention (percent, basis, release date, bond).

![Site & options](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-optionen-en.png)

## Material from the warehouse

The plugin uses the [warehouse](Warehouse-(EN)) of YaBS: material taken from the warehouse for an order (order number on the withdrawal) shows

- in the **banner** of the order and of the invoice made from it as *n material item(s) from the warehouse not billed* with **Take over** (as document lines, like *Create ▾ › Take material from the warehouse*). **More ▾ › Book material for this order …** opens the dialog [Book material](Warehouse-(EN)#booking-material-for-an-order): book several products with quantity and location for the order at once, optionally added as positions right away;
- in the **time sheets** under *Material from the warehouse* (date, product, quantity, location, note, billed). **Take over open reports and material** takes hours, travel and material in one step.

![Banner in an order](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-banner-en.png)

![Time sheets with material from the warehouse](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-material-en.png)

## Template Placeholders (`[hw.*]`)

| Placeholder | Value |
| --- | --- |
| `[hw.chamberName]` / `[hw.chamberNumber]` | Chamber of crafts name & registration number |
| `[hw.siteProjectNo]` / `[hw.siteName]` / `[hw.siteAddress]` | Project no., site name & address snapshot |
| `[hw.contractType]` | Contract type (`BGB` or `VOB/B`) |
| `[hw.laborNet]` / `[hw.laborVat]` / `[hw.laborGross]` | § 35a EStG labor/travel/machine share (net / VAT / gross) |
| `[hw.materialNet]` / `[hw.materialVat]` / `[hw.materialGross]` | Material share (net / VAT / gross) |
| `[hw.taxCredit35a]` / `[hw.notice35a]` | Estimated § 35a credit & formatted statutory notice |
| `[hw.notice14b]` | 2-year private property retention notice (§ 14b Abs. 1 S. 5 UStG) |
| `[hw.notice13b]` / `[hw.ust1tgNo]` / `[hw.ust1tgValidUntil]` | § 13b Reverse Charge notice & USt 1 TG certificate details |
| `[hw.freistellungTaxNo]` / `[hw.freistellungSecNo]` / `[hw.freistellungValidUntil]` / `[hw.freistellungNotice]` | § 48b withholding tax exemption certificate details & notice |
| `[hw.retentionPercent]` / `[hw.retentionBasis]` / `[hw.retentionAmount]` | Retention %, effective basis & amount |
| `[hw.payableAfterRetention]` / `[hw.retentionReleaseDate]` / `[hw.retentionBondRef]` | Payable amount after retention, release date & warranty bond ref |
| `[hw.acceptanceDate]` / `[hw.warrantyYears]` / `[hw.warrantyUntil]` / `[hw.maintenanceDue]` | Acceptance date, warranty period/expiry & next maintenance |
| `[hw.boqFormat]` / `[hw.boqProject]` / `[hw.boqLabel]` / `[hw.boqSummary]` | BoQ/GAEB metadata & position summary |
| `[hw.measurementsSummary]` | Formatted site measurement summary |
| `[hw.measurementDate]` | Date of the measurement sheet (only in the *Measurement sheet* template) |
| `[hw.timeSheetsSummary]` / `[hw.totalHours]` | Time sheet breakdown & total hours |

## See also

- [Plugins (EN)](Plugins-(EN))
- [Templates](Templates-(EN))
- [Writing plugins](Writing-plugins-(EN))
