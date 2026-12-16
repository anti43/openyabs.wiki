# Lager

English: [Warehouse (EN)](Warehouse-(EN)) · Übersicht: [Dokumentation (DE)](Openyabs-Dokumentation-(DE))

Das **Lager** ist die Lagerverwaltung von YaBS: Bestand je Artikel und je **Lagerort** (Lager, Bus 1, Bus 2 …), Zu- und Abgänge per Barcode-Scanner oder Tastatur und der **Verlauf jeder Änderung**: welcher Artikel, wie viel, wer, wann und für welchen Auftrag. Geöffnet wird es in der Navigation unter **Artikel › Lagerverwaltung**.

![Lager: Kennzahlen, Buchungsformular, Bestand je Lagerort und Details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-stock-de.png)

## Ohne Umstellung

- Der Lagerbestand eines Artikels bleibt, wo er immer war: im Artikel (*Lagerbestand*). Bestehender Bestand muss nicht übernommen werden.
- Es gibt immer einen **Hauptlagerort** (anfangs *Hauptlager*, umbenennbar). Dort liegt aller Bestand, der an keinem anderen Lagerort ist.
- **Jede Änderung** des Bestands wird als Buchung des Hauptlagers festgehalten, auch ohne das Lager: Positionen mit Artikelbezug auf Rechnungen (*Entnahme*, mit dem Beleg, abgerechnet; siehe *Bestand abbuchen durch*), die Lagerverwaltung (*Zugang*, *Entnahme*, Inventur als *Korrektur*) und das Bearbeiten des Artikels (*Korrektur*).
- **Mit einem Lagerort** ist das Lager eine Bestandsliste mit Verlauf: keine Lagerort-Spalten, keine Umbuchung. Lagerorte und Umbuchungen erscheinen, sobald unter **Lagerorte ▾** ein zweiter angelegt wird.

![Lager mit einem Lagerort](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-single-de.png)

## Die Ansicht

- **Kacheln** oben: Artikel am Lager, *Unter Mindestbestand*, *Material nicht abgerechnet* und *Buchungen heute*. Ein Klick filtert die Liste.
- **Neue Buchung** (rechts, neben der Liste): *Entnahme*, *Zugang* oder *Umbuchung* (Alt+1/2/3). Der Artikel wird über Nummer, EAN, Herstellernummer oder Namen gefunden, beim Tippen erscheinen Vorschläge mit Bestand. Optional Auftrag oder Kunde: die Vorschläge zeigen die Belege, Aufträge zuerst.
- **Scan-Modus**: Ein Scan (Code + Enter) bucht sofort die eingestellte Menge. Ausgeschaltet springt Enter zur Menge.
- Wird mehr entnommen als am Lagerort liegt, fragt YaBS nach. Die letzte Buchung lässt sich mit **Rückgängig** zurücknehmen.
- Eine Buchung schaltet beim Artikel **Lagerbestand führen** ein; Mindestbestand und Warnung beim Erreichen gelten wie in der Artikelliste.
- **Ein Klick** auf eine Zeile füllt die *Neue Buchung* mit Artikel und Lagerort (die Art der Buchung bleibt) und zeigt darunter, in derselben Karte, die **Details**: Bestand je Lagerort, letzte Buchungen und die Aktionen (Artikel oder Beleg öffnen, Buchungen anzeigen, erneut buchen, stornieren und **Erstellen ▾**: neues Angebot, neuer Auftrag oder neue Rechnung mit dem Artikel).
- **Doppelklick** öffnet den Artikel (in den Buchungen den Beleg).
- **Bestand**: je Artikel eine Zeile, je Lagerort eine Spalte, *Gesamt* und *Mindestbestand*; Artikel unter dem Mindestbestand sind rot hinterlegt.
- **Buchungen**: Filter *Zugang*, *Entnahme*, *Umbuchung*, *Korrektur* und *Nicht abgerechnet*, Suche, Filter nach Lagerort. Rechtsklick zeigt die Aktionen.
- **Verkaufsstatistik** (oben rechts): Verkäufe je Artikel und Abgleich mit dem Lager, siehe [Verkaufsstatistik](Verkaufsstatistik).
- **Export**: die Liste wie angezeigt als CSV-Datei.
- **Lagerorte ▾**: anlegen, umbenennen, löschen (nicht den Hauptlagerort, nur ohne Buchungen) und **Lager beim Start von YaBS öffnen** (Benutzereinstellung, aus).
- **Inventur & Listen** öffnet die bisherige Lagerverwaltung: viele Artikel auf einmal buchen (Liste, CSV), Inventur mit Export.
- Tastatur: F2 Artikel, Strg+F Suche, Strg+Enter buchen, F5 aktualisieren.

![Entnahme für einen Auftrag](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-order-de.png)

## Bestand abbuchen durch

Beim Einrichten einer neuen Datenbank fragt der Startassistent danach (Seite *Ihr Unternehmen*), später unter **Lagerorte ▾ › Bestand abbuchen durch**. Festgelegt wird für alle Benutzer, welche Belege mit ihren Artikelpositionen den Bestand abbuchen:

