# DATEV-Export (Belegpaket, Buchungsstapel & Stammdaten)

English: [DATEV export (EN)](DATEV-export-(EN))

Das **DATEV-Export-Plugin** (`datev.jar`, Version **2.0.0**, ab OpenYaBS **2.0.23**) stellt aus dem [Journal](Journal) drei DATEV-konforme Exporte für **DATEV Unternehmen online** und **DATEV Kanzlei-Rechnungswesen** bereit:

1. **DATEV-Belegpaket (ZIP – Unternehmen online, mit E-Rechnungen)** – DATEV XML-Schnittstelle online (Version 6.0) für *Belege online* / *DATEV Belegtransfer* mit Rechnungsdaten und Originalbelegen (PDF/ZUGFeRD bzw. XRechnung). Benötigt **keine** Berater- oder Mandantennummer.
2. **DATEV-Buchungsstapel (EXTF-CSV – Kanzlei-Rechnungswesen)** – DATEV-Format EXTF, Header-Version 700, Formatkategorie 21, Formatversion 13 (125 Spalten), inkl. automatischer Einbindung im Steuerberater-ZIP.
3. **DATEV-Stammdaten Debitoren/Kreditoren (EXTF-CSV – Kanzlei-Rechnungswesen)** – DATEV-Format EXTF, Header-Version 700, Formatkategorie 16, Formatversion 5 (51 Spalten).

## Installation

1. `datev.jar` aus dem Ordner `plugins/` der OpenYaBS-Distribution (bzw. `openyabs-plugins-<version>.zip`) unter **Einstellungen › Plugins › Plugin importieren** einbinden (erfordert OpenYaBS **2.0.23** oder neuer).
2. Kontenrahmen importieren (falls noch nicht geschehen): unter **Einstellungen › Konten › Importieren** stehen aktualisierte Kontenrahmen im Ordner `ext/` bereit:
   - `ext/accounts-german-skr03.xml` – **SKR03** (bereinigt: veraltete 16-%-Konten entfernt, UStVA-Kennzahlen auf aktuellem Stand, z. B. Kz. 81 statt 51, GWG-Konto `0480` korrekt benannt),
   - `ext/accounts-german-skr04.xml` – **SKR04**.

## Einstellungen

Erreichbar über **Einstellungen › Plugins › DATEV-Export**, direkt über **Plugins › DATEV: Einstellungen öffnen** oder über die Schaltfläche **Einstellungen…** in jedem DATEV-Exportdialog. Alle Werte werden je Datenbank unter dem Präfix `datev.*` gespeichert; wurden noch keine Einstellungen gespeichert, nutzt der Export automatisch die passenden Standardwerte des erkannten Kontenrahmens und weist im Exportdialog darauf hin.

![DATEV-Export-Einstellungen mit Übersicht für Belegpaket vs. EXTF-CSV, Konsistenzstatus und SKR03/SKR04-Konfiguration](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-datev.png)

Die Einstellungsseite ist in drei klare Bereiche gegliedert und prüft Eingaben direkt beim Speichern:

- **Übersicht & Statusprüfung:**
  - Zeigt auf einen Blick, welche Angaben für das **Belegpaket (Unternehmen online)** ausreichen (Kontenrahmen + Rechnungsordner; keine Berater-/Mandantennummer) und welche nur für **Buchungsstapel & Stammdaten (EXTF-CSV)** benötigt werden.
  - **SKR03/SKR04-Konsistenzprüfung:** Erkennt automatisch den in YaBS importierten Kontenrahmen, zeigt an, ob die **Kleinunternehmerregelung (§ 19 UStG)** in den Firmendaten aktiv ist, und warnt sofort bei gemischten SKR03-/SKR04-Konten (sowohl auf der Einstellungsseite als auch in den Export-Vorschauen).
