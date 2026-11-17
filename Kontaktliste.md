# Kontaktliste

Die Kontaktliste zeigt alle Kontakte (Kunden, Lieferanten, Hersteller) in einer Tabelle. Kontakte lassen sich dort filtern, exportieren, direkt bearbeiten und auf fehlende Daten für E-Rechnungen prüfen.

*English: [Contact-list-(EN)](Contact-list-(EN))*

## Aufbau

- **Suche** (Karte oben): Suchtext, Auswahl der Kontaktarten, *Filter* / *Löschen*. Ganz rechts die grünen Schaltflächen zum Anlegen: **Kunde**, **Lieferant**, **Hersteller**.
- **Tabelle**: Die Spalten nutzen die volle Breite; reicht der Platz nicht, wird waagerecht gescrollt. Geänderte Spaltenbreiten bleiben gespeichert. Ein Klick auf einen Spaltenkopf sortiert.
- **Unter der Tabelle**: links der **Export** (Drucker, VCF, CSV, XML), rechts der Umschalter **Bearbeitungsmodus**.

## Spalten

| Spalte | Bedeutung |
|---|---|
| Kundennummer | Nummer des Kontakts (früher „ID"). Die interne ID wird nicht mehr angezeigt. |
| Land | Land des Kontakts |
| USt-IdNr./Steuernr. | Feld *UST-ID* des Kontakts |
| IBAN | Bankverbindung des Kontakts |
| Zahlt auf Ihr Konto | Ihr Konto, auf das dieser Kontakt überweist. Erscheint in den Vorlagen (`item.paymentiban`, `item.paymentbic`, `item.paymentbank`, `item.paymentaccountname`) und in E-Rechnungen. *Standard* = Konto der Firmeninformation. |
| Steuersatz | Steuersatz des Kontakts, für die Vorlagen: Felder `taxrate` (z. B. `19`) und `taxname` des Kontakts. Belege rechnen wie bisher mit dem Steuersatz ihrer Positionen. |
| E-Rechnung gültig | Ergebnis der Prüfung: **ja**, **prüfen** oder **nein**. Nach dieser Spalte sortieren, um unvollständige Kontakte zu finden; der Tooltip nennt den Grund. |

*Zahlt auf Ihr Konto* und *Steuersatz* können auch im Kontakt selbst eingestellt werden (Karte *Konditionen*).

## Bearbeitungsmodus

Mit dem Umschalter **Bearbeitungsmodus** (unten rechts) werden die Kontakte direkt in der Tabelle geändert:

- Doppelklick auf eine Zelle, Wert ändern, Enter. **Jede Änderung wird sofort gespeichert.**
- Land, *Zahlt auf Ihr Konto* und Steuersatz werden aus einer Liste gewählt.
- Die Kundennummer kann nur im Kontakt selbst geändert werden.
- Solange der Modus aktiv ist, öffnet ein Doppelklick den Kontakt nicht; dazu den Modus wieder ausschalten.

## Prüfung für E-Rechnungen

Im Bearbeitungsmodus sind Zeilen farbig hinterlegt, wenn Daten für eine [E-Rechnung](E-Rechnung) fehlen oder fehlerhaft sind. Die betroffene Zelle ist kräftiger gefärbt, der Tooltip nennt den Grund.

| Farbe | Spalte „E-Rechnung gültig" | Grund |
|---|---|---|
| rot | nein | Name/Firma, Straße, PLZ, Ort oder E-Mail fehlen; Land unbekannt; IBAN ungültig |
| gelb | prüfen | Im Feld USt-IdNr. steht keine gültige USt-IdNr. (z. B. eine Steuernummer – sie wird in der E-Rechnung weggelassen); Kontakt im Ausland (anderes Land als in der Firmeninformation) ohne gültige USt-IdNr. |

Geprüft werden die Hauptdaten des Kontakts, nicht eine abweichende Rechnungsadresse.
