# Journal: EÜR, Übersicht und Export für den Steuerberater

English: [Journal (EN)](Journal-(EN))

Das Journal (*Journal* in der Werkzeugleiste) zeigt alle Belege, Einnahmen, Ausgaben und Zahlungseingänge eines Zeitraums – für die Einnahmen-Überschuss-Rechnung (EÜR), die Umsatzsteuer-Voranmeldung, als Übersicht und für die Übergabe an den Steuerberater. Jede Änderung eines Filters lädt das Journal neu (im Hintergrund); *Aktualisieren* lädt es von Hand, *Filter* blendet die Filter aus, damit die Tabelle mehr Platz hat.

![Das neu gestaltete Journal mit getrennten Filtern für Einnahmen und Ausgaben, Summen, USt-Saldo, Aufschlüsselung nach Steuersatz und Export](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/journal.png)

## Zeitraum und Ansicht

- **Zeitraum:** von – bis, oder ein Klick auf *Dieser Monat*, *Vormonat*, *Dieses Quartal*, *Vorquartal*, *Dieses Jahr*, *Vorjahr*.
- **Ansicht** setzt die Filter für die üblichen Aufgaben:
  - **EÜR (Zufluss/Abfluss):** nur bezahlte Belege, nach Zahlungsdatum – das Ergebnis der EÜR.
  - **Alle Belege:** alle Belege nach Belegdatum.
  - **Offene Posten:** unbezahlte Rechnungen und Ausgaben.
  - **Benutzerdefiniert:** wird gewählt, sobald ein Filter von Hand geändert wird. Die Einstellungen bleiben für den Benutzer gespeichert.
- **Erfasst von:** nur Belege eines Benutzers.

## Einnahmen und Ausgaben getrennt filtern

Ausgangsbelege und Ausgaben sind verschiedene Datensätze; sie haben darum eigene Filter:

- **Einnahmen (Ausgangsbelege):** Rechnungen, Gutschriften, Anzahlungs- und Abschlagsrechnungen und Einnahmen (sonstige Einnahmen), je mit eigenem **Status** (alle, bezahlt, nicht bezahlt, storniert) und **Datum** (Beleg- oder Zahlungsdatum). Angebote und Aufträge lassen sich unter *Nicht Teil des Ergebnisses* dazunehmen.
- **Ausgaben (Eingangsbelege):** mit eigenem Status (alle, bezahlt, nicht bezahlt) und Datum.
- **Gruppen** und **Konten** gelten für beide und sehen gleich aus: eine durchsuchbare Liste mit Mehrfachauswahl; nichts gewählt heißt alle. *Untergruppen einbeziehen* nimmt die Untergruppen der gewählten Gruppen mit.

Im Journal eines Kontakts (*Verlauf*) gibt es nur die Ausgangsbelege des Kontakts; der zweite Reiter zeigt die Kontaktübersicht.

## Tabelle

- Graue Zeilen zählen nicht zum Ergebnis (nicht bezahlt, storniert, Angebote, Aufträge, Rechnungen mit Teilzahlungen – dort zählen die Zahlungen). Die Spalte *Profit* (Ergebnis) ist grün für Einnahmen, rot für Ausgaben und Gutschriften.
- **Suchen** filtert die Zeilen der Tabelle (die Summen gelten weiter für alle geladenen Zeilen).
- Doppelklick öffnet den Beleg; Rechtsklick: Löschen, E-Mail, SEPA-Lastschrift, PDF/ODT, *Bezahlt* setzen.

## Summen

| Einnahmen | Ausgaben | Ergebnis | Offene Posten | Belegvolumen |
|---|---|---|---|---|
| netto | netto | Überschuss netto | Forderungen (brutto) | netto |
| Umsatzsteuer | Vorsteuer | USt-Saldo (USt − Vorsteuer) | Verbindlichkeiten (brutto) | Steuer |
| brutto | brutto | Überschuss brutto | Rabatte | brutto |

- Einnahmen und Ausgaben zählen nur bezahlte Belege. **Gutschriften mindern Einnahmen und Umsatzsteuer** (sie sind keine Ausgaben mit Vorsteuer).
- **Nach Steuersatz:** Einnahmen und Ausgaben je Steuersatz (netto / Steuer), z. B. für die Umsatzsteuer-Voranmeldung. Der Steuersatz ist der im Beleg gespeicherte: bei Ausgaben und Einnahmen ihr Steuersatz, bei Rechnungen der ihrer Positionen – Rechnungen mit mehreren Steuersätzen werden nach ihren Positionen aufgeteilt, auf den Cent genau auf die gespeicherten Beträge (Rabatte eingerechnet); Zahlungseingänge im Verhältnis ihrer Rechnung. Die Namen kommen aus *Einstellungen › Steuersätze*; Sätze, die dort nicht mehr stehen (z. B. 16 % aus 2020), behalten ihre eigene Zeile.
- **E-Rechnung:** Anzahl der Rechnungen an Unternehmen über 250 EUR im Zeitraum und wie viele davon als E-Rechnung gehen (Format am Kontakt, Reiter *E-Rechnung*). Rot, wenn welche ohne E-Rechnung sind; die Regeln stehen im Tooltip und unten.