- **1. Kontenrahmen & Kontenzuordnung:**
  - **Kontenrahmen** (`SKR03` oder `SKR04` – wird aus den importierten Konten vorbefüllt). Beim Umschalten zwischen SKR03 und SKR04 werden die DATEV-Standardkonten automatisch auf den gewählten Kontenrahmen umgestellt.
  - **Erweiterte Konten- und BU-Schlüssel-Zuordnung** (standardmäßig eingeklappt, sofern keine eigenen Anpassungen gespeichert sind):
    - **Geldkonten:** Geldkonto Einnahmen und Geldkonto Ausgaben (Standard `1200` bei SKR03, `1800` bei SKR04), optional ein **Kassenkonto** (z. B. `1000` / `1600`) für Barverkäufe aus der [Kasse (POS)](Kasse-und-TSE).
    - **Automatikkonten & BU-Schlüssel:** Option **DATEV-Automatikkonten (AM/AV) ohne BU-Schlüssel exportieren** (Standard: aktiv) sowie ein eigenes Feld für **mandantenspezifische Automatikkonten**. Der BU-Schlüssel wird ausschließlich bei offiziellen DATEV-Automatikkonten (AM/AV in SKR03/SKR04, z. B. `8400`/`8300`/`3400`/`3300` bzw. `4400`/`4300`/`5400`/`5300`) und den konfigurierten eigenen Automatikkonten weggelassen. Auf regulären Sachkonten ohne Automatikfunktion (z. B. SKR03 `4930` Bürobedarf, `4600` Werbekosten, `0480` GWG) wird immer der passende BU-Schlüssel (`9`/`8` für 19 %/7 % Ausgaben, `3`/`2` für 19 %/7 % Einnahmen) gesetzt.
    - **Konten für 0-%-Umsätze nach USt-Kategorie & Kleinunternehmer (§ 19 UStG):**
      Die Kategorie stammt aus dem Steuersatz der Positionen (Steuersatz des Kunden, des Produkts, sonst Standard-Steuersatz; siehe [E-Rechnung](E-Rechnung)):
      - **Steuerfreier Inlandsumsatz (0 %, ohne spezielle Kategorie / Kategorie `E`):** `8100` (SKR03) bzw. `4100` (SKR04). Ist in den Firmendaten die **Kleinunternehmerregelung (§ 19 UStG)** aktiv ([Kleinunternehmer](Kleinunternehmer)), wird automatisch `8195` (SKR03) bzw. `4185` (SKR04) ohne BU-Schlüssel verwendet.
      - **EU-Lieferkonto 0 %** (Kategorie `K`, innergemeinschaftliche Lieferung, § 4 Nr. 1b UStG): `8125` (SKR03) bzw. `4125` (SKR04).
      - **EU-Leistungen, Reverse Charge** (Kategorie `AE`, Kunde mit USt-IdNr. eines anderen EU-Landes, § 3a Abs. 2 UStG): `8336` bzw. `4336` (UStVA Kz. 21, nicht Kz. 41).
      - **§ 13b UStG im Inland** (Kategorie `AE` ohne EU-USt-IdNr.): `8337` bzw. `4337`.
      - **Ausfuhr Drittland** (Kategorie `G`, § 4 Nr. 1a UStG): `8120` bzw. `4120`.
      - Rechnungen mit gemischten 0-%-Kategorien werden sauber je Kategorie aufgeteilt. Bei 0-%-EU-Umsätzen wird die USt-IdNr. des Kontakts (inkl. Normalisierung `GR` → `EL` für Griechenland) in Spalte 40 (*EU-Land u. UStID*) für die Zusammenfassende Meldung übergeben.
    - **Konten & BU-Schlüssel je Steuersatz:** Fallback-Erlös- und Aufwandskonten sowie BU-Schlüssel für jeden Steuersatz (Schaltfläche *Standardwerte aus Kontenrahmen* stellt die SKR03-/SKR04-Vorgaben wieder her).
- **2. Belegpaket (DATEV Unternehmen online):**
  - **Rechnungsordner in Belege online** (Standard: `Ausgangsrechnungen`).
