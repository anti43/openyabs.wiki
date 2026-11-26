# DATEV-Export (Buchungsstapel, Stammdaten & Belegpaket)

English: [DATEV export (EN)](DATEV-export-(EN))

Das **DATEV-Export-Plugin** (`datev.jar`, Version **2.0.0**, ab OpenYaBS **2.0.23**) stellt aus dem [Journal](Journal) drei DATEV-konforme Exporte für **DATEV Kanzlei-Rechnungswesen** und **DATEV Unternehmen online** bereit:

1. **DATEV-Buchungsstapel (CSV)** – DATEV-Format EXTF, Header-Version 700, Formatkategorie 21, Formatversion 13 (125 Spalten), inkl. automatischer Einbindung im Steuerberater-ZIP.
2. **DATEV-Stammdaten Debitoren/Kreditoren (CSV)** – DATEV-Format EXTF, Header-Version 700, Formatkategorie 16, Formatversion 5 (51 Spalten).
3. **DATEV-Belegpaket (ZIP)** – DATEV XML-Schnittstelle online (Version 6.0) für *Belege online* / *DATEV Belegtransfer* mit Rechnungsdaten und Originalbelegen (PDF/ZUGFeRD bzw. XRechnung).

![DATEV-Export-Einstellungen mit SKR03/SKR04, EU-/Export-Erlöskonten und Steuersatz-Zuordnung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-datev.png)

## Installation

1. `datev.jar` aus dem Ordner `plugins/` der OpenYaBS-Distribution (bzw. `openyabs-plugins-<version>.zip`) unter **Einstellungen › Plugins › Plugin importieren** einbinden (erfordert OpenYaBS **2.0.23** oder neuer).
2. Kontenrahmen importieren (falls noch nicht geschehen): unter **Einstellungen › Konten › Importieren** stehen aktualisierte Kontenrahmen im Ordner `ext/` bereit:
   - `ext/accounts-german-skr03.xml` – **SKR03** (bereinigt: veraltete 16-%-Konten entfernt, UStVA-Kennzahlen auf aktuellem Stand, z. B. Kz. 81 statt 51, GWG-Konto `0480` korrekt benannt),
   - `ext/accounts-german-skr04.xml` – **SKR04**.

## Einstellungen

Unter **Einstellungen › Plugins › DATEV-Export** (je Datenbank unter dem Präfix `datev.*` gespeichert; wurden noch keine Einstellungen gespeichert, nutzt der Export automatisch die passenden Standardwerte des erkannten Kontenrahmens und weist im Exportdialog darauf hin):

- **Kopfdaten & Wirtschaftsjahr:**
  - **Beraternummer** (`1001–9999999`) und **Mandantennummer** (`1–99999`) – vom Steuerberater erfragen.
  - **Wirtschaftsjahresbeginn** (`JJJJMMTT`, z. B. `20260101`) – unterstützt auch **abweichende Wirtschaftsjahre** (z. B. `20250701`) ohne falsche Jahreswechsel-Warnung; ungültige Kalenderdaten werden geprüft.
  - **Sachkontenlänge** (`4–8`, üblicherweise `4`) – Konten der Klasse 0 (z. B. `0480` GWG, `0670`) werden korrekt links mit Nullen aufgefüllt; zu lange Kontonummern werden beim Export gemeldet.
  - **Kontenrahmen** (`03` = SKR03, `04` = SKR04 – wird aus den importierten Konten vorbefüllt).
  - **Bezeichnung des Stapels** (max. 30 Zeichen), optional **Diktatkürzel** (1–2 Großbuchstaben), **Festschreibung** (Standard: aus, damit die Kanzlei vor dem Festschreiben prüfen kann).
- **Belegdatum & Leistungsdatum:**
  - **Belegdatum:** *Zahlungsdatum (EÜR / Ist-Versteuerung)* (Standard) oder *Belegdatum (Rechnungsdatum)*.
  - **Leistungsdatum / Steuerperiode (Spalten 115–116) exportieren (§ 14 Abs. 4 Nr. 6 UStG):** Standardmäßig aktiv. Weicht das Liefer-/Leistungsdatum vom Buchungsdatum ab, werden Leistungsdatum (`TTMMJJJJ`) und Zuordnung zur Steuerperiode mitexportiert – wichtig für Periodenabgrenzung und Steuersatzwechsel.
