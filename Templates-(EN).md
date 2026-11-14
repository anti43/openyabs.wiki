# Templates: demo templates and all fields (EN)

- New installations import **18 demo templates** (one per template type, named "Demo - <type>") with a dummy logo, assigned to the administrator for all groups; the demo invoice is imported but the regular invoice template stays assigned.
- Each demo template ends with a page **"Verfügbare Felder"** listing every field of its type with a ready-to-copy placeholder; delete the page in your own template.
- Image fields: `QRCode.img` (GiroCode on invoices), `TSEQRCode.img` (TSE QR code on receipts).
- Regenerate with `python3 tools/templates/gen.py .` (output `src/main/resources/extra/templates/demo-XX.odt`).

---

*Deutsch: [Vorlagen](Vorlagen)*
