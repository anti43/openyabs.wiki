# Verkaufsstatistik

English: [Sales statistics (EN)](Sales-statistics-(EN)) · Übersicht: [Dokumentation (DE)](Openyabs-Dokumentation-(DE))

Die **Verkaufsstatistik** zeigt je Artikel, was in einem Zeitraum verkauft wurde, und gleicht es mit dem [Lager](Lager) ab: wurde das Verkaufte auch vom Lager abgebucht? So fallen bei der **Inventur** Abweichungen auf, bevor gezählt wird. Geöffnet wird sie in der Navigation unter **Artikel › Verkäufe** oder im Lager über **Verkaufsstatistik**.

![Verkaufsstatistik](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/sales-statistics-de.png)

## Was gezählt wird

- **Verkauft**: die Menge der Positionen mit Artikelbezug auf **Rechnungen** minus **Gutschriften**, nach Belegdatum. Stornierte Belege zählen nicht (wie im Journal).
- **Umsatz netto**: die Positionen nach Positionsrabatt, Gutschriften abgezogen.
- **Rechnungen**, **Kunden**, **Letzter Verkauf** je Artikel.
- Aus dem Lager, nach Buchungsdatum: **Abgang Verkauf** (durch die Belege, die laut [Einstellung](Lager#bestand-abbuchen-durch) abbuchen, und Material, das auf eine Rechnung übernommen wurde; bei *Manuell* jede Entnahme für einen Beleg), **Abgang andere Belege** (für andere Belege), **Abgang manuell** (ohne Beleg), **Zugang**, **Korrekturen** (Inventur, Bearbeiten) und **Bestand jetzt**.
- **Differenz** = verkauft minus Abgang Verkauf. Über 0: verkauft, aber nicht abgebucht, der Bestand im System ist zu hoch. Unter 0: mehr abgebucht als verkauft.

Lagerbuchungen gibt es erst, seit das Lager in YaBS ist. Verkäufe vor der ersten Lagerbuchung werden deshalb mitgezählt, aber nicht abgeglichen (Hinweis unten rechts).

## Abgleich

Die Spalte **Abgleich** und die Filter oben:

- **Negativer Bestand**: der Bestand ist unter null. Zählen und im Lager über **✎ Bearbeiten** korrigieren.
- **Verkauft ≠ abgebucht**: die Menge auf Rechnungen weicht von der abgebuchten ab, z.B. weil der Artikel erst nachträglich auf *Lagerbestand führen* gestellt wurde oder eine Gutschrift keine Ware zurückgebracht hat.
- **Abgang durch andere Belege**: für Belege, die laut Einstellung nicht abbuchen, wurde Bestand abgebucht, z.B. für ein Angebot. Wird daraus eine Rechnung, ist die Ware doppelt abgebucht.
- **Inventurdifferenz**: der Bestand wurde von Hand korrigiert: Schwund, Bruch oder Buchungsfehler.
- **Ohne Lagerführung**: verkauft, aber der Artikel wird nicht im Lager geführt (kein Fehler).

**Zu prüfen** zeigt alle Artikel mit Negativem Bestand, Abweichung, Abgang durch andere Belege oder Inventurdifferenz. Doppelklick öffnet den Artikel, **Export** speichert die Liste als CSV-Datei.

## Zeitraum

Dieser Monat, letzter Monat, dieses Jahr (Vorgabe), letztes Jahr, letzte 12 Monate oder seit der ersten Lagerbuchung.
