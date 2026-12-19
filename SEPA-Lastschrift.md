# SEPA-Lastschrift (SEPA direct debit)

YaBS erstellt aus unbezahlten Rechnungen eine **SEPA-Lastschriftdatei** (XML, Format pain.008.001.08, SEPA-Basislastschrift). Diese Datei laden Sie im Online-Banking Ihrer Bank hoch; die Bank zieht die Beträge bei Ihren Kunden ein.

*English: [SEPA-direct-debit-(EN)](SEPA-direct-debit-(EN))*

## Voraussetzungen

### Bei Ihrer Bank

- Eine **Inkassovereinbarung** (Lastschriftvereinbarung) für SEPA-Basislastschriften. Ohne sie nimmt die Bank die Datei nicht an.
- Online-Banking, in dem Sie **SEPA-Sammeldateien (XML)** hochladen können (z.B. „Datei-Upload“, „Sammler hochladen“ oder eine Finanzsoftware mit Dateiimport).

### Gläubiger-Identifikationsnummer

- Eine **Gläubiger-ID** (z.B. `DE98ZZZ09999999999`). In Deutschland beantragen Sie sie kostenlos online bei der **Deutschen Bundesbank**.

### In YaBS: Firmeninformation

*Systemsteuerung › Firmeninformation*, Kachel *Bankverbindung und Zahlung*:

| Feld | Pflicht | Hinweis |
|---|---|---|
| Firma (oder Vorname und Name) | ja | Ihr Name als Zahlungsempfänger |
| Kontoinhaber | nein | Falls der Kontoinhaber nicht der Firmenname ist; sonst wird die Firma (bzw. Vor- und Nachname) verwendet |
| IBAN | ja | Konto, auf dem die Beträge eingehen |
| BIC | nein | Kann leer bleiben |
| Gläubiger-ID (SEPA) | ja | Wird beim Tippen geprüft |

### In YaBS: Kontakte

| Feld | Pflicht | Hinweis |
|---|---|---|
| IBAN | ja | Konto des Kunden. Rechnungen von Kunden ohne gültige IBAN werden übersprungen und angezeigt. |
| BIC | nein | Kann leer bleiben |
| Kontoinhaber | nein | Name des Zahlungspflichtigen, falls er vom Kontakt abweicht; leer: Vor- und Nachname, sonst die Firma |
| Kundennummer | ja | Ist die **Mandatsreferenz** in der Datei |

### Lastschriftmandat

Jeder Kunde muss Ihnen ein unterschriebenes **SEPA-Lastschriftmandat** erteilt haben. Wichtig:

- **Mandatsreferenz = Kundennummer** des Kontakts in YaBS. Tragen Sie die Kundennummer als Mandatsreferenz auf dem Mandat ein (bzw. teilen Sie sie dem Kunden so mit).
- **Datum des Mandats = Anlagedatum des Kontakts** in YaBS. Das Mandat sollte also spätestens an dem Tag erteilt sein, an dem der Kontakt angelegt wurde.
- Vor jedem Einzug muss der Kunde rechtzeitig informiert werden (**Pre-Notification**, i.d.R. 14 Tage vorher, kürzer, wenn vereinbart) – z.B. auf der Rechnung: „Der Betrag wird am … von Ihrem Konto IBAN … mit der Mandatsreferenz … und unserer Gläubiger-ID … eingezogen.“

## So geht's

1. **Journal** öffnen, die einzuziehenden **unbezahlten Rechnungen** auswählen.
2. Rechtsklick › **SEPA-Lastschriftdatei erstellen**, Speicherort wählen.
3. YaBS zeigt, welche Rechnungen in der Datei sind und welche übersprungen wurden.
4. Die Datei im **Online-Banking hochladen** und freigeben.
5. Nach dem Zahlungseingang die Rechnungen als bezahlt markieren (Rechtsklick › *'Bezahlt' Status setzen*).

## Was in der Datei steht

| | |
|---|---|
| Format | pain.008.001.08, SEPA-Basislastschrift (CORE), Sequenz „wiederkehrend“ (RCUR), Sammelbuchung (`BtchBookg=true`) |
| Validierung | Automatische Prüfung gegen das offizielle ISO-20022-Schema (`pain.008.001.08.xsd`) sowie EPC130-08-Bereinigung für `EndToEndId` und `MndtId` |
| Fälligkeit | nächster Werktag (Montag – Freitag) nach dem Erstellen |
| Betrag | Bruttobetrag der Rechnung |
| Verwendungszweck | Art und Nummer, z.B. `Rechnung RE-00042` |
| Bezahlte Rechnungen | werden nicht aufgenommen |
| Sonderzeichen | in den SEPA-Zeichensatz umgewandelt (ä → ae, ß → ss, & → +) |

## SEPA-Sammellastschrift (SEPA-Sammler) & Vereine

- **Mehrere Rechnungen gleichzeitig:** Wenn Sie im Journal mehrere unbezahlte Rechnungen markieren, erzeugt YaBS automatisch eine einzige **SEPA-Sammellastschrift** (`BtchBookg=true`) mit allen ausgewählten Posten.
- **Für Vereine (e.V.):** Das [Vereinsverwaltung-Plugin](Vereinsverwaltung-Plugin) bietet zusätzlich den Befehl **Verein: SEPA-Sammellastschrift (pain.008.001.08) exportieren**, der alle offenen SEPA-Beitragsrechnungen eines Beitragsjahrs mit der jeweils hinterlegten **individuellen Mandatsreferenz**, dem **Mandatsdatum** und einem frei wählbaren **Fälligkeitsdatum** (z. B. +14 Tage für die Pre-Notification) XSD-geprüft exportiert.