- **3. Buchungsstapel & Stammdaten (EXTF-CSV für Kanzlei-Rechnungswesen):**
  - **Beraternummer** (`1001–9999999`) und **Mandantennummer** (`1–99999`) – vom Steuerberater erfragen.
  - **Wirtschaftsjahresbeginn** (`JJJJMMTT`, z. B. `20260101`) – unterstützt auch **abweichende Wirtschaftsjahre** (z. B. `20250701`) ohne falsche Jahreswechsel-Warnung; ungültige Kalenderdaten werden geprüft.
  - **Sachkontenlänge** (`4–8`, üblicherweise `4`) – Konten der Klasse 0 (z. B. `0480` GWG, `0670`) werden korrekt links mit Nullen aufgefüllt; zu lange Kontonummern werden beim Export gemeldet.
  - **Bezeichnung des Stapels** (max. 30 Zeichen), optional **Diktatkürzel** (**leer, 2 oder 4 Großbuchstaben**, z. B. `AB` oder `ABCD` – gemäß DATEV-EXTF-Spezifikation Feld 18 ist ein einzelner Buchstabe unzulässig und wird nicht übernommen), **Festschreibung** (Standard: aus, damit die Kanzlei vor dem Festschreiben prüfen kann).
  - **Belegdatum:** *Zahlungsdatum (EÜR / Ist-Versteuerung)* (Standard) oder *Belegdatum (Rechnungsdatum)*.
  - **Leistungsdatum / Steuerperiode (Spalten 115–116) exportieren (§ 14 Abs. 4 Nr. 6 UStG):** Standardmäßig aktiv. Weicht das Liefer-/Leistungsdatum vom Buchungsdatum ab, werden Leistungsdatum (`TTMMJJJJ`) und Zuordnung zur Steuerperiode mitexportiert – wichtig für Periodenabgrenzung und Steuersatzwechsel.

## 1. DATEV-Belegpaket (ZIP – Unternehmen online, mit E-Rechnungen)

Aufruf über **Journal › Exportieren › DATEV-Belegpaket (ZIP – Unternehmen online, mit E-Rechnungen)**.

![Vorschau- und Prüfdialog für das DATEV-Belegpaket (ZIP) mit Belegliste, Konten und Summen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-datev-belegpaket.png)

- **Format & Ziel:** Erzeugt ein ZIP-Archiv `DATEV_Belege_<JJJJMMTT>_<JJJJMMTT>.zip` nach den offiziellen DATEV-XSD-Schemata der **XML-Schnittstelle online (Version 6.0)** für **DATEV Unternehmen online / Belege online** (Einreichung über **DATEV Belegtransfer** in den konfigurierten Rechnungsordner, Standard `Ausgangsrechnungen`).
- **Keine Berater-/Mandantennummer nötig:** Gemäß DATEV-Empfehlung für die XML-Schnittstelle online v6.0 werden Berater- und Mandantennummer im Belegpaket weggelassen, da der Zielmandant beim Upload in *DATEV Belegtransfer* ausgewählt wird.
- **Auswahl:** Alle Ausgangsrechnungen, Anzahlungs- und Abschlagsrechnungen sowie Gutschriften, deren **Rechnungsdatum** im gewählten Zeitraum liegt – unabhängig von Zahlungsstatus und Journal-Filtern. Stornierte Rechnungen werden nur zusammen mit ihrer Stornorechnung exportiert (ohne Stornorechnung werden sie ausgelassen und im Dialog benannt).
- **Inhalt des ZIP-Pakets:**
  - `document.xml` (Beleg-Index),
  - je Rechnung/Gutschrift eine Belegsatzdatei (`accountsReceivableLedger`, `Rechnungsdaten_RA_….xml` bzw. `Rechnungskorrektur_RAK_….xml`) mit identischer Steuersatz-, Konten- und BU-Schlüssel-Zuordnung wie im Buchungsstapel sowie Rechnungs-, Leistungs- und (bei bezahlten Rechnungen) Zahlungsdatum,
  - je Beleg die zugehörige Originaldatei: bevorzugt das **archivierte Original** (PDF, ZUGFeRD oder XRechnung, z. B. aus dem [GoBD-Plugin](GoBD-Plugin)); für E-Rechnungskunden ohne Archivdatei die erzeugte **XRechnung-XML** (niemals ein abweichendes zweites „Original“).
- **Prüfung & DATEV-Grenzen:** Der Vorschau- und Prüfdialog zeigt Summen (Netto, USt, Brutto), die Tabs *Belege*, *Nicht exportiert* und *Hinweise* (inkl. SKR03/SKR04-Konsistenzprüfung) sowie einen direkten Zugriff auf *Einstellungen…*. Dateien über 20 MB (DATEV-Limit) werden gemeldet; Pakete über dem DATEV-Beleglimit oder über 100 MB erzeugen einen entsprechenden Hinweis bzw. blockieren das Schreiben.
- **Bereits exportierte Belege:** Jeder gespeicherte Beleg wird im **Exportprotokoll** vermerkt (Belegnummer, Art, Rechnungsdatum sowie Bruttobetrag, Zahlungsdatum und Storno-Status, wie DATEV sie erhalten hat). DATEV erkennt einen zweiten Import desselben Belegs nicht als Dublette. Deshalb zeigt der Prüfdialog Belege aus früheren Paketen im Reiter *Bereits exportiert* (mit Exportzeitpunkt und Datei):
  - **unverändert:** Nach *Speichern …* fragt OpenYaBS, ob diese Belege weggelassen oder trotzdem exportiert werden sollen.
  - **geändert** (z. B. inzwischen bezahlt, Betrag korrigiert, storniert): Der Beleg wird mit dem neuen Stand exportiert; den früher importierten Beleg in DATEV löschen bzw. ersetzen.
  - Das Protokoll des Belegpakets ist vom Protokoll des Buchungsstapels getrennt: Ein Beleg im Paket und seine Buchung im Stapel sind keine Dublette.
