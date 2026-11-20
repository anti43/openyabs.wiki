# Plugins (Übersicht)

English: [Plugins (EN)](Plugins-(EN))

OpenYaBS hält länderspezifische und branchenspezifische Anforderungen bewusst außerhalb des Kerns und stellt sie als eigenständige **Plugins** bereit. Alle offiziellen Java-Plugins liegen im Ordner `plugins/` der Distribution sowie gebündelt im Release-Asset `openyabs-plugins-<version>.zip`.

## Offizielle Plugins

| Plugin | JAR | Beschreibung |
| --- | --- | --- |
| [DATEV-Export](DATEV-Export) | `datev.jar` | DATEV-Buchungsstapel (EXTF 700, Version 13, CSV) für SKR03/SKR04 inkl. Steuerberater-ZIP |
| [GoBD-Plugin](GoBD-Plugin) | `gobd-compliance.jar` | GoBD-Festschreibung, Prüfprotokoll und Nachvollziehbarkeit (siehe auch [Ist YaBS GoBD-konform?](Ist-Yabs-GoBD-konforme-Software%3F)) |
| [Heilpraktiker-Plugin](Heilpraktiker-Plugin) | `heilpraktiker.jar` | Offizieller GebüH-85/2002-Katalog (144 Ziffern), ICD-10-GM, PKV/Beihilfe-Prüfung, § 4 Nr. 14 UStG und Rechnungsvorlage |
| [Kfz-Werkstatt-Plugin](Kfz-Werkstatt-Plugin) | `workshop.jar` | Fahrzeugverwaltung, Werkstattaufträge, Arbeitswerte (AW), Reifeneinlagerung (§ 688 BGB), HU/AU-Termine und DE/EN-Vorlagen |
| [Vereinsverwaltung-Plugin (e.V.)](Vereinsverwaltung-Plugin) | `verein.jar` | Mitgliederverwaltung, jährlicher SEPA-Beitragslauf, BMF-Zuwendungsbestätigungen (§ 10b EStG) und 4-Sphären-Auswertung (Stand 2026) |
| [ScriptOnSavePlugin](ScriptOnSavePlugin) | – | Ausführen eigener Skripte beim Speichern von Datensätzen |

## Installation eines Plugins

1. OpenYaBS öffnen und **Einstellungen › Plugins** aufrufen.
2. **Plugin importieren** wählen und die gewünschte `.jar`- oder `.groovy`-Datei auswählen.
3. Das Plugin startet sofort und registriert seine Befehle im Menü **Plugins** sowie ggf. eine eigene Einstellungsseite unter **Einstellungen › Plugins**.

## Eigene Plugins & Skripte entwickeln

- [Plugins schreiben (Java und Groovy)](Plugins-schreiben) – Erweiterungspunkte (`ExtensionContext`), inkl. `addTemplateFields` und der Plugin-Übersetzungs-API (`addTranslationBundle` / `tr`)
- [Skripte (Skriptmanager)](Skripte)