## Export

*Exportieren* oben rechts:

- **Paket für den Steuerberater (ZIP):** das geladene Journal mit
  - `journal.csv` – eine Zeile je Beleg (Semikolon, Dezimalkomma, UTF-8; öffnet in Excel),
  - `journal_steuersaetze.csv` – eine Zeile je Beleg und Steuersatz (für den Import in eine Buchhaltung),
  - `zusammenfassung.txt` – Zeitraum, Filter, EÜR-Summen, Beträge nach Steuersatz, offene Posten, E-Rechnungs-Prüfung und was nicht enthalten ist,
  - `belege/` – die archivierten Belege der Ausgaben und Einnahmen (Originaldateien, auch empfangene E-Rechnungen),
  - `e-rechnungen/` – die XRechnung-XML der Ausgangsrechnungen an Kontakte mit E-Rechnung (aus den aktuellen Belegdaten erzeugt; die versendeten Originale liegen im Archiv, z. B. [GoBD-Plugin](GoBD-Plugin)),
  - `zm.csv` – bei vorhandenen innergemeinschaftlichen Umsätzen automatisch die Zusammenfassende Meldung (§ 18a UStG),
  - `datev/` – bei aktivem [DATEV-Export-Plugin](DATEV-Export) zusätzlich der DATEV-Buchungsstapel (`EXTF_Buchungsstapel_….csv`).
- **Zusammenfassende Meldung (ZM, § 18a UStG, CSV):** fasst innergemeinschaftliche Warenlieferungen (Steuerkategorie `K` → Kennzeichen `L` / ELSTER `0`) und innergemeinschaftliche B2B-Dienstleistungen mit Reverse Charge (Kategorie `AE` → Kennzeichen `S` / ELSTER `1`) je USt-IdNr. des Kunden zusammen. Gutschriften mindern die Bemessungsgrundlage; Beträge werden zusätzlich auf volle Euro abgerundet (§ 18a Abs. 7 UStG, UTF-8 mit BOM). Fehlende, ungültige oder Nicht-EU-USt-IdNr. werden als Hinweis gemeldet.
- **DATEV-Exporte** (bei installiertem [DATEV-Export-Plugin](DATEV-Export)): **DATEV-Buchungsstapel (CSV)** (EXTF 700, v13 mit Vorschau-, Prüf- und GoBD-Exportprotokoll), **DATEV-Stammdaten Debitoren/Kreditoren (CSV)** (EXTF 700, Kat. 16, v5) sowie **DATEV-Belegpaket (ZIP, XML-Schnittstelle online 6.0)** mit Originalbelegen / E-Rechnungen.
- **CSV-Datei (Excel, Semikolon)** und **HTML-Datei:** die Tabelle wie angezeigt (sortiert, gesucht, Spaltenreihenfolge).
- **Vorlage (PDF/ODT):** die Journal-Vorlage ([Vorlagen](Vorlagen)); neue Felder `journal.profitgrosvalue`, `journal.openreceivables`, `journal.openpayables`.
- **Drucker.**

## E-Rechnung und Kassenbuch

- Seit 01.01.2025 müssen Unternehmen im Inland E-Rechnungen **empfangen** können.
- **Ausstellen** an andere Unternehmen im Inland: ab 01.01.2027 bei einem Vorjahresumsatz über 800.000 EUR, ab 01.01.2028 für alle – als XRechnung oder ZUGFeRD ab Profil EN 16931 ([E-Rechnung](E-Rechnung)).
- Ausgenommen: Kleinbetragsrechnungen bis 250 EUR brutto, Fahrausweise, Rechnungen an Privatkunden.
- **Kassenbuch und Kassenbelege** (Barverkäufe) brauchen keine E-Rechnung; dort gelten GoBD, Kassensicherungsverordnung (TSE) und der DSFinV-K-Export ([Kasse und TSE](Kasse-und-TSE)).
- E-Rechnungen sind im Originalformat (XML) aufzubewahren.