- **Hinweis:** Das Paket ist nach den offiziellen Musterdateien und XSD-Schemata von DATEV (Version 6.0) aufgebaut, aber nicht von DATEV zertifiziert – den ersten Import bitte gemeinsam mit der Steuerberatung prüfen.

## 2. DATEV-Buchungsstapel (EXTF-CSV – Kanzlei-Rechnungswesen)

Aufruf über **Journal › Exportieren › DATEV-Buchungsstapel (EXTF-CSV – Kanzlei-Rechnungswesen)** oder direkt für das laufende Jahr über **Plugins › DATEV: Buchungsstapel exportieren (aktuelles Jahr)**.

![Vorschau- und Prüfdialog für den DATEV-Buchungsstapel (EXTF-CSV) mit Buchungszeilen, Konten, EU-USt-IdNr. und Summen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-datev-buchungsstapel.png)

- **Vollständig & filterunabhängig:** Der Export lädt alle Belege des gewählten Zeitraums neu (nach Zahlungsdatum oder Belegdatum gemäß DATEV-Einstellungen). Aktive Such- oder Tabellenfilter im Journal beeinflussen den Buchungsstapel nicht.
- **Vorschau- und Prüfdialog:** Vor dem Speichern zeigt der Dialog Zeitraum, Dateiname, Auswahlregel, Mandantendaten, Summen (Zugänge Soll, Abgänge Haben, Saldo, Anzahl Buchungszeilen) sowie die drei Reiter **Buchungen** (inkl. Leistungsdatum, WKZ, Konto, Gegenkonto, BU-Schlüssel, EU-USt-IdNr.), **Nicht oder nur teilweise im Stapel** (mit konkretem Grund, z. B. *offen*, *storniert*, *in anderem Zeitraum bezahlt*) und **Hinweise** (inkl. SKR03/SKR04-Konsistenzprüfung und direkter Schaltfläche *Einstellungen…*).
- **Blockierende Fehlerprüfung:** Fehler, die zu einem DATEV-Importabbruch oder fehlerhaften Buchungen führen würden (z. B. fehlende/ungültige Berater- oder Mandantennummer, Buchungsdatum außerhalb des Stapelzeitraums, Kontonummer überschreitet Sachkontenlänge, Belegnummer länger als 36 Zeichen, Fremdwährung ohne Wechselkurs/Basis-Umsatz), sperren das Speichern. Im **Steuerberater-ZIP** wird ein fehlerhafter Stapel nicht still eingebunden, sondern als Fehler gemeldet.
- **Dateiformat & Zeichensatz:** `EXTF_Buchungsstapel_<JJJJMMTT>_<JJJJMMTT>.csv` in **Windows-1252**, CRLF, Semikolon, Dezimalkomma, Texte in Anführungszeichen. Sonderzeichen werden NFC-normalisiert und verlustfrei für Windows-1252 aufbereitet (Umlaute in Belegnummern werden ausgeschrieben statt gelöscht; Steuerzeichen und nicht darstellbare Emojis werden sicher entfernt).
- **Buchungsregeln:**
  - Exportiert werden ausschließlich buchungsrelevante (bezahlte) Belege (Rechnungen, Abschlags-/Anzahlungsrechnungen, Gutschriften, Einnahmen, Ausgaben sowie Teilzahlungen einzeln mit ihrem jeweiligen Zahlungsdatum) – niemals stornierte oder unbezahlte Belege.
  - Belege mit mehreren Steuersätzen (inkl. Positions- und Gesamtrabatten) und Teilzahlungen werden exakt auf den Cent nach Steuersätzen und 0-%-Kategorien aufgeteilt.
  - Gutschriften und Stornorechnungen werden eindeutig mit umgekehrtem Soll/Haben-Kennzeichen (`H`) verbucht (ohne doppelte Vorzeichenumkehr).
  - **Fremdwährungen:** Fremdwährungsbuchungen exportieren `WKZ Umsatz`, `Kurs`, `Basis-Umsatz` und `WKZ Basis-Umsatz` (Spalten 3–6) gemäß EXTF-Spezifikation.
