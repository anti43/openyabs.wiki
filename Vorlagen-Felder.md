# Alle Vorlagenfelder (vollständige Referenz)

*English: [All template fields (EN)](Template-fields-(EN)) · Zurück zu [Vorlagen](Vorlagen)*

Diese Seite listet **alle festen Platzhalter** auf, die YaBS beim Erzeugen von Dokumenten (ODT/PDF) befüllt.

- **Schreibweise in ODT-Vorlagen (LibreOffice):** in spitzen Klammern, z. B. `<item.cnumber>` oder `<companyinfo.vatid>`.
- **Schreibweise in E-Mail-Vorlagen und Textvariablen:** in eckigen Klammern, z. B. `[item.cnumber]` oder `[contact.fullname]`.
- **Leere Werte:** Ist ein Feld nicht ausgefüllt, wird es leer ausgegeben (kein Platzhaltertext im PDF).
- **Live-Ansicht im Programm:** Unter *Systemsteuerung › Vorlagen › Alle Platzhalter anzeigen* zeigt YaBS für einen echten Beleg alle verfügbaren Felder inklusive ihrer aktuellen Werte (Doppelklick kopiert den Platzhalter).

---

## 1. Belege (`item.*`)

Gilt für **Rechnung (0)**, **Auftrag (1)**, **Angebot (2)**, **Lieferschein (3)**, **Auftragsbestätigung (4)**, **Vertrag (11)**, **Serienbrief (13)**, **Gutschrift (20)**, **Abschlagsrechnung (21)** und **Anzahlungsrechnung (22)**.

### Allgemeine Belegdaten

| Feld | Beschreibung |
|---|---|
| `item.cnumber` | Belegnummer (z. B. `RE-2026-0001`) |
| `item.cname` | Kurzbezeichnung / Betreff des Belegs |
| `item.description` | Freitext / Bemerkung des Belegs (Variablen werden ausgewertet) |
| `item.type` | Belegart als Text (z. B. `Rechnung`, `Angebot`, `Gutschrift`) |
| `item.status` | Status als Text (z. B. `Abgeschlossen`, `Bezahlt`, `Storniert`) |
| `item.dateadded` | Belegdatum / Ausstellungsdatum |
| `item.servicedate` | Leistungsdatum (`BT-72`; leer → Belegdatum in der E-Rechnung) |
| `item.dateend` | Zahlungsdatum bzw. Enddatum |
| `item.datetodo` | Fälligkeits- / Wiedervorlagedatum |
| `item.datelastupdated` | Datum der letzten Änderung (automatisch gesetzt) |
| `item.reference` | Verknüpfter Referenzbeleg (z. B. Auftragsnummer) |
| `item.account` | Buchungskonto des Belegs |
| `item.group` | Gruppenname |
| `item.grouppath` | Vollständiger Gruppenpfad |
| `item.groupdescription` | Beschreibung der Gruppe |
| `item.addedby` | Benutzername des Erstellers |
| `item.addedbyfull` | Vollständiger Name des Erstellers |

### Beträge, Rabatte & Zahlungseingänge

Felder ohne `f` sind reine Zahlen (z. B. `1.226,30`), Felder mit `f` enthalten die lokale Währung (z. B. `1.226,30 €`).

| Feld | Beschreibung |
|---|---|
| `item.netvalue` / `item.netvaluef` | Nettobetrag nach Rabatt |
| `item.netnodiscvalue` / `item.netnodiscvaluef` | Nettobetrag vor Rabatt (Listenpreis) |
| `item.taxvalue` / `item.taxvaluef` | Umsatzsteuer gesamt |
| `item.grosvalue` / `item.grosvaluef` | Bruttobetrag / Rechnungsbetrag nach Rabatt |
| `item.grosnodiscvalue` / `item.grosnodiscvaluef` | Bruttobetrag vor Rabatt |
| `item.discountvalue` / `item.discountvaluef` | Gesamtrabatt netto |
| `item.discounttax` / `item.discounttaxf` | Auf den Rabatt entfallende Umsatzsteuer |
| `item.discountgrosvaluef` | Gesamtrabatt brutto (formatiert) |
| `item.paidvaluef` | Bereits erhaltene Teilzahlungen (leer ohne Zahlungen) |
| `item.openvaluef` | Noch offener Restbetrag (leer ohne Zahlungen) |

