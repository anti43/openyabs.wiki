Damit OpenYABS (anti43/openyabs) in Deutschland rechtskonform eingesetzt werden kann, muss die Software die Anforderungen der GoBD (Grundsätze zur ordnungsmäßigen Führung und Aufbewahrung von Büchern, Aufzeichnungen und Unterlagen in elektronischer Form sowie zum Datenzugriff) erfüllen.

Wichtig vorab: Es gibt in Deutschland keine staatliche Zertifizierung für GoBD-Software. Die Konformität ergibt sich immer aus dem Zusammenspiel von technischer Software-Architektur und der Verfahrensdokumentation des Anwenders. Fehlt die technische Absicherung in der Software, droht dem Nutzer bei einer Betriebsprüfung eine Verwerfung der Buchführung (inklusive teurer Hinzuschätzungen durch das Finanzamt).

Out of the box, Yabs ist *nicht* GoBD konform. Diese Anforderung gibt es so nur in Deutschland. Um Yabs GoBD konform zu betreiben, müssen einige Dinge umgesetzt sein. 

_Ein erstes Plugin zur Umsetzung steht hier zum Test bereit: https://github.com/anti43/openyabs/blob/master/plugins/groovy/GoBD.md_

Hier sind die konkreten technischen Anforderungen:

1. Unveränderbarkeit & Historisierung (§ 146 Abs. 4 AO)
Das Herzstück der GoBD: Sobald ein steuerrelevanter Beleg (Rechnung, Gutschrift, Zahlungseingang) abgeschlossen ist, darf er weder unprotokolliert geändert noch gelöscht werden können.

Entwurfs- und Festschreibungs-Workflow: Führe einen klaren Status ein (Entwurf → Festgeschrieben). Nur Entwürfe dürfen bearbeitet oder gelöscht werden. Sobald eine Rechnung versendet, gedruckt oder als PDF/E-Rechnung exportiert wird, muss sie automatisch festgeschrieben (gesperrt) werden.

Storno statt Bearbeitung: Wenn eine festgeschriebene Rechnung fehlerhaft ist, muss OpenYABS eine Stornorechnung (mit eigener Belegnummer und Bezug auf die Originalrechnung) erzeugen und anschließend eine neue Rechnung erstellen. Ein nachträgliches Überschreiben der Datenbankzeile muss auf Applikationsebene strikt blockiert sein.

Stammdaten-Snapshots: Wenn sich später die Adresse, Steuernummer oder der Name eines Kunden ändert, darf sich eine alte Rechnung beim erneuten Anzeigen nicht mitändern. Die Stammdaten des Empfängers sowie die Positionsdaten müssen zum Zeitpunkt der Festschreibung als statische Kopie (Snapshot) direkt am Beleg gespeichert werden.

Änderungsprotokoll (Audit-Log): Jede relevante Änderung (z. B. an Steuersätzen, Nummernkreisen, Kontenrahmen oder Stammdaten) muss in einer nicht-editierbaren Historientabelle protokolliert werden (Zeitstempel, Benutzer-ID, alter Wert, neuer Wert).

2. Vollständigkeit & Lückenlose Nummernkreise
Lückenlose Rechnungsnummern: Rechnungs- und Stornonummern müssen fortlaufend und lückenlos vergeben werden. Entwürfe dürfen noch keine endgültige Rechnungsnummer verbrauchen (nutze stattdessen z. B. ENTWURF-001) – die echte Rechnungsnummer wird erst bei der Festschreibung vergeben.

Pflichtangaben prüfen (§ 14 Abs. 4 UStG): Vor der Festschreibung sollte OpenYABS validieren, ob alle gesetzlichen Pflichtfelder gefüllt sind (vollständige Anschriften, Steuernummer oder USt-IdNr., Ausstellungsdatum, Leistungs-/Lieferdatum, fortlaufende Nummer, Aufschlüsselung nach Steuersätzen bzw. Hinweis auf Kleinunternehmerregelung nach § 19 UStG).

