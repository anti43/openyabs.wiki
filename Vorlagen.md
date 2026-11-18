# Vorlagen: Demo-Vorlagen und alle Felder

*English: [Templates-(EN)](Templates-(EN))*

## Demo-Vorlagen

Neue Installationen bringen **18 Demo-Vorlagen** mit – eine je Vorlagenart, mit Platzhalter-Logo („Ihr Logo – Musterfirma GmbH“). Sie werden beim Einrichten importiert und dem Administrator für **Alle Gruppen** zugewiesen; im Vorlagen-Manager heißen sie „Demo - <Art>“.

| Art (Typ-Nr.) | Inhalt |
|---|---|
| Rechnung (0), Auftrag (1), Angebot (2), Lieferschein (3), Auftragsbestätigung (4), Vertrag (11), Serienbrief (13), Gutschrift (20), Abschlagsrechnung (21), Anzahlungsrechnung (22) | Beleg mit Positionstabelle und Summen; Felder `item.*`, `item.contact.*`, `companyinfo.*` |
| Artikeldatenblatt (5), Leistungsbeschreibung (6) | `product.*` |
| Mahnung (7) | `reminder.*` und der Beleg `item.*` |
| Kontaktdatenblatt (8) | `contact.*` |
| Journal (9) | Tabelle `xtable1` |
| Bestellung (10) | `productorder.*`, Lieferant `productorder.contact.*`, Positionen |
| Gesprächsnotiz (12) | `conversation.*`, `conversation.contact.*` |
| Tätigkeitsliste (14) | `activitylist.*`, `activitylist.contact.*`, Positionen |

- Die **Demo-Rechnung** wird importiert, aber nicht zugewiesen – die normale Rechnungsvorlage bleibt die aktive.
- Jede Demo-Vorlage hat am Ende eine Seite **„Verfügbare Felder – <Art>“**: links der Feldname, rechts der fertige Platzhalter zum Kopieren in eigene Vorlagen (in LibreOffice: Platzhalter kopieren und einfügen). Die Seite in der eigenen Vorlage einfach löschen.
- Das Logo ist ein Bild in der Kopfzeile: in LibreOffice anklicken, *Bild ersetzen*.
- Positionstabellen sind Tabellen mit dem Namen `xtable1` (Spalten nach dem Format der Vorlage, z. B. `1,2,4,5,7,6`).
- Spalten des Formats: 1 Pos., 2 Menge, 3 Einheit, 4 Text, 5 Einzelpreis netto, 6 Gesamt netto, 7 Steuersatz, 8 Steuerbetrag, 9 Gesamt brutto, 10 Link, 11 Kurzname, 12 Rabatt %, 13 Gesamt netto nach Rabatt.
- Die Beleg-Vorlagen (Rechnung, Angebot, Auftrag, Lieferschein, Auftragsbestätigung, Vertrag, Gutschrift, Abschlags- und Anzahlungsrechnung) zeigen den **Steuersatz jeder Position** (Format `1,2,4,5,7,6`) und unter den Summen die **MwSt. je Steuersatz**.

## MwSt. je Steuersatz (§ 14 Abs. 4 Nr. 8 UStG)

Enthält eine Rechnung Positionen mit verschiedenen Steuersätzen (z. B. 19 % und 7 %), müssen Nettobetrag und Steuerbetrag **je Steuersatz** ausgewiesen werden. Die Steuer wird je Satz auf die Summe der Nettobeträge gerechnet und einmal gerundet – genau wie in der E-Rechnung (ZUGFeRD / XRechnung, `ApplicableTradeTax`), so stimmen PDF und XML auf den Cent überein.

**Tabelle mit einer Zeile je Steuersatz:** eine Tabellenzeile mit Platzhaltern `vatgroups.*` wird für jeden Steuersatz wiederholt (höchster Satz zuerst):

| Steuersatz | Netto | MwSt. | Brutto |
|---|---|---|---|
| `<vatgroups.name>` | `<vatgroups.netf>` | `<vatgroups.vatf>` | `<vatgroups.grossf>` |
| Gesamt | `<item.netvaluef>` | `<item.taxvaluef>` | `<item.grosvaluef>` |

| Feld | Inhalt |
|---|---|
| `vatgroups.rate` | Steuersatz, z. B. `19,00 %` |
| `vatgroups.ratevalue` | Steuersatz als Zahl, z. B. `19` oder `7.7` |
| `vatgroups.name` | Name des Steuersatzes aus *Einstellungen › Steuersätze*, sonst `MwSt. 19,00 %` bzw. `Steuerfrei` |
| `vatgroups.net` / `vatgroups.netf` | Summe netto des Satzes (Zahl / mit Währung) |
| `vatgroups.vat` / `vatgroups.vatf` | Steuerbetrag des Satzes |
| `vatgroups.gross` / `vatgroups.grossf` | Summe brutto des Satzes |

**Feste Felder** (z. B. für Vorlagen mit festem Layout): `item.vatgroup1.rate`, `item.vatgroup1.netf`, `item.vatgroup1.vatf`, `item.vatgroup1.grossf` … und ebenso `item.vatgroup2.*`, `item.vatgroup3.*` (dieselben Namen wie oben). Dazu `item.vatgroupcount` (Anzahl der Steuersätze) und `item.hasmultipletaxrates` (`true` / `false`).

**Ältere Vorlagen** funktionieren unverändert: `item.tax` (Steuersatz, bei mehreren Sätzen der niedrigste), `item.taxgroup1`, `item.taxgroupvalue1` … und `item.taxgroups` (Text mit allen Sätzen) bleiben, wie sie waren. Bereits importierte Vorlagen und ihr Spaltenformat werden nicht geändert; die neuen Demo-Vorlagen lassen sich im Vorlagen-Manager importieren.

## Bilder in Vorlagen

| Bildname | Inhalt |
|---|---|
| `QRCode.img` | EPC-QR-Code (GiroCode) auf Rechnungen – siehe [QR-Code](QR-Code) |
| `TSEQRCode.img` | QR-Code der TSE-Daten auf dem Kassenbon – siehe [Kasse und TSE](Kasse-und-TSE) |

Den Namen vergibt man in LibreOffice unter *Bild › Eigenschaften › Optionen › Name*. Ohne Daten wird das Bild entfernt.

## Demo-Vorlagen neu erzeugen

Die Vorlagen werden aus der deutschen Standardvorlage `src/main/resources/extra/DE-Yabs-2.0.odt` erzeugt; die Feldlisten kommen aus der Datenbankstruktur:

```bash
python3 tools/templates/gen.py .
```

Ergebnis: `src/main/resources/extra/templates/demo-XX.odt` (XX = Typ-Nr.). Logo: `tools/templates/logo.png`. Danach neu bauen; bestehende Installationen importieren die Vorlagen nicht automatisch (Vorlagen-Manager › Importieren).