### Zahlungsziel, Bankkonto & Skonto

| Feld | Beschreibung |
|---|---|
| `item.paymentdays` | Zahlungsziel in Tagen (`0` = sofort fällig) |
| `item.paymentduedate` | Berechnetes Fälligkeitsdatum |
| `item.paymentterms` | Fertiger Zahlungstext (z. B. „Zahlbar bis 29.11.2026“ oder „Zahlbar sofort ohne Abzug“) |
| `item.paymentiban` | IBAN des Zielkontos (Kundenkonto oder Standardkonto der Firma) |
| `item.paymentbic` | BIC des Zielkontos |
| `item.paymentbank` | Bankname des Zielkontos |
| `item.paymentaccountname` | Bezeichnung des Zielkontos |
| `item.paymentaccountholder` | Kontoinhaber des Zielkontos (leer: Firmenname, sonst Vor- und Nachname) |
| `item.skontopercent` | Skontosatz in % (leer ohne Skonto) |
| `item.skontodays` | Skontofrist in Tagen |
| `item.skontodate` | Skonto-Stichtag (Belegdatum + Skontotage) |
| `item.skontoamount` | Skontobetrag vom Brutto |
| `item.skontopayamount` | Zu zahlender Betrag nach Abzug von Skonto |

### MwSt.-Aufschlüsselung (§ 14 Abs. 4 Nr. 8 UStG)

Für eine dynamische Tabelle mit **einer Zeile je Steuersatz** (höchster Satz zuerst) werden die Felder `vatgroups.*` in einer Tabellenzeile verwendet:

| Feld | Beschreibung |
|---|---|
| `vatgroups.name` | Name des Steuersatzes (z. B. `MwSt. 19,00 %` oder `Steuerfrei`) |
| `vatgroups.rate` | Steuersatz formatiert (z. B. `19,00 %`) |
| `vatgroups.ratevalue` | Steuersatz als Zahl (z. B. `19`, `7`, `0`) |
| `vatgroups.net` / `vatgroups.netf` | Netto-Summe dieses Steuersatzes |
| `vatgroups.vat` / `vatgroups.vatf` | Steuerbetrag dieses Steuersatzes |
| `vatgroups.gross` / `vatgroups.grossf` | Brutto-Summe dieses Steuersatzes |
| `vatgroups.category` | EN-16931-Steuerkategorie (`S`, `E`, `K`, `AE`, `G`) |
| `vatgroups.note` | Steuerhinweis / Befreiungsgrund dieses Satzes |

Zusätzlich stehen **feste Felder** direkt am Beleg zur Verfügung:

| Feld | Beschreibung |
|---|---|
| `item.vatgroup1.*` … `item.vatgroup3.*` | Dieselben Unterfelder (`name`, `rate`, `ratevalue`, `net`, `netf`, `vat`, `vatf`, `gross`, `grossf`, `category`, `note`) für feste Layouts |
| `item.vatgroupcount` | Anzahl unterschiedlicher Steuersätze im Beleg |
| `item.hasmultipletaxrates` | `true`, wenn mehr als ein Steuersatz vorkommt, sonst `false` |
| `item.taxnotes` | Zusammengefasste gesetzliche Steuerhinweise (Reverse Charge, innergem. Lieferung, Ausfuhr, Kleinunternehmer) |
| `item.tax` | Steuersatz (ältere Vorlagen; bei mehreren Sätzen der niedrigste) |
| `item.taxgroup1`, `item.taxgroupvalue1` … | Ältere Steuersatz-Einzelfelder |
| `item.taxgroups` | Alle Steuersätze als Fließtext (ältere Vorlagen) |