3. Maschinell auswertbarer Betriebsprüfer-Export (Z3-Datenzugriff)
Bei einer Betriebsprüfung hat das Finanzamt das Recht auf den sogenannten Z3-Zugriff (Datenträgerüberlassung). Der Prüfer liest die Daten in seine Prüfsoftware (IDEA) ein. Ein reiner PDF-Export reicht dafür nicht aus.

GoBD- / GDPdU-Exportpaket: Implementiere eine Export-Funktion (für einen wählbaren Zeitraum / ein Geschäftsjahr), die ein ZIP-Archiv nach dem offiziellen Beschreibungsstandard erzeugt:

Strukturierte CSV-Tabellen: Flache Tabellen für alle relevanten Daten (z. B. rechnungen.csv, rechnungspositionen.csv, zahlungen.csv, kunden.csv, buchungsjournal.csv) mit einheitlichem Zeichensatz (UTF-8 oder ISO-8859-15), festem Trennzeichen sowie konsistentem Datums- und Zahlenformat.

index.xml: Eine XML-Beschreibungsdatei, die exakt definiert, welche CSV-Dateien enthalten sind, wie die Spalten heißen, welche Datentypen sie haben (AlphaNumeric, Numeric, Date) und wie die Tabellen über Primär-/Fremdschlüssel verknüpft sind.

gdpdu-01-09-2004.dtd: Die offizielle DTD-Datei muss dem ZIP-Archiv beiliegen, damit IDEA den Import automatisch validieren kann.

Nur-Lese-Zugriff (Z1-Zugriff): Optional ist eine eigene Benutzerrolle „Betriebsprüfer“ sinnvoll, die ausschließlich Leserechte auf Belege, Auswertungen und Stammdaten besitzt.

4. Revisionssichere Archivierung & E-Rechnung (XRechnung / ZUGFeRD)
Seit dem 1. Januar 2025 gilt in Deutschland die E-Rechnungspflicht im B2B-Bereich, und das aktuelle GoBD-Schreiben des BMF (Stand Juli 2025) stellt klare Anforderungen an elektronische Formate:

Aufbewahrung im Ursprungsformat: Digitale Belege müssen über die gesetzliche Aufbewahrungsfrist (8 Jahre für Rechnungen/Buchungsbelege nach § 147 Abs. 3 AO, 10 Jahre für Bücher/Abschlüsse) im maschinell auswertbaren Originalformat gespeichert werden:

Bei XRechnung muss die originale XML-Datei archiviert werden (eine bloße PDF-Visualisierung genügt nicht).

Bei ZUGFeRD / Factur-X wird die PDF/A-3-Datei inklusive der eingebetteten XML-Struktur archiviert.

Integritätsnachweis (Hash-Werte): Sobald ein Beleg festgeschrieben oder ein Eingangsbeleg hochgeladen wird, sollte OpenYABS einen SHA-256-Hash der Datei berechnen und in der Datenbank speichern (idealerweise verkettet). Damit lässt sich jederzeit nachweisen, dass die Datei auf dem Speichermedium nachträglich nicht manipuliert wurde.

Belegzwang (Keine Buchung ohne Beleg): Falls OpenYABS auch Eingangsrechnungen/Ausgaben erfasst, muss jeder Buchungssatz fest mit dem hochgeladenen Originalbeleg verknüpft sein, und der Beleg darf nach der Verbuchung nicht mehr ausgetauscht oder gelöscht werden können.

5. Zugriffsschutz & Systemdokumentation
Rechte- und Rollenkonzept: Normale Benutzer dürfen keine Möglichkeit haben, die Sperrmechanismen in der Anwendung zu umgehen. Zudem sollte dokumentiert sein, dass direkte Schreibzugriffe auf die Datenbank (UPDATE/DELETE auf festgeschriebene Tabellen) organisatorisch und technisch unterbunden werden müssen.

