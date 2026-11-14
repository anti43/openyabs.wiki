# Cash register and TSE (EN)

> **No legal advice.** In Germany an electronic cash register used for real cash sales needs a **certified TSE** (§ 146a AO, KassenSichV), and register and TSE must be reported to the tax office. **YaBS does not support a certified TSE yet**; until then the register is for tests and demonstrations only.

Done: the TSE interface; *Control Panel › Cash register*, card *TSE*: **none** or **test TSE (not certified)** and the register serial (client ID); every sale starts a TSE transaction before booking and finishes it with the totals per VAT rate and the payment (`Kassenbeleg-V1`); a TSE failure does not stop the sale and is recorded and printed; the data is stored in the table `postransactions` (database version 1.1985); receipt fields `pos.tse.*` (see the table above).

Still to do (issue #29): a certified TSE (Epson via JavaPOS ADK), TAR / DSFinV-K exports, daily closing, cancellations as signed transactions, the QR code image, procedure documentation and notification data.

---

*Deutsch: [Kasse-und-TSE](Kasse-und-TSE)*