### Gutschrift / Korrektur & Abschlags-/Schlussrechnung

| Feld | Beschreibung |
|---|---|
| `item.correctedinvoice` | Fertiger Bezugstext auf die korrigierte Rechnung (z. B. „Rechnung Nr. RE-2026-0001 vom 04.11.2026“) |
| `item.correctedinvoicenumber` | Nummer der korrigierten Rechnung |
| `item.correctedinvoicedate` | Datum der korrigierten Rechnung |
| `item.finalinvoice` | `true`, wenn Abschlags-/Anzahlungsrechnungen abgezogen wurden |
| `item.deductedinvoices` | Aufstellung der abgezogenen Abschlags-/Anzahlungsrechnungen |
| `item.deductednetf` | Summe der abgezogenen Nettobeträge (formatiert) |
| `item.deductedtaxf` | Summe der abgezogenen Steuerbeträge (formatiert) |

### Außenhandel & Zoll (Export / Handelsrechnung)

| Feld | Beschreibung |
|---|---|
| `item.currency` | ISO-4217-Währungscode (`BT-5`, z. B. `EUR`, `CHF`, `USD`) |
| `item.incoterms` | Incoterms® + benannter Ort (z. B. `DAP Zürich`), aus Beleg- oder Kontakt-Eigenschaft `incoterms` |
| `item.netweight` | Gesamt-Eigenmasse (kg); ohne Beleg-Eigenschaft `netweight` automatisch aus den Produktgewichten summiert |
| `item.grossweight` | Gesamt-Rohmasse (kg), aus Beleg-Eigenschaft `grossweight` |
| `item.packages` | Anzahl / Art der Packstücke, aus Beleg-Eigenschaft `packages` |

---

## 2. Positionstabelle (`xtable1`)

In ODT-Vorlagen wird die Positionstabelle mit dem Tabellennamen **`xtable1`** versehen. Die Spaltenreihenfolge wird im *Vorlagen-Manager* über *Spalten wählen …* (Format-String, z. B. `1,2,4,5,7,6`) festgelegt:

| Spalte | Inhalt |
|---|---|
| **1** | Positionsnummer (`Count`) |
| **2** | Menge (`Quantity`) |
| **3** | Einheit (`Measure`, z. B. `Stk`, `Std`) |
| **4** | Beschreibung (`Description`) |
| **5** | Einzelpreis netto |
| **6** | Gesamtpreis netto (vor Rabatt) |
| **7** | MwSt.-Satz (%) |
| **8** | MwSt.-Betrag |
| **9** | Gesamtpreis brutto |
| **10** | Link / URL der Position |
| **11** | Kurzname (`Cname`) |
| **12** | Rabatt (%) |
| **13** | Gesamtpreis netto nach Rabatt |
| **14** | Zolltarifnr. / HS-Code des verknüpften Produkts |
| **15** | Ursprungsland (ISO 3166 Alpha-2) des verknüpften Produkts |
| **16** | Eigenmasse / Nettogewicht der Position in kg (Stückgewicht × Menge) |

> **Hinweis:** Ist die globale Einstellung `org.openyabs.exportproperty.productsresolved` aktiviert, werden ab Spalte 17 alphabetisch alle Felder des verknüpften Artikels angehängt.

---

## 3. Kontakt (`contact.*` bzw. `item.contact.*`) & Adressen

Im **Kontaktdatenblatt** lautet das Präfix `contact.*`, in **Belegen** `item.contact.*`, in **Bestellungen** `productorder.contact.*` und in **Gesprächsnotizen** `conversation.contact.*`.

