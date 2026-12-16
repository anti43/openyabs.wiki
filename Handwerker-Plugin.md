# Handwerker-Plugin (`handwerk.jar`)

English: [Skilled Trades Plugin (EN)](Skilled-trades-plugin-(EN)) · Übersicht: [Plugins (DE)](Plugins)

Das **Handwerker-Plugin** (`handwerk.jar`) erweitert OpenYaBS um Baustellenverwaltung, deutsche und europäische Handwerks-Compliance (§ 35a EStG, § 14b UStG, § 13b UStG, § 48b EStG, VOB/B & BGB), ein formatneutrales Leistungsverzeichnis-Modul (GAEB DA XML, GAEB 90, CSV), DATANORM-4.0/5.0-Artikelimport, Aufmaß-Formelrechner, Stundenzettel sowie 7 vorgefertigte `.fodt`-Dokumentvorlagen. Das Plugin passt sich automatisch an **Deutsch und Englisch** an (`ExtensionContext.tr`) und hält sämtliche Branchenlogik außerhalb des OpenYaBS-Kerns.

![Startseite Handwerk: Projekte mit Stand, Kunde, Belegen und offenen Stunden, Fristen und Details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/plugin-handwerk.png)

## Erste Schritte: vom Projekt zur Rechnung

Nach der Installation steht im Menü **Plugins › Handwerksbetriebe & Bau** der Eintrag **Projekte & Fristen**. Er öffnet die Startseite *Handwerk*. Solange noch kein Projekt existiert, erklärt sie die vier Schritte und bietet **Erstes Projekt anlegen …** an:

![Startseite ohne Projekte](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-start-de.png)

1. **Projekt anlegen:** **Neues Projekt …** (auf der Startseite, im Kontakt-Banner oder im Menü *Plugins*) startet den Assistenten in drei Schritten:
   - *Kunde:* vorhandenen Kontakt suchen (Name, Firma, Ort oder Kundennummer) oder **Neuer Kunde** anlegen. Die **Kundenart** (Privatkunde, Gewerbekunde, Bauleistender mit Reverse Charge, öffentlicher Auftraggeber) bestimmt die Vorgaben.
   - *Baustelle:* Projekt-Nr. (fortlaufend je Jahr vorgeschlagen, z. B. `2026-004`), Bezeichnung, Adresse (wahlweise wie beim Kunden), Vertrag BGB oder VOB/B, Sicherheitseinbehalt.
   - *Erster Beleg:* Angebot, Auftrag, Rechnung oder *Nur Baustelle anlegen*; Betreff und Optionen (§ 35a Lohnanteil und § 14b-Hinweis bei Privatkunden, Reverse Charge bei Bauleistenden sind vorbelegt). Eine Zusammenfassung zeigt, was angelegt wird.
2. **Angebot schreiben:** Der Beleg öffnet sich mit Kunde und zugeordneter Baustelle; Positionen wie gewohnt erfassen oder ein LV (GAEB) über **Mehr ▾ › LV / GAEB** importieren.
3. **Auf der Baustelle:** Im Auftrag in der Leiste *Handwerk* oben: **Aufmaß**, **Stundenzettel** (Stunden, Fahrten) und Material aus dem [Lager](Lager).
4. **Abrechnen:** Rechnung über *Erstellen* im Beleg oder auf der Startseite (**Beleg erstellen ▾**); offene Stundenzettel und Material übernehmen. Lohnanteil, Reverse Charge und Einbehalt berechnet das Plugin.

![Assistent „Neues Projekt“: Kunde wählen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-wizard-1-de.png)

![Assistent „Neues Projekt“: erster Beleg mit Zusammenfassung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-wizard-3-de.png)

### Die Startseite