- **Rechnungen** (Vorgabe): jede neue Position mit Artikelbezug auf einer Rechnung bucht ab. Angebote, Aufträge und Gutschriften buchen nichts ab, eine Rechnung aus einem Angebot bucht also nur einmal ab.
- **Aufträge (Lieferscheine)**: für Betriebe, die mit dem Auftrag ausliefern. Dann bucht der Auftrag ab und die Rechnung daraus nicht mehr.
- **Manuell (beim Bereitstellen der Lieferung)**: kein Beleg bucht ab. Die Ware wird im Lager abgebucht, wenn die Lieferung zusammengestellt wird (*Entnahme* oder *Material buchen …* für den Beleg).

**Produktbestellungen** (Bestellungen beim Lieferanten) verändern den Bestand nicht mehr; bisher haben sie ihn fälschlich verringert. Gelieferte Ware wird im Lager als *Zugang* gebucht.

Abgebucht wird beim Anlegen einer Position. Wird die Menge einer gespeicherten Position später geändert oder die Position gelöscht, ändert sich der Bestand nicht: dann im Lager korrigieren. Material, das über das Lager für einen Auftrag gebucht und auf die Rechnung übernommen wird, bucht kein zweites Mal ab.

## Bestand und Mindestbestand bearbeiten

**✎ Bearbeiten** (über der Bestandsliste) schaltet den Bearbeitungsmodus ein: die Zellen *Bestand je Lagerort* (mit einem Lagerort: *Gesamt*) und *Mindestbestand* sind blau hinterlegt. Doppelklick oder einfach lostippen, **Enter** speichert, Esc bricht ab; *1,5* und *1.5* gehen beide.

- Ein neuer Bestand wird als **Korrektur** gebucht (Notiz *Bestand bearbeitet*): die Differenz zum alten Bestand steht in den Buchungen, mit Benutzer und Datum. So bleibt jede Inventur nachvollziehbar.
- Ein leerer Mindestbestand ist 0: keine Warnung.

![Bearbeitungsmodus](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-edit-de.png)

## Mehrere Artikel auf einmal

- **Mehrere Zeilen wählen** (Strg+Klick, Umschalt+Klick): rechts erscheint *n Artikel ausgewählt* mit den Aktionen für alle; ebenso im Rechtsklick-Menü.
- **Erstellen ▾** übernimmt alle ausgewählten Artikel als Positionen in ein neues Angebot, einen neuen Auftrag, eine neue Rechnung oder unter *In geöffneten Beleg* in einen Beleg, der gerade offen ist (danach prüfen und speichern). Das gilt auch auf der Artikelseite.
- **Entnehmen …** bucht alle ausgewählten Artikel in einem Schritt aus (siehe unten).

![Mehrere Artikel ausgewählt](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-multi-de.png)

## Material für einen Auftrag buchen

Der Dialog **Material buchen** bucht mehrere Artikel auf einmal aus dem Lager, für einen Beleg oder ohne. Er öffnet sich

- im Beleg über **Erstellen ▾ › Material aus dem Lager buchen …**,
- im Handwerker-Plugin über **Mehr ▾ › Material für diesen Auftrag buchen …** und in den Stundenzetteln über **Material buchen …**,
- im Lager über **Entnehmen …** mit den ausgewählten Artikeln.

Oben steht der Beleg (aus dem Beleg heraus vorbelegt, sonst Auftragsnummer oder Kunde suchen; leer = nur vom Bestand abbuchen) und eine Notiz. Darunter die Artikel: suchen oder scannen (jeder Scan zählt 1 dazu), Menge und – bei mehreren Lagerorten – Lagerort in der Liste ändern, mit **Entfernen** oder Entf herausnehmen. Ist weniger auf Lager als entnommen wird, fragt YaBS einmal für alle nach. Mit **Danach als Positionen in diesen Beleg übernehmen** landet das Material (und früher gebuchtes, noch nicht abgerechnetes) gleich im Beleg; sonst später über *Material aus dem Lager übernehmen*.

![Material für einen Auftrag buchen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-material-de.png)

## Material abrechnen

Den Auftrag oder die daraus erstellte Rechnung öffnen und **Erstellen ▾ › Material aus dem Lager übernehmen** wählen. Alle noch nicht abgerechneten Entnahmen für den Auftrag werden als Positionen übernommen (Artikelpreis, Steuersatz und Einheit) und als abgerechnet markiert. Die Positionen sind nicht mit dem Artikel verknüpft, damit die Rechnung den Bestand nicht ein zweites Mal abbucht.

Mit dem [Handwerker-Plugin](Handwerker-Plugin) steht das offene Material zusätzlich im Banner des Belegs und in den Stundenzetteln.

![Buchungen mit Details](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/warehouse-moves-de.png)

## Tabellen

`warehouselocations` (Lagerorte; der mit der kleinsten ID ist der Hauptlagerort) und `warehousemoves` (Buchungen: Artikel, Lagerort, Menge mit Vorzeichen, Art `IN`/`OUT`/`TRANSFER`/`CORRECTION`, Beleg, Benutzer, Datum, Notiz, abgerechnet; Umbuchungen verweisen über `pairids` aufeinander). Der Bestand eines Lagerorts ist die Summe seiner Buchungen, der des Hauptlagerorts der Lagerbestand des Artikels abzüglich der anderen Lagerorte. Datenbankversion 1.1996.