| Feld (ohne Präfix) | Beschreibung |
|---|---|
| `cnumber` | Kunden-/Lieferantennummer |
| `title` | Titel (z. B. `Dr.`) |
| `prename` | Vorname |
| `cname` | Nachname (oder Firmenname bei reinen Firmenkontakten) |
| `fullname` | Vorname + Nachname |
| `company` | Firmenname |
| `department` | Abteilung |
| `gender` | Anrede (`Herr` / `Frau`) |
| `intro` | Briefanrede (z. B. `Sehr geehrter Herr` / `Sehr geehrte Frau`) |
| `street` | Straße und Hausnummer |
| `zip` | Postleitzahl |
| `city` | Ort |
| `country` | Land (ausgeschriebener Landesname) |
| `mainphone` | Haupttelefonnummer |
| `workphone` | Telefon geschäftlich |
| `mobilephone` | Mobiltelefon |
| `fax` | Faxnummer |
| `mailaddress` | E-Mail-Adresse |
| `website` | Webseite |
| `taxnumber` | USt-IdNr. des Kunden |
| `eori` | EORI-Nummer des Kunden (Eigenschaft `eori`) |
| `peppolid` | Peppol-ID des Kunden (`BT-49`, Eigenschaft `peppol-id`) |
| `bankaccount` | IBAN / Kontonummer |
| `bankid` | BIC / Bankleitzahl |
| `bankname` | Bankname |
| `bankowner` | Kontoinhaber (leer: Vor- und Nachname, sonst die Firma) |
| `bankcountry` | Land der Bank |
| `bankcurrency` | Währung des Kontakts (ISO 4217, z. B. `EUR`, `CHF`) |
| `payterm` | Zahlungsziel des Kontakts (Tage) |
| `taxrate` | Standard-Steuersatz des Kontakts (%) |
| `taxname` | Name des Standard-Steuersatzes |
| `notes` | Notizen |
| `dateadded` | Anlagedatum |

### Abweichende Adressen

Zusätzliche Adressen eines Kontakts stehen als Unterobjekte mit denselben Adressfeldern (`title`, `prename`, `cname`, `fullname`, `company`, `department`, `gender`, `intro`, `street`, `zip`, `city`, `country`, `taxnumber`) bereit:

| Unterobjekt | Beschreibung |
|---|---|
| `…contact.invoiceaddress.*` (auch `…contact.invoice.*`) | Rechnungsadresse (Fallback: Hauptadresse) |
| `…contact.deliveryaddress.*` (auch `…contact.delivery.*`) | Lieferadresse (z. B. `<item.contact.deliveryaddress.street>`) |
| `…contact.address.*` | Standardadresse |
| `…contact.address0.*`, `…address1.*` … | Alle weiteren Adressen nach Index |

---

## 4. Eigene Firma (`companyinfo.*`) & Vorlagen-Texte (`template.*`)

Die Werte stammen aus *Werkzeuge › Einstellungen › Firmeninformation* (verfügbar in allen Vorlagen):

| Feld | Beschreibung |
|---|---|
| `companyinfo.business` | Firmenname |
| `companyinfo.firstname` | Vorname (Inhaber / Ansprechpartner) |
| `companyinfo.name` | Nachname |
| `companyinfo.street` | Straße und Hausnummer |
| `companyinfo.zip` | Postleitzahl |
| `companyinfo.city` | Ort |
| `companyinfo.country` | Land |
| `companyinfo.phoneprefix` | Telefon-Vorwahl |
| `companyinfo.phone` | Telefonnummer |
| `companyinfo.fax` | Faxnummer |
| `companyinfo.email` | E-Mail-Adresse |
| `companyinfo.account` | IBAN |
| `companyinfo.banknumber` | BIC |
| `companyinfo.bankname` | Bankname |
| `companyinfo.bankowner` | Kontoinhaber (leer: Firmenname, sonst Vor- und Nachname) |
| `companyinfo.vatid` (auch `companyinfo.account1`) | USt-IdNr. der eigenen Firma |
| `companyinfo.taxnumber` | Steuernummer |
| `companyinfo.taxauthority` | Finanzamt |
| `companyinfo.taxmandant` | Steuerberater-Mandantennummer |
| `companyinfo.taxadvsior` | Name des Steuerberaters |
| `companyinfo.taxadvjob` | Berufsbezeichnung des Steuerberaters |
| `companyinfo.payterm` | Standard-Zahlungsziel (Tage) |
| `companyinfo.sepacreditorid` | SEPA-Gläubiger-ID |
| `companyinfo.eori` | EORI-Nummer der eigenen Firma |
| `companyinfo.peppolid` | Peppol-ID der eigenen Firma (`BT-34`) |
| `companyinfo.smallbusinessnote` | Kleinunternehmer-Hinweis (§ 19 UStG; leer wenn nicht aktiviert) |
| `template.<Schlüssel>` | Eigene Vorlagen-Textbausteine aus den Benutzereinstellungen (`template.*`) |