- Die Startseite öffnet sich **beim Start von YaBS** (abschaltbar mit *Beim Start öffnen* oben rechts).
- **Kacheln:** laufende Projekte (davon im Angebot / beauftragt), offene Stunden, fällige Wartungen und abgelaufene oder bald ablaufende Bescheinigungen. Ein Klick zeigt die passende Liste.
- **Projekte:** Projekt-Nr., Baustelle, Kunde, Ort, **Stand** (Neu, Angebot, Beauftragt, Rechnung offen, Bezahlt), Anzahl Belege und offene Stunden; Umschalter *Laufend* / *Archiviert* und Suche. Ein Klick zeigt rechts die Details: Kunde (Link), Belege (Links), Baustellendaten und die Aktionen **Beleg erstellen ▾** (Angebot, Auftrag, Rechnung mit zugeordneter Baustelle), **Baustelle bearbeiten …** und **Archivieren** / **Wieder aufnehmen**. Doppelklick öffnet den neuesten Beleg, Rechtsklick zeigt die Aktionen.
- **Gewährleistung & Einbehalte**, **Wartung**, **Bescheinigungen:** die Fristen; Doppelklick öffnet Baustelle, Beleg oder Kontakt.

![Startseite mit Projekten und Details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-hub-de.png)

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
- **Aufmaß-Formelrechner & Stundenzettel:** Sicherer arithmetischer Formel-Evaluator (z. B. `2 * (4,50 + 3,20) * 2,60 - 1,20 * 2,10`) mit Übernahme der Summen in die Belegpositionen und druckbarem Aufmaßblatt (siehe [Aufmaß](#aufmaß)) sowie Erfassung von Stundenzetteln mit Ein-Klick-Übernahme in Rechnungspositionen.
- **Startseite, Assistent, Suche & DSGVO:** Startseite mit Projekten (Stand, Belege, offene Stunden) und Assistent *Neues Projekt*; Fristen für ablaufende Steuerbescheinigungen, Gewährleistungen/Einbehalte und Wartungen; Integration in **Alles durchsuchen** (`Shift Shift`) und den DSGVO-Export/Löschlauf (`PrivacyContributor`).

## Installation

1. `handwerk.jar` aus dem Ordner `plugins/` der OpenYaBS-Distribution (oder aus `openyabs-plugins-<version>.zip`) unter **Einstellungen › Plugins › Java-Plugin importieren…** auswählen.
2. Beim Start legt das Plugin automatisch seine datenbankübergreifenden Tabellen (`trades_schema_version`, `trades_contact_meta`, `trades_sites`, `trades_item_meta`, `trades_line_cost_type`, `trades_boq_documents`, `trades_boq_positions`, `trades_measurements`, `trades_time_sheets`) für H2, Derby, MySQL/MariaDB oder PostgreSQL an.
3. Beim ersten Start auf einer Datenbank richtet das Plugin außerdem alles Nötige ein, einmal und im Hintergrund: die 7 Dokumentvorlagen (mit dem Aufmaßblatt), den 0-%-Steuersatz für § 13b (`AE / VATEX-EU-AE`) und die Standardleistungen (`HW-MEISTER`, `HW-GESELLE`, `HW-AZUBI`, `HW-ANFAHRT`, `HW-MASCHINE`, `HW-WARTUNG`, `HW-KLEINMAT`), die die § 35a-Aufteilung erkennt. Vorhandenes bleibt, wie es ist. Danach fragt das Plugin einmal, ob die Rechnungsvorlage *Handwerk - Rechnung (DE)* (englische Oberfläche: *Trades - Invoice (EN)*) die bisherige Rechnungsvorlage **ersetzen** soll:
   - **Ersetzen:** Rechnungen werden ab jetzt mit der Handwerk-Vorlage erstellt; die bisherigen Rechnungsvorlagen bleiben erhalten, sind dem Benutzer aber nicht mehr zugewiesen (wieder zuweisen unter **Einstellungen › Vorlagen**).
   - **Zusätzlich:** alle Handwerk-Vorlagen (außer dem Aufmaßblatt) werden zugewiesen; beim Export fragt YaBS jedes Mal, welche Vorlage verwendet werden soll.
   - **Nicht jetzt:** nichts ändern. Die Frage lässt sich jederzeit in der Plugin-Einrichtung über **Handwerk-Rechnungsvorlage verwenden …** erneut stellen.

   ![Handwerk-Vorlagen verwenden?](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-vorlagen-frage-de.png)

## Einstellungen

Konfiguration pro Datenbank unter **Einstellungen › Plugins › Handwerksbetriebe & Bau**:

- **Handwerkskammer & Betriebsnummer:** Für Rechnungs- und Angebotsvorlagen (`[hw.chamberName]`, `[hw.chamberNumber]`).
- **Eigene Bescheinigungen:** Steuernummer, Sicherheitsnummer und Gültigkeitsdatum der eigenen § 48b-Freistellungsbescheinigung sowie Gültigkeit der eigenen USt 1 TG.
- **Stundensätze & Kalkulation:** Meister-, Gesellen- und Azubi-Stundensatz, Anfahrtspauschale sowie DATANORM-Kalkulationsaufschlag (%).
- **Standard-Vertragsart & Sicherheitseinbehalt:** `BGB` (5 Jahre Gewährleistung) oder `VOB_B` (4 Jahre), Standard-Einbehalt (%) und Berechnungsbasis (`GROSS`/`NET`).
- **Vorlaufzeit & Vorabprüfung:** Warntage vor Ablauf von Bescheinigungen (Standard: `30`) und Vorabprüfung beim Speichern von Belegen.

## Befehle und Arbeitsablauf

Im Menü **Plugins** stehen u. a. diese Befehle zur Verfügung:

1. **Handwerk: LV / GAEB importieren (.X83, .D83, .CSV)** – importiert ein Leistungsverzeichnis als Positionen in den geöffneten Beleg.
2. **Handwerk: Bepreistes LV / GAEB-Angebot exportieren (.X84, .D84, .CSV)** – schreibt aktuelle Einheitspreise und Bietertexte als gültige Angebotsdatei zurück.
3. **Handwerk: DATANORM 4.0 / 5.0-Katalog importieren** – importiert eine oder mehrere Großhandels-DATANORM-Dateien in den Artikelstamm.
4. **Handwerk: Projekte & Fristen** – öffnet die Startseite (Projekte, Gewährleistung/Einbehalte, Wartung, Bescheinigungen); **Handwerk: Neues Projekt …** startet den Assistenten (siehe [Erste Schritte](#erste-schritte-vom-projekt-zur-rechnung)).
5. **Handwerk: Standardleistungen & § 13b-Steuersatz anlegen** – legt Standard-Handwerksleistungen (`HW-MEISTER`, `HW-GESELLE`, `HW-AZUBI`, `HW-ANFAHRT`, `HW-MASCHINE`, `HW-WARTUNG`, `HW-KLEINMAT`) sowie den 0-%-Steuersatz `AE / VATEX-EU-AE` an.
6. **Handwerk: Aktuellen Beleg prüfen** – führt alle Compliance- und LV-Prüfungen für den geöffneten Beleg aus.
7. **Handwerk: Dokumentvorlagen (.fodt) speichern** – exportiert alle 7 mitgelieferten LibreOffice-Vorlagen (Handwerkerrechnung DE/EN, Schlussrechnung DE, Abnahmeprotokoll DE, Stundenzettel DE, Aufmaßblatt DE/EN).

Kontakte zeigen im Banner **Neues Projekt …**, **Baustellen & Bescheinigungen** und **Handwerk-Übersicht**; Angebote, Aufträge, Abschlags- und Schlussrechnungen zeigen ein Banner mit Baustelle, Kennzahlen und offenem Material; dort **Baustelle & Optionen**, **Stundenzettel**, **Aufmaß** und unter **Mehr ▾** **LV / GAEB**, **Lohn-/Materialaufteilung**, **Prüfen** und **Material für diesen Auftrag buchen**.

## Aufmaß

Das Aufmaß hält fest, was auf der Baustelle gemessen wurde, und macht daraus die Mengen der Belegpositionen. Öffnen im Beleg über **Aufmaß** in der Leiste *Handwerk*.

- **Links** stehen die Positionen des Belegs mit Einheit, Menge *Im Beleg*, Summe *Aufmaß* und *Differenz* (grün ✓ = stimmt, orange = weicht ab).
- **Rechts** stehen die gemessenen Stellen der gewählten Position. Eine neue Zeile: *Ort / Bauteil* (z. B. „Wohnzimmer Wand Nord“) und *Rechenansatz*, z. B. `2*(4,50+3,20)*2,60 - 1,20*2,10` (Wandfläche minus Tür). Das Ergebnis erscheint schon beim Tippen; **Enter** oder **Hinzufügen** speichert die Zeile. Einheit und Positionsnummer kommen aus der Position.
- Erlaubt sind Zahlen, `+ - * /` und Klammern, Komma oder Punkt; `×` und `·` gehen auch.
- *Ort* und *Rechenansatz* lassen sich per Doppelklick ändern; **Löschen** (oder Entf) entfernt markierte Zeilen, **Zuordnen ▾** verschiebt sie zu einer anderen Position. Zeilen aus älteren Versionen ohne Position stehen unter *Ohne Position* und lassen sich so zuordnen.
- **Mengen übernehmen** zeigt alle geänderten Mengen (alt → neu) und schreibt nach Bestätigung die Aufmaß-Summen in die Positionen; die Belegsummen werden neu berechnet.
- **Aufmaßblatt …** füllt die YaBS-Vorlage **Handwerk - Aufmaßblatt (DE)** (bei englischer Oberfläche **Trades - Measurement sheet (EN)**) und öffnet sie als PDF zum Drucken, Speichern oder Versenden: Firmenkopf, Auftraggeber, Baustelle, je Position die Zeilen mit Rechenansatz und Ergebnis und die Summe, darunter Unterschriftszeilen für Auftragnehmer und Auftraggeber.
- Die Vorlage wird mit den anderen Handwerk-Vorlagen in der Plugin-Einrichtung unter **Dokumentvorlagen importieren** angelegt (fehlt sie, legt *Aufmaßblatt …* sie beim ersten Mal selbst an). Sie wird keinem Benutzer zugewiesen, damit der Export eines Auftrags nicht nach der Vorlage fragt. Anpassen lässt sie sich wie jede Vorlage unter **Einstellungen › Vorlagen** in LibreOffice; die Tabelle `xtable1` hat die Spalten *Pos. · Ort / Bauteil · Rechenansatz · Ergebnis* (Format `1,2,3,4`).
- Ohne LibreOffice bzw. wenn die Vorlage nicht gefüllt werden kann, wird das Aufmaßblatt direkt gedruckt.

![Aufmaß](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-aufmass-de.png)

![Aufmaßblatt aus der Vorlage](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-aufmassblatt-de.png)

## Baustelle & Optionen

**Baustelle & Optionen** im Beleg legt fest, zu welcher Baustelle der Beleg gehört (die Objektadresse wird in den Beleg übernommen), welche Hinweise er trägt (§ 35a-Lohnanteil, Barzahlung, § 14b-Aufbewahrungshinweis, § 13b Reverse Charge) und den Sicherheitseinbehalt (Prozent, Basis, Freigabedatum, Bürgschaft).

![Baustelle & Optionen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-optionen-de.png)

## Material aus dem Lager

Das Plugin nutzt das [Lager](Lager) von YaBS: Material, das im Lager für einen Auftrag entnommen wurde (Auftragsnummer bei der Entnahme), erscheint

- im **Banner** des Auftrags und der daraus erstellten Rechnung als *n Material-Position(en) aus dem Lager nicht abgerechnet* mit **Übernehmen** (als Belegpositionen, wie *Erstellen ▾ › Material aus dem Lager übernehmen*). Unter **Mehr ▾ › Material für diesen Auftrag buchen …** öffnet sich der Dialog [Material buchen](Lager#material-für-einen-auftrag-buchen): mehrere Artikel mit Menge und Lagerort auf einmal für den Auftrag buchen, auf Wunsch gleich als Positionen übernehmen;
- in den **Stundenzetteln** unter *Material aus dem Lager* (Datum, Artikel, Menge, Lagerort, Notiz, abgerechnet). **Offene Stundenzettel und Material übernehmen** übernimmt Stunden, Fahrten und Material in einem Schritt.

![Banner im Auftrag](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-banner-de.png)

![Stundenzettel mit Material aus dem Lager](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/handwerk-material-de.png)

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
| `[hw.measurementDate]` | Datum des Aufmaßblatts (nur in der Vorlage *Aufmaßblatt*) |
| `[hw.timeSheetsSummary]` / `[hw.totalHours]` | Stundenzettel-Aufstellung & Gesamtstunden |

## Siehe auch

- [Plugins (Übersicht)](Plugins)
- [E-Rechnung (XRechnung & ZUGFeRD)](E-Rechnung)
- [Vorlagen](Vorlagen)
- [Plugins schreiben](Plugins-schreiben)
