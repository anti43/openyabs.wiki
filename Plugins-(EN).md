# Plugins (Overview)

Deutsch: [Plugins (DE)](Plugins)

OpenYaBS keeps country-specific and industry-specific requirements strictly outside the core application and ships them as self-contained **plugins**. All official Java plugins are included in the `plugins/` folder of the distribution and bundled in the `openyabs-plugins-<version>.zip` release asset.

## Official Plugins

| Plugin | JAR | Description |
| --- | --- | --- |
| [Association plugin (e.V.)](Association-plugin-(EN)) | `verein.jar` | German non-profit association (e.V.): member tiers, SEPA dues batch run, BMF donation receipts (§ 10b EStG), and 4-sphere tax summary (2026 law) |
| [Car repair shop plugin](Car-repair-shop-plugin-(EN)) | `workshop.jar` | Vehicle management, repair orders, labor units (AW), tire storage, inspection reminders, and DE/EN `.fodt` templates |
| [DATEV export](DATEV-export-(EN)) | `datev.jar` | German DATEV booking batch (EXTF 700, v13), debtor/creditor master data (Cat. 16, v5), and document package (XML-Schnittstelle online 6.0) for SKR03/SKR04 plus tax-adviser ZIP integration |
| [Demo data plugin](Demo-data-plugin-(EN)) | `demodaten.jar` | Sample customers, products with product images, invoices (one customer gets ZUGFeRD e-invoices by email), an offer, expenses and a mail template for trying YaBS, training and screenshots |
| [GoBD plugin](GoBD-plugin-(EN)) | `gobd-compliance.jar` | German GoBD immutability, audit trail, and compliance checks |
| [Heilpraktiker plugin](Heilpraktiker-plugin-(EN)) | `heilpraktiker.jar` | German GebüH 85/2002 catalog (144 codes), ICD-10-GM, PKV/Beihilfe validation, § 4 Nr. 14 UStG, and `.fodt` template |
| [Short-term employment plugin](Short-term-employment-plugin-(EN)) | `openyabs-kurzfristige-beschaeftigung.jar` | German short-term employment: 70-day limit, minimum wage, flat tax, U1/U2/U3, payslip, time sheet, GoBD archive, hand-over to SV-Meldeportal, ELSTER and DATEV |
| [Skilled trades plugin](Skilled-trades-plugin-(EN)) | `handwerk.jar` | Construction sites, § 35a/§ 14b/§ 13b/§ 48b compliance, VOB/B & BGB retention/warranty, GAEB DA XML / GAEB 90 / CSV BoQs, DATANORM 4/5, site measurements, and time sheets |

## Installing a Plugin

1. Open OpenYaBS and go to **Settings › Plugins**.
2. Click **Import Java plugin…** (for `.jar`) or **Import Groovy plugin…** (for `.groovy`), or drag and drop the file directly onto the page.
3. The plugin starts immediately and registers its commands under the **Plugins** menu and any settings page under **Settings › Plugins**.

## Building Your Own Plugins & Scripts

- [Writing plugins (Java and Groovy)](Writing-plugins-(EN)) – complete `ExtensionContext` API reference, Groovy vs. Java comparison, practical examples, unit testing, and starter prompts for AI coding agents
- [Scripts (Script manager)](Scripts-(EN))