- **Geldkonten:** Geldkonto Einnahmen und Geldkonto Ausgaben (Standard `1200` bei SKR03, `1800` bei SKR04), optional ein **Kassenkonto** (z. B. `1000` / `1600`) für Barverkäufe aus der [Kasse (POS)](Kasse-und-TSE).
- **Automatikkonten & BU-Schlüssel:**
  - Option **DATEV-Automatikkonten (AM/AV) ohne BU-Schlüssel exportieren** (Standard: aktiv): Der BU-Schlüssel wird ausschließlich bei offiziellen DATEV-Automatikkonten (AM/AV in SKR03/SKR04, z. B. `8400`/`8300`/`3400`/`3300` bzw. `4400`/`4300`/`5400`/`5300`) sowie optional konfigurierten eigenen Automatikkonten weggelassen.
  - Auf regulären Sachkonten ohne Automatikfunktion (z. B. SKR03 `4930` Bürobedarf, `4600` Werbekosten, `0480` GWG) wird immer der passende BU-Schlüssel (`9`/`8` für 19 %/7 % Ausgaben, `3`/`2` für 19 %/7 % Einnahmen) gesetzt, sodass weder Doppelbesteuerung noch fehlender Vorsteuerabzug entsteht.
- **Konten für 0-%-Umsätze nach USt-Kategorie & Kleinunternehmer (§ 19 UStG):**
  Die Kategorie stammt aus dem Steuersatz der Positionen (Steuersatz des Kunden, des Produkts, sonst Standard-Steuersatz; siehe [E-Rechnung](E-Rechnung)):
  - **Steuerfreier Inlandsumsatz (0 %, ohne spezielle Kategorie / Kategorie `E`):** `8100` (SKR03) bzw. `4100` (SKR04). Ist in den Firmendaten die **Kleinunternehmerregelung (§ 19 UStG)** aktiv ([Kleinunternehmer](Kleinunternehmer)), wird automatisch `8195` (SKR03) bzw. `4185` (SKR04) ohne BU-Schlüssel verwendet.
  - **EU-Lieferkonto 0 %** (Kategorie `K`, innergemeinschaftliche Lieferung, § 4 Nr. 1b UStG): `8125` (SKR03) bzw. `4125` (SKR04).
  - **EU-Leistungen, Reverse Charge** (Kategorie `AE`, Kunde mit USt-IdNr. eines anderen EU-Landes, § 3a Abs. 2 UStG): `8336` bzw. `4336` (UStVA Kz. 21, nicht Kz. 41).
  - **§ 13b UStG im Inland** (Kategorie `AE` ohne EU-USt-IdNr.): `8337` bzw. `4337`.
  - **Ausfuhr Drittland** (Kategorie `G`, § 4 Nr. 1a UStG): `8120` bzw. `4120`.
  - Rechnungen mit gemischten 0-%-Kategorien werden sauber je Kategorie aufgeteilt. Bei 0-%-EU-Umsätzen wird die USt-IdNr. des Kontakts (inkl. Normalisierung `GR` → `EL` für Griechenland) in Spalte 40 (*EU-Land u. UStID*) für die Zusammenfassende Meldung übergeben.
- **Belegpaket:** **Rechnungsordner in Belege online** (Standard: `Ausgangsrechnungen`).
- **Konten & BU-Schlüssel je Steuersatz:** Fallback-Erlös- und Aufwandskonten sowie BU-Schlüssel für jeden Steuersatz (Button *Standardwerte aus Kontenrahmen* übernimmt die SKR03-/SKR04-Vorgaben).

## 1. DATEV-Buchungsstapel (CSV)

Aufruf über **Journal › Exportieren › DATEV-Buchungsstapel (CSV)** oder direkt für das laufende Jahr über **Plugins › DATEV: Buchungsstapel exportieren (aktuelles Jahr)**.

