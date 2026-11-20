# Small business VAT exemption

*Deutsch: [Kleinunternehmerregelung](Kleinunternehmer)*

Small businesses under the VAT exemption scheme charge no VAT. Most EU states
have such a scheme (Art. 281 ff. VAT Directive 2006/112/EC); in Germany it is
"Kleinunternehmer", § 19 UStG. YaBS supports it with a setting in the company
info. The invoice note depends on the company's country.

## Settings

**At the first start** YaBS asks for your company data. "Small business" is
preselected there. "Demo - Rechnung Kleinunternehmer" is then your invoice
template: no VAT, with the note and a QR code for the payment. The regular demo
invoice with VAT is installed as well, but not assigned (see
[Templates](Templates-(EN))). The next page asks for the folders for documents,
receipts, incoming e-invoices and database backups.

Later:
*Tools > Control Panel > Company Info*, section **Small business VAT exemption**:

| Field | Meaning |
|---|---|
| **Small business** | Switch the exemption on or off. |
| **Note on invoices** | Leave empty for the legal wording of your country. Germany: "Gemäß § 19 UStG wird keine Umsatzsteuer berechnet (Kleinunternehmerregelung)." Austria: reference to § 6 Abs. 1 Z 27 UStG. Other countries: a general note. |
| **KU-IdNr.** | Only for the EU small business scheme (§ 19a UStG); appended to the note. |

A **VAT ID is not required**: for e-invoices the tax number is enough.

## What changes

- **Invoice template:** The note is available as the field
  `<companyinfo.smallbusinessnote>`. Add it to your invoice template once
  ("Demo - Rechnung Kleinunternehmer" already has it).
  Without the exemption the field is empty.
  See [Templates](Templates-(EN)) for template fields.
- **Positions:** Use **0 %** for all positions. When you save an invoice showing VAT,
  YaBS warns you: VAT shown on an invoice is owed to the tax office (§ 14c UStG).
  Tip: choose 0 % as default tax rate in the user settings.
- **E-invoices (XRechnung, ZUGFeRD):**
  - Lines have 0 %, category `E` and the note as exemption reason.
  - The note is also added as an invoice note.
  - Without a VAT ID the tax number is used (BT-32, `schemeID="FC"`, and as seller identifier BT-29 for BR-CO-26).
  - A line with VAT prevents the e-invoice.
  - Small businesses do not *have to* issue e-invoices, but they may.

## Revenue limits (Germany)

Since 2025 the exemption applies when the revenue

- of the **prior year** was at most **25,000 EUR**, and
- of the **current year** does not exceed **100,000 EUR**.

When 100,000 EUR is exceeded, regular taxation starts **with the transaction that
exceeds it**. That invoice must already show VAT.

YaBS checks when you save a **new invoice**:

- If the prior year's revenue was above 25,000 EUR, it shows a note.
- If this invoice takes the year's revenue above 100,000 EUR, it warns you
  *before* the invoice is saved.

Revenue is the sum of the net amounts of the year's invoices minus credit notes.
Cancelled invoices and the trash bin do not count. This is an aid, not tax advice:
the total turnover under § 19 UStG is what counts.

## Association plugin

The [Association plugin](Association-plugin-(EN)) uses the same setting.
Its default is "small business". Saving the setting in the plugin also changes
the company info (and vice versa).
