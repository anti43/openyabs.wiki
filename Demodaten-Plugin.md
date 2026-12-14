# Demodaten-Plugin

English: [Demo data plugin (EN)](Demo-data-plugin-(EN))

Das Plugin **Demodaten** (`demodaten.jar`) füllt eine leere YaBS-Datenbank mit realistischen Beispieldaten. Damit lässt sich YaBS ausprobieren, ohne erst eigene Kunden und Artikel anzulegen. Es eignet sich auch für Schulungen, Screenshots und Videos; das Demovideo auf der [Webseite](https://anti43.github.io/openyabs/#demo) wurde damit erstellt.

> **Nur in einer Test- oder Demodatenbank verwenden.** Die Daten werden in die aktuell geöffnete Datenbank geschrieben und lassen sich nicht automatisch wieder entfernen. Eine eigene Demodatenbank legt man über den Datenbank-Assistenten an (siehe [Datenbank](Datenbank)).

## Bedienung

1. Plugin installieren: **Einstellungen › Plugins › Java-Plugin importieren…** und `demodaten.jar` wählen (enthalten im Release-Asset `openyabs-plugins-<version>.zip`).
2. Im Menü **Plugins** den Befehl **Demodaten anlegen** aufrufen und die Rückfrage bestätigen.
3. Nach wenigen Sekunden öffnet sich die Beispielrechnung an die Muster GmbH.

Sind die Demodaten in der Datenbank schon vorhanden (erkannt am Artikel `ART-1001`), fragt das Plugin vor dem erneuten Anlegen nach.

Die Sprache der Daten (Texte, Artikelbezeichnungen, Mailvorlage) richtet sich nach der eingestellten YaBS-Sprache, also Deutsch oder Englisch.

## Was angelegt wird

| Bereich | Inhalt |
| --- | --- |
| Firmendaten | Nordlicht Messtechnik GmbH, Hamburg, mit Steuernummer, IBAN und BIC. Wird **nur** gesetzt, wenn noch keine Firmendaten eingetragen sind. |
| Kunden | Muster GmbH (Berlin), Helvetia Precision AG (Zürich), Alpen Metallbau GmbH (München), Stadtwerke Lüneburg und Brauhaus Elbtal GmbH (Dresden). Die Muster GmbH erhält Rechnungen per E-Mail als **ZUGFeRD-E-Rechnung** (siehe [E-Rechnung](E-Rechnung)). |
| Lieferant | Elektro Großhandel Nord, Hamburg |
| Artikel | Industrie-Sensor Pro X2, Druckerpatrone schwarz XL und die Dienstleistung Beratung & Inbetriebnahme, jeweils mit **Produktbild**, Einkaufs- und Verkaufspreis, EAN und Lieferant |
| Rechnungen | Je eine bezahlte Rechnung pro Monat über die letzten elf Monate sowie drei aktuelle Rechnungen; das Journal zeigt damit gleich einen Jahresverlauf |
| Angebot | Ein offenes Angebot an die Muster GmbH |
| Ausgaben | Monatliche Lagermiete sowie Büromaterial, Kalibrierung und Fachliteratur |
| Mailvorlage | „Ihre Rechnung [item.cnumber]“ mit Hinweis auf die ZUGFeRD-E-Rechnung |

Alle Datumsangaben werden relativ zum heutigen Tag erzeugt, sodass die Daten immer aktuell wirken.

Siehe auch: [Plugins (Übersicht)](Plugins)
