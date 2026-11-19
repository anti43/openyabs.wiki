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

- Die **Demo-Rechnung** („Demo - Rechnung“, mit Logo-Platzhalter und [QR-Code](QR-Code) `QRCode.img`) ist die zugewiesene Rechnungsvorlage des Administrators. Benutzer ohne Rechnungsvorlage bekommen sie bei der ersten Anmeldung ebenfalls.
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

## Eigene Vorlagenfelder (Eigenschaften)

Neben den festen Feldern lassen sich **eigene Felder** mit frei gewähltem Namen anlegen. In der Vorlage heißen sie immer `<…property.NAME>`.

### Wo man sie anlegt

| Wo | Gilt für | Feld in der Vorlage |
|---|---|---|
| Kontakt › Bereich **Eigenschaften** (Name, Wert) | diesen einen Kontakt | Belege: `<item.contact.property.NAME>`, Kontaktdatenblatt: `<contact.property.NAME>` |
| *Systemsteuerung › Skriptmanager*, „Für“ und Gruppe wählen (siehe [Skripte](Skripte)) – **bevorzugt** | alle Datensätze dieser Art und Gruppe, z. B. **Alle Belege** | Kontakt: wie oben; Beleg: `<item.property.NAME>`; Artikel / Leistung: `<product.property.NAME>` |

- Im Kontakt werden die Eigenschaften **mit dem Kontakt gespeichert**. Ein mit eingegebenes Präfix (`contact.property.anrede`, `<item.contact.property.anrede>`) wird entfernt – gespeichert wird `anrede`. **Testen…** zeigt alle Felder des Kontakts, wie sie in einer Rechnung heißen (`<item.contact.…>`), mit ihren Werten (Skripte ausgeführt).
- **NAME** nur aus Buchstaben und Ziffern, am besten klein geschrieben. Namen, die mit `modify` oder `execute` beginnen, sind Skripte, die beim Speichern laufen – sie werden **kein** Vorlagenfeld.
- Das Präfix vor `.property.` ist das Präfix des Datensatzes in der Vorlage: Der Kontakt eines Belegs ist `item.contact`, also `<item.contact.property.anrede>` – **nicht** `item.contact.anrede` und nicht `contact.property.anrede` (das gilt nur im Kontaktdatenblatt).
- Artikel haben keinen eigenen Bereich *Eigenschaften*; Artikelfelder legt man im Skriptmanager an. Sie stehen im Artikeldatenblatt / in der Leistungsbeschreibung zur Verfügung, **nicht** in den Positionen eines Belegs.

### Fester Text oder Skript

- Ein **normaler Wert** (z. B. `2 Wochen`) erscheint unverändert.
- Ein Wert, der mit `#` **beginnt und endet**, ist ein **Groovy-Skript**; in die Vorlage kommt sein Ergebnis. Im Skriptmanager wird das `#` automatisch ergänzt – dort nur das Skript selbst eintragen. Im Bereich *Eigenschaften* muss man die `#` selbst schreiben. Innerhalb des Skripts darf kein `#` vorkommen.
- Im Skript heißen die Felder **wie in der Vorlage, ohne `<>`**:
  - in einem Kontaktfeld: `contact.cname`, `contact.prename`, `contact.ismale`, `contact.property.lieferzeit` …
  - in einem Belegfeld: `item.cnumber`, `item.netvalue`, `item.contact.cname`, `item.contact.ismale`, `item.contact.property.anrede` …
  - in einem Artikelfeld: `product.cnumber`, `product.externalnetvalue` …

  Es sind die **Rohwerte**: `ismale` ist `true`/`false` (in der Vorlage `1`/`0`), Beträge sind Zahlen. Formatierte Felder (`item.netvaluef`) gibt es mit `getFormField('item.netvaluef')`. Verfügbar sind die Felder des Datensatzes, dem das Feld gehört, und alles, was daran hängt – in einem Kontaktfeld gibt es also `contact.…`, aber kein `item.…`, auch wenn der Kontakt gerade in einer Rechnung gedruckt wird.
- Außerdem: `dbo` – der Datensatz selbst (z. B. `dbo.__getCname()`), `getObject('contact', 'Name')` – ein anderer Datensatz.
- Schlägt ein Skript fehl (z. B. eine unbekannte Variable), erscheint der Skripttext unverändert im Dokument – das ist der Hinweis, das Skript zu prüfen (*Mit einem Datensatz testen…* im Skriptmanager).

### Beispiele

**Briefanrede je Kontakt** – im Kontakt unter *Eigenschaften*:

| Name | Wert |
|---|---|
| `anrede` | `#contact.ismale ? "Sehr geehrter Herr " + contact.cname + "," : "Sehr geehrte Frau " + contact.cname + ","#` |

In der Rechnungsvorlage: `<item.contact.property.anrede>` → *Sehr geehrter Herr Müller,*

**Dasselbe für alle Kontakte** – im Skriptmanager: Art *Kontakt*, Gruppe *Alle Gruppen*, Name `anrede`, Skript (ohne `#`):

```groovy
contact.ismale ? "Sehr geehrter Herr " + contact.cname + "," : "Sehr geehrte Frau " + contact.cname + ","
```

**Fester Wert je Kontakt** – Name `lieferzeit`, Wert `2 Wochen`; in der Vorlage `<item.contact.property.lieferzeit>`.

**Feld am Beleg mit Daten des Kontakts** – Skriptmanager, Art *Rechnung*, Name `gruss`:

```groovy
(item.contact.ismale ? "Lieber Herr " : "Liebe Frau ") + item.contact.cname
```

In der Vorlage: `<item.property.gruss>`.

**Artikelfeld** – Skriptmanager, Art *Artikel*, Name `hinweis`: `"Artikel " + product.cnumber + " – Preis zzgl. Versand"`; im Artikeldatenblatt `<product.property.hinweis>`.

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
