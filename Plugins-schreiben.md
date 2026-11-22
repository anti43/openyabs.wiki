*English: [Writing plugins](Writing-plugins-(EN))*

# Plugins für OpenYaBS schreiben

Plugins erweitern OpenYaBS, ohne den Kern anzufassen. Über eine einzige, einheitliche Schnittstelle — den [`ExtensionContext`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/ExtensionContext.java) — kann ein Plugin Folgendes beisteuern:

- **Befehle** (im Menü **Plugins** und in **Alles durchsuchen** über `Umschalt Umschalt`)
- **Eigene Suchergebnisse** in **Alles durchsuchen**
- **Einstellungsseiten** (unter *Einstellungen › Plugins*, über die Einstellungssuche auffindbar)
- **Eigene Tabs** im Hauptfenster
- **Markierungen & Sperren in Datensatz-Ansichten** (Badges im Kopfbereich, Banner mit Schaltflächen, Inhaltssperren)
- **Reaktionen auf Aktivitäten** (neue/geänderte/gelöschte Datensätze, erzeugte PDF-/ODT-/E-Rechnungsdateien, Meldungen)
- **Record-Modifier** (Datensätze vor dem Speichern oder Löschen prüfen, anpassen oder blockieren)
- **Eigene Vorlagen-Platzhalter** (`[meinplugin.feld]` in LibreOffice-`.odt`- und `.fodt`-Vorlagen)
- **Journal-Exporte & Steuerberater-ZIP-Beiträge** (eigene Einträge im *Export*-Menü des Journals und Dateien im Steuerberater-ZIP)
- **Warnungen vor dem E-Mail-Versand** (Rückfrage im interaktiven Betrieb oder Überspringen im Stapelversand)
- **Ausnahmeregeln für E-Rechnungen** (Fallback auf reines PDF statt ZUGFeRD / XRechnung für passende Rechnungen)
- **DSGVO-/Datenschutz-Integration** (zusätzliche Aufbewahrungsfristen, Art.-15/20-Exportdateien, Bereinigung bei endgültiger Löschung)
- **Archivierte Originale für gesperrte Belege** (unveränderliche Originale öffnen und gestempelte Duplikate steuern)
- **Plugin-eigene Übersetzungen (i18n)** (automatische Sprachauflösung, `MessageFormat`-Platzhalter, kollisionsfrei pro Plugin-ID)

Plugins lassen sich entweder als **einzelnes Groovy-Skript** (`.groovy`, ohne Build-Schritt) oder als **Java-JAR** (`.jar`, mit voller IDE- und Build-Unterstützung) entwickeln. **Beide erhalten exakt dieselbe `ExtensionContext`-Schnittstelle.**

---

## Inhaltsverzeichnis