---

## 5. Artikel & Dienstleistungen (`product.*`)

Gilt für **Artikeldatenblatt (5)** und **Leistungsbeschreibung (6)**:

| Feld | Beschreibung |
|---|---|
| `product.cnumber` | Artikel-/Leistungsnummer |
| `product.cname` | Bezeichnung |
| `product.description` | Beschreibung |
| `product.type` | Art (`Produkt` oder `Dienstleistung`) |
| `product.measure` | Einheit (z. B. `Stk`, `Std`) |
| `product.externalnetvalue` | Verkaufspreis netto |
| `product.externalbrutvalue` | Verkaufspreis brutto |
| `product.internalnetvalue` | Einkaufspreis netto |
| `product.tax` / `product.taxpercentvalue` | Steuersatz (%) |
| `product.ean` | EAN / GTIN |
| `product.reference` | Referenz- / Herstellernummer |
| `product.url` | Web-Link |
| `product.stockvalue` | Aktueller Lagerbestand |
| `product.thresholdvalue` | Mindestbestand |
| `product.hscode` | Zolltarifnummer / HS-Code (`BT-158`) |
| `product.origincountry` | Ursprungsland (`BT-159`, ISO 3166 Alpha-2) |
| `product.netweight` | Eigenmasse / Nettogewicht pro Einheit in kg |
| `product.productgroup.cname` | Name der Warengruppe |
| `product.supplier.*` | Alle Kontaktfelder des Standard-Lieferanten |
| `product.manufacturer.*` | Alle Kontaktfelder des Herstellers |

---

## 6. Mahnungen (`reminder.*`), Bestellungen (`productorder.*`) & Gespräche (`conversation.*`)

| Präfix / Feld | Beschreibung |
|---|---|
| `reminder.cnumber`, `reminder.dateadded`, `reminder.description` | Mahnungsnummer, Datum, Text |
| `reminder.extravalue` | Mahngebühr |
| `reminder.stage.cname` | Name der Mahnstufe (z. B. `1. Mahnung`) |
| `reminder.item.*` | Alle Beleg- und Kontaktfelder der gemahnten Rechnung (z. B. `reminder.item.cnumber`, `reminder.item.grosvaluef`, `reminder.item.paymentduedate`, `reminder.item.contact.fullname`) |
| `productorder.*` | Bestellung an Lieferanten: `cnumber`, `cname`, `description`, `status`, `dateadded`, `dateend`, `datetodo`, `netvalue(f)`, `taxvalue(f)`, `grosvalue(f)`, `discountvalue(f)`, `productorder.contact.*`, Tabelle `productorder.xtable1` |
| `conversation.*` | Gesprächsnotiz: `cnumber`, `cname`, `description`, `dateadded`, `conversation.contact.*` |

---

## 7. Journal (`journal.*`)

Gilt für die **Journal-Vorlage (9)** (Tabelle `Journal.xtable1` enthält alle angezeigten Journalzeilen):