- **GoBD-Nachvollziehbarkeit & Exportprotokoll:**
  - Jede Buchungszeile enthält eine deterministische **Buchungs-GUID** (Spalte 103) sowie – sofern vorhanden – **Beleglink** (Spalte 20, BEDI-UUID) und **Beleginfo** zur eindeutigen Zuordnung zum Originalbeleg.
  - Jeder gespeicherte Stapel wird im **Exportprotokoll** (mit Dateiname, Zeitraum, Zeilenzahl, SHA-256-Prüfsumme und exportierten Buchungsschlüsseln) vermerkt. Bei einem erneuten Export bereits übertragener Buchungszeilen warnt der Dialog vor einem möglichen **Doppelimport**. Bei überlappenden Zeiträumen werden genau die bereits exportierten Zeilen gemeldet (z. B. die Teilzahlung vom 05.02. beim Export Februar–März nach dem Export Februar). Zwei Teilzahlungen einer Rechnung am selben Tag erhalten eigene Buchungs-GUIDs.
- **Paket für den Steuerberater (ZIP):** Ist das Plugin aktiv, wird der Buchungsstapel automatisch unter `datev/EXTF_Buchungsstapel_<JJJJMMTT>_<JJJJMMTT>.csv` in das Steuerberater-ZIP aufgenommen.

## 3. DATEV-Stammdaten Debitoren/Kreditoren (EXTF-CSV – Kanzlei-Rechnungswesen)

Aufruf über **Journal › Exportieren › DATEV-Stammdaten Debitoren/Kreditoren (EXTF-CSV – Kanzlei-Rechnungswesen)**.

![Vorschau- und Prüfdialog für DATEV-Stammdaten (Debitoren und Kreditoren) im EXTF-CSV-Format](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-datev-stammdaten.png)

- **Format:** DATEV-Format **EXTF 700, Formatkategorie 16, Formatversion 5**, Windows-1252, CRLF, Semikolon, 51 Spalten.
- **Dateiname:** `EXTF_Stammdaten_Debitoren_Kreditoren_<JJJJMMTT>.csv`.
- **Vorschau- und Prüfdialog:** Zeigt vor dem Speichern die Anzahl der Debitoren und Kreditoren, alle zu exportierenden Kontakte (Konto, Art, Adressattyp, Name, EU-USt-IdNr., PLZ/Ort, IBAN), eventuelle nicht exportierte Einträge sowie Warnungen/Fehler (inkl. Prüfung von Berater- und Mandantennummer) und direkten Zugriff auf *Einstellungen…*.
- **Inhalt:** Exportiert Kunden (Debitoren, z. B. `10000–69999`) und Lieferanten (Kreditoren, z. B. `70000–99999`) mit Personenkonten der Länge `Sachkontenlänge + 1`, korrektem **Adressattyp** (`1` = natürliche Person, `2` = Unternehmen), Name/Vorname, Postanschrift, **EU-Land & USt-IdNr.** (inkl. `EL` für Griechenland), Kommunikationsdaten sowie Bankverbindung (IBAN, SWIFT/BIC inkl. Pflicht-Leerfeld in Spalte 46).

## Hinweis zum Import in DATEV

- Die CSV-Dateien **nicht** in Excel öffnen und erneut speichern (Excel verändert Kopfzeile, Trennzeichen, führende Nullen und Zahlenformate).
- **DATEV Unternehmen online** (Belegpaket-ZIP): Übertragung über **DATEV Belegtransfer** in den konfigurierten Ordner (Standard `Ausgangsrechnungen`).
- **DATEV Kanzlei-Rechnungswesen** (Buchungsstapel und Stammdaten): Import über **Bestand › Importieren › Stapelverarbeitung**.

## Siehe auch

- [Journal](Journal)
- [E-Rechnung](E-Rechnung)
- [Kleinunternehmer](Kleinunternehmer)
- [GoBD-Plugin](GoBD-Plugin)
- [Plugins](Plugins)
- [Plugins schreiben](Plugins-schreiben)
