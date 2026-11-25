# Heilpraktiker-Plugin (GebüH 85/2002, ICD-10, § 4 Nr. 14 UStG)

English: [Heilpraktiker plugin (EN)](Heilpraktiker-plugin-(EN))

Das **Heilpraktiker-Plugin** (`heilpraktiker.jar`) erweitert OpenYaBS um die für deutsche Heilpraktikerpraxen relevanten Funktionen – vollständig gekapselt als Plugin, ohne den OpenYaBS-Kern mit länderspezifischen oder medizinischen Regeln zu belasten.

![Heilpraktiker- & GebüH-Einstellungen mit § 1 HeilprG, § 4 Nr. 14 UStG, GebüH-Prüfung und AES-256-GCM-Verschlüsselung für SOAP-Notizen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-heilpraktiker.png)

## Funktionen im Überblick

- **Offizieller GebüH-85/2002-Katalog:** Alle **144 offiziellen Ziffern** in 27 Leistungsgruppen (Ziffern `1`–`39.13`; die unbelegten Ziffern `12.3`, `12.6`, `39.3` sind nicht enthalten) mit Mindestsatz und Höchstsatz, per Ein-Klick-Import als steuerfreie Leistungen (`0 % USt`) anlegbar.
- **Patientendaten & SOAP-Dokumentation am Kontakt:** Geburtsdatum, Versicherungsart (`Selbstzahler`, `PKV`, `Beihilfe`, `PKV + Beihilfe`, `Zusatzversicherung`), Vermerk zur schriftlichen Honorarvereinbarung (§ 630a BGB) sowie Behandlungsdokumentation / SOAP-Notizen (§ 630f BGB).
- **Medizinische Rechnungsdaten:** ICD-10-GM-Code(s), Klartext-Diagnose, Behandlungsdatum/-zeitraum (wichtig für Sammelrechnungen) sowie Umschaltung zwischen steuerfreier Heilbehandlung (§ 4 Nr. 14 Buchst. a UStG) und steuerpflichtiger Prävention/Wellness.
- **GebüH- & PKV/Beihilfe-Prüfung:** Automatisch vor dem Speichern (abschaltbar) sowie jederzeit manuell prüfbar – erkennt fehlende Pflichtangaben, unplausible Steuersätze, GebüH-Höchstsatzüberschreitungen ohne Honorarvereinbarung, Analogabrechnungen (`A <Ziffer>`) sowie GebüH-Kombinations- und Ausschlussregeln.
- **Vorlagen-Platzhalter & LibreOffice-Vorlage:** Stellt `[hp.*]`-Platzhalter für eigene [Vorlagen](Vorlagen) bereit und liefert eine fertige `.fodt`-Rechnungsvorlage mit.

## Installation

1. `heilpraktiker.jar` aus dem Ordner `plugins/` der OpenYaBS-Distribution (bzw. `openyabs-plugins-<version>.zip`) unter **Einstellungen › Plugins › Plugin importieren** einbinden.
2. OpenYaBS legt beim Start automatisch die plugin-eigenen Tabellen `hp_patient_data` und `hp_invoice_data` in der verbundenen Datenbank an.

## Einstellungen

Unter **Einstellungen › Plugins › Heilpraktiker & GebüH** (je Datenbank gespeichert):

- **Berufsbezeichnung** (`[hp.practitionerTitle]`), z. B. `Heilpraktiker` oder `Heilpraktikerin`.
- **Erlaubnis / Gesundheitsamt** (`[hp.licenseAuthority]`), z. B. Erlaubnis nach § 1 HeilprG und zuständiges Gesundheitsamt.
- **USt-Befreiungshinweis** (`[hp.ustgNotice]`), Standard: *„Umsatzsteuerbefreit gemäß § 4 Nr. 14 Buchst. a UStG (Heilbehandlung im Bereich der Humanmedizin).“* (wird nur ausgegeben, wenn die Rechnung als Heilbehandlung markiert ist).
- **Standard-Honorar bei GebüH-Import:** *Höchstsatz (maxFee)*, *Mittelwert (min/max)* oder *Mindestsatz (minFee)*.
- **Heilpraktiker-Rechnungen beim Speichern auf GebüH- / PKV-Plausibilität prüfen:** zeigt bei Auffälligkeiten einen Hinweisdialog (*Trotzdem speichern?*), blockiert aber keine gewollten Abweichungen.

## Befehle & Arbeitsablauf