- **Vollständig & filterunabhängig:** Der Export lädt alle Belege des gewählten Zeitraums neu (nach Zahlungsdatum oder Belegdatum gemäß DATEV-Einstellungen). Aktive Such- oder Tabellenfilter im Journal beeinflussen den Buchungsstapel nicht.
- **Vorschau- und Prüfdialog:** Vor dem Speichern zeigt der Dialog Zeitraum, Dateiname, Auswahlregel, Mandantendaten, Summen (Zugänge Soll, Abgänge Haben, Saldo, Anzahl Buchungszeilen), alle erzeugten **Buchungen** (inkl. Leistungsdatum, WKZ, Konto, Gegenkonto, BU-Schlüssel, EU-USt-IdNr.) sowie eine zweite Tabelle **Nicht exportiert** mit konkretem Grund (z. B. *offen*, *storniert*, *in anderem Zeitraum bezahlt*).
- **Blockierende Fehlerprüfung:** Fehler, die zu einem DATEV-Importabbruch oder fehlerhaften Buchungen führen würden (z. B. fehlende/ungültige Berater- oder Mandantennummer, Buchungsdatum außerhalb des Stapelzeitraums, Kontonummer überschreitet Sachkontenlänge, Belegnummer länger als 36 Zeichen, Fremdwährung ohne Wechselkurs/Basis-Umsatz), sperren das Speichern. Im **Steuerberater-ZIP** wird ein fehlerhafter Stapel nicht still eingebunden, sondern als Fehler gemeldet.
- **Dateiformat & Zeichensatz:** `EXTF_Buchungsstapel_<JJJJMMTT>_<JJJJMMTT>.csv` in **Windows-1252**, CRLF, Semikolon, Dezimalkomma, Texte in Anführungszeichen. Sonderzeichen werden NFC-normalisiert und verlustfrei für Windows-1252 aufbereitet (Umlaute in Belegnummern werden ausgeschrieben statt gelöscht; Steuerzeichen und nicht darstellbare Emojis werden sicher entfernt).
- **Buchungsregeln:**
  - Exportiert werden ausschließlich buchungsrelevante (bezahlte) Belege (Rechnungen, Abschlags-/Anzahlungsrechnungen, Gutschriften, Einnahmen, Ausgaben sowie Teilzahlungen einzeln mit ihrem jeweiligen Zahlungsdatum) – niemals stornierte oder unbezahlte Belege.
  - Belege mit mehreren Steuersätzen (inkl. Positions- und Gesamtrabatten) und Teilzahlungen werden exakt auf den Cent nach Steuersätzen und 0-%-Kategorien aufgeteilt.
  - Gutschriften und Stornorechnungen werden eindeutig mit umgekehrtem Soll/Haben-Kennzeichen (`H`) verbucht (ohne doppelte Vorzeichenumkehr).
  - **Fremdwährungen:** Fremdwährungsbuchungen exportieren `WKZ Umsatz`, `Kurs`, `Basis-Umsatz` und `WKZ Basis-Umsatz` (Spalten 3–6) gemäß EXTF-Spezifikation.
- **GoBD-Nachvollziehbarkeit & Exportprotokoll:**
  - Jede Buchungszeile enthält eine deterministische **Buchungs-GUID** (Spalte 103) sowie – sofern vorhanden – **Beleglink** (Spalte 20, BEDI-UUID) und **Beleginfo** zur eindeutigen Zuordnung zum Originalbeleg.
  - Jeder gespeicherte Stapel wird im **Exportprotokoll** (mit Dateiname, Zeitraum, Zeilenzahl, SHA-256-Prüfsumme und exportierten Buchungsschlüsseln) vermerkt. Bei einem erneuten Export bereits übertragener Buchungszeilen warnt der Dialog vor einem möglichen **Doppelimport**.
- **Paket für den Steuerberater (ZIP):** Ist das Plugin aktiv, wird der Buchungsstapel automatisch unter `datev/EXTF_Buchungsstapel_<JJJJMMTT>_<JJJJMMTT>.csv` in das Steuerberater-ZIP aufgenommen.

## 2. DATEV-Stammdaten Debitoren/Kreditoren (CSV)

Aufruf über **Journal › Exportieren › DATEV-Stammdaten Debitoren/Kreditoren (CSV)**.