| Feld | Beschreibung |
|---|---|
| `journal.datefrom` / `journal.dateto` / `journal.datenow` | Zeitraum von / bis / aktuelles Druckdatum |
| `journal.group` / `journal.childgroups` | Gewählte Gruppen / Untergruppen einbezogen (`true`/`false`) |
| `journal.user` / `journal.accounts` | Benutzerfilter / Kontenfilter |
| `journal.netvalue` / `journal.taxvalue` / `journal.grosvalue` | Belegvolumen netto / Steuer / brutto |
| `journal.revenuevalue` / `journal.revenuetax` / `journal.revenuegrosvalue` | Einnahmen netto / USt. / brutto |
| `journal.expensevalue` / `journal.expensetax` / `journal.expensegrosvalue` | Ausgaben netto / Vorsteuer / brutto |
| `journal.profitvalue` / `journal.profittax` / `journal.profitgrosvalue` | Überschuss netto / USt-Saldo / Überschuss brutto |
| `journal.discountvalue` | Summe Rabatte |
| `journal.openreceivables` / `journal.openpayables` | Offene Forderungen / offene Verbindlichkeiten |
| `journal.openoffers` / `journal.openorders` | Offene Angebote / offene Aufträge |

---

## 8. Kasse & TSE (`pos.*`)

Verfügbar auf Kassenbelegen des integrierten Kassenmoduls ([Kasse und TSE](Kasse-und-TSE)):

| Feld | Beschreibung |
|---|---|
| `pos.time` | Uhrzeit des Kassiervorgangs (`HH:mm`) |
| `pos.seller` | Kassierer / Verkäufer |
| `pos.storno` | Storno-Kennzeichen bei Stornobeleg |
| `pos.register.serial` | Seriennummer / Client-ID der Kasse |
| `pos.tse.note` / `pos.tse.failed` | TSE-Hinweis bzw. Ausfallvermerk |
| `pos.tse.transaction` / `pos.tse.counter` | TSE-Transaktionsnummer / Signaturzähler |
| `pos.tse.start` / `pos.tse.end` | Beginn und Ende des Vorgangs |
| `pos.tse.serial` / `pos.tse.algorithm` | TSE-Seriennummer / Signaturalgorithmus |
| `pos.tse.signature` / `pos.tse.processdata` | Prüfwert (Signatur) / Prozessdaten |
| `pos.tse.qrdata` | Inhalt des TSE-QR-Codes (wird automatisch für `TSEQRCode.img` verwendet) |

---

## 9. Bild-Platzhalter (QR-Code & Barcode)

Der Name wird in LibreOffice Writer unter *Bild › Eigenschaften › Zusätze › Name* eingetragen:

| Bildname | Beschreibung |
|---|---|
| `QRCode.img` | EPC-QR-Code (GiroCode) zur Überweisung auf Rechnungen ([QR-Code](QR-Code)) |
| `Barcode.img` (oder `Code39.img`) | Code-39-Barcode der Dokumentnummer (`cnumber`) mit Klartext darunter |
| `TSEQRCode.img` | TSE-QR-Code nach KassenSichV auf Kassenbelegen ([Kasse und TSE](Kasse-und-TSE)) |

---

## 10. Eigene Felder (Eigenschaften & Skripte) und Plugins

- **Eigene Felder:** Jede am Datensatz oder im *Skriptmanager* angelegte Eigenschaft `NAME` steht als `<item.property.NAME>`, `<contact.property.NAME>`, `<item.contact.property.NAME>` bzw. `<product.property.NAME>` zur Verfügung – Details unter [Vorlagen](Vorlagen#eigene-vorlagenfelder-eigenschaften) und [Skripte](Skripte).
- **Offizielle Plugins** stellen bei Aktivierung eigene Platzhalter bereit:
  - [Handwerker-Plugin](Handwerker-Plugin) (`hw.*` – Baustelle, § 35a EStG, § 13b/§ 48b, Sicherheitseinbehalt)
  - [Heilpraktiker-Plugin](Heilpraktiker-Plugin) (`hp.*` – Diagnose, ICD-10, Behandlungsdaten, § 4 Nr. 14 UStG)
  - [Vereinsverwaltung-Plugin](Vereinsverwaltung-Plugin) (`verein.*` – Mitgliedsdaten, 4 Sphären, Zuwendungsbestätigung)
  - [Kfz-Werkstatt-Plugin](Kfz-Werkstatt-Plugin) (`ws.*` – Fahrzeug, Kennzeichen, FIN, Kilometerstand, HU/AU)