1. [Wie Plugins in OpenYaBS funktionieren](#wie-plugins-in-openyabs-funktionieren)
2. [Groovy vs. Java: Vorteile, Nachteile und Entscheidungshilfe](#groovy-vs-java-vorteile-nachteile-und-entscheidungshilfe)
3. [Schnellstart: Groovy-Plugin (30 Sekunden)](#schnellstart-groovy-plugin-30-sekunden)
4. [Schnellstart: Java-Plugin (Gradle und Java 21)](#schnellstart-java-plugin-gradle-und-java-21)
5. [Vollständige API-Referenz](#vollständige-api-referenz)
   - [`YabsExtension` und Versionsprüfung](#yabsextension-und-versionsprüfung)
   - [`ExtensionContext` Beiträge (werden beim Stoppen automatisch entfernt)](#extensioncontext-beiträge-werden-beim-stoppen-automatisch-entfernt)
   - [`ExtensionContext` Aktionen, Hilfen und i18n](#extensioncontext-aktionen-hilfen-und-i18n)
   - [Weitere API-Interfaces und Typen](#weitere-api-interfaces-und-typen)
6. [Praxisbeispiele (Groovy und Java)](#praxisbeispiele-groovy-und-java)
   - [1. Befehle, Hintergrundarbeit und eigene Tabs](#1-befehle-hintergrundarbeit-und-eigene-tabs)
   - [2. Einstellungsseiten: lokale vs. datenbankweite Einstellungen](#2-einstellungsseiten-lokale-vs-datenbankweite-einstellungen)
   - [3. Eigene Ergebnisse in „Alles durchsuchen“](#3-eigene-ergebnisse-in-alles-durchsuchen)
   - [4. Auf Datensätze und erzeugte Dateien reagieren (`onActivity`)](#4-auf-datensätze-und-erzeugte-dateien-reagieren-onactivity)
   - [5. Speichern oder Löschen prüfen und verhindern (`addRecordModifier`)](#5-speichern-oder-löschen-prüfen-und-verhindern-addrecordmodifier)
   - [6. Datensatz-Ansichten dekorieren und sperren (`onView`)](#6-datensatz-ansichten-dekorieren-und-sperren-onview)
   - [7. Eigene Vorlagen-Platzhalter (`addTemplateFields`)](#7-eigene-vorlagen-platzhalter-addtemplatefields)
   - [8. Journal-Export und Steuerberater-ZIP (`addJournalExport`)](#8-journal-export-und-steuerberater-zip-addjournalexport)
   - [9. E-Mail-Warnungen und E-Rechnung überspringen](#9-e-mail-warnungen-und-e-rechnung-überspringen)
   - [10. DSGVO-Fristen, Datenexport und endgültige Löschung (`addPrivacyContributor`)](#10-dsgvo-fristen-datenexport-und-endgültige-löschung-addprivacycontributor)
   - [11. Archivierte Originale gesperrter Belege (`addLockedDocumentProvider`)](#11-archivierte-originale-gesperrter-belege-addlockeddocumentprovider)
   - [12. Mehrsprachige Plugins und i18n (`addTranslationBundle`, `tr`)](#12-mehrsprachige-plugins-und-i18n-addtranslationbundle-tr)
   - [13. Eigene Datenbanktabellen und datenbankübergreifendes JDBC](#13-eigene-datenbanktabellen-und-datenbankübergreifendes-jdbc)
   - [14. Arbeiten mit OpenYaBS-Fachobjekten (`DatabaseObject`, `Context`)](#14-arbeiten-mit-openyabs-fachobjekten-databaseobject-context)
7. [Threads, mitgelieferte Bibliotheken und Best Practices](#threads-mitgelieferte-bibliotheken-und-best-practices)
8. [Plugins testen und debuggen](#plugins-testen-und-debuggen)
9. [Plugins mit KI-Coding-Agenten entwickeln](#plugins-mit-ki-coding-agenten-entwickeln)
10. [Offizielle Plugins als Referenz](#offizielle-plugins-als-referenz)
11. [Klassische Plugins (Legacy)](#klassische-plugins-legacy)

---

## Wie Plugins in OpenYaBS funktionieren

- **Speicherort:** Plugins liegen im Ordner **`plugins/`** im OpenYaBS-Programmordner (*Einstellungen › Plugins › Ordner öffnen*).
- **Verwaltung:** *Einstellungen › Plugins* zeigt alle eingebauten, Groovy- und Java-Plugins samt Zustand (`RUNNING`, `STOPPED`, `DISABLED`, `FAILED`), Anzahl der Beiträge und eventueller Fehlermeldung. Unter *Plugin hinzufügen* stehen **Neues Groovy-Plugin…**, **Groovy-Plugin importieren…** und **Java-Plugin importieren…** bereit; außerdem lassen sich `.groovy`- und `.jar`-Dateien per Drag & Drop direkt auf die Seite ziehen.
- **Start im Hintergrund:** Nach der Anmeldung sucht OpenYaBS Plugins und kompiliert Groovy-Skripte in einem Hintergrund-Thread (`yabs-plugins`), zeigt den Fortschritt in der Statuszeile (*Plugins werden geladen (2/5): …*) und ruft anschließend `start(ctx)` der Plugins nacheinander im Swing-Event-Dispatch-Thread (EDT) auf.
- **Fehlerisolation:** Wirft ein Plugin in `start(ctx)` eine Exception oder erfüllt `minYabsVersion()` nicht, werden bereits registrierte Teilbeiträge zurückgenommen, das Plugin als `FAILED` mit Fehlermeldung markiert, und OpenYaBS sowie alle anderen Plugins laufen normal weiter.
- **Automatisches Aufräumen & Hot-Reload:** Alles, was über `ExtensionContext` registriert wurde, ist an die Plugin-ID gebunden und wird beim Stoppen, Deaktivieren, Neuladen, Entfernen oder bei einem Startfehler automatisch entfernt. Plugins lassen sich daher ohne Neustart von OpenYaBS entwickeln und neu laden.
- **Datenbankwechsel:** Wechselt der Benutzer auf eine andere Datenbankverbindung, ruft OpenYaBS `stopAll()` und danach `startAllInBackground()` auf. Datenbankzugriffe in `start(ctx)` sollten daher immer mit `hasDatabase()` abgesichert werden.
- **Plugin-IDs & nahtloses Ersetzen:** Jedes Plugin besitzt eine eindeutige, stabile `id()`. Zwei Plugins mit derselben ID laufen nie gleichzeitig. Wird eine neue Datei installiert, deren Plugin dieselbe ID hat wie eine bereits vorhandene Datei (z. B. der Umstieg von Groovy auf Java), stoppt OpenYaBS automatisch das alte Plugin, startet das neue und benennt die alte Datei in `<Dateiname>.replaced` um.
- **Dateien pro Plugin im Ordner `plugins/`:**
  - `plugins.properties` – kommagetrennte Liste deaktivierter Plugin-IDs
  - `<sichere-plugin-id>.properties` – Schlüssel/Wert-Speicher für `ctx.settings()`
  - `<sichere-plugin-id>/` – eigener Datenordner für `ctx.dataFolder()` (wird bei Bedarf automatisch angelegt)

---

## Groovy vs. Java: Vorteile, Nachteile und Entscheidungshilfe

Sowohl Groovy- als auch Java-Plugins haben vollen Zugriff auf `ExtensionContext` und sämtliche OpenYaBS-Klassen. Der Unterschied liegt in **Workflow, Paketierung, Startzeit und Wartbarkeit**.

### Direkter Vergleich

| Kriterium | Groovy-Plugin (`.groovy`) | Java-Plugin (`.jar`) |
|---|---|---|
| **API-Einstieg** | Skriptvariablen `yabs` (`ExtensionContext`) und `plugin` (`GroovyExtension`) | `YabsExtension.start(ExtensionContext ctx)` |
| **Metadaten** | Kopfkommentare: `// @id`, `@name`, `@description`, `@version`, `@author`, `@minYabsVersion` | Interface-Methoden: `id()`, `name()`, `description()`, `version()`, `author()`, `minYabsVersion()` |
| **Stopp-Hook** | `onStop = { … }` oder `yabs.onStop { … }` | `stop()` und/oder `ctx.onStop(() -> …)` |
| **Build-Werkzeuge** | Keine — reine Textdatei speichern und fertig | JDK 21 + Gradle (oder Maven / `javac` + `jar`) |
| **Entwicklungszyklus** | Sofort (`Strg+S` im eingebauten Editor) | JAR neu bauen → kopieren/importieren → *Neu laden* |
| **Eingebauter Editor** | Ja (*Einstellungen › Plugins › Bearbeiten*): Syntax-Highlighting, Zeilennummern, `F5`-Prüfung, Code-Snippets | Nein — Entwicklung in IntelliJ IDEA, VS Code, Eclipse oder per CLI + KI-Agent |
| **Typsicherheit** | Dynamisch (Tippfehler fallen erst zur Laufzeit auf, außer mit `@CompileStatic`) | Volle Kompilierzeit-Prüfung und IDE-Refactoring |
| **Startzeit** | Wird bei jedem App-Start per `GroovyShell` neu kompiliert (bei großen Skripten spürbar) | Vorkompilierter Bytecode — praktisch verzögerungsfrei |
| **Codestruktur** | Eine einzelne `.groovy`-Datei (ab ca. 60.000 Zeichen schaltet der Editor das Highlighting ab) | Beliebig viele Pakete, Klassen und saubere Schichttrennung |
| **Mitgelieferte Ressourcen** | Nicht nativ gebündelt (müssen als Strings eingebettet oder separat geliefert werden) | Direkt im JAR via `getResourceAsStream`: `.fodt`-Vorlagen, `i18n/*.properties`, JSON-Kataloge, Icons |
| **Externe Bibliotheken** | **Kein `@Grab`** (Apache Ivy ist bewusst nicht enthalten); beschränkt auf JDK + OpenYaBS-`lib/` | Volle Freiheit — zusätzliche Abhängigkeiten lassen sich als Fat-/Shaded-JAR bündeln |
| **Mehrere Plugins pro Datei** | 1 Plugin pro `.groovy`-Datei | Mehrere `YabsExtension`-Klassen in einem JAR (eine Klasse pro Zeile in `META-INF/services/…`) |
| **Unit-Tests & CI** | Über `ExtensionManager.install(file)` möglich, interne Hilfsfunktionen aber schwer isoliert testbar | Erstklassige JUnit-5-Tests für Logik, SQL gegen H2 und Headless-`ExtensionManager` |
| **Weitergabe** | Eine `.groovy`-Datei; Benutzer können Code direkt einsehen und anpassen | Eine `.jar`-Datei; saubere Versionierung und reproduzierbare Builds |

### Groovy-Plugins – Vor- und Nachteile

**Vorteile:**
- **Null Einrichtung:** Kein JDK, kein Gradle, keine IDE nötig — jeder OpenYaBS-Benutzer kann in 30 Sekunden ein lauffähiges Plugin erstellen.
- **Eingebauter Editor:** Groovy-Highlighting, Zeilennummern, fertige Beispiele (*Beispiel einfügen*), `F5`-Syntaxprüfung mit Sprung zur Fehlerzeile und `Strg+S` für sofortigen Hot-Reload.
- **Kompakte Syntax:** Groovy-Closures werden automatisch in Java-Funktionsinterfaces (`Runnable`, `Consumer`, `Function`, `Predicate`, `Supplier`) umgewandelt.
- **Ideal für schnelle KI-Automatisierungen:** Ein KI-Agent kann eine einzige `.groovy`-Datei generieren, die der Benutzer ohne Build-Tool direkt in `plugins/` ablegt.

**Nachteile:**
- **Fehler erst zur Laufzeit:** Falsch geschriebene Methodennamen oder falsche Typen zeigen sich erst, wenn der jeweilige Codepfad ausgeführt wird.
- **Keine gebündelten Ressourcen:** `.fodt`-Vorlagen, `.properties`-Übersetzungsdateien oder JSON-Kataloge lassen sich nicht sauber mitliefern.
- **Kein `@Grab`:** Apache Ivy ist aus der Groovy-Laufzeit entfernt; externe Maven-Bibliotheken können nicht nachgeladen werden.
- **Skaliert schlecht für große Plugins:** Lange Skripte verzögern den Start, sind schwer zu pflegen, und ab ~60.000 Zeichen deaktiviert der eingebaute Editor die Syntaxhervorhebung.

### Java-Plugins – Vor- und Nachteile

**Vorteile:**
- **Kompilierzeit-Sicherheit:** Der Java-21-Compiler erkennt API-Abweichungen, fehlende Imports und Typfehler sofort beim Bauen.
- **Saubere Architektur:** Klare Trennung in Einstiegspunkt (`*Plugin`), Persistenz (`*Store`), reine Prüflogik (`*Validator`) und Oberfläche (`*Ui`), genau wie bei allen offiziellen Plugins.
- **Ressourcen & i18n im JAR:** `.fodt`-Vorlagen, UTF-8-`messages_de.properties` / `messages_en.properties`, JSON-Kataloge und Icons werden direkt in `src/main/resources/` mitverpackt.
- **Schneller Start & Isolation:** Vorkompilierter Bytecode lädt über einen eigenen `URLClassLoader`.
- **Voll automatisiert testbar:** Schnelle JUnit-5-Tests für Validatoren, SQL gegen In-Memory-H2, Übersetzungsschlüssel und Headless-`ExtensionManager` — ideal, damit KI-Agenten ihre Arbeit selbst per `./gradlew test` verifizieren können.
- **Drittanbieter-Bibliotheken:** Zusätzliche Abhängigkeiten können bei Bedarf direkt mit ins JAR gepackt (geshadet) werden.

**Nachteile:**
- **Build-Toolchain erforderlich:** Benötigt JDK 21 und Gradle (oder Maven).
- **Etwas längerer manueller Edit-Reload-Zyklus:** Nach Änderungen ist ein `./gradlew jar` und ein Klick auf *Neu laden* nötig (automatisierte JUnit-Tests gleichen das jedoch weitgehend aus).

### Entscheidungshilfe: Wann Groovy, wann Java?

| **Groovy** wählen, wenn… | **Java** wählen, wenn… |
|---|---|
| Du eine kleine Automatisierung (< ~300 Zeilen) brauchst: eigener Befehl, Benachrichtigung, kleine Suche, einfache Speicherregel. | Du ein Fach- oder Branchenmodul baust (eigene DB-Tabellen, Dialoge, Auswertungen, Vorlagen, Exporte). |
| Du eine Idee live in OpenYaBS prototypisieren möchtest, ohne eine Build-Umgebung einzurichten. | Du `.fodt`-Vorlagen, mehrsprachige `.properties`-Dateien oder Datenkataloge in einer Datei ausliefern willst. |
| Der Endanwender das Skript direkt unter *Einstellungen › Plugins › Bearbeiten* anpassen können soll. | Du Kompilierzeit-Prüfung, JUnit-5-Tests, Git/CI-Workflows oder robuste Verteilung an viele Nutzer möchtest. |
| Dir JDK + eingebaute OpenYaBS-Klassen ausreichen. | Du externe Bibliotheken oder mehrere Klassen/Pakete brauchst. |

### Nahtlose Migration: Groovy → Java

Du kannst problemlos in **Groovy** starten und das Plugin später nach **Java** portieren, ohne bestehende Installationen zu verlieren:

1. Gib in deiner Java-`YabsExtension` **exakt dieselbe `id()`** zurück wie zuvor im Groovy-Skript (z. B. `"groovy.mein-plugin"` oder deine eigene `// @id`).
2. Installiert der Benutzer die neue `.jar`-Datei über *Einstellungen › Plugins › Java-Plugin importieren…*, stoppt OpenYaBS automatisch das Groovy-Plugin, startet das Java-Plugin und benennt `mein-plugin.groovy` in `mein-plugin.groovy.replaced` um.
3. Da `ctx.settings()`, `ctx.dataFolder()` und eigene Datenbanktabellen an die ID gebunden sind, **bleiben alle Einstellungen, Dateien und Daten nahtlos erhalten**. (Das offizielle [GoBD-Plugin](https://github.com/anti43/openyabs/blob/master/plugins/gobd/src/main/java/org/openyabs/gobd/GobdCompliance.java) nutzt genau diesen Mechanismus mit `ID = "groovy.gobd-compliance"`.)

---

## Schnellstart: Groovy-Plugin (30 Sekunden)

### Variante A: Über den eingebauten Plugin-Editor

1. *Einstellungen › Plugins* öffnen und **Neues Groovy-Plugin…** klicken.
2. Einen Namen eingeben (z. B. `rechnungshelfer`). OpenYaBS legt `plugins/rechnungshelfer.groovy` aus einer lauffähigen Vorlage an und öffnet den **Groovy-Plugin-Editor**.
3. Über **Beispiel einfügen ▾** lassen sich fertige Bausteine einfügen (Befehl, Suchergebnisse, Reaktion auf neue Datensätze, Einstellungsseite, eigener Tab, Record-Modifier, gespeicherte Werte, Hintergrundarbeit).
4. **`F5`** (*Prüfen*) prüft die Syntax im Hintergrund und springt bei Fehlern direkt in die betroffene Zeile.
5. **`Strg+S`** (*Speichern und starten*) speichert und lädt das Plugin sofort neu. Mit **Anderer Editor** öffnest du die Datei in VS Code, IntelliJ oder einem anderen Editor.

### Variante B: Datei direkt in `plugins/` anlegen

Datei `plugins/rechnungshelfer.groovy` (UTF-8):

```groovy
// @id com.example.rechnungshelfer
// @name Rechnungshelfer
// @description Zählt offene Rechnungen und meldet neu angelegte Rechnungen
// @version 1.0.0
// @author Dein Name
// @minYabsVersion 2.0.10

import mpv5.db.common.Context
import mpv5.db.common.DatabaseObject
import mpv5.db.objects.Item
import mpv5.handler.Activity
import mpv5.plugin.api.SearchResult

// 1. Befehl im Menü "Plugins" und in "Alles durchsuchen" (Umschalt Umschalt)
yabs.addCommand('Offene Rechnungen zählen', 'Zählt alle unbezahlten Rechnungen im Hintergrund', {
    yabs.background({
        def all = DatabaseObject.getObjects(Context.getInvoice())
        all.count { Item inv ->
            inv.__getIntstatus() != Item.STATUS_PAID && inv.__getIntstatus() != Item.STATUS_CANCELLED
        }
    }, { count ->
        yabs.notify("Offene Rechnungen: ${count}")
    })
})

// 2. Auf neu angelegte Rechnungen reagieren (sprachunabhängig über Context!)
yabs.onActivity({ Activity.Entry entry ->
    if (entry.kind == Activity.Kind.CREATED && Context.getInvoice().equals(entry.context)) {
        yabs.notify("Neue Rechnung erstellt: ${entry.text}")
    }
})

// 3. Eigene Treffer in "Alles durchsuchen" (läuft im Hintergrund-Thread)
yabs.addSearchProvider({ String query ->
    if (query == null || !query.toLowerCase().startsWith('web ')) {
        return []
    }
    def term = query.substring(4).trim()
    if (term.isEmpty()) {
        return []
    }
    [new SearchResult("Im Web suchen: '${term}'", 'Öffnet den Standardbrowser', {
        java.awt.Desktop.desktop.browse(new URI('https://duckduckgo.com/?q=' + URLEncoder.encode(term, 'UTF-8')))
    } as Runnable)]
})

// 4. Optionales Aufräumen beim Stoppen (Deaktivieren, Neuladen, Beenden)
onStop = {
    // Nur nötig für selbst angelegte Ressourcen (Timer, Threads, Verbindungen).
    // Alles über 'yabs' Registrierte entfernt OpenYaBS automatisch.
}
```

Speichern, dann in *Einstellungen › Plugins* auf **Neu laden** klicken – fertig.

### Besonderheiten von Groovy-Plugins

- **Kopf-Tags:** Müssen ganz am Dateianfang als `// @schlüssel wert` stehen. Das Auslesen endet bei der ersten Zeile, die weder leer noch ein `//`-Kommentar ist. Schlüssel sind case-insensitiv:
  - `@id` – stabile eindeutige ID (Standard: `groovy.<Dateiname-ohne-Endung>`)
  - `@name` – Anzeigename (Standard: `<Dateiname-ohne-Endung>`)
  - `@description` – Kurzbeschreibung (Standard: `""`)
  - `@version` – Versionsangabe (Standard: `"1.0"`)
  - `@author` – Autor (Standard: `""`)
  - `@minYabsVersion` (Aliase: `@minYabs`, `@minVersion`) – erforderliche Mindestversion von OpenYaBS (Standard: `null`, also jede Version)
- **Gebundene Variablen:**
  - `yabs` – der [`ExtensionContext`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/ExtensionContext.java)
  - `plugin` – die [`GroovyExtension`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/GroovyExtension.java)-Instanz selbst
- **Ein `YabsExtension`-Objekt zurückgeben:** Statt `yabs.*` direkt im Skript aufzurufen, darf ein Groovy-Skript mit `return` eine Instanz zurückgeben, die `mpv5.plugin.api.YabsExtension` implementiert. OpenYaBS delegiert dann `name()`, `description()`, `version()`, `author()`, `minYabsVersion()`, `start(ctx)` und `stop()` an dieses Objekt (`id()` wird weiterhin vor dem Start aus `@id` bzw. `groovy.<Dateiname>` gelesen).

---

## Schnellstart: Java-Plugin (Gradle und Java 21)

### 1. Projektstruktur (eigenständiges Plugin-Repository)

```text
mein-openyabs-plugin/
├── build.gradle
├── settings.gradle
└── src/
    ├── main/
    │   ├── java/com/example/meinplugin/
    │   │   └── HalloPlugin.java
    │   └── resources/
    │       ├── META-INF/services/
    │       │   └── mpv5.plugin.api.YabsExtension
    │       └── com/example/meinplugin/i18n/
    │           ├── messages_de.properties
    │           └── messages_en.properties
    └── test/
        └── java/com/example/meinplugin/
            └── HalloPluginTest.java
```

### 2. `YabsExtension` implementieren

`src/main/java/com/example/meinplugin/HalloPlugin.java`:

```java
package com.example.meinplugin;

import mpv5.plugin.api.ExtensionContext;
import mpv5.plugin.api.YabsExtension;

public final class HalloPlugin implements YabsExtension {

    public static final String ID = "com.example.hallo";
    private ExtensionContext ctx;

    @Override
    public String id() {
        return ID;
    }

    @Override
    public String name() {
        return ctx != null ? ctx.tr("plugin.name") : "Hallo-Plugin";
    }

    @Override
    public String description() {
        return ctx != null ? ctx.tr("plugin.description") : "Beispiel-Java-Plugin für OpenYaBS.";
    }

    @Override
    public String version() {
        return "1.0.0";
    }

    @Override
    public String author() {
        return "Dein Name";
    }

    @Override
    public String minYabsVersion() {
        return "2.0.10";
    }

    @Override
    public void start(ExtensionContext yabs) throws Exception {
        this.ctx = yabs;

        ClassLoader cl = HalloPlugin.class.getClassLoader();
        yabs.addTranslationBundle("en", "/com/example/meinplugin/i18n/messages_en.properties", cl);
        yabs.addTranslationBundle("de", "/com/example/meinplugin/i18n/messages_de.properties", cl);

        yabs.addCommand(
                yabs.tr("cmd.greet.title"),
                yabs.tr("cmd.greet.desc"),
                () -> yabs.notify(yabs.tr("cmd.greet.msg", yabs.yabsVersion())));

        yabs.onStop(() -> {
            // Eigene Threads, Timer oder Verbindungen hier freigeben.
        });
    }

    @Override
    public void stop() {
        this.ctx = null;
    }
}
```

### 3. Registrierung über Java `ServiceLoader`

Datei `src/main/resources/META-INF/services/mpv5.plugin.api.YabsExtension` mit vollqualifiziertem Klassennamen (eine Klasse pro Zeile):

```text
com.example.meinplugin.HalloPlugin
```

> **Hinweis:** Ein JAR kann mehrere `YabsExtension`-Klassen enthalten (eine pro Zeile). Sie teilen sich einen `URLClassLoader` und werden gemeinsam neu geladen oder entfernt. Fehlt `META-INF/services/mpv5.plugin.api.YabsExtension` oder ist sie leer, weist OpenYaBS das JAR beim Import ab.

### 4. `build.gradle` (eigenständig)

`openyabsDir` zeigt auf eine entpackte OpenYaBS-Installation (mit `openyabs.jar` und `lib/*.jar`) oder einen lokalen OpenYaBS-Build (`build/libs`):

```groovy
plugins {
    id 'java'
}

group = 'com.example'
version = '1.0.0'

def openyabsDir = findProperty('openyabsDir') ?: '/pfad/zu/openyabs'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.withType(JavaCompile).configureEach {
    options.release = 21
    options.encoding = 'UTF-8'
}

repositories {
    mavenCentral()
}

dependencies {
    compileOnly files("${openyabsDir}/openyabs.jar")
    compileOnly fileTree(dir: "${openyabsDir}/lib", include: ['*.jar'])

    testImplementation platform('org.junit:junit-bom:5.10.0')
    testImplementation 'org.junit.jupiter:junit-jupiter'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    testImplementation files("${openyabsDir}/openyabs.jar")
    testImplementation fileTree(dir: "${openyabsDir}/lib", include: ['*.jar'])
}

test {
    useJUnitPlatform()
}

jar {
    archiveBaseName = 'hallo-plugin'
    manifest {
        attributes(
            'Implementation-Title': 'OpenYaBS Hallo-Plugin',
            'Implementation-Version': project.version
        )
    }
}
```

Bauen und installieren:

```bash
./gradlew jar
```

Danach `build/libs/hallo-plugin-1.0.0.jar` über *Einstellungen › Plugins › Java-Plugin importieren…* installieren (oder per Drag & Drop auf die Seite ziehen).

> **Plugin direkt im `openyabs`-Repository entwickeln:** Die Root-[`build.gradle`](https://github.com/anti43/openyabs/blob/master/build.gradle) erkennt automatisch jedes Unterverzeichnis `plugins/<name>/`, das `src/main/java` enthält, legt dafür ein eigenes Gradle-Source-Set an, bindet es in `src/test` ein und erzeugt per `./gradlew pluginJars` automatisch `build/plugins/<name>.jar`.

> **Drittanbieter-Bibliotheken bündeln:** Benötigt dein Java-Plugin eine Bibliothek, die *nicht* in OpenYaBS' `lib/` liegt, verpacke sie ins Plugin-JAR (z. B. über das Gradle-Shadow-Plugin oder Entpacken von `configurations.runtimeClasspath`). `openyabs.jar` und `lib/*.jar` bleiben dabei immer `compileOnly`, damit sie nicht doppelt im Plugin-JAR landen.

---

## Vollständige API-Referenz

Alle öffentlichen Plugin-API-Klassen liegen im Paket **`mpv5.plugin.api`** ([auf GitHub ansehen](https://github.com/anti43/openyabs/tree/master/src/main/java/mpv5/plugin/api)).

### `YabsExtension` und Versionsprüfung

Quelltext: [`mpv5.plugin.api.YabsExtension`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/YabsExtension.java)

| Methode | Pflicht? | Standard | Beschreibung |
|---|---|---|---|
| `String id()` | **Ja** | — | Stabile, eindeutige ID (z. B. `"com.example.meinplugin"`). Steuert Duplikatprüfung, Ersetzen, `settings()`, `dataFolder()` und i18n-Scoping. |
| `String name()` | **Ja** | — | Anzeigename im Plugin-Manager und im Menü *Plugins*. |
| `String description()` | Nein | `""` | Kurze Beschreibung (1–2 Sätze) im Plugin-Manager. |
| `String version()` | Nein | `"1.0"` | Versionsnummer des Plugins (z. B. `"1.2.0"`). |
| `String author()` | Nein | `""` | Autor oder Organisation. |
| `String minYabsVersion()` | Nein | `null` | Erforderliche Mindestversion von OpenYaBS (z. B. `"2.0.10"`). `null`/leer erlaubt jede Version. |
| `void start(ExtensionContext ctx) throws Exception` | **Ja** | — | Läuft im Swing-EDT; registriert alle Beiträge. Bei einer Exception wird das Plugin als `FAILED` markiert und alle Teilregistrierungen werden zurückgenommen. |
| `void stop()` | Nein | leer | Läuft im Swing-EDT beim Stoppen. Über `ctx` registrierte Beiträge entfernt OpenYaBS automatisch; hier nur selbst erzeugte Ressourcen (Threads, Timer, Sockets, Schlüssel) freigeben. |

**So prüft OpenYaBS `minYabsVersion()`:**
- Bei regulären Releases (z. B. `2.0.17`) wird semantisch streng geprüft (`aktuell >= minYabsVersion`).
- Bei Entwicklungs-/CI-Builds (z. B. `2.0-dev` oder `2.0.17-dev.123`) sind Plugins für die aktuelle Major.Minor-Linie erlaubt, damit Entwickler und CI neue Features testen können.
- Mit dem JVM-Flag `-Dyabs.plugins.ignoreVersion=true` lässt sich die Versionsprüfung beim Debuggen umgehen.

---

### `ExtensionContext` Beiträge (werden beim Stoppen automatisch entfernt)

Quelltext: [`mpv5.plugin.api.ExtensionContext`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/ExtensionContext.java)

Alle über diese Methoden registrierten Beiträge sind an die Plugin-ID gebunden und werden beim Stoppen, Neuladen, Deaktivieren oder bei einem Startfehler **automatisch wieder entfernt**.

| Methode | Ausführungs-Thread | Wirkung |
|---|---|---|
| `addCommand(String title, String description, Runnable action)` | Swing-EDT | Fügt einen Befehl im Menü **Plugins** (gruppiert nach Plugin-Name) und in **Alles durchsuchen** (`Umschalt Umschalt`) hinzu. Fehler werden abgefangen und gemeldet. |
| `addSettingsPage(String title, String description, Supplier<JComponent> page)` | Swing-EDT | Fügt eine Seite in den *Einstellungen* (Gruppe *Plugins*) hinzu, inkl. Einstellungssuche. `page.get()` wird erst beim Öffnen der Seite aufgerufen. |
| `addSearchProvider(Function<String, List<SearchResult>> provider)` | Hintergrund-Thread | Liefert eigene Treffer für **Alles durchsuchen** (`Umschalt Umschalt`). Schnell halten; bei keinem Treffer leere Liste zurückgeben. |
| `onActivity(Consumer<Activity.Entry> listener)` | Swing-EDT | Informiert über angelegte/geänderte/gelöschte Datensätze, erzeugte Dateien (PDF/ODT/E-Rechnung) und Meldungen. Bei `FILE` immer `entry.draft` prüfen! |
| `addRecordModifier(DatabaseObjectModifier modifier)` | Aufrufer-Thread (i. d. R. EDT) | Hakt sich in den Lebenszyklus von `DatabaseObject` ein (`modifyOnSave`, `modifyOnDelete`, `executeAfterCreate`, `executeAfterSave`, `modifyOnExplode`, `modifyOnResolve`). `ChangeNotApprovedException` verhindert das Speichern/Löschen. |
| `onView(Consumer<DataPanel> listener)` | Swing-EDT | Wird aufgerufen, sobald eine Datensatz-Ansicht (`DataPanel`) geöffnet oder neu befüllt wird — **sowie sofort für alle beim Start bereits offenen Ansichten**. |
| `addJournalExport(JournalExport export)` | `export`: EDT<br>`adviserPackageEntries`: Hintergrund | Ergänzt einen Eintrag im *Export*-Menü des Journals und optional zusätzliche Dateien im Steuerberater-ZIP (`JournalAdviserPackage`). |
| `addTemplateFields(Function<DatabaseObject, Map<String, Object>> provider)` | Export-Thread | Liefert zusätzliche Platzhalter (`Schlüssel -> Wert`) beim Formatieren eines `DatabaseObject` für ODT-/FODT-/PDF-Exporte (`[Schlüssel]` in Vorlagen). |
| `addMailWarningProvider(Function<DatabaseObject, String> provider)` | Interaktiv: EDT<br>Stapel: Hintergrund | Wird vor dem E-Mail-Versand aufgerufen. Ein nicht-leerer Warntext fragt im Einzelversand per Dialog nach — und **überspringt im Stapelversand** den Versand mit Protokolleintrag. `null`/leer = keine Warnung. |
| `addEInvoiceSkipRule(Predicate<Item> rule)` | Export- / Mail-Thread | Liefert `true`, um für passende Rechnungen auf ZUGFeRD / XRechnung zu verzichten und stattdessen ein normales PDF zu verwenden (z. B. steuerfreie Leistungen nach § 4 Nr. 14 UStG). |
| `addPrivacyContributor(PrivacyContributor contributor)` | Aufrufer / Hintergrund | Bindet Plugin-Daten in das DSGVO-Modul ein: zusätzliche Aufbewahrungsfristen, Art.-15/20-Exportdateien im ZIP und Bereinigung bei endgültiger Kontaktlöschung. |
| `addLockedDocumentProvider(LockedDocumentProvider provider)` | Aufrufer / EDT | Meldet OpenYaBS die archivierte Originaldatei gesperrter Belege. Drucken, PDF, Vorschau, ODT und E-Rechnung öffnen diese statt einer Neuerzeugung; fehlt die Datei, steuert der Provider gestempelte Duplikate. |
| `addTranslations(String languageCode, Map<String, String> messages)` | Beliebig | Registriert sprachabhängige Texte pro Plugin-ID (`languageCode` z. B. `"de"`, `"en"`, `"de_DE"`, `"de-AT"`). |
| `addTranslations(String languageCode, Properties messages)` | Beliebig | Überladung für `java.util.Properties`. |
| `addTranslationBundle(String languageCode, String resourcePath, ClassLoader loader)` | Beliebig | Lädt eine **UTF-8**-`.properties`-Datei aus dem Plugin-Klassenpfad (z. B. `"/com/example/i18n/messages_de.properties"`) und registriert sie für `languageCode`. |
| `onStop(Runnable action)` | Swing-EDT | Führt Aufräumcode beim Stoppen, Deaktivieren, Neuladen oder Startfehler aus. Mehrfach aufrufbar; funktioniert in Java und Groovy identisch. |

---

### `ExtensionContext` Aktionen, Hilfen und i18n

| Methode | Rückgabe | Wirkung |
|---|---|---|
| `openTab(String title, JComponent content)` | `void` | Öffnet (oder aktiviert) einen eigenen Tab im Hauptfenster (wechselt automatisch auf den Swing-EDT). |
| `notify(String message)` | `void` | Zeigt eine kurze Meldung in der Statuszeile und in der Aktivitätenliste. |
| `notify(String message, DatabaseObject about)` | `void` | Zeigt eine Benachrichtigung zu einem Datensatz, mit dem Datensatz protokolliert (Klick öffnet ihn). |
| `popup(String message)` | `void` | Zeigt ein Benachrichtigungsfenster (inkl. Aktivitätenliste). |
| `error(String message)` | `void` | Zeigt eine Fehler- oder Warnmeldung als Benachrichtigung. |
| `select(String sql)` | `Object[][]` | Führt ein einfaches `SELECT` auf der YaBS-Datenbank aus (nie `null`; leeres Array bei leerem Ergebnis oder SQL-Fehler — Fehler werden geschluckt). |
| `execute(String sql)` | `void` | Führt einfaches SQL (`CREATE TABLE`, `INSERT`, `UPDATE` …) aus. **Hinweis:** Für Benutzereingaben, Transaktionen oder strikte Fehlerbehandlung JDBC-`PreparedStatement` nutzen (siehe [Beispiel 13](#13-eigene-datenbanktabellen-und-datenbankübergreifendes-jdbc)). |
| `ui(Runnable r)` | `void` | Führt `r` sofort aus, falls bereits im Swing-EDT, sonst über `SwingUtilities.invokeLater(r)`. |
| `<T> void background(Supplier<T> work, Consumer<T> then)` | `void` | Führt `work` in einem Daemon-Thread (`plugin-<id>`) aus und übergibt das Ergebnis im Swing-EDT an `then` (`then` darf `null` sein). Fehler werden protokolliert und gemeldet. |
| `currentView()` | `DataPanel` | Die Datensatz-Ansicht im aktuell gewählten Tab des Hauptfensters, oder `null`. |
| `refreshView(DatabaseObject record)` | `void` | Lädt `record` in **allen** offenen Tabs des Hauptfensters neu, die diesen Datensatz anzeigen (z. B. nach dem Sperren oder Ändern von Metadaten). |
| `openFile(File file)` | `void` | Öffnet eine Datei mit ihrem konfigurierten Programm (PDFs nutzen den Betrachter aus *Einstellungen › Externe Programme*). |
| `settings()` | `PluginSettings` | Lokaler Schlüssel/Wert-Speicher auf diesem Rechner in `plugins/<sichereId>.properties`. |
| `dataFolder()` | `File` | Eigener Ordner `plugins/<sichereId>/` für Plugin-Dateien (wird per `mkdirs()` angelegt). |
| `yabsVersion()` | `String` | Aktuelle OpenYaBS-Versionsnummer (z. B. `"2.0.17"` oder `"2.0-dev"`). |
| `language()` | `String` | Aktive UI-Sprache von OpenYaBS, normalisiert als `ll` oder `ll_CC` (z. B. `"de"`, `"de_DE"`, `"en"`). |
| `tr(String key, Object... args)` | `String` | Löst einen Plugin-Übersetzungsschlüssel für die aktive Sprache auf und formatiert optionale `MessageFormat`-Argumente (`{0}`, `{1}`, …). Liefert `key`, falls nicht vorhanden. |
| `trOrDefault(String key, String fallback, Object... args)` | `String` | Wie `tr`, verwendet aber `fallback`, falls `key` nicht registriert ist. |

---

### Weitere API-Interfaces und Typen

#### `PluginSettings` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/PluginSettings.java))
- `String get(String key, String fallback)`
- `void set(String key, String value)` – `null` entfernt den Schlüssel
- `boolean getBoolean(String key, boolean fallback)`
- `void setBoolean(String key, boolean value)`

#### `SearchResult` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/SearchResult.java))
- Konstruktor: `new SearchResult(String title, String detail, Runnable open)`
- Felder: `public final String title`, `public final String detail` (graue Unterzeile, nie `null`), `public final Runnable open` (wird bei Enter/Klick ausgeführt).

#### `Activity.Entry` & `Activity.Kind` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/handler/Activity.java))
- `Activity.Kind`: `MESSAGE`, `WARNING`, `FILE`, `CREATED`, `CHANGED`, `DELETED`
- Felder von `Activity.Entry`:
  - `Date time` – Zeitstempel
  - `Kind kind` – Ereignistyp
  - `String text` – Anzeigetext bzw. Dateiname
  - `String detail` – übersetzter Typname bzw. Dateibesitzer (für Logik **nicht** auf Text vergleichen, sondern `context` prüfen!)
  - `File file` – erzeugte Datei bei `Kind.FILE`, sonst `null`
  - `Context context` – Datensatz-Kontext (z. B. `Context.getInvoice()`, `Context.getContact()`), oder `null`
  - `int id` – Datenbank-ID (`ids`) des Datensatzes, oder `0`
  - `boolean draft` – `true` bei Vorschauen oder Zwischen-PDFs (z. B. vor ZUGFeRD-Einbettung); **bei Festschreibung/Archivierung immer `!entry.draft` prüfen!**
- Hilfsmethoden: `hasRecord()`, `hasFile()`, `matches(String needle)`

#### `DataPanel` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/ui/panels/DataPanel.java))
Relevante Methoden in `onView`:
- `DatabaseObject getDataOwner()` – der angezeigte Datensatz (`Item`, `Contact`, `Product`, `Expense`, `Revenue` …; für gespeicherte Datensätze `owner != null && owner.__getIDS() > 0` prüfen)
- `void setDataOwner(DatabaseObject object, boolean populateData)` – zeigt einen Datensatz (neu) an
- `void setPluginBadge(JComponent badge)` – kleine Markierung im Kopfbereich neben dem Status
- `void setPluginBanner(JComponent banner)` – Banner über die volle Breite unterhalb der Werkzeugleiste (z. B. Statuszeile + Schaltflächen)
- `void setContentLocked(boolean locked)` / `boolean isContentLocked()` – sperrt Inhaltsfelder, Positionen und Löschen (Zahlungsstatus, Mahnungen und Export bleiben bedienbar)
- `void setLockedDocument(File file)` / `File getLockedDocument()` – setzt die archivierte Datei an der Ansicht (`addLockedDocumentProvider` ist zuverlässiger, da es auch ohne neu gezeichnete Ansicht greift)
- `boolean hasUnsavedChanges()` – ob ungespeicherte Änderungen vorliegen

> OpenYaBS entfernt `pluginBadge`, `pluginBanner` und `contentLocked` automatisch vor jedem Neuaufbau der Ansicht sowie beim Stoppen eines Plugins mit `onView`-Listener und ruft anschließend alle verbleibenden aktiven `onView`-Listener erneut auf.

#### `DatabaseObjectModifier` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/db/common/DatabaseObjectModifier.java))
- `DatabaseObject modifyOnExplode(DatabaseObject object)` – beim Erzeugen/Laden eines Datensatzes
- `DatabaseObject modifyOnSave(DatabaseObject object) throws ChangeNotApprovedException` – **vor** dem Speichern; Felder anpassen oder `new ChangeNotApprovedException(object)` werfen, um das Speichern abzubrechen
- `DatabaseObject executeAfterCreate(DatabaseObject object)` – nach dem Neuanlegen eines Datensatzes
- `DatabaseObject executeAfterSave(DatabaseObject object)` – nach jedem Speichern
- `Map<String, Object> modifyOnResolve(Map<String, Object> map)` – beim Auflösen von Referenzen
- `DatabaseObject modifyOnDelete(DatabaseObject object) throws ChangeNotApprovedException` – **vor** dem Löschen; `new ChangeNotApprovedException(object)` blockiert das Löschen

#### `JournalExport` & `JournalExportContext` ([JournalExport](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/JournalExport.java), [JournalExportContext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/JournalExportContext.java))
- `JournalExport`:
  - `String title()` – Menüeintrag im *Export*-Menü des Journals
  - `default String tooltip()` – optionaler Tooltip (Standard: `null`)
  - `void export(JournalExportContext context)` – läuft im Swing-EDT beim Auswählen
  - `default Map<String, byte[]> adviserPackageEntries(JournalExportContext context) throws Exception` – läuft im Hintergrund beim Erstellen des Steuerberater-ZIPs; liefert `zipPfad -> DateiBytes` (z. B. `"meinexport/bericht.csv" -> bytes`)
- Felder von `JournalExportContext`:
  - `List<JournalCalc.Entry> entries` – geladene Journalzeilen (`obj`, `itemId`, `type`, `status`, `net`, `tax`, `gross`, `discount`, `open`, `date`, `number`, `contact`, `prename`, `street`, `city`, `country`, `group`, `account`, `description`, `rates`, `effect`, `counted`, `overpayment`)
  - `JournalCalc.Totals totals` – berechnete Summen
  - `Date from`, `Date to` – gewählter Zeitraum
  - `List<String> filters` – aktive Filterbeschreibungen
  - `Map<BigDecimal, String> rateLabels` – Beschriftungen der Steuersätze
  - `Component parent` – Elternkomponente für Dialoge (kann im Headless-/Hintergrundlauf `null` sein!)
  - `Consumer<File> onExported` / `notifyExported(File file)` – `context.notifyExported(file)` zeigt den Link zur exportierten Datei direkt im Journal an

#### `PrivacyContributor` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/PrivacyContributor.java))
- `default Date retentionUntil(Contact contact)` – liefert eine zusätzliche gesetzliche Aufbewahrungsfrist (z. B. 10 Jahre für Behandlungsakten nach § 630f Abs. 3 BGB) oder `null`
- `default Map<String, String> exportData(Contact contact)` – liefert zusätzliche Dateien (`zipEintrag -> UTF-8-Inhalt`, z. B. `"meinplugin_daten.json" -> json`) für das Art.-15/20-DSGVO-Export-ZIP
- `default void onDeleteFinally(Contact contact)` – wird aufgerufen, wenn ein Kontakt nach Ablauf aller Fristen endgültig gelöscht wird; eigene Plugin-Datensätze zu `contact.__getIDS()` hier löschen

#### `LockedDocumentProvider` ([Quelltext](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/api/LockedDocumentProvider.java))
- `File lockedDocument(DatabaseObject record)` – liefert die archivierte Originaldatei (auch wenn sie auf der Festplatte fehlt), falls gesperrt, sonst `null`
- `default String duplicateRefused(DatabaseObject record)` – fehlt die Archivdatei: Begründung zurückgeben, um ein Duplikat abzulehnen, oder `null` zum Erlauben
- `default List<String> duplicateWarnings(DatabaseObject record)` – Abweichungen zwischen aktuellem DB-Stand und gesperrtem Original, die der Benutzer vor Erstellung eines Duplikats bestätigen muss
- `default void duplicateCreated(DatabaseObject record, File missing, File duplicate)` – wird nach Erstellung eines gestempelten Duplikat-PDFs aufgerufen (z. B. für das Audit-Log)

---

## Praxisbeispiele (Groovy und Java)

### 1. Befehle, Hintergrundarbeit und eigene Tabs

Der Swing-EDT darf nie durch Datenbankabfragen, Dateizugriffe oder Netzwerkanfragen blockiert werden. Mit `ctx.background(work, then)` läuft die Arbeit im Hintergrund und aktualisiert die Oberfläche sicher im EDT.

**Java:**

```java
yabs.addCommand("Umsatzübersicht", "Öffnet einen Tab mit allen bezahlten Rechnungen", () -> {
    yabs.background(() -> yabs.select(
            "SELECT cnumber, cname, netvalue, taxvalue FROM items "
            + "WHERE inttype = 0 AND intstatus = " + mpv5.db.objects.Item.STATUS_PAID
            + " ORDER BY dateadded DESC"),
    rows -> {
        String[] cols = {"Nummer", "Titel", "Netto", "Steuer"};
        javax.swing.JTable table = new javax.swing.JTable(rows, cols);
        table.setAutoCreateRowSorter(true);
        yabs.openTab("Bezahlte Rechnungen (" + rows.length + ")", new javax.swing.JScrollPane(table));
    });
});
```

**Groovy:**

```groovy
yabs.addCommand('Umsatzübersicht', 'Öffnet einen Tab mit bezahlten Rechnungen', {
    yabs.background({
        yabs.select("SELECT cnumber, cname, netvalue, taxvalue FROM items WHERE inttype = 0 AND intstatus = ${mpv5.db.objects.Item.STATUS_PAID} ORDER BY dateadded DESC")
    }, { rows ->
        def table = new javax.swing.JTable(rows, ['Nummer', 'Titel', 'Netto', 'Steuer'] as Object[])
        table.autoCreateRowSorter = true
        yabs.openTab("Bezahlte Rechnungen (${rows.length})", new javax.swing.JScrollPane(table))
    })
})
```

---

### 2. Einstellungsseiten: lokale vs. datenbankweite Einstellungen

OpenYaBS bietet Plugins **zwei** Speicherorte für Einstellungen — wähle je nach Anwendungsfall den richtigen:

| Speicherort | API | Geltungsbereich | Geeignet für |
|---|---|---|---|
| **Lokale Plugin-Einstellungen** | `ctx.settings().get/set` | Datei `plugins/<sichereId>.properties` **nur auf diesem Rechner** | Lokale Pfade (Archivordner), lokale Ports, Fenster-Optionen |
| **Globale DB-Einstellungen** | `mpv5.globals.GlobalSettings.getProperty/setProperty` + `GlobalSettings.save()` | Gespeichert in der **OpenYaBS-Datenbank** (für alle Clients/Benutzer gemeinsam) | Geschäftsregeln, Stundensätze, Steuer-Optionen, Kontenzuordnungen |

> **Tipp:** Schlüssel in `GlobalSettings` immer mit einem eigenen Plugin-Präfix versehen (z. B. `"meinplugin.stundensatz"`).

**Java (Einstellungsseite mit `ctx.settings()`):**

```java
yabs.addSettingsPage("Mein Plugin", "Webhook-URL und Benachrichtigungen konfigurieren", () -> {
    javax.swing.JPanel panel = new javax.swing.JPanel(new java.awt.GridBagLayout());
    panel.setBorder(javax.swing.BorderFactory.createEmptyBorder(12, 12, 12, 12));
    java.awt.GridBagConstraints g = new java.awt.GridBagConstraints();
    g.insets = new java.awt.Insets(4, 6, 4, 6);
    g.anchor = java.awt.GridBagConstraints.WEST;

    javax.swing.JTextField urlField = new javax.swing.JTextField(yabs.settings().get("webhook.url", ""), 30);
    javax.swing.JCheckBox enabledBox = new javax.swing.JCheckBox("Benachrichtigungen aktivieren",
            yabs.settings().getBoolean("webhook.enabled", false));
    javax.swing.JButton saveBtn = new javax.swing.JButton("Speichern");
    saveBtn.addActionListener(e -> {
        yabs.settings().set("webhook.url", urlField.getText().trim());
        yabs.settings().setBoolean("webhook.enabled", enabledBox.isSelected());
        yabs.notify("Einstellungen gespeichert.");
    });

    g.gridx = 0; g.gridy = 0; panel.add(new javax.swing.JLabel("Webhook-URL:"), g);
    g.gridx = 1; panel.add(urlField, g);
    g.gridx = 1; g.gridy = 1; panel.add(enabledBox, g);
    g.gridx = 1; g.gridy = 2; panel.add(saveBtn, g);
    return panel;
});
```

---

### 3. Eigene Ergebnisse in „Alles durchsuchen“

Suchanbieter laufen bei jedem Tastendruck in **Alles durchsuchen** (`Umschalt Umschalt`) in einem **Hintergrund-Thread**. Mindestlänge prüfen (z. B. `>= 2` Zeichen), schnell antworten und Trefferzahl begrenzen.

```java
yabs.addSearchProvider(query -> {
    if (query == null || query.trim().length() < 2) {
        return java.util.Collections.emptyList();
    }
    String needle = query.trim().toLowerCase(java.util.Locale.ROOT);
    java.util.List<mpv5.plugin.api.SearchResult> out = new java.util.ArrayList<>();
    for (Vehicle v : loadMatchingVehicles(needle, 10)) {
        out.add(new mpv5.plugin.api.SearchResult(
                v.licensePlate + " – " + v.makeModel,
                "Kunde #" + v.contactId + " · Klick öffnet Fahrzeug",
                () -> openVehicleDialog(v)));
    }
    return out;
});
```

---

### 4. Auf Datensätze und erzeugte Dateien reagieren (`onActivity`)

Prüfe immer `entry.context` (sprachunabhängig) statt `entry.detail` (übersetzter Text), und prüfe bei `Activity.Kind.FILE` **immer `!entry.draft`**, damit Vorschauen oder Zwischen-PDFs nicht als endgültige Dokumente behandelt werden!

```java
yabs.onActivity(entry -> {
    // 1. Auf neu angelegte Rechnungen reagieren
    if (entry.kind == mpv5.handler.Activity.Kind.CREATED
            && mpv5.db.common.Context.getInvoice().equals(entry.context)) {
        yabs.notify("Neue Rechnung #" + entry.id + ": " + entry.text);
    }

    // 2. Auf erzeugte (nicht vorläufige) Exportdateien reagieren
    if (entry.kind == mpv5.handler.Activity.Kind.FILE
            && !entry.draft
            && entry.hasFile()
            && mpv5.db.common.Context.getInvoice().equals(entry.context)) {
        java.io.File exported = entry.file;
        int invoiceId = entry.id;
        yabs.background(() -> archiveCopy(invoiceId, exported),
                ok -> yabs.notify("Archiviert: " + exported.getName()));
    }
});
```

---

### 5. Speichern oder Löschen prüfen und verhindern (`addRecordModifier`)

Wirf `new ChangeNotApprovedException(object)` in `modifyOnSave` oder `modifyOnDelete`, um das Speichern bzw. Löschen sauber abzubrechen.

**Java:**

```java
import java.util.Map;
import javax.swing.JOptionPane;
import mpv5.db.common.DatabaseObject;
import mpv5.db.common.DatabaseObjectModifier;
import mpv5.db.objects.Item;
import mpv5.globals.Constants;
import mpv5.ui.panels.ChangeNotApprovedException;

yabs.addRecordModifier(new DatabaseObjectModifier() {
    @Override
    public DatabaseObject modifyOnSave(DatabaseObject object) throws ChangeNotApprovedException {
        if (object instanceof Item) {
            Item item = (Item) object;
            if (item.__getInttype() == Constants.TYPE_INVOICE
                    && (item.__getDescription() == null || item.__getDescription().trim().isEmpty())) {
                int choice = JOptionPane.showConfirmDialog(
                        null,
                        "Diese Rechnung hat noch keine Beschreibung. Trotzdem speichern?",
                        "Rechnungsprüfung",
                        JOptionPane.YES_NO_OPTION,
                        JOptionPane.WARNING_MESSAGE);
                if (choice != JOptionPane.YES_OPTION) {
                    throw new ChangeNotApprovedException(item);
                }
            }
        }
        return object;
    }

    @Override
    public DatabaseObject modifyOnDelete(DatabaseObject object) throws ChangeNotApprovedException {
        return object;
    }

    @Override public DatabaseObject modifyOnExplode(DatabaseObject object) { return object; }
    @Override public DatabaseObject executeAfterCreate(DatabaseObject object) { return object; }
    @Override public DatabaseObject executeAfterSave(DatabaseObject object) { return object; }
    @Override public Map<String, Object> modifyOnResolve(Map<String, Object> map) { return map; }
});
```

**Groovy (Map-Coercion):**

```groovy
import mpv5.db.common.DatabaseObjectModifier
import mpv5.db.objects.Contact
import mpv5.ui.panels.ChangeNotApprovedException

yabs.addRecordModifier([
    modifyOnSave: { obj ->
        if (obj instanceof Contact && obj.__getCname()?.trim()?.isEmpty()) {
            yabs.error('Kontaktname darf nicht leer sein.')
            throw new ChangeNotApprovedException(obj)
        }
        obj
    },
    modifyOnDelete    : { o -> o },
    modifyOnExplode   : { o -> o },
    executeAfterCreate: { o -> o },
    executeAfterSave  : { o -> o },
    modifyOnResolve   : { m -> m }
] as DatabaseObjectModifier)
```

---

### 6. Datensatz-Ansichten dekorieren und sperren (`onView`)

Füge jeder `DataPanel`-Ansicht (Rechnungen, Kontakte, Produkte, Ausgaben, Einnahmen …) ein Badge im Kopfbereich, ein interaktives Banner mit Schaltflächen oder eine Inhaltssperre hinzu.

```java
import java.awt.Color;
import java.awt.FlowLayout;
import javax.swing.BorderFactory;
import javax.swing.JButton;
import javax.swing.JLabel;
import javax.swing.JPanel;
import mpv5.db.common.DatabaseObject;
import mpv5.db.objects.Item;

yabs.onView(view -> {
    DatabaseObject owner = view.getDataOwner();
    if (!(owner instanceof Item) || owner.__getIDS() <= 0) {
        return;
    }
    Item invoice = (Item) owner;

    // 1. Badge im Kopfbereich neben dem Status
    if (invoice.__getIntstatus() == Item.STATUS_PAID) {
        JLabel badge = new JLabel("  BEZAHLT  ");
        badge.setOpaque(true);
        badge.setBackground(new Color(220, 252, 231));
        badge.setForeground(new Color(22, 101, 52));
        view.setPluginBadge(badge);
    }

    // 2. Banner mit Schaltfläche unterhalb der Werkzeugleiste
    JPanel banner = new JPanel(new FlowLayout(FlowLayout.LEFT, 8, 4));
    banner.setBackground(new Color(239, 246, 255));
    banner.setBorder(BorderFactory.createMatteBorder(0, 0, 1, 0, new Color(147, 197, 253)));
    banner.add(new JLabel("Zusatzdaten für " + invoice.__getCnumber()));
    JButton editBtn = new JButton("Details bearbeiten…");
    editBtn.addActionListener(e -> {
        // Nach Änderungen alle offenen Ansichten dieses Datensatzes aktualisieren:
        yabs.refreshView(invoice);
    });
    banner.add(editBtn);
    view.setPluginBanner(banner);

    // 3. Optional Inhaltsfelder und Löschen sperren (Zahlungsstatus & Export bleiben aktiv)
    // view.setContentLocked(true);
});
```

---

### 7. Eigene Vorlagen-Platzhalter (`addTemplateFields`)

Stelle eigene Plugin-Felder für beliebige LibreOffice-`.odt`- oder `.fodt`-Vorlagen bereit!

- Jeder Eintrag `"meinplugin.feldname" -> wert` in der zurückgegebenen Map steht in Vorlagen als **`[meinplugin.feldname]`** zur Verfügung.
- Schlüssel immer mit einem kurzen Plugin-Präfix versehen (`meinplugin.*`), damit es keine Kollisionen mit eingebauten Feldern (`item.*`, `contact.*`, `companyinfo.*`, `template.*`) gibt.
- Für leere optionale Felder `""` statt `null` zurückgeben, damit im erzeugten Dokument kein unersetzter Platzhalter `[meinplugin.feld]` stehen bleibt.

```java
yabs.addTemplateFields(obj -> {
    java.util.Map<String, Object> fields = new java.util.LinkedHashMap<>();
    if (obj instanceof mpv5.db.objects.Item) {
        mpv5.db.objects.Item item = (mpv5.db.objects.Item) obj;
        fields.put("meinplugin.projektCode", loadProjectCode(item.__getIDS())); // "" wenn leer
        fields.put("meinplugin.kundenRef", "K-" + item.__getContactsids());
    }
    return fields;
});
```

**Fertige `.fodt`-Vorlagen im JAR mitliefern (Java):** Vorlagen unter `src/main/resources/com/example/meinplugin/templates/` ablegen und einen Befehl anbieten, der sie über `MeinPlugin.class.getResourceAsStream(...)` und `mpv5.ui.dialogs.DialogForFile` abspeichert (vollständiges Beispiel: [`WorkshopPlugin.java`](https://github.com/anti43/openyabs/blob/master/plugins/workshop/src/main/java/org/openyabs/workshop/WorkshopPlugin.java)).

---

### 8. Journal-Export und Steuerberater-ZIP (`addJournalExport`)

Ergänzt sowohl einen eigenen Eintrag im *Export*-Menü des Journals als auch automatische Zusatzdateien im Steuerberater-ZIP:

```java
import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.Collections;
import java.util.Map;
import mpv5.handler.JournalCalc;
import mpv5.plugin.api.JournalExport;
import mpv5.plugin.api.JournalExportContext;
import mpv5.ui.dialogs.DialogForFile;

yabs.addJournalExport(new JournalExport() {
    @Override
    public String title() {
        return "Eigener Buchhaltungs-CSV-Export";
    }

    @Override
    public String tooltip() {
        return "Exportiert alle gezählten Journalzeilen als UTF-8-CSV mit Semikolon.";
    }

    @Override
    public void export(JournalExportContext ctx) {
        DialogForFile chooser = new DialogForFile(DialogForFile.FILES_ONLY, "journal-export.csv");
        if (!chooser.saveFile()) {
            return;
        }
        try {
            File target = chooser.getFile();
            Files.write(target.toPath(), renderCsv(ctx).getBytes(StandardCharsets.UTF_8));
            ctx.notifyExported(target); // zeigt anklickbaren Dateilink im Journal
            yabs.notify("Exportiert: " + target.getName());
        } catch (Exception e) {
            yabs.error("Export fehlgeschlagen: " + e.getMessage());
        }
    }

    @Override
    public Map<String, byte[]> adviserPackageEntries(JournalExportContext ctx) {
        byte[] bytes = renderCsv(ctx).getBytes(StandardCharsets.UTF_8);
        return Collections.singletonMap("eigener-export/journal.csv", bytes);
    }

    private String renderCsv(JournalExportContext ctx) {
        StringBuilder sb = new StringBuilder("Datum;Nummer;Kontakt;Netto;Steuer;Brutto\n");
        for (JournalCalc.Entry e : ctx.entries) {
            if (!e.counted) {
                continue;
            }
            sb.append(e.date).append(';')
              .append(e.number).append(';')
              .append(e.contact).append(';')
              .append(e.net).append(';')
              .append(e.tax).append(';')
              .append(e.gross).append('\n');
        }
        return sb.toString();
    }
});
```

---

### 9. E-Mail-Warnungen und E-Rechnung überspringen

Nützlich für besonders schützenswerte Dokumente (z. B. Gesundheitsdaten nach Art. 9 DSGVO) oder steuerbefreite Leistungen, die nicht der E-Rechnungspflicht unterliegen:

```java
// 1. Warnung vor dem E-Mail-Versand (Einzelversand: Ja/Nein-Dialog; Stapel: Protokoll & überspringen)
yabs.addMailWarningProvider(obj -> {
    if (obj instanceof mpv5.db.objects.Item) {
        mpv5.db.objects.Item item = (mpv5.db.objects.Item) obj;
        if (containsConfidentialNotes(item.__getIDS())) {
            return "Diese Rechnung enthält vertrauliche Hinweise. Trotzdem unverschlüsselt per E-Mail senden?";
        }
    }
    return null; // keine Warnung
});

// 2. ZUGFeRD / XRechnung überspringen und normales PDF verwenden
yabs.addEInvoiceSkipRule(item -> isExemptFromEInvoice(item.__getIDS()));
```

---

### 10. DSGVO-Fristen, Datenexport und endgültige Löschung (`addPrivacyContributor`)

Speichert dein Plugin personenbezogene Daten zu einem `Contact`, binde einen `PrivacyContributor` ein — dann berücksichtigen OpenYaBS' DSGVO-Werkzeuge (*Datenschutz / DSGVO*) automatisch deine Aufbewahrungsfristen, packen deine Daten ins Art.-15/20-Export-ZIP und löschen sie beim endgültigen Entfernen:

```java
import java.util.Collections;
import java.util.Date;
import java.util.Map;
import mpv5.db.objects.Contact;
import mpv5.plugin.api.PrivacyContributor;

yabs.addPrivacyContributor(new PrivacyContributor() {
    @Override
    public Date retentionUntil(Contact contact) {
        // Datum zurückgeben, wenn das Plugin eine längere Aufbewahrung erfordert, sonst null
        return loadRetentionEndDate(contact.__getIDS());
    }

    @Override
    public Map<String, String> exportData(Contact contact) {
        String json = exportPluginRecordsAsJson(contact.__getIDS());
        if (json == null) {
            return Collections.emptyMap();
        }
        return Collections.singletonMap("meinplugin_kontaktdaten.json", json);
    }

    @Override
    public void onDeleteFinally(Contact contact) {
        deletePluginRecordsForContact(contact.__getIDS());
    }
});
```

---

### 11. Archivierte Originale gesperrter Belege (`addLockedDocumentProvider`)

Schreibt ein Plugin einen Beleg samt archivierter Originaldatei fest, registriere einen `LockedDocumentProvider`. Beim Klicken auf Drucken, PDF, Vorschau, ODT oder E-Rechnung fragt OpenYaBS alle Provider und öffnet das archivierte Original statt eine neue Datei zu erzeugen — selbst wenn die Ansicht noch nicht neu geladen wurde. Fehlt die Datei auf der Platte, bietet OpenYaBS ein gestempeltes Duplikat an, das der Provider steuern und protokollieren kann:

```java
import java.io.File;
import java.util.List;
import mpv5.db.common.DatabaseObject;
import mpv5.plugin.api.LockedDocumentProvider;

yabs.addLockedDocumentProvider(new LockedDocumentProvider() {
    @Override
    public File lockedDocument(DatabaseObject record) {
        return findArchivedFileOrNull(record); // File auch dann zurückgeben, wenn !file.exists()
    }

    @Override
    public String duplicateRefused(DatabaseObject record) {
        return hasTamperedData(record) ? "Datensatz weicht vom festgeschriebenen Hash ab." : null;
    }

    @Override
    public List<String> duplicateWarnings(DatabaseObject record) {
        return findCustomerAddressDifferences(record); // Benutzer muss Abweichungen bestätigen
    }

    @Override
    public void duplicateCreated(DatabaseObject record, File missing, File duplicate) {
        logDuplicateAuditEntry(record, missing, duplicate);
    }
});
```

---

### 12. Mehrsprachige Plugins und i18n (`addTranslationBundle`, `tr`)

OpenYaBS bringt eine eigene, pro Plugin-ID getrennte Übersetzungs-API mit `java.text.MessageFormat`-Unterstützung (`{0}`, `{1}`, …) und automatischem Aufräumen beim Stoppen mit.

**Fallback-Kette:** exakte Locale (`de_AT`) → Basissprache (`de`, erkennt automatisch OpenYaBS-Namen wie `DE-Yabs-2.0`) → `en` → `fallback` (bei `trOrDefault`) → `key`.

**Java (UTF-8-`.properties`-Dateien in den JAR-Ressourcen):**

`src/main/resources/com/example/meinplugin/i18n/messages_de.properties`:
```properties
plugin.name=Mein Plugin
cmd.hello.title=Hallo sagen
cmd.hello.msg=Hallo {0}, OpenYaBS {1} läuft!
```

`src/main/resources/com/example/meinplugin/i18n/messages_en.properties`:
```properties
plugin.name=My Plugin
cmd.hello.title=Say hello
cmd.hello.msg=Hello {0}, running on OpenYaBS {1}!
```

Registrieren in `start(ExtensionContext yabs)`:
```java
ClassLoader cl = MeinPlugin.class.getClassLoader();
yabs.addTranslationBundle("en", "/com/example/meinplugin/i18n/messages_en.properties", cl);
yabs.addTranslationBundle("de", "/com/example/meinplugin/i18n/messages_de.properties", cl);

String msg = yabs.tr("cmd.hello.msg", "Alice", yabs.yabsVersion());
String activeLang = yabs.language(); // z. B. "de", "de_DE", "en"
```

**Groovy (Inline-Maps):**
```groovy
yabs.addTranslations('en', [greet: 'Hello {0}!', title: 'My Tool'])
yabs.addTranslations('de', [greet: 'Hallo {0}!', title: 'Mein Werkzeug'])

yabs.addCommand(yabs.tr('title'), '', {
    yabs.notify(yabs.tr('greet', 'Welt'))
})
```

---

### 13. Eigene Datenbanktabellen und datenbankübergreifendes JDBC

OpenYaBS unterstützt **H2** (Standard, im Derby-Kompatibilitätsmodus), **Apache Derby**, **MySQL / MariaDB** und **PostgreSQL**.

- `ctx.select(sql)` und `ctx.execute(sql)` sind praktisch für schnelle Abfragen, nehmen aber reines SQL entgegen und schlucken SQL-Fehler.
- Für produktive Plugins mit eigenen Tabellen oder Benutzereingaben nutze **JDBC `PreparedStatement`** auf der OpenYaBS-Datenbankverbindung und sichere den Zugriff immer über `hasDatabase()` ab (wichtig für Headless-Tests und Datenbankwechsel):

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import mpv5.db.common.DatabaseConnection;

public static boolean hasDatabase() {
    try {
        return DatabaseConnection.getConnector() != null
                && DatabaseConnection.getConnector().getConnection() != null;
    } catch (Throwable t) {
        return false;
    }
}

public static Connection connection() throws SQLException {
    DatabaseConnection dc = DatabaseConnection.getConnector();
    Connection c = dc == null ? null : dc.getConnection();
    if (c == null) {
        throw new SQLException("Keine aktive OpenYaBS-Datenbankverbindung");
    }
    return c;
}

public static void initSchema(Connection conn) throws SQLException {
    // Tabellennamen immer mit eigenem Plugin-Präfix versehen!
    // Portable SQL-Typen nutzen: INT, BIGINT, VARCHAR(...), CLOB/TEXT, TIMESTAMP.
    try (Statement st = conn.createStatement()) {
        st.execute("CREATE TABLE IF NOT EXISTS myp_notes ("
                + "item_id INT PRIMARY KEY, "
                + "note VARCHAR(2000) NOT NULL, "
                + "updated_at VARCHAR(32) NOT NULL)");
    } catch (SQLException e) {
        // Älteres Apache Derby kennt kein IF NOT EXISTS (SQLState X0Y32 = Tabelle existiert bereits)
        if (!"X0Y32".equalsIgnoreCase(e.getSQLState())) {
            throw e;
        }
    }
}
```

**Tipps für datenbankübergreifendes SQL:**
- Eigene Tabellen immer mit eindeutigem Plugin-Präfix benennen (z. B. `ws_`, `hp_`, `verein_`, `gobd_`).
- Benutzereingaben niemals per String-Konkatenation ins SQL einbauen — immer `?`-Parameter im `PreparedStatement` verwenden.
- Die gemeinsame OpenYaBS-`Connection` **niemals schließen** (`close()`)! Nur eigene `Statement`, `PreparedStatement` und `ResultSet` per `try (...)` schließen.
- Datenbankspezifische `UPSERT`-Dialekte (`ON CONFLICT`, `MERGE`, `ON DUPLICATE KEY`) vermeiden; portabel ist `UPDATE ... WHERE id = ?` und bei `executeUpdate() == 0` ein `INSERT INTO ...`.
- ISO-Daten als `VARCHAR(10)` (`YYYY-MM-DD`) verhalten sich über H2, Derby, MySQL und PostgreSQL hinweg zeitzonenfrei und identisch.

---

### 14. Arbeiten mit OpenYaBS-Fachobjekten (`DatabaseObject`, `Context`)

Häufig genutzte OpenYaBS-Klassen in Plugins:

| Aufgabe | Code |
|---|---|
| Einen Datensatz per ID laden | `Item inv = (Item) DatabaseObject.getObject(Context.getInvoice(), itemId);` |
| Alle Datensätze eines Typs laden | `ArrayList<DatabaseObject> list = DatabaseObject.getObjects(Context.getContact());` |
| Neuen Datensatz anlegen & speichern | `Product p = new Product(); p.setInttype(Product.TYPE_SERVICE); p.setCnumber("SVC-1"); p.setCname("Beratung"); p.setExternalnetvalue(new BigDecimal("100.00")); p.save(true);` |
| Rechnungspositionen lesen | `SubItem[] lines = item.getSubitems();` |
| Rechnungssummen lesen | `item.getGrossAmount()`, `item.getNetAfterDiscount()`, `item.__getNetvalue()`, `item.__getTaxvalue()` |
| Aktueller Benutzer | `User u = User.getCurrentUser();` |
| Datensatz in einem Tab öffnen | `mpv5.YabsViewProxy.instance().getIdentifierView().addTab(record);` |

**Wichtige `Context`-Methoden (`mpv5.db.common.Context`):**
`getInvoice()`, `getOrder()`, `getOffer()`, `getDelivery()`, `getConfirmation()`, `getCredit()`, `getPartPayment()`, `getDeposit()`, `getContact()`, `getCustomer()`, `getSupplier()`, `getProduct()`, `getProductGroup()`, `getSubItem()`, `getExpense()`, `getRevenue()`, `getTaxes()`, `getAccounts()`, `getGroup()`, `getUser()`, `getTemplate()`, `getSchedule()`, `getConversation()`.

**Wichtige Dokumenttyp-Konstanten (`mpv5.globals.Constants`):**
`TYPE_INVOICE` (0), `TYPE_ORDER` (1), `TYPE_OFFER` (2), `TYPE_DELIVERY_NOTE` (3), `TYPE_ORDER_CONFIRMATION` (4), `TYPE_CREDIT` (20), `TYPE_PART_PAYMENT` (21), `TYPE_DEPOSIT` (22), `TYPE_EXPENSE` (18), `TYPE_REVENUE` (19), `TYPE_PAYMENT` (23), `TYPE_CANCELLATION` (24).

**Wichtige `Item`-Statuskonstanten (`mpv5.db.objects.Item`):**
`STATUS_QUEUED`, `STATUS_IN_PROGRESS`, `STATUS_PAUSED`, `STATUS_FINISHED`, `STATUS_PAID`, `STATUS_CANCELLED`.

---

## Threads, mitgelieferte Bibliotheken und Best Practices

### Thread-Übersicht

| Callback / Methode | Thread | Regel |
|---|---|---|
| `YabsExtension.start`, `stop`, `onStop` | **Swing-EDT** | Kurz halten; aufwendige Start-Abfragen in `ctx.background(...)` auslagern. |
| `addCommand`-Aktion | **Swing-EDT** | Kurz halten; DB-/Datei-/Netzwerkarbeit über `ctx.background(...)`. |
| `addSettingsPage`-Supplier | **Swing-EDT** | Swing-Komponenten direkt erzeugbar. |
| `onActivity`, `onView` | **Swing-EDT** | `DataPanel`-Badges/-Banner sicher aktualisierbar; keine langsamen Abfragen. |
| `addSearchProvider` | **Hintergrund-Thread** | Thread-sicher und schnell halten; keine Swing-Komponenten direkt anfassen (`SearchResult.open` läuft bei Auswahl im EDT). |
| `JournalExport.export` | **Swing-EDT** | Dialoge sicher möglich; große Exporte über `background(...)`. |
| `JournalExport.adviserPackageEntries` | **Hintergrund-Thread** | Darf **keine** modalen Swing-Dialoge öffnen (`ctx.parent` kann `null` sein). |
| `background(work, then)` | `work`: Daemon-Thread<br>`then`: Swing-EDT | Standardweg für länger laufende Aufgaben mit UI-Rückmeldung. |

### Bereits in OpenYaBS mitgelieferte Bibliotheken (`lib/` & Laufzeit)

Plugins erben automatisch den Klassenpfad von OpenYaBS (Parent-ClassLoader). Wichtige bereits enthaltene Bibliotheken (in Java als `compileOnly` einbinden, in Groovy direkt importieren):

- **Java 21** Standardbibliothek (`java.net.http.HttpClient`, `java.time.*`, `javax.crypto.*` usw.)
- **Apache Groovy 4.0.24** (ohne Apache Ivy / `@Grab`)
- **Jackson 2.22** (`com.fasterxml.jackson.databind.ObjectMapper` – JSON lesen/schreiben)
- **Apache PDFBox 3.0.8** (PDFs prüfen, erzeugen, stempeln)
- **Apache Commons IO 2.17**, **Commons Lang**, **Commons Codec**
- **FlatLaf 3.5.4** (modernes Swing Look & Feel)
- **ODFDOM** / **XDocReport** (ODT-Dokumente)
- **Mustangproject** (ZUGFeRD-/XRechnung-Bibliotheken)
- **H2 2.3**, **Derby**, **PostgreSQL**, **MySQL** JDBC-Treiber

### UI-Helfer für einheitliches Design

Damit sich Einstellungsseiten und Tabs optisch nahtlos einfügen (inkl. Dark Mode und HiDPI-Skalierung), kannst du OpenYaBS' Swing-Helfer mitnutzen:
- `mpv5.ui.modern.ModernTheme` (`px(int)` für HiDPI, `font(delta, style)`, `accent()`, `muted()`, `roomy(JTextField)`)
- `mpv5.ui.modern.Card`, `mpv5.ui.modern.Applets`, `mpv5.ui.modern.PrimaryButton` (siehe [`CashRegister.java`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/builtin/CashRegister.java))
- `mpv5.ui.dialogs.DialogForFile` (Datei-/Ordner-Auswahldialoge)

---

## Plugins testen und debuggen

### Headless-Unit-Tests mit JUnit 5 (ohne GUI!)

`ExtensionManager` lässt sich in Unit-Tests direkt mit einem temporären Verzeichnis und einem minimalen Stub-`Host` starten. So testest du Registrierung, Befehle, Suchanbieter, i18n, Vorlagenfelder, Aufräumen beim Stoppen und JAR-Paketierung schnell und deterministisch:

```java
import static org.junit.jupiter.api.Assertions.*;

import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import javax.swing.JComponent;
import mpv5.plugin.ExtensionManager;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

class HalloPluginTest {

    @TempDir
    Path tempDir;

    static final class StubHost implements ExtensionManager.Host {
        final List<String> messages = new ArrayList<>();
        final List<String> errors = new ArrayList<>();
        @Override public void openTab(String title, JComponent content) {}
        @Override public void notify(String message) { messages.add(message); }
        @Override public void ui(Runnable r) { r.run(); }
        @Override public void changed() {}
        @Override public void error(String plugin, Throwable t) { errors.add(plugin + ": " + t); }
    }

    @Test
    void startetRegistriertBefehlUebersetztUndRaeumtAuf() {
        StubHost host = new StubHost();
        ExtensionManager mgr = new ExtensionManager(tempDir.toFile(), host);

        ExtensionManager.Installed inst = mgr.register(new HalloPlugin());
        assertTrue(mgr.start(inst));
        assertEquals(ExtensionManager.State.RUNNING, inst.getState());
        assertEquals(1, mgr.commands().size());
        assertTrue(host.errors.isEmpty());

        // Übersetzungen für verschiedene Locales prüfen
        assertEquals("Hallo sagen", mgr.translateForLocale(HalloPlugin.ID, "de_DE", "cmd.greet.title", null));
        assertEquals("Say hello", mgr.translateForLocale(HalloPlugin.ID, "en", "cmd.greet.title", null));

        // Befehl ausführen
        mgr.commands().get(0).action.run();
        assertFalse(host.messages.isEmpty());

        // Stoppen entfernt alle Beiträge
        mgr.stop(inst);
        assertEquals(0, mgr.contributions(HalloPlugin.ID));
        assertTrue(mgr.commands().isEmpty());
    }
}
```

Eigene SQL-Tabellen lassen sich direkt gegen eine In-Memory-H2-Datenbank testen:

```java
try (Connection conn = DriverManager.getConnection("jdbc:h2:mem:plugintest;MODE=Derby;DB_CLOSE_DELAY=-1")) {
    MeinPluginStore.initSchema(conn);
    // INSERT, SELECT, UPDATE prüfen …
}
```

### Debugging-Tipps

- **Groovy-Konsole (*Einstellungen › GroovyConsole*):** Perfekt zum interaktiven Ausprobieren von `DatabaseObject`-, `Context`- und Swing-Aufrufen gegen die laufende Datenbank.
- **Eingebauter Plugin-Editor (`F5`):** Findet Groovy-Syntaxfehler im Hintergrund und springt direkt in die Zeile.
- **Fehlermeldung im Plugin-Manager:** Gerät ein Plugin in den Zustand `FAILED`, stehen Exception-Typ und Meldung direkt unter *Einstellungen › Plugins*.
- **Protokollierung:** `mpv5.logging.Log.Debug(MeinPlugin.class, "Meldung oder Exception")` schreibt in das OpenYaBS-Log.

---

## Plugins mit KI-Coding-Agenten entwickeln

Die Plugin-Architektur von OpenYaBS eignet sich hervorragend für KI-Coding-Agenten (Claude Code, Codex, Cursor, Antigravity, GitHub Copilot usw.): Die gesamte öffentliche API besteht aus wenigen klaren Interfaces in `mpv5.plugin.api`, Plugins lassen sich ohne GUI über `ExtensionManager` + In-Memory-H2 testen, und fünf umfangreiche offizielle Java-Plugins liegen als Open-Source-Referenz direkt im Repository.

### Starter-Prompt: Groovy-Plugin (schnelle Automatisierung)

Kopieren, den Abschnitt **Ziel** anpassen und in deinen KI-Agenten einfügen:

```text
Schreibe ein eigenständiges OpenYaBS-Groovy-Plugin (.groovy) gemäß der OpenYaBS-Plugin-Dokumentation:
https://github.com/anti43/openyabs/wiki/Plugins-schreiben

Ziel:
<Beschreibe, was dein Plugin tun soll, z. B. "Füge einen Befehl hinzu, der alle überfälligen unbezahlten Rechnungen > 30 Tage als CSV exportiert, und zeige beim Öffnen überfälliger Rechnungen ein rotes Badge an.">

Anforderungen:
- Metadaten-Kopfkommentare ganz oben in der Datei: // @id, // @name, // @description, // @version, // @author, // @minYabsVersion 2.0.10.
- Nutze die gebundene Variable `yabs` (mpv5.plugin.api.ExtensionContext).
- Verwende KEIN @Grab (Ivy ist nicht gebündelt). Nur JDK 21, Groovy 4 und OpenYaBS-Klassen verwenden.
- Prüfe Datensatztypen über mpv5.db.common.Context (z. B. Context.getInvoice()) und mpv5.globals.Constants.TYPE_*, niemals über sprachabhängige Strings wie "Rechnung".
- Prüfe in onActivity bei FILE-Ereignissen immer !entry.draft.
- Lagere langsame DB-/Datei-/Netzwerkarbeit in yabs.background({ ... }, { ... }) aus, damit der Swing-EDT flüssig bleibt.
- Saubere Fehlerbehandlung und ggf. Aufräumen in onStop = { ... }.
```

### Starter-Prompt: Java-Plugin (vollständiges Modul mit Gradle & Tests)

Kopieren, den Abschnitt **Ziel** anpassen und in deinen KI-Agenten einfügen:

```text
Erstelle ein OpenYaBS-Java-Plugin-Projekt (Gradle, Java 21) gemäß der OpenYaBS-Plugin-Dokumentation:
https://github.com/anti43/openyabs/wiki/Plugins-schreiben

Orientiere dich an den offiziellen Plugins unter https://github.com/anti43/openyabs/tree/master/plugins (insbesondere plugins/workshop und plugins/verein).

Ziel:
<Beschreibe dein Fach-Plugin: eigene Tabellen, Banner/Dialoge, Einstellungsseite, Befehle, Vorlagen-Platzhalter, Exporte, Prüfregeln usw.>

Technische Anforderungen:
1. Implementiere mpv5.plugin.api.YabsExtension (Java 21, minYabsVersion "2.0.10") und registriere die Klasse in src/main/resources/META-INF/services/mpv5.plugin.api.YabsExtension.
2. Saubere Trennung in *Plugin (Einstiegspunkt), *Store (datenbankübergreifendes JDBC mit PreparedStatement & GlobalSettings), *Validator (reine testbare Logik + Vorlagenfelder) und *Ui (Swing-Seiten/Dialoge).
3. Datenbankinitialisierung in start(ctx) mit hasDatabase() absichern, damit Headless-Tests und Datenbankwechsel sauber funktionieren.
4. Nutze die OpenYaBS-Plugin-i18n-API (addTranslationBundle + ctx.tr) mit UTF-8-Dateien messages_de.properties und messages_en.properties (identische Schlüssel).
5. Eigene Tabellen und Vorlagen-Platzhalter (z. B. [meinplugin.*]) mit eigenem Präfix versehen; bei leeren Feldern "" statt null zurückgeben.
6. Die gemeinsame JDBC-Connection von OpenYaBS niemals schließen (nur Statement/PreparedStatement/ResultSet).
7. Schreibe JUnit-5-Tests für: ServiceLoader-Erkennung, Schlüsselgleichheit der Übersetzungsdateien, reine Prüf-/Vorlagenlogik, SQL-Store gegen In-Memory-H2 (jdbc:h2:mem:...;MODE=Derby) und Headless-ExtensionManager-Start/Stopp.
8. Mit `./gradlew test jar` prüfen und sicherstellen, dass META-INF/services/mpv5.plugin.api.YabsExtension im gebauten JAR liegt.
```

### Checkliste typischer KI-Stolperfallen

Beim Prüfen von KI-generierten Plugins lohnt sich ein kurzer Blick auf diese häufigen Fehlerquellen:

1. **Falsches Plugin-Paket:** Immer **`mpv5.plugin.api.YabsExtension`** + **`ExtensionContext`** verwenden, *niemals* das veraltete `mpv5.pluginhandling.YabsPlugin` / `plugin.Main`.
2. **Fehlende `ServiceLoader`-Datei:** Java-JARs **müssen** `META-INF/services/mpv5.plugin.api.YabsExtension` (exakter Dateiname!) mit dem vollqualifizierten Klassennamen enthalten.
3. **Kopfkommentare nach `import` in Groovy:** Die Tags `// @name`, `// @id` usw. werden nur ganz am Anfang der Datei vor der ersten Code-/Import-Zeile gelesen.
4. **`@Grab` in Groovy:** Apache Ivy ist in OpenYaBS nicht enthalten; `@Grab` schlägt fehl. Für externe Bibliotheken Java + Gradle nutzen.
5. **Sprachabhängige Vergleiche in `onActivity`:** `Context.getInvoice().equals(entry.context)` nutzen statt `entry.detail == "Rechnung"` (sonst funktioniert es in englischer Oberfläche nicht).
6. **`entry.draft` vergessen:** Vorschauen und Zwischen-PDFs lösen `Activity.Kind.FILE` mit `entry.draft == true` aus — beim Archivieren/Festschreiben immer überspringen.
7. **Swing-EDT blockiert:** Langsame DB-Abfragen, Dateiexporte oder HTTP-Aufrufe gehören in `ctx.background(work, then)`.
8. **Fehlender `hasDatabase()`-Guard in `start(ctx)`:** Bei Headless-Tests oder Datenbankwechseln kann `start(ctx)` ohne aktive Datenbankverbindung laufen.
9. **Gemeinsame JDBC-`Connection` geschlossen:** `DatabaseConnection.getConnector().getConnection()` niemals in ein `try (...)` setzen — das Schließen trennt OpenYaBS von der Datenbank!
10. **Falscher Einstellungsbereich:** `ctx.settings()` gilt nur lokal auf einem Rechner (`plugins/<id>.properties`); für gemeinsame Geschäftsregeln in einer Mehrbenutzer-Datenbank `GlobalSettings` verwenden.
11. **`ChangeNotApprovedException`-Konstruktor:** `throw new ChangeNotApprovedException(object)` erwartet das `DatabaseObject`, keinen Text-String — Hinweise vorher per `JOptionPane` oder `ctx.error(...)` anzeigen.
12. **Unersetzte `[meinplugin.key]`-Platzhalter:** Alle dokumentierten Vorlagenfelder bei leerem Wert mit `""` statt `null` befüllen.

---

## Offizielle Plugins als Referenz

Die offiziellen Open-Source-Plugins im OpenYaBS-Repository zeigen bewährte Muster für jeden Teil der API:

| Plugin | Quelltext | Beste Referenz für |
|---|---|---|
| **Kfz-Werkstatt** | [`plugins/workshop`](https://github.com/anti43/openyabs/tree/master/plugins/workshop) | Zweisprachige i18n-Bundles (`addTranslationBundle` / `tr`), eigene JDBC-Tabellen (`WorkshopStore`), `onView`-Banner + Dialoge, `addTemplateFields` + `.fodt`-Vorlagen, `modifyOnSave`-Prüfung, JUnit-5-Tests |
| **Vereinsverwaltung (e.V.)** | [`plugins/verein`](https://github.com/anti43/openyabs/tree/master/plugins/verein) | Massen-Rechnungserstellung (`Item.save(true)`), SEPA-Sammellastschrift-XML, eigener Übersichts-Tab, zweisprachiges i18n, Starter-Produktimport |
| **DATEV-Export** | [`plugins/datev`](https://github.com/anti43/openyabs/tree/master/plugins/datev) | `addJournalExport` (interaktives CSV + `adviserPackageEntries` im Steuerberater-ZIP), `JournalLoader.loadAllResult`, Prüf-Dialog |
| **Heilpraktiker & GebüH** | [`plugins/heilpraktiker`](https://github.com/anti43/openyabs/tree/master/plugins/heilpraktiker) | `addPrivacyContributor` (DSGVO-Fristen, Art.-15/20-JSON-Export, endgültiges Löschen), `addMailWarningProvider`, `addEInvoiceSkipRule`, JSON-Katalog im JAR, AES-256-GCM-Verschlüsselung in `ctx.dataFolder()` |
| **GoBD-Konformität** | [`plugins/gobd`](https://github.com/anti43/openyabs/tree/master/plugins/gobd) | `addLockedDocumentProvider` (archivierte Originale + Duplikate), `onView`-Inhaltssperren, `onActivity`-Dateiverarbeitung, `addSearchProvider`, JDBC-Transaktionen, Z1-Prüfer-Tab, Groovy→Java-ID-Migration |
| **Aktivitätsjournal** *(eingebaut)* | [`ActivityJournal.java`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/builtin/ActivityJournal.java) | Kompaktes ~170-Zeilen-Beispiel mit `onActivity`, `addCommand`, `addSearchProvider`, `addSettingsPage`, `ctx.settings()` und `ctx.dataFolder()` |
| **Kasse** *(eingebaut)* | [`CashRegister.java`](https://github.com/anti43/openyabs/blob/master/src/main/java/mpv5/plugin/builtin/CashRegister.java) | Eingebetteter HTTP-Server (`start`/`stop`), moderne OpenYaBS-UI-Karten (`ModernTheme`, `Card`, `Applets`, `PrimaryButton`) |

---

## Klassische Plugins (Legacy)

Plugins älterer YaBS-Versionen (eine Klasse `plugin.Main`, die `mpv5.pluginhandling.YabsPlugin` implementiert und pro Benutzer in der Datenbank gespeichert wird) funktionieren aus Kompatibilitätsgründen weiterhin und stehen unten unter *Einstellungen › Plugins* im Abschnitt *Klassische Plugins (Datenbank)* (mit *Anzeigen* aufklappen). **Für neue Plugins bitte ausschließlich die moderne API (`mpv5.plugin.api.YabsExtension` oder `.groovy`-Skripte) verwenden.**
