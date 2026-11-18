# Templates: demo templates and all fields (EN)

- New installations import **18 demo templates** (one per template type, named "Demo - <type>") with a dummy logo, assigned to the administrator for all groups; the demo invoice is imported but the regular invoice template stays assigned.
- Each demo template ends with a page **"Verfügbare Felder"** listing every field of its type with a ready-to-copy placeholder; delete the page in your own template.
- Image fields: `QRCode.img` (GiroCode on invoices), `TSEQRCode.img` (TSE QR code on receipts).
- Regenerate with `python3 tools/templates/gen.py .` (output `src/main/resources/extra/templates/demo-XX.odt`).
- Position tables are tables named `xtable1`; their columns follow the format of the template: 1 pos., 2 quantity, 3 unit, 4 text, 5 unit price net, 6 total net, 7 tax rate, 8 tax amount, 9 total gross, 10 link, 11 short name, 12 discount %, 13 total net after discount. The document templates use `1,2,4,5,7,6`: the **tax rate of each position** before the total.

## VAT per tax rate (§ 14 Abs. 4 Nr. 8 UStG)

If an invoice has positions with different tax rates (e.g. 19 % and 7 %), the net and the tax amount must be stated **per rate**. YaBS calculates the tax per rate on the sum of the net amounts and rounds once – exactly like the e-invoice (ZUGFeRD / XRechnung, `ApplicableTradeTax`), so the PDF and the XML match to the cent. The document demo templates show this table below the totals.

**A table with one row per rate:** a table row with `vatgroups.*` placeholders is repeated for each rate (highest first):

| Rate | Net | VAT | Gross |
|---|---|---|---|
| `<vatgroups.name>` | `<vatgroups.netf>` | `<vatgroups.vatf>` | `<vatgroups.grossf>` |
| Total | `<item.netvaluef>` | `<item.taxvaluef>` | `<item.grosvaluef>` |

| Field | Content |
|---|---|
| `vatgroups.rate` | the rate, e.g. `19,00 %` |
| `vatgroups.ratevalue` | the rate as number, e.g. `19` or `7.7` |
| `vatgroups.name` | the name of the rate in *Settings › Taxes*, else `VAT 19,00 %` / `Tax free` |
| `vatgroups.net` / `vatgroups.netf` | net of the rate (number / with currency) |
| `vatgroups.vat` / `vatgroups.vatf` | tax of the rate |
| `vatgroups.gross` / `vatgroups.grossf` | gross of the rate |

**Fixed fields** (for templates with a fixed layout): `item.vatgroup1.rate`, `item.vatgroup1.netf`, `item.vatgroup1.vatf`, `item.vatgroup1.grossf` … and `item.vatgroup2.*`, `item.vatgroup3.*` (same names as above), plus `item.vatgroupcount` (number of rates) and `item.hasmultipletaxrates` (`true` / `false`).

**Older templates** keep working: `item.tax` (the rate; with several rates the lowest one), `item.taxgroup1`, `item.taxgroupvalue1` … and `item.taxgroups` (text with all rates) stay as they were. Templates already imported, and their column format, are not changed; import the new demo templates in the template manager.

---

*Deutsch: [Vorlagen](Vorlagen)*