Im Plugin-Menü stehen drei Aktionen bereit:

1. **Heilpraktiker: GebüH-Katalog (144 Ziffern) importieren** – legt alle 144 GebüH-Ziffern als Leistungen (`GEBUEH-1` … `GEBUEH-39.13`) mit `0 % USt` an. Bereits vorhandene Artikelnummern werden übersprungen (idempotent).
2. **Heilpraktiker: Rechnungsvorlage (.fodt) speichern** – speichert die vorgefertigte LibreOffice-Vorlage `heilpraktiker_rechnung.fodt`, die anschließend unter **Einstellungen › Vorlagen** eingebunden werden kann.
3. **Heilpraktiker: Aktuelle Rechnung prüfen** – führt die GebüH-/PKV-Prüfung für die gerade geöffnete Rechnung aus.

In der **Kontaktansicht** erscheint oben ein Banner mit dem Button **Patientendaten / SOAP**, in der **Rechnungsansicht** ein Banner mit **Diagnose & Behandlung** und **Prüfen**.

## Geprüfte Regeln

- **PKV-/Beihilfe-Pflichtfelder** (bei Heilbehandlung): Diagnose (Klartext oder ICD-10-GM), Geburtsdatum des Patienten, Behandlungsdatum/-termine.
- **Umsatzsteuer-Plausibilität:** Warnung bei `> 0 % USt` auf Heilbehandlungen (§ 4 Nr. 14 Buchst. a UStG) sowie bei `0 % USt` auf nicht als Heilbehandlung markierten Rechnungen (Prävention/Wellness i. d. R. `19 % USt`, außer Kleinunternehmerregelung § 19 UStG).
- **GebüH-Höchstsatz & Analogabrechnung:** Warnung, wenn ein Einzelpreis den GebüH-Höchstsatz überschreitet und beim Patienten keine schriftliche Honorarvereinbarung (§ 630a BGB) hinterlegt ist. Analogziffern (`A <Ziffer>`, z. B. `A 21.1`) werden erkannt und gegen den zugrunde liegenden GebüH-Satz geprüft.
- **Kombinations- und Ausschlussregeln:** Prüfung auf alleinige Berechnungsfähigkeit, zulässige Begleitziffern, gegenseitige Ausschlüsse sowie Begrenzungen je Sitzung bzw. Behandlungsfall.

## Vorlagen-Platzhalter (`[hp.*]`)

Alle Platzhalter stehen in ODT/FODT-Rechnungsvorlagen automatisch zur Verfügung:

| Platzhalter | Inhalt |
| --- | --- |
| `[hp.patientDob]` | Geburtsdatum des Patienten |
| `[hp.insuranceType]` | Versicherungsart (z. B. `PKV`, `Beihilfe`, `Selbstzahler`) |
| `[hp.honorarvereinbarung]` | Schriftliche Honorarvereinbarung vorhanden (`ja` / `nein`) |
| `[hp.icd10]` | ICD-10-GM-Code(s) der Rechnung |
| `[hp.diagnosis]` | Klartext-Diagnose der Rechnung |
| `[hp.treatmentDates]` | Behandlungsdatum / -termine |
| `[hp.ustgNotice]` | USt-Befreiungshinweis (leer bei Prävention/Wellness) |
| `[hp.practitionerTitle]` | Berufsbezeichnung aus den Einstellungen |
| `[hp.licenseAuthority]` | Erlaubnis / Gesundheitsamt aus den Einstellungen |

## Rechtliche Hinweise (Stand 2026)

- **GebüH 85/2002:** Das Gebührenverzeichnis für Heilpraktiker umfasst 144 Ziffern (`1`–`39.13`). Beihilfesätze (BBhV bzw. Landes-BhV) können niedriger sein als die GebüH-Höchstsätze.
- **Aufbewahrungsfristen:** Patientenakten sind nach **§ 630f Abs. 3 BGB** mindestens **10 Jahre** aufzubewahren; steuerliche Rechnungen/Buchungsbelege unterliegen seit 01.01.2025 (BEG IV) einer Frist von **8 Jahren** (§ 14b UStG / § 147 AO).
- Das Plugin unterstützt bei der formalen Prüfung, ersetzt jedoch keine Rechts- oder Steuerberatung.

## Siehe auch

- [Vorlagen](Vorlagen)
- [DATEV-Export](DATEV-Export)
- [GoBD-Plugin](GoBD-Plugin)
- [Plugins schreiben](Plugins-schreiben)
