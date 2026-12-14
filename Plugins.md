# Plugins (Übersicht)

English: [Plugins (EN)](Plugins-(EN))

OpenYaBS hält länderspezifische und branchenspezifische Anforderungen bewusst außerhalb des Kerns und stellt sie als eigenständige **Plugins** bereit. Alle offiziellen Java-Plugins liegen im Ordner `plugins/` der Distribution sowie gebündelt im Release-Asset `openyabs-plugins-<version>.zip`.

## Offizielle Plugins

| Plugin | JAR | Beschreibung |
| --- | --- | --- |
| [DATEV-Export](DATEV-Export) | `datev.jar` | DATEV-Buchungsstapel (EXTF 700, v13), Stammdaten Debitoren/Kreditoren (Kat. 16, v5) und Belegpaket (XML-Schnittstelle online 6.0) für SKR03/SKR04 inkl. Steuerberater-ZIP |
| [Demodaten-Plugin](Demodaten-Plugin) | `demodaten.jar` | Beispielkunden, Artikel mit Produktbildern, Rechnungen (eine davon als ZUGFeRD-E-Rechnung per Mail), Angebot, Ausgaben und Mailvorlage zum Ausprobieren, für Schulungen und Screenshots |
| [GoBD-Plugin](GoBD-Plugin) | `gobd-compliance.jar` | GoBD-Festschreibung, Prüfprotokoll und Nachvollziehbarkeit (siehe auch [Ist YaBS GoBD-konform?](Ist-Yabs-GoBD-konforme-Software)) |
| [Handwerker-Plugin](Handwerker-Plugin) | `handwerk.jar` | Baustellen, § 35a/§ 14b/§ 13b/§ 48b-Compliance, VOB/B & BGB, GAEB DA XML / GAEB 90 / CSV-LV, DATANORM 4/5, Aufmaß und Regieberichte |
| [Heilpraktiker-Plugin](Heilpraktiker-Plugin) | `heilpraktiker.jar` | Offizieller GebüH-85/2002-Katalog (144 Ziffern), ICD-10-GM, PKV/Beihilfe-Prüfung, § 4 Nr. 14 UStG und Rechnungsvorlage |
| [Kfz-Werkstatt-Plugin](Kfz-Werkstatt-Plugin) | `workshop.jar` | Fahrzeugverwaltung, Werkstattaufträge, Arbeitswerte (AW), Reifeneinlagerung (§ 688 BGB), HU/AU-Termine und DE/EN-Vorlagen |
| [Kurzfristige Beschäftigung](Kurzfristige-Beschaeftigung-Plugin) | `openyabs-kurzfristige-beschaeftigung.jar` | Aushilfen (kurzfristige Beschäftigung): 70-Tage-Grenze, Mindestlohn, Pauschalsteuer, U1/U2/U3, Entgeltabrechnung, Arbeitszeitnachweis, GoBD-Archiv, Übergabe an SV-Meldeportal, ELSTER und DATEV |
| [Vereinsverwaltung-Plugin (e.V.)](Vereinsverwaltung-Plugin) | `verein.jar` | Mitgliederverwaltung, jährlicher SEPA-Beitragslauf, BMF-Zuwendungsbestätigungen (§ 10b EStG) und 4-Sphären-Auswertung (Stand 2026) |
| [ScriptOnSavePlugin](ScriptOnSavePlugin) | – | Ausführen eigener Skripte beim Speichern von Datensätzen |

## Installation eines Plugins

1. OpenYaBS öffnen und **Einstellungen › Plugins** aufrufen.
2. **Java-Plugin importieren…** (für `.jar`) oder **Groovy-Plugin importieren…** (für `.groovy`) wählen — oder die Datei einfach per Drag & Drop auf die Seite ziehen.
3. Das Plugin startet sofort und registriert seine Befehle im Menü **Plugins** sowie ggf. eine eigene Einstellungsseite unter **Einstellungen › Plugins**.

## Eigene Plugins & Skripte entwickeln

- [Plugins schreiben (Java und Groovy)](Plugins-schreiben) – vollständige `ExtensionContext`-API-Referenz, Vergleich Groovy vs. Java, Praxisbeispiele, Unit-Tests und Starter-Prompts für KI-Coding-Agenten
- [Skripte (Skriptmanager)](Skripte)
