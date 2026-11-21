*English: [Cancelling an invoice](Cancelling-an-invoice-(EN))* · Siehe auch: [GoBD-Plugin](GoBD-Plugin), [Ist YaBS GoBD-konforme Software?](Ist-Yabs-GoBD-konforme-Software)

# Rechnung zurückziehen oder stornieren

Typischer Fall: Die Rechnung ist geschrieben, das PDF erzeugt – und vor dem Versand fällt auf, dass eine Position fehlt oder zu viel berechnet wurde. Diese Seite beschreibt den rechtlich sauberen Weg und wie er in YaBS geht.

> Diese Seite ersetzt keine steuerliche oder rechtliche Beratung. Im Zweifel den Steuerberater fragen.

## Rechtlicher Rahmen (Deutschland)

* **Rechnungsnummer:** Nach § 14 Abs. 4 Nr. 4 UStG kennzeichnet die Nummer eine Rechnung **einmalig**. Eine vergebene Nummer wird nicht ein zweites Mal verwendet, auch nicht für die korrigierte Rechnung.
* **Unveränderbarkeit und Nachvollziehbarkeit (GoBD, § 146 Abs. 4 AO):** Ein abgeschlossener Beleg wird nicht einfach geändert oder gelöscht. Lücken in den Nummern müssen erklärbar sein. Die Korrektur geschieht über einen neuen Beleg, der auf den alten verweist.
* **Noch nicht versendet:** Hat der Kunde die Rechnung nie erhalten, ist sie umsatzsteuerlich nicht „in der Welt“ – ein zu hoher Steuerausweis (§ 14c UStG) entsteht nicht. Trotzdem bleibt die Nummer vergeben; das Storno dokumentiert, warum es zu dieser Nummer keine gültige Rechnung gibt.
* **Schon versendet:** Stornorechnung (mit Nummer und Datum der Originalrechnung) an den Kunden schicken und eine neue Rechnung ausstellen – oder eine Rechnungskorrektur bzw. Gutschrift über die Differenz.

**Kurz:** Solange die Rechnung ein Entwurf ist, einfach korrigieren. Ist sie abgeschlossen, **stornieren statt löschen**, Original und Storno aufbewahren, eine **neue Rechnung mit neuer Nummer** erstellen und nur diese versenden.

## Mit dem GoBD-Plugin

### Das PDF schreibt die Rechnung bereits fest

Mit der Standardeinstellung *Rechnungen beim Export automatisch festschreiben* (*Einstellungen › Plugins › GoBD-Konformitaet*) wird eine Rechnung **in dem Moment festgeschrieben, in dem PDF, ZUGFeRD oder XRechnung erzeugt werden** – unabhängig davon, ob sie versendet wird. Danach

* sind Kunde, Nummer, Datum, Beschreibung und Positionen gesperrt,
* lassen sich Beleg und Positionen weder löschen noch in den Papierkorb verschieben,
* öffnen Drucken, PDF und Vorschau die archivierte Datei, statt eine neue zu erzeugen,
* ist das manuelle Setzen des Status „Storniert“ gesperrt (Hinweis auf die Stornorechnung).

Die Ansicht zeigt dann `GoBD FESTGESCHRIEBEN`. Eine Rechnung ohne endgültige Nummer (leer, `ENTWURF…`, `DRAFT…`) erhält beim Festschreiben die nächste Nummer – ein Entwurfsname schützt also nicht vor der Festschreibung beim Export.

### Stornieren

1. Die Rechnung öffnen und im Banner **„Stornorechnung erstellen“** wählen – oder *Plugins › GoBD: 2. Beleg stornieren (Stornorechnung)* und die Rechnung auswählen.
2. YaBS erstellt die Stornorechnung:
   * eine Gutschrift mit denselben Positionen und Beträgen (positiv; die Belegart mindert),
   * mit einer Nummer aus dem eigenen Nummernformat **Stornorechnung** (*Systemsteuerung › Formate*, ohne eigenes Format `ST-JJJJ-NNNNN`),
   * mit der Beschreibung „Stornorechnung zu Rechnung Nr. …“ und dem Bezug auf die Originalrechnung – auf dem Beleg (`<item.correctedinvoice>`) und in der E-Rechnung (Typ 381, BT-25/BT-26),
   * selbst festgeschrieben und archiviert.
3. Die Originalrechnung erhält den Status **Storniert** (`GoBD STORNIERT`); der Vorgang steht im Audit-Log (`CANCELLED`).
4. Eine **neue Rechnung** anlegen – z. B. die alte kopieren –, korrigieren und versenden. Sie erhält die nächste freie Nummer.

War die alte Rechnung nie beim Kunden, muss die Stornorechnung nicht versendet werden; sie bleibt als Nachweis im Archiv.

### Künftig: erst prüfen, dann festschreiben

Wer das PDF vor dem Versand noch prüfen möchte, schaltet *Rechnungen beim Export automatisch festschreiben* aus. Dann bleibt die Rechnung nach dem Export ein Entwurf (`GoBD: Entwurf (offen)`) und wird erst über **„Jetzt GoBD-festschreiben“** im Banner oder *Plugins › GoBD: 1. Beleg festschreiben* gesperrt – am besten direkt vor dem Versand. Wichtig: dann das Festschreiben vor dem Versand nicht vergessen.

## Ohne GoBD-Plugin

YaBS sperrt die Rechnung nicht; technisch lässt sie sich weiter bearbeiten. Rechtlich gilt trotzdem dasselbe. Der saubere Weg von Hand:

1. Das erzeugte PDF aufbewahren (nicht löschen).
2. In der Rechnung *Erstellen › Gutschrift erzeugen* wählen: Die Gutschrift übernimmt Kunde und Positionen; im Feld **Korrigierte Rechnung** die Originalrechnung wählen (Nummer und Datum stehen dann auf der Gutschrift und in der E-Rechnung, BT-25/BT-26) und in der Beschreibung z. B. „Stornorechnung zu Rechnung Nr. … vom …“ vermerken.
3. Den Status der Originalrechnung auf **Storniert** setzen.
4. Eine neue Rechnung mit neuer Nummer erstellen und versenden.

Löschen ist kein Ersatz: Beim Löschen einer ausgestellten Rechnung (abgeschlossen, bezahlt, storniert, gedruckt/exportiert oder mit Zahlung) weist YaBS darauf hin und empfiehlt eine Gutschrift. Die Nummer einer gelöschten Rechnung wird nicht erneut vergeben, ausgestellte Rechnungen bleiben 8 Jahre im Papierkorb.