- **Format:** DATEV-Format **EXTF 700, Formatkategorie 16, Formatversion 5**, Windows-1252, CRLF, Semikolon, 51 Spalten.
- **Dateiname:** `EXTF_Stammdaten_Debitoren_Kreditoren_<JJJJMMTT>.csv`.
- **Inhalt:** Exportiert Kunden (Debitoren, z. B. `10000–69999`) und Lieferanten (Kreditoren, z. B. `70000–99999`) mit Personenkonten der Länge `Sachkontenlänge + 1`, korrektem **Adressattyp** (`1` = natürliche Person, `2` = Unternehmen), Name/Vorname, Postanschrift, **EU-Land & USt-IdNr.** (inkl. `EL` für Griechenland), Kommunikationsdaten sowie Bankverbindung (IBAN, SWIFT/BIC inkl. Pflicht-Leerfeld in Spalte 46).

## 3. DATEV-Belegpaket (XML-Schnittstelle online, mit E-Rechnungen)

Aufruf über **Journal › Exportieren › DATEV-Belegpaket (XML-Schnittstelle online, mit E-Rechnungen)**.

- **Format & Ziel:** Erzeugt ein ZIP-Archiv `DATEV_Belege_<JJJJMMTT>_<JJJJMMTT>.zip` nach den offiziellen DATEV-XSD-Schemata der **XML-Schnittstelle online (Version 6.0)** für **DATEV Unternehmen online / Belege online** (Einreichung über **DATEV Belegtransfer** in den konfigurierten Rechnungsordner, Standard `Ausgangsrechnungen`).
- **Auswahl:** Alle Ausgangsrechnungen, Anzahlungs- und Abschlagsrechnungen sowie Gutschriften, deren **Rechnungsdatum** im gewählten Zeitraum liegt – unabhängig von Zahlungsstatus und Journal-Filtern. Stornierte Rechnungen werden nur zusammen mit ihrer Stornorechnung exportiert (ohne Stornorechnung werden sie ausgelassen und im Dialog benannt).
- **Inhalt des ZIP-Pakets:**
  - `document.xml` (Beleg-Index),
  - je Rechnung/Gutschrift eine Belegsatzdatei (`accountsReceivableLedger`, `Rechnungsdaten_RA_….xml` bzw. `Rechnungskorrektur_RAK_….xml`) mit identischer Steuersatz-, Konten- und BU-Schlüssel-Zuordnung wie im Buchungsstapel sowie Rechnungs-, Leistungs- und (bei bezahlten Rechnungen) Zahlungsdatum,
  - je Beleg die zugehörige Originaldatei: bevorzugt das **archivierte Original** (PDF, ZUGFeRD oder XRechnung, z. B. aus dem [GoBD-Plugin](GoBD-Plugin)); für E-Rechnungskunden ohne Archivdatei die erzeugte **XRechnung-XML** (niemals ein abweichendes zweites „Original“).
- **Prüfung & DATEV-Grenzen:** Der Vorschau- und Prüfdialog zeigt Summen (Netto, USt, Brutto), alle Belege samt Konten und Belegdateien sowie die Tabelle *Nicht exportiert*. Dateien über 20 MB (DATEV-Limit) werden gemeldet; Pakete über dem DATEV-Beleglimit oder über 100 MB erzeugen einen entsprechenden Hinweis bzw. blockieren das Schreiben.
- **Hinweis:** Das Paket ist nach den offiziellen Musterdateien und XSD-Schemata von DATEV (Version 6.0) aufgebaut, aber nicht von DATEV zertifiziert – den ersten Import bitte gemeinsam mit der Steuerberatung prüfen.

## Hinweis zum Import in DATEV

- Die CSV-Dateien **nicht** in Excel öffnen und erneut speichern (Excel verändert Kopfzeile, Trennzeichen, führende Nullen und Zahlenformate).
- **DATEV Kanzlei-Rechnungswesen** (Buchungsstapel und Stammdaten): Import über **Bestand › Importieren › Stapelverarbeitung**.
- **DATEV Unternehmen online** (Belegpaket-ZIP): Übertragung über **DATEV Belegtransfer** in den konfigurierten Ordner (Standard `Ausgangsrechnungen`).

## Siehe auch

- [Journal](Journal)
- [E-Rechnung](E-Rechnung)
- [Kleinunternehmer](Kleinunternehmer)
- [GoBD-Plugin](GoBD-Plugin)
- [Plugins](Plugins)
- [Plugins schreiben](Plugins-schreiben)
