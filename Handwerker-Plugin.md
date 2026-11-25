# Handwerker-Plugin (`handwerk.jar`)

English: [Skilled Trades Plugin (EN)](Skilled-trades-plugin-(EN)) · Übersicht: [Plugins (DE)](Plugins)

Das **Handwerker-Plugin** (`handwerk.jar`) erweitert OpenYaBS um Baustellenverwaltung, deutsche und europäische Handwerks-Compliance (§ 35a EStG, § 14b UStG, § 13b UStG, § 48b EStG, VOB/B & BGB), ein formatneutrales Leistungsverzeichnis-Modul (GAEB DA XML, GAEB 90, CSV), DATANORM-4.0/5.0-Artikelimport, Aufmaß-Formelrechner, Regieberichte sowie 5 vorgefertigte `.fodt`-Dokumentvorlagen. Das Plugin passt sich automatisch an **Deutsch und Englisch** an (`ExtensionContext.tr`) und hält sämtliche Branchenlogik außerhalb des OpenYaBS-Kerns.

![Handwerker-Übersicht mit aktiven Baustellen, Freistellungsbescheinigungen (§ 13b / § 48b), Gewährleistungen und Wartungsplan](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-handwerk.png)

## Funktionen

- **Baustellenverwaltung (1:n pro Kontakt):** Projektnummer, Objektname, Baustellenadresse, Vertragsart (**BGB** oder **VOB/B**), Sicherheitseinbehalt (Prozentsatz & Brutto-/Netto-Basis), Abnahmedatum, automatische Gewährleistungsfrist (**4 Jahre** nach VOB/B § 13 Abs. 4 oder **5 Jahre** nach BGB § 634a), Wartungsintervall und Archivierungsstatus. Belege speichern einen unveränderlichen Adress-Snapshot.
- **Lohn-/Material-Trennung nach § 35a EStG:** Automatische Klassifizierung von Lohn-, Fahrt- und Maschinenkosten vs. Material sowie individuelle prozentuale Überschreibung pro Position (z. B. Pauschalpakete mit 30 % Lohnanteil). Berechnet Netto, USt, Brutto und den geschätzten 20-%-Steuerbonus (max. 1.200 EUR/Jahr) und warnt bei Barzahlung.
- **Aufbewahrungshinweis nach § 14b Abs. 1 S. 5 UStG:** Automatischer 2-Jahres-Hinweis für Privatkunden bei grundstücksbezogenen Leistungen inkl. Vorabprüfung beim Speichern.
- **Reverse Charge nach § 13b UStG:** Pflege der Kunden-Bescheinigung **USt 1 TG** inkl. Ablaufdatum, automatisches Anlegen des 0-%-Steuersatzes (`AE` / `VATEX-EU-AE` für ZUGFeRD & XRechnung) und Warnung bei abgelaufener USt 1 TG oder fehlerhaft berechneter USt.
- **Bauabzugssteuer nach § 48b EStG:** Hinterlegung der eigenen **Freistellungsbescheinigung** (Steuer- & Sicherheitsnummer, Gültigkeit) sowie Kunden-Bescheinigungen. Warnt automatisch bei gewerblichen Rechnungen / Jahresumsätzen über 5.000 EUR, wenn die eigene Bescheinigung fehlt oder abgelaufen ist.
- **VOB/B & BGB § 650m Sicherheitseinbehalt:** Berechnet Sicherheitseinbehalt (bei § 13b Reverse Charge automatisch auf Netto-Basis gem. VOB/B § 17 Abs. 6), prüft Obergrenzen (5 % Verbraucherbauvertrag § 650m BGB, 10 % einzelne Abschlagsrechnung VOB/B) und verwaltet Freigabedaten sowie Gewährleistungsbürgschaften.
- **Formatneutrales LV- & GAEB-Modul (`BoqCodec`):**
  - **GAEB DA XML 3.1 / 3.2 / 3.3:** Verlustfreier Import (`.X81`, `.X83`, `.X86`) inkl. Titel-Hierarchie, Normal-/Bedarfs-/Alternativpositionen und Langtexten sowie Export bepreister Angebote (`.X84`) mit Umschaltung auf den `DA84`-Namensraum, neu erzeugtem `<GAEBInfo>` und Bietertexten.
  - **GAEB 90:** Import (`.D81`, `.D83`, `.D86`) und Export (`.D84`) im klassischen 80-Zeichen-Festbreitenformat.
  - **CSV-Leistungsverzeichnis:** Europäisch einsetzbarer CSV-Import und -Export (Semikolon oder Komma, deutsche Dezimalkommas) für Tabellen-LVs (z. B. Frankreich DPGF/BPU, UK NRM 2, Italien Computo Metrico).
