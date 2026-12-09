*English: [Short-term employment – step by step](Short-term-employment-step-by-step-(EN))*

# Kurzfristige Beschäftigung – Schritt für Schritt

Diese Seite zeigt den Arbeitsablauf mit dem Plugin [Kurzfristige Beschäftigung](Kurzfristige-Beschaeftigung-Plugin) anhand von Bildern: vom Einrichten über das Einstellen einer Aushilfe und die Monatsabrechnung bis zum Monats- und Jahresabschluss. Regeln, Prüfungen, Rechengrößen und Vorlagen beschreibt die [Hauptseite des Plugins](Kurzfristige-Beschaeftigung-Plugin).

Die Bilder zeigen Beispieldaten (Café Sonnenschein GmbH, drei Aushilfen im November 2026). Namen, Nummern und Beträge sind erfunden.

**Inhalt**

1. [Die Arbeitsoberfläche](#1-die-arbeitsoberfläche)
2. [Einrichten](#2-einrichten)
3. [Aushilfe einstellen](#3-aushilfe-einstellen)
4. [Stammdaten und Verträge ändern](#4-stammdaten-und-verträge-ändern)
5. [Arbeitszeiten erfassen](#5-arbeitszeiten-erfassen)
6. [Monat abrechnen](#6-monat-abrechnen)
7. [Monatsabschluss: Meldungen, ELSTER, DATEV, SEPA](#7-monatsabschluss-meldungen-elster-datev-sepa)
8. [Entgeltunterlagen](#8-entgeltunterlagen)
9. [Jahresabschluss](#9-jahresabschluss)
10. [Rechengrößen](#10-rechengrößen)
11. [Der Monat im Überblick](#11-der-monat-im-überblick)

---

## 1. Die Arbeitsoberfläche

Der Befehl *Kurzfristige Beschäftigung* öffnet die Arbeitsoberfläche.

![Arbeitsoberfläche: Kopfbereich mit Kennzahlen und Knöpfen, darunter der Reiter Beschäftigte](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-uebersicht.png)

- **Kopfbereich:** Name des Arbeitgebers und der Abrechnungsmonat (bis zum 14. des Monats der Vormonat, ab dem 15. der laufende Monat).
- **Knöpfe rechts:** *Einstellungen* sowie die Assistenten *Jahresabschluss*, *Monatsabschluss* und *Aushilfe einstellen*. Der blaue Hauptknopf *Monat abrechnen …* startet die Abrechnung und ist auch mit **Umschalt+Enter** erreichbar.
- **Vier Kennzahlen:**
  - **Beschäftigte:** aktive Personen und wie viele davon im Monat einen Vertrag haben.
  - **Abrechnungen:** festgeschriebene von allen fälligen Abrechnungen; offene sind orange.
  - **Auszahlung:** Summe der Nettolöhne und die Arbeitgeberkosten.
  - **Nächste Frist:** die nächste Lohnsteuer-Anmeldung (10. des Folgemonats), der nächste Beitragsnachweis (fünftletzter Bankarbeitstag) oder im Februar die UV-Jahresmeldung. Ab drei Tagen vorher ist sie orange.
- **Hinweisleiste:** Fehlen Arbeitgeberdaten oder die Betriebsnummer, erscheint darüber ein orangefarbener Hinweis.
- **Reiter:** *Beschäftigte*, *Arbeitszeiten*, *Abrechnungen*, *Entgeltunterlagen* und *Rechengrößen*.
- **Tabellen:**
  - Knöpfe über einer Tabelle sind erst aktiv, wenn eine Zeile gewählt ist.
  - Ein Doppelklick öffnet den Eintrag.
  - Die Spalte *Zustand* ist farbig: grün für aktiv, festgeschrieben oder vollständig, orange für Entwurf oder offen.

Solange noch nichts erfasst ist, zeigt jeder Reiter, was als Nächstes zu tun ist:

![Leere Arbeitsoberfläche mit dem Hinweis „Noch keine Beschäftigten“ und dem Knopf „Aushilfe einstellen“](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-leer.png)

## 2. Einrichten

Öffnen Sie *Einstellungen* in der Arbeitsoberfläche oder *Einstellungen › Plugins › Kurzfristige Beschäftigung*. Die Angaben erscheinen in Abrechnungen, Meldehilfen und Exporten.

![Einstellungen mit den Karten Vorlagen, Arbeitgeber, Pauschale Kirchensteuer, Berufsgenossenschaft, Auszahlungskonto und Konten](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellungen.png)

| Karte | Inhalt |
| :--- | :--- |
| Vorlagen | *Vorlagen exportieren …* kopiert die eingebauten Vorlagen in den Plugin-Ordner `vorlagen`. Dort geänderte Dateien ersetzen die eingebauten (siehe [Vorlagen](Kurzfristige-Beschaeftigung-Plugin#vorlagen)). |
| Arbeitgeber | Name und Anschrift (vorbelegt aus den YaBS-Firmendaten), **Betriebsnummer**, Steuernummer, Finanzamt, Zahl der Beschäftigten (für die Umlage U1), Privathaushalt. |
| Pauschale Kirchensteuer | Vereinfachtes Verfahren (pauschal für alle) oder Nachweisverfahren, dazu der pauschale Satz Ihres Bundeslands. |
| Berufsgenossenschaft | Betriebsnummer der BG, Mitglieds- bzw. Unternehmernummer und der Beitragsfuß für die Schätzung. Diese Angaben braucht der Jahresabschluss für UV-Jahresmeldung und Lohnnachweis. |
| Auszahlungskonto | Konto für die SEPA-Überweisungsdatei, vorbelegt mit dem ersten Bankkonto aus den YaBS-Firmendaten. |
| Konten für den DATEV-Export | SKR03 oder SKR04 sowie die Konten für Aushilfslöhne, pauschale Steuern, Umlagen und die Verbindlichkeiten. |

Mit **Speichern** (unten rechts) werden die Angaben übernommen.

## 3. Aushilfe einstellen

*Aushilfe einstellen …* führt in fünf Schritten durch die Einstellung. Die Leiste oben zeigt, wo Sie stehen; erledigte Schritte tragen ein ✓. Mit *Weiter →* geht es vor, mit *← Zurück* zurück, *Abbrechen* verwirft alles. Fehlende Pflichtangaben stehen rot neben *Abbrechen*, der Assistent geht dann nicht weiter.

**Schritt 1 – Person.** Stammdaten wie im Personalfragebogen. Steuer-ID, Versicherungsnummer und IBAN werden auf gültige Prüfziffern geprüft. Graue Texte im leeren Feld zeigen das erwartete Format (z. B. *TT.MM.JJJJ*).

![Assistent Aushilfe einstellen, Schritt 1 Person](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-1-person.png)

**Schritt 2 – Status.** Der Status während der Beschäftigung (Schüler/in, Student/in, Rentner/in, Hausfrau/-mann …) entscheidet über die Prüfung der Berufsmäßigkeit. Unter dem Feld steht, welcher Nachweis zu archivieren ist. Weiter folgen Krankenversicherung (Pflichtangabe in der Anmeldung), Kirchensteuer und **Vorbeschäftigungen** im selben Kalenderjahr bei anderen Arbeitgebern. Diese zählen zur Grenze von 70 Arbeitstagen bzw. drei Monaten mit.

![Schritt 2 Status mit Krankenversicherung, Kirchensteuer und Vorbeschäftigungen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-2-status.png)

**Schritt 3 – Vertrag.**
- **Vertragsart:** befristeter Vertrag oder Rahmenvereinbarung.
- **Beginn, Ende und Arbeitstage je Woche:** Darunter rechnet der Assistent sofort die Dauer aus und zeigt, ob die Beschäftigung länger als vier Wochen dauert (dann Umlage U1 und Entgeltfortzahlung).
- **Stundenlohn:** vorbelegt mit dem aktuellen Mindestlohn.
- **Besteuerung:** in der Regel Pauschalsteuer 25 %.
- **Sofortmeldung:** in den Branchen mit Sofortmeldepflicht ankreuzen.

![Schritt 3 Vertrag mit Dauer, Stundenlohn und Besteuerung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-3-vertrag.png)

**Schritt 4 – Prüfung.** Vorausschauende Beurteilung, bevor die Arbeit beginnt:
- **Fehler (rot)** müssen behoben werden.
- **Warnungen (orange)** sollten Sie prüfen.
- **Hinweise (blau)** erklären, welche Grenze gilt und wie viele Tage bereits verbraucht sind.

![Schritt 4 Prüfung mit Warnung und Hinweis zur Zeitgrenze](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-4-pruefung.png)

**Schritt 5 – Meldungen & Unterlagen.** Der Schritt listet, was an die Minijob-Zentrale zu melden ist (Personengruppe 110, Beitragsgruppe 0000), mit Abgabegrund und Frist; ggf. auch die Sofortmeldung. Auf Wunsch erzeugt der Assistent den **Personalfragebogen** und öffnet ihn zur Unterschrift. Vorhandene Nachweise (Fragebogen, Statusnachweis, Vertrag, Meldebestätigung) können Sie gleich hier archivieren oder später im Reiter *Entgeltunterlagen*. **Einstellen** speichert Person und Vertrag.

![Schritt 5 Meldungen und Unterlagen mit Knopf „Einstellen“](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-5-meldungen.png)

Die Meldungen selbst erfassen Sie im **SV-Meldeportal**; das Plugin übermittelt nichts.

## 4. Stammdaten und Verträge ändern

Im Reiter *Beschäftigte* öffnet ein Doppelklick (oder *Stammdaten …*) die Stammdaten mit den Reitern *Person* und *Status & Steuer*:

![Stammdaten einer Aushilfe, Reiter Person](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-stammdaten.png)

Die übrigen Knöpfe über der Tabelle:

| Knopf | Wirkung |
| :--- | :--- |
| *Personalfragebogen* | erzeugt den Fragebogen erneut als PDF |
| *Lohnkonto …* | erzeugt das Lohnkonto für ein Jahr |
| *Verträge …* | listet alle Verträge der Person |
| *Neuer Vertrag …* | startet den Einstellungs-Assistenten ohne den Personen-Schritt, z. B. für einen weiteren Einsatz im selben Jahr |

![Verträge einer Aushilfe mit Zustand](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-vertraege.png)

Ein Doppelklick auf einen Vertrag öffnet ihn. Hier ergänzen Sie z. B. nachträglich die **Gefahrtarifstelle** der Berufsgenossenschaft, die der Jahresabschluss für den Lohnnachweis braucht. Festgeschriebene Abrechnungen ändern sich dadurch nicht.

![Vertrag bearbeiten mit den Karten Vertrag, Entgelt und Steuer sowie Meldungen, Umlagen, Unfallversicherung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-vertrag.png)

## 5. Arbeitszeiten erfassen

Im Reiter *Arbeitszeiten* wählen Sie Monat, Jahr und Vertrag. Vorgewählt ist der aktuelle Abrechnungsmonat.

![Reiter Arbeitszeiten mit Tagesliste, Status und Summenzeile](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-arbeitszeiten.png)

- *+ Tag erfassen* legt einen Arbeitstag an: Datum, Beginn, Ende, Pause, Stundensatz und Notiz. Die Nettozeit und das Entgelt rechnet das Plugin selbst.
- Neue Tage sind **Entwurf**. *Alle Entwürfe freigeben* gibt sie frei; nur **freigegebene** Tage werden abgerechnet.
- Mit der Abrechnung werden die Tage **festgeschrieben** und lassen sich nicht mehr ändern oder löschen.
- Die Summenzeile unten zeigt Arbeitstage, Stunden und Entgelt des Monats.

Die Arbeitszeiten lassen sich auch direkt im Abrechnungsassistenten erfassen (Schritt 2).

## 6. Monat abrechnen

*Monat abrechnen …* rechnet einen Vertrag für einen Monat ab und schreibt die Abrechnung fest.

**Schritt 1 – Zeitraum & Vertrag.** Jeder Vertrag, der im Monat läuft, steht mit seinem Zustand in der Liste: *offen*, *Entwurf* oder *festgeschrieben*. Vorgewählt ist der erste noch nicht festgeschriebene Vertrag.

![Abrechnung Schritt 1: Liste der Verträge mit Zustand](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-1-vertrag.png)

**Schritt 2 – Arbeitszeiten.** Die Tage des Vertrags im Monat, wie im Reiter *Arbeitszeiten*. Fehlende Tage erfassen, Entwürfe freigeben.

![Abrechnung Schritt 2: Arbeitszeiten des Monats](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-2-arbeitszeiten.png)

**Schritt 3 – Berechnung.**
- **Ergebnis:** Arbeitstage und Stunden, Bruttoentgelt, Pauschalsteuer mit Solidaritätszuschlag und Kirchensteuer, die Umlagen U1/U2/U3, die BG-Schätzung, der Auszahlungsbetrag und die Arbeitgeberkosten.
- **Hinweise darunter:** welche Zeitgrenze gilt, wie viele Tage im Jahr verbraucht sind und was fehlt (z. B. die Gefahrtarifstelle).
- **Sperren:** Verstöße gegen Mindestlohn, Zeitgrenzen oder die Grenzen der Pauschalierung erscheinen als Fehler und verhindern das Festschreiben.

![Abrechnung Schritt 3: Berechnung mit Steuern, Umlagen und Auszahlung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-3-berechnung.png)

**Schritt 4 – Festschreiben.** Die Zusammenfassung sagt, was beim Festschreiben geschieht:
- Die Abrechnung wird mit einer SHA-256-Prüfsumme festgeschrieben.
- Die Arbeitstage werden gesperrt.
- **Entgeltabrechnung** und **Arbeitszeitnachweis** werden als PDF erzeugt und als Entgeltunterlagen archiviert.
- Alles wird im GoBD-Änderungsprotokoll vermerkt.

Bestätigen Sie das Kästchen *Ich habe die Abrechnung geprüft* und klicken Sie **Festschreiben**. Die Festschreibung ist endgültig.

![Abrechnung Schritt 4: Festschreiben mit Bestätigung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-4-festschreiben.png)

Alle Abrechnungen eines Monats stehen im Reiter *Abrechnungen*. Von dort lassen sich Entgeltabrechnung und Arbeitszeitnachweis erneut öffnen; *Prüfsumme prüfen* zeigt, ob eine festgeschriebene Abrechnung unverändert ist. Die Summenzeile zeigt Brutto, Auszahlung und Arbeitgeberkosten des Monats.

![Reiter Abrechnungen mit Steuern, Umlagen, Auszahlung, Arbeitgeberkosten und Zustand](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnungen.png)

## 7. Monatsabschluss: Meldungen, ELSTER, DATEV, SEPA

Sind alle Abrechnungen des Monats festgeschrieben, führt *Monatsabschluss …* durch die Übergabe. Solange noch eine Abrechnung offen ist, nennt Schritt 1 sie und der Assistent geht nicht weiter.

**Schritt 1 – Monat & Status:** Übersicht der Abrechnungen des Monats.

![Monatsabschluss Schritt 1: alle Abrechnungen festgeschrieben](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-1-status.png)

**Schritt 2 – SV-Meldeportal:** alle **DEÜV-Meldungen** des Monats mit Abgabegrund und Frist (Sofortmeldung, Anmeldung, Abmeldung) und der **Beitragsnachweis** an die Minijob-Zentrale (U1, U2, Insolvenzgeldumlage) mit Übermittlungs- und Fälligkeitstag. Übertragen Sie die Werte ins SV-Meldeportal und haken Sie *erfasst* an.

![Monatsabschluss Schritt 2: DEÜV-Meldungen und Beitragsnachweis](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-2-sv-meldeportal.png)

**Schritt 3 – Mein ELSTER:** die Werte der **Lohnsteuer-Anmeldung** nach Kennzahlen (Kz. 86, 42, 41, 49, 47, 61, 62) mit Gesamtbetrag und Fälligkeit. Übertragen Sie sie in das Formular *Lohnsteuer-Anmeldung* in Mein ELSTER und haken Sie *übermittelt* an.

![Monatsabschluss Schritt 3: Kennzahlen für die Lohnsteuer-Anmeldung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-3-elster.png)

**Schritt 4 – Export:** **Dateien speichern** schreibt in den gewählten Ordner:
- den **DATEV-Buchungsstapel** (EXTF) mit Aushilfslöhnen, pauschalen Steuern und Umlagen für den Steuerberater;
- das **Übergabeprotokoll** mit allen Meldewerten, als Ansicht und CSV;
- auf Wunsch die **SEPA-Überweisungsdatei** (pain.001.001.09) für die Nettolöhne, zum Hochladen im Online-Banking. Das Ausführungsdatum ist wählbar.

![Monatsabschluss Schritt 4: Export mit DATEV, Übergabeprotokoll und SEPA](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-4-export.png)

## 8. Entgeltunterlagen

Der Reiter *Entgeltunterlagen* zeigt je Person alle archivierten Unterlagen: Art, Titel, Datei, Archivierungsdatum, **Aufbewahrungsfrist** und SHA-256-Prüfsumme.

![Reiter Entgeltunterlagen mit Aufbewahrungsfrist und Hinweis auf fehlende Unterlagen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-entgeltunterlagen.png)

- **Unten** steht orange, welche Pflichtunterlagen noch fehlen, z. B. Personalfragebogen, Statusnachweis, Arbeitsvertrag oder DEÜV-Meldebestätigung.
- **Unterlage archivieren …** nimmt eine Datei (z. B. den unterschriebenen Fragebogen als Scan) auf.
- **Alle prüfen** vergleicht alle Dateien mit ihren Prüfsummen.

## 9. Jahresabschluss

*Jahresabschluss …* fasst das Kalenderjahr zusammen. Vorgewählt ist bis Ende März das Vorjahr.

**Schritt 1 – Jahr & Status:** Brutto und Abrechnungen je Monat (offene rot) und die Arbeitstage je Person einschließlich Vorbeschäftigungen, gemessen an der Grenze von 70 Tagen.

![Jahresabschluss Schritt 1: Abrechnungen je Monat und Arbeitstage je Person](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-1-status.png)

**Schritt 2 – Unfallversicherung:** die **UV-Jahresmeldung** (Abgabegrund 92) je beschäftigter Person und der **digitale Lohnnachweis** an die Berufsgenossenschaft je Gefahrtarifstelle, mit Frist 16. Februar. Fehlt bei einem Vertrag die Gefahrtarifstelle, steht dort *fehlt*.

![Jahresabschluss Schritt 2: UV-Jahresmeldung und Lohnnachweis](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-2-unfallversicherung.png)

**Schritt 3 – Lohnsteuer:** Abgleich der zwölf Lohnsteuer-Anmeldungen mit den Abrechnungen. Bei pauschal besteuerten Aushilfen ist keine Lohnsteuerbescheinigung nötig; bei individueller Besteuerung (ELStAM) nennt der Schritt die Werte dafür.

![Jahresabschluss Schritt 3: Abgleich der Lohnsteuer-Anmeldungen](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-3-lohnsteuer.png)

**Schritt 4 – Lohnkonten & Export:** **Jahresabschluss ausführen** erzeugt die **Lohnkonten** aller Beschäftigten, archiviert sie als Entgeltunterlagen und speichert die Jahresübersicht als CSV. Bereits archivierte Lohnkonten bleiben erhalten; eine neue Fassung wird nur auf Wunsch zusätzlich abgelegt.

![Jahresabschluss Schritt 4: Lohnkonten archivieren und Jahresübersicht exportieren](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-4-lohnkonten.png)

## 10. Rechengrößen

Der Reiter *Rechengrößen* listet alle Werte, mit denen das Plugin rechnet: Mindestlohn, Grenzen der Pauschalierung, Steuersätze, Umlagesätze und Zeitgrenzen, jeweils mit **Gültig ab**.

![Reiter Rechengrößen mit Gültigkeitsdatum, Wert, Einheit und Beschreibung](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-rechengroessen.png)

Ändert sich ein Wert (z. B. der Mindestlohn zum 1. Januar), legen Sie mit *Neuer Wert ab Stichtag …* eine neue Zeile an. Bestehende Zeilen bleiben unverändert, damit ältere Abrechnungen nachvollziehbar bleiben. Die Werte und ihre Bedeutung stehen unter [Rechengrößen](Kurzfristige-Beschaeftigung-Plugin#rechengrößen).

## 11. Der Monat im Überblick

| Wann | Was | Wo |
| :--- | :--- | :--- |
| vor Arbeitsbeginn | Aushilfe einstellen, ggf. Sofortmeldung | Assistent *Aushilfe einstellen*, SV-Meldeportal |
| laufend | Arbeitstage erfassen und freigeben | Reiter *Arbeitszeiten* |
| Monatsende | jeden Vertrag abrechnen und festschreiben | *Monat abrechnen* |
| vor dem fünftletzten Bankarbeitstag | Beitragsnachweis an die Minijob-Zentrale | *Monatsabschluss*, SV-Meldeportal |
| bis zum 10. des Folgemonats | Lohnsteuer-Anmeldung | *Monatsabschluss*, Mein ELSTER |
| nach der Abrechnung | Nettolöhne überweisen, DATEV-Stapel an den Steuerberater | *Monatsabschluss* (SEPA, DATEV) |
| bis 16. Februar | UV-Jahresmeldung und Lohnnachweis | *Jahresabschluss*, SV-Meldeportal |
| Jahresende | Lohnkonten archivieren | *Jahresabschluss* |

Die Fristen sind Arbeitshilfen ohne Gewähr; maßgeblich sind die Angaben von Minijob-Zentrale, Finanzamt und Berufsgenossenschaft.