- **DATANORM 4.0 & 5.0 Großhandelsimport:** Verarbeitet `DATANORM.001`–`.999`, `DATPREIS.001`, `.RAB` und `.WRG` (Satzarten `V`, `A`, `B`, `T`, `P`, `R`, `S`), inklusive Cent-Umrechnung, Preiseinheiten (`0`=/1 bis `3`=/1000), Rabattgruppen und frei konfigurierbarem Kalkulationsaufschlag in den Artikelstamm.
- **Aufmaß-Formelrechner & Regieberichte:** Sicherer arithmetischer Formel-Evaluator (z. B. `2 * (4,50 + 3,20) * 2,60 - 1,20 * 2,10`) mit Übernahme der Summe in eine Belegposition sowie Erfassung von Stundenlohn-/Regieberichten mit Ein-Klick-Übernahme in Rechnungspositionen.
- **4-Tab-Übersicht, Suche & DSGVO:** Übersicht für aktive Baustellen, ablaufende Steuerbescheinigungen, Gewährleistungen/Einbehalte und Wartungen; Integration in **Alles durchsuchen** (`Shift Shift`) und den DSGVO-Export/Löschlauf (`PrivacyContributor`).

## Installation

1. `handwerk.jar` aus dem Ordner `plugins/` der OpenYaBS-Distribution (oder aus `openyabs-plugins-<version>.zip`) unter **Einstellungen › Plugins › Java-Plugin importieren…** auswählen.
2. Beim Start legt das Plugin automatisch seine datenbankübergreifenden Tabellen (`trades_schema_version`, `trades_contact_meta`, `trades_sites`, `trades_item_meta`, `trades_line_cost_type`, `trades_boq_documents`, `trades_boq_positions`, `trades_measurements`, `trades_time_sheets`) für H2, Derby, MySQL/MariaDB oder PostgreSQL an.

## Einstellungen

Konfiguration pro Datenbank unter **Einstellungen › Plugins › Handwerksbetriebe & Bau**:

- **Handwerkskammer & Betriebsnummer:** Für Rechnungs- und Angebotsvorlagen (`[hw.chamberName]`, `[hw.chamberNumber]`).
- **Eigene Bescheinigungen:** Steuernummer, Sicherheitsnummer und Gültigkeitsdatum der eigenen § 48b-Freistellungsbescheinigung sowie Gültigkeit der eigenen USt 1 TG.
- **Stundensätze & Kalkulation:** Meister-, Gesellen- und Azubi-Stundensatz, Anfahrtspauschale sowie DATANORM-Kalkulationsaufschlag (%).
- **Standard-Vertragsart & Sicherheitseinbehalt:** `BGB` (5 Jahre Gewährleistung) oder `VOB_B` (4 Jahre), Standard-Einbehalt (%) und Berechnungsbasis (`GROSS`/`NET`).
- **Vorlaufzeit & Vorabprüfung:** Warntage vor Ablauf von Bescheinigungen (Standard: `30`) und Vorabprüfung beim Speichern von Belegen.

## Befehle und Arbeitsablauf

Im Menü **Plugins** stehen sieben Befehle zur Verfügung:

1. **Handwerk: LV / GAEB importieren (.X83, .D83, .CSV)** – importiert ein Leistungsverzeichnis als Positionen in den geöffneten Beleg.
2. **Handwerk: Bepreistes LV / GAEB-Angebot exportieren (.X84, .D84, .CSV)** – schreibt aktuelle Einheitspreise und Bietertexte als gültige Angebotsdatei zurück.
3. **Handwerk: DATANORM 4.0 / 5.0-Katalog importieren** – importiert eine oder mehrere Großhandels-DATANORM-Dateien in den Artikelstamm.
4. **Handwerk: Handwerks-Übersicht öffnen** – öffnet das 4-Tab-Dashboard (Baustellen, Bescheinigungen, Gewährleistung/Einbehalte, Wartungsplan).
5. **Handwerk: Standardleistungen & § 13b-Steuersatz anlegen** – legt Standard-Handwerksleistungen (`HW-MEISTER`, `HW-GESELLE`, `HW-AZUBI`, `HW-ANFAHRT`, `HW-MASCHINE`, `HW-WARTUNG`, `HW-KLEINMAT`) sowie den 0-%-Steuersatz `AE / VATEX-EU-AE` an.
6. **Handwerk: Aktuellen Beleg prüfen** – führt alle Compliance- und LV-Prüfungen für den geöffneten Beleg aus.
7. **Handwerk: Dokumentvorlagen (.fodt) speichern** – exportiert alle 5 mitgelieferten LibreOffice-Vorlagen (Handwerkerrechnung DE/EN, Schlussrechnung DE, Abnahmeprotokoll DE, Regiebericht DE).

Kontakte zeigen im Banner die Schaltfläche **Baustellen & Bescheinigungen**; Angebote, Aufträge, Abschlags- und Schlussrechnungen bieten im Banner Direktzugriff auf **Baustelle & Recht**, **§ 35a-Aufteilung**, **LV / GAEB**, **Aufmaß**, **Regieberichte** und **Prüfen**.

## Vorlagen-Platzhalter (`[hw.*]`)

| Platzhalter | Inhalt |
| --- | --- |
| `[hw.chamberName]` / `[hw.chamberNumber]` | Handwerkskammer & Betriebsnummer |
| `[hw.siteProjectNo]` / `[hw.siteName]` / `[hw.siteAddress]` | Projektnummer, Objektname & Baustellenadresse (Snapshot) |
| `[hw.contractType]` | Vertragsart (`BGB` oder `VOB/B`) |
| `[hw.laborNet]` / `[hw.laborVat]` / `[hw.laborGross]` | § 35a EStG Lohn-, Fahrt- & Maschinenkosten (Netto / USt / Brutto) |
| `[hw.materialNet]` / `[hw.materialVat]` / `[hw.materialGross]` | Materialanteil (Netto / USt / Brutto) |
| `[hw.taxCredit35a]` / `[hw.notice35a]` | Geschätzter § 35a-Steuerbonus & fertiger Pflichthinweis |
| `[hw.notice14b]` | 2-Jahres-Aufbewahrungshinweis (§ 14b Abs. 1 S. 5 UStG) |
| `[hw.notice13b]` / `[hw.ust1tgNo]` / `[hw.ust1tgValidUntil]` | Reverse-Charge-Hinweis (§ 13b UStG) & USt 1 TG-Daten |
| `[hw.freistellungTaxNo]` / `[hw.freistellungSecNo]` / `[hw.freistellungValidUntil]` / `[hw.freistellungNotice]` | Daten & Hinweistext zur § 48b-Freistellungsbescheinigung |
| `[hw.retentionPercent]` / `[hw.retentionBasis]` / `[hw.retentionAmount]` | Sicherheitseinbehalt (%, Basis, Betrag) |
| `[hw.payableAfterRetention]` / `[hw.retentionReleaseDate]` / `[hw.retentionBondRef]` | Zahlbetrag nach Einbehalt, Freigabedatum & Bürgschaft |
| `[hw.acceptanceDate]` / `[hw.warrantyYears]` / `[hw.warrantyUntil]` / `[hw.maintenanceDue]` | Abnahme, Gewährleistungsfrist & nächster Wartungstermin |
| `[hw.boqFormat]` / `[hw.boqProject]` / `[hw.boqLabel]` / `[hw.boqSummary]` | LV-/GAEB-Metadaten & Positionszusammenfassung |
| `[hw.measurementsSummary]` | Formatierte Aufmaß-Übersicht |
| `[hw.timeSheetsSummary]` / `[hw.totalHours]` | Regiebericht-Aufstellung & Gesamtstunden |

## Siehe auch

- [Plugins (Übersicht)](Plugins)
- [E-Rechnung (XRechnung & ZUGFeRD)](E-Rechnung)
- [Vorlagen](Vorlagen)
- [Plugins schreiben](Plugins-schreiben)
