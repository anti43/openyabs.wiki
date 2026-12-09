*English: [Short-term employment plugin](Short-term-employment-plugin-(EN))*

# Plugin Kurzfristige Beschäftigung

Das Plugin **openyabs-kurzfristige-beschaeftigung** (ID `org.openyabs.kurzfristig`) verwaltet Aushilfen in **kurzfristiger Beschäftigung** (Sozialversicherung): Stammdaten, Verträge, tägliche Arbeitszeiten, Monatsabrechnung mit Pauschalsteuer von 25 %, Entgeltunterlagen nach GoBD und Beitragsverfahrensverordnung (BVV) sowie die Übergabe an **SV-Meldeportal**, **Mein ELSTER** und **DATEV**. Es liegt YaBS als **`plugins/openyabs-kurzfristige-beschaeftigung.jar`** bei ([Quelltext](https://github.com/anti43/openyabs/tree/master/plugins/kurzfristig)).

![Arbeitsoberfläche des Plugins mit Kennzahlen und dem Reiter Beschäftigte](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-uebersicht.png)

Den Arbeitsablauf mit Bildern aller Ansichten und Assistenten zeigt **[Kurzfristige Beschäftigung – Schritt für Schritt](Kurzfristige-Beschaeftigung-Schritt-fuer-Schritt)**.

> **Hinweis:** YaBS ist kein Rechtsanwalt und kein Steuerberater. Die Prüfungen und Berechnungen des Plugins sind Arbeitshilfen ohne Gewähr und ersetzen keine Rechts- oder Steuerberatung. Prüfen Sie die Ergebnisse eigenverantwortlich und klären Sie Zweifelsfälle mit Ihrer Steuerberatung oder der Minijob-Zentrale.
>
> Das Plugin übermittelt selbst nichts an Sozialversicherung oder Finanzamt (keine zertifizierte Meldeschnittstelle). Es berechnet und bereitet auf; Meldungen, Beitragsnachweis und Lohnsteuer-Anmeldung erfassen Sie im SV-Meldeportal bzw. in Mein ELSTER. Die individuelle Lohnsteuer nach ELStAM berechnet das Plugin nicht, sie wird aus einer geprüften Lohnsteuerberechnung übernommen.

## Installation

1. `openyabs-kurzfristige-beschaeftigung.jar` über *Einstellungen › Plugin-Manager › Java-Plugin importieren...* installieren. Benötigt YaBS **2.0.10** oder neuer.
2. Beim Start legt das Plugin seine Tabellen an (versionierte Migrationen in `short_term_schema_version`) – für H2, Derby, MySQL und PostgreSQL.
3. *Einstellungen › Plugins › Kurzfristige Beschäftigung* (oder Befehl *Kurzfristige Beschäftigung: Setup*): Arbeitgeber, **Betriebsnummer**, Steuernummer, Zahl der Beschäftigten (für U1), Kirchensteuerverfahren, Berufsgenossenschaft (Betriebsnummer der BG, Mitglieds-/Unternehmernummer, Beitragsfuß), Auszahlungskonto für die SEPA-Datei (Vorbelegung aus den YaBS-Bankkonten) und Konten (SKR03/SKR04).

## Befehle und Assistenten

| Befehl | Inhalt |
| :--- | :--- |
| *Kurzfristige Beschäftigung* | Arbeitsoberfläche mit den Reitern Beschäftigte, Arbeitszeiten, Abrechnungen, Entgeltunterlagen und Rechengrößen |
| *Kurzfristig: Aushilfe einstellen* | Assistent: Person → Status (Schüler, Student, Rentner …, Vorbeschäftigungen) → Vertrag → Prüfung (Zeitgrenzen, Rahmenvertrag, Mindestlohn, Pauschalierung) → Meldungen & Unterlagen (Sofortmeldung, Anmeldung 10/20, Personalfragebogen, Statusnachweis) |
| *Kurzfristig: Monat abrechnen* | Assistent: Monat und Vertrag → Arbeitszeiten erfassen und freigeben → Berechnung mit allen Prüfungen → Festschreiben (Entgeltabrechnung und Arbeitszeitnachweis werden erzeugt und archiviert) |
| *Kurzfristig: Monatsabschluss* | Assistent: Status der Abrechnungen → DEÜV-Meldungen und Beitragsnachweis → Lohnsteuer-Anmeldung → Export DATEV + Übergabeprotokoll, auf Wunsch SEPA-Überweisungsdatei für die Nettolöhne |
| *Kurzfristig: Jahresabschluss* | Assistent: Jahr und Status (offene Monate, Arbeitstage je Person) → Unfallversicherung (UV-Jahresmeldung, Lohnnachweis an die BG) → Lohnsteuer (Abgleich der Monate, Werte für Lohnsteuerbescheinigungen) → Lohnkonten archivieren und Jahresübersicht exportieren |

Im Reiter *Beschäftigte* erzeugt *Lohnkonto …* das Lohnkonto einer Person für ein Jahr als PDF.

Zusätzlich: Suche nach Beschäftigten in der YaBS-Suche, ein Journal-Export *DATEV Aushilfslöhne* (auch im Steuerberater-Paket, Ordner `Lohn/`) und die Felder `[employee.*]` in allen YaBS-Vorlagen eines Kontakts, der als Beschäftigte(r) verknüpft ist.

## Prüfungen bei der Abrechnung

| Prüfung | Regel | Ergebnis |
| :--- | :--- | :--- |
| Zeitgrenze | 70 Arbeitstage im Kalenderjahr (alle Arbeitgeber, Vorbeschäftigungen zählen mit); 3 Monate = 90 Kalendertage bei befristeter Beschäftigung an mindestens 5 Tagen/Woche | Warnung ab 60 Tagen bzw. 75 Kalendertagen, Sperre über 70 bzw. 90 |
| Rahmenvertrag | Höchstens 12 Monate, zwischen zwei Rahmenverträgen mindestens 2 Monate Pause | Sperre |
| Berufsmäßigkeit | Berufsmäßig ausgeübt und Entgelt über der Geringfügigkeitsgrenze (603 € 2026, 633 € 2027) | Sperre – keine kurzfristige Beschäftigung |
| Mindestlohn | 13,90 €/h (2026), 14,60 €/h (2027); nicht für Unter-18-Jährige ohne Berufsabschluss | Sperre |
| Pauschalsteuer 25 % | höchstens 18 zusammenhängende Arbeitstage, Stundenlohn ≤ 19 €, Tageslohn ≤ 150 € (entfällt bei unvorhersehbarem Sofortbedarf) | sonst Wechsel auf individuelle Besteuerung nach ELStAM |
| Arbeitszeit | ArbZG (über 10 h, Pausen), JArbSchG bei Minderjährigen | Warnung |

Pauschalsteuer: 25 % Lohnsteuer, 5,5 % Solidaritätszuschlag, pauschale Kirchensteuer (vereinfachtes Verfahren mit Landessatz oder Nachweisverfahren). KV, PV, RV und AV sind 0 (Personengruppe 110, Beitragsgruppe 0000). Umlagen an die Minijob-Zentrale: **U1** 0,80 % nur bei höchstens 30 Beschäftigten **und** einer Beschäftigung von mehr als 4 Wochen, **U2** 0,22 %, **Insolvenzgeldumlage (U3)** 0,15 %.

## Rechengrößen

Alle Werte stehen versioniert in `payroll_statutory_rates` (Spalte `valid_from`) und werden mit Gültigkeitsdatum angewendet. Neue Werte trägt man im Reiter *Rechengrößen* ein; bestehende Werte werden nicht überschrieben, festgeschriebene Abrechnungen enthalten eine Kopie der verwendeten Werte.

| Schlüssel | 2026 | 2027 |
| :--- | ---: | ---: |
| `min_wage_hourly` | 13,90 | 14,60 |
| `geringfuegigkeitsgrenze_monthly` | 603 | 633 |
| `flat_tax_rate` | 0,25 | 0,25 |
| `soli_rate` | 0,055 | 0,055 |
| `flat_tax_max_consecutive_days` | 18 | 18 |
| `flat_tax_max_daily_wage` | 150 | 150 |
| `flat_tax_max_hourly_wage` | 19 | 19 |
| `umlage_u1_rate` | 0,0080 | 0,0080 |
| `umlage_u2_rate` | 0,0022 | 0,0022 |
| `insolvenzgeldumlage_rate` | 0,0015 | 0,0015 |
| `short_term_max_working_days` / `short_term_max_calendar_days` | 70 / 90 | 70 / 90 |

## GoBD und Entgeltunterlagen

* Alle Tabellen haben `created_at` und `updated_at`; jede Änderung wird in `short_term_audit_log` mit SHA-256-Hash-Kette protokolliert.
* Arbeitszeiten haben den Status *Entwurf → Freigegeben → Festgeschrieben*. Beim Festschreiben einer Abrechnung erhält sie eine Prüfsumme über Beträge und Arbeitszeiten; die Arbeitszeiten werden festgeschrieben und sind nicht mehr änderbar. Korrekturen erfolgen im Folgemonat.
* Entgeltunterlagen (`short_term_entgeltunterlage`): Datei schreibgeschützt im Plugin-Ordner `entgeltunterlagen/`, mit SHA-256, Zeitstempel und Aufbewahrungsfrist (Entgeltabrechnung 8 Jahre, übrige Unterlagen 6 Jahre bis Jahresende). *Alle prüfen* vergleicht die Dateien mit den gespeicherten Prüfsummen.

## Übergabe an SV-Meldeportal, Mein ELSTER und DATEV

Der Monatsabschluss schreibt zwei Dateien:

* **`Uebergabe_SV-Meldeportal_ELSTER_<JJJJ-MM>.csv`** (Semikolon, UTF-8): DEÜV-Meldungen mit Abgabegrund **20** (Sofortmeldung), **10** (Anmeldung), **30** (Abmeldung), **40** (An- und Abmeldung), PGS 110, BGS 0000; Beitragsnachweis an die Minijob-Zentrale (Betriebsnummer **98000006**) mit U1/U2/U3, Übermittlung bis zum fünftletzten und Fälligkeit am drittletzten Bankarbeitstag; Lohnsteuer-Anmeldung mit den Kennzahlen 86, 42, 41, 49, 47, 61, 62, fällig am 10. des Folgemonats.
* **`EXTF_Buchungsstapel_Lohn_<von>_<bis>.csv`**: DATEV-Buchungsstapel im selben Format wie der [DATEV-Export](DATEV-Export) (Berater-/Mandantennummer aus dessen Einstellungen):

| Buchung | SKR03 | SKR04 |
| :--- | :--- | :--- |
| Aushilfslöhne an Verbindlichkeiten Lohn | 4190 → 1740 | 6030 → 3720 |
| Pauschale Steuern (Arbeitgeber trägt) an Verbindlichkeiten Lohnsteuer | 4199 → 1741 | 6040 → 3730 |
| Abwälzung auf den Arbeitnehmer | 1740 → 1741 | 3720 → 3730 |
| Umlagen U1/U2/U3 an Verbindlichkeiten soziale Sicherheit | 4130 → 1742 | 6110 → 3740 |

## SEPA-Überweisung der Nettolöhne

Im letzten Schritt des Monatsabschlusses kann zusätzlich **`SEPA_Ueberweisung_Aushilfen_<JJJJ-MM>.xml`** geschrieben werden: eine Sammelüberweisung im Format **pain.001.001.09** (Kategorie und Zweck `SALA`) über alle festgeschriebenen Abrechnungen des Monats mit Auszahlungsbetrag größer 0. Verwendungszweck: *Lohn MM/JJJJ Name Pers.-Nr.*; Ende-zu-Ende-Referenz je Abrechnung. Die Datei wird im Online-Banking oder in der Banksoftware hochgeladen und dort freigegeben – das Plugin selbst hat keinen Bankzugang. Fehlende oder ungültige IBANs werden vorher gemeldet. Ob die Bank pain.001.001.09 annimmt, bitte bei der Bank erfragen (ältere Zugänge erwarten teils noch pain.001.001.03).

## Jahresabschluss

Der Assistent *Kurzfristig: Jahresabschluss* (Vorbelegung: bis März das Vorjahr) zählt nur festgeschriebene Abrechnungen und weist auf offene Monate hin. Er zeigt:

* **UV-Jahresmeldung** (DEÜV-Abgabegrund **92**) je Beschäftigte(r): Zeitraum, Gefahrtarifstelle, UV-Entgelt, Arbeitsstunden – Erfassung im SV-Meldeportal bis **16. Februar** des Folgejahres.
* **Digitaler Lohnnachweis** an die Berufsgenossenschaft: Entgelt, Stunden und Personen je Gefahrtarifstelle – ebenfalls bis **16. Februar**. Dafür werden Betriebsnummer der BG und Mitglieds-/Unternehmernummer aus den Einstellungen gebraucht.
* **Lohnsteuer**: Abgleich der zwölf Monate (Kennzahlen 42, 41, 49, Kirchensteuer, U1–U3) mit den abgegebenen Anmeldungen; Werte für die **Lohnsteuerbescheinigung** nur für individuell nach ELStAM besteuerte Löhne (bei Pauschalsteuer gibt es keine) – Übermittlung bis Ende Februar.
* **Arbeitstage** je Person einschließlich Vorbeschäftigungen gegen die 70-Tage-Grenze.

Im letzten Schritt werden die **Lohnkonten** (Vorlage `payroll_account`) aller Beschäftigten als Entgeltunterlage archiviert (ein zweiter Lauf erzeugt nur auf Wunsch eine *neue Fassung*) und die Übersicht als **`Jahresabschluss_Aushilfen_<JJJJ>.csv`** exportiert.

## Vorlagen

Eingebaut sind vier ODF-Vorlagen (FODT), die als PDF erzeugt werden:

* `payslip_short_term` – Entgeltabrechnung
* `timesheet_milog` – Arbeitszeitnachweis zum Mindestlohn (Zeile mit `[workLogs.*]` wird je Arbeitstag wiederholt)
* `onboarding_questionnaire` – Personalfragebogen für kurzfristig Beschäftigte
* `payroll_account` – Lohnkonto je Person und Jahr (Querformat; Zeile mit `[accountRows.*]` wird je Abrechnung wiederholt)

Mit *Vorlagen zum Anpassen exportieren* in den Einstellungen werden sie in den Plugin-Ordner `vorlagen/` kopiert; dort angepasste Dateien ersetzen die eingebauten. Platzhalter sind englische Schlüssel in eckigen Klammern, sichtbare Texte deutsch.

### Platzhalter-Referenz

| Platzhalter (Key) | Deutsches Formular-/Abrechnungsfeld | Vorlagen |
|---|---|---|
| `[employer.name]` | Arbeitgeber (Name/Firma) | payslip_short_term, timesheet_milog, onboarding_questionnaire, payroll_account |
| `[employer.street]` | Arbeitgeber ? Stra?e, Hausnummer | payslip_short_term, timesheet_milog, onboarding_questionnaire, payroll_account |
| `[employer.zip]` | Arbeitgeber ? PLZ | payslip_short_term, timesheet_milog, onboarding_questionnaire, payroll_account |
| `[employer.city]` | Arbeitgeber ? Ort | payslip_short_term, timesheet_milog, onboarding_questionnaire, payroll_account |
| `[employer.betriebsnummer]` | Betriebsnummer des Arbeitgebers | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employer.taxNumber]` | Steuernummer der lohnsteuerlichen Betriebsst?tte | payslip_short_term, payroll_account |
| `[employee.personnelNumber]` | Personalnummer | payslip_short_term, timesheet_milog, onboarding_questionnaire, payroll_account |
| `[employee.firstName]` | Vorname | payslip_short_term, timesheet_milog, onboarding_questionnaire |
| `[employee.lastName]` | Familienname | payslip_short_term, timesheet_milog, onboarding_questionnaire |
| `[employee.fullName]` | Name, Vorname (Anzeige) | payslip_short_term, timesheet_milog, payroll_account |
| `[employee.birthName]` | Geburtsname | onboarding_questionnaire |
| `[employee.birthDate]` | Geburtsdatum | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employee.birthPlace]` | Geburtsort | onboarding_questionnaire |
| `[employee.nationality]` | Staatsangeh?rigkeit | onboarding_questionnaire |
| `[employee.gender]` | Geschlecht | onboarding_questionnaire |
| `[employee.street]` | Stra?e, Hausnummer | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employee.zip]` | PLZ | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employee.city]` | Ort | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employee.taxId]` | Steuerliche Identifikationsnummer | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employee.svNumber]` | Versicherungsnummer (Rentenversicherung) | payslip_short_term, onboarding_questionnaire, payroll_account |
| `[employee.iban]` | IBAN | payslip_short_term, onboarding_questionnaire |
| `[employee.bic]` | BIC | onboarding_questionnaire |
| `[employee.accountHolder]` | Kontoinhaber/in | onboarding_questionnaire |
| `[employee.statusGroup]` | Status (Sch?ler/in, Student/in, Rentner/in ...) | onboarding_questionnaire |
| `[employee.berufsmaessig]` | Berufsm??ige Besch?ftigung (Ja/Nein) | onboarding_questionnaire |
| `[employee.churchTaxLiable]` | Kirchensteuerpflicht (Ja/Nein) | onboarding_questionnaire |
| `[employee.churchDenomination]` | Konfession | onboarding_questionnaire, payroll_account |
| `[employee.under18NoTraining]` | Unter 18 ohne abgeschlossene Berufsausbildung (Ja/Nein) | onboarding_questionnaire |
| `[employee.healthInsuranceType]` | Art der Krankenversicherung (gesetzlich/privat) | onboarding_questionnaire |
| `[employee.healthInsurer]` | Krankenkasse / Versicherungsunternehmen | onboarding_questionnaire, payroll_account |
| `[employee.priorEmploymentYear]` | Kalenderjahr der Vorbesch?ftigungen | onboarding_questionnaire |
| `[employee.priorDaysOtherEmployers]` | Arbeitstage bei anderen Arbeitgebern im Kalenderjahr | onboarding_questionnaire |
| `[employee.priorMonthsOtherEmployers]` | Monate bei anderen Arbeitgebern im Kalenderjahr | onboarding_questionnaire |
| `[contract.number]` | Vertragsnummer | payslip_short_term, timesheet_milog, onboarding_questionnaire |
| `[contract.type]` | Vertragsart (befristet / Rahmenvereinbarung) | payslip_short_term, onboarding_questionnaire |
| `[contract.startDate]` | Besch?ftigungsbeginn | payslip_short_term, onboarding_questionnaire |
| `[contract.endDate]` | Besch?ftigungsende (Befristung) | payslip_short_term, onboarding_questionnaire |
| `[contract.hourlyWage]` | Vereinbarter Stundenlohn | payslip_short_term, timesheet_milog, onboarding_questionnaire |
| `[contract.jobDescription]` | T?tigkeit | payslip_short_term, onboarding_questionnaire |
| `[contract.daysPerWeek]` | Arbeitstage je Woche | onboarding_questionnaire |
| `[payroll.periodStart]` | Abrechnungszeitraum von | payslip_short_term, timesheet_milog |
| `[payroll.periodEnd]` | Abrechnungszeitraum bis | payslip_short_term, timesheet_milog |
| `[payroll.periodLabel]` | Abrechnungsmonat (MM/JJJJ) | payslip_short_term, timesheet_milog |
| `[payroll.daysWorked]` | Arbeitstage im Abrechnungszeitraum | payslip_short_term, timesheet_milog |
| `[payroll.totalHours]` | Geleistete Stunden | payslip_short_term, timesheet_milog |
| `[payroll.hourlyRate]` | Stundensatz | payslip_short_term |
| `[payroll.grossAmount]` | Bruttoentgelt (steuer- und SV-Brutto) | payslip_short_term, timesheet_milog |
| `[payroll.taxMode]` | Besteuerungsart (Pauschalsteuer / ELStAM) | payslip_short_term |
| `[payroll.lohnsteuer]` | Lohnsteuer | payslip_short_term |
| `[payroll.soli]` | Solidarit?tszuschlag | payslip_short_term |
| `[payroll.kirchensteuer]` | Kirchensteuer | payslip_short_term |
| `[payroll.totalTax]` | Steuern gesamt | payslip_short_term |
| `[payroll.taxBorneBy]` | Steuern getragen von (Arbeitgeber/Arbeitnehmer) | payslip_short_term |
| `[payroll.employeeDeductions]` | Abz?ge Arbeitnehmer gesamt | payslip_short_term |
| `[payroll.kvAmount]` | Krankenversicherung (AN-Anteil) | payslip_short_term |
| `[payroll.rvAmount]` | Rentenversicherung (AN-Anteil) | payslip_short_term |
| `[payroll.avAmount]` | Arbeitslosenversicherung (AN-Anteil) | payslip_short_term |
| `[payroll.pvAmount]` | Pflegeversicherung (AN-Anteil) | payslip_short_term |
| `[payroll.personGroupKey]` | Personengruppenschl?ssel | payslip_short_term, payroll_account |
| `[payroll.contributionGroupKey]` | Beitragsgruppenschl?ssel | payslip_short_term, payroll_account |
| `[payroll.leviesNote]` | Hinweis Umlagen (vom Arbeitgeber getragen) | payslip_short_term |
| `[payroll.u1Amount]` | Umlage U1 (Arbeitgeber) | payslip_short_term |
| `[payroll.u2Amount]` | Umlage U2 (Arbeitgeber) | payslip_short_term |
| `[payroll.u3Amount]` | Insolvenzgeldumlage U3 (Arbeitgeber) | payslip_short_term |
| `[payroll.netPayout]` | Auszahlungsbetrag | payslip_short_term |
| `[payroll.paymentIban]` | ?berweisung auf IBAN | payslip_short_term |
| `[payroll.issueDate]` | Abrechnungsdatum | payslip_short_term, timesheet_milog, onboarding_questionnaire, payroll_account |
| `[payroll.documentId]` | Abrechnungs-/Dokumentkennung (GoBD) | payslip_short_term, timesheet_milog |
| `[timesheet.totalHours]` | Summe Nettoarbeitszeit | timesheet_milog |
| `[timesheet.totalGross]` | Summe Entgelt | timesheet_milog |
| `[timesheet.minWage]` | Gesetzlicher Mindestlohn im Zeitraum | timesheet_milog |
| `[workLogs.date]` | Datum | timesheet_milog |
| `[workLogs.weekday]` | Wochentag | timesheet_milog |
| `[workLogs.start]` | Beginn | timesheet_milog |
| `[workLogs.end]` | Ende | timesheet_milog |
| `[workLogs.breakMinutes]` | Pause (Minuten) | timesheet_milog |
| `[workLogs.netHours]` | Nettoarbeitszeit (Stunden) | timesheet_milog |
| `[workLogs.rate]` | Stundensatz | timesheet_milog |
| `[workLogs.gross]` | Tagesentgelt | timesheet_milog |
| `[account.year]` | Kalenderjahr des Lohnkontos | payroll_account |
| `[account.workingDaysInYear]` | Arbeitstage im Kalenderjahr (inkl. Vorbesch?ftigungen) | payroll_account |
| `[account.totalDays]` | Summe Arbeitstage | payroll_account |
| `[account.totalHours]` | Summe Stunden | payroll_account |
| `[account.totalGross]` | Summe Bruttoarbeitslohn | payroll_account |
| `[account.totalLohnsteuer]` | Summe Lohnsteuer | payroll_account |
| `[account.totalSoli]` | Summe Solidarit?tszuschlag | payroll_account |
| `[account.totalKirchensteuer]` | Summe Kirchensteuer | payroll_account |
| `[account.totalLevies]` | Summe Umlagen U1/U2/U3 | payroll_account |
| `[account.totalNetPayout]` | Summe Auszahlungen | payroll_account |
| `[account.documentId]` | Dokumentkennung Lohnkonto | payroll_account |
| `[accountRows.month]` | Abrechnungsmonat | payroll_account |
| `[accountRows.contract]` | Vertrag | payroll_account |
| `[accountRows.days]` | Arbeitstage | payroll_account |
| `[accountRows.hours]` | Stunden | payroll_account |
| `[accountRows.gross]` | Bruttoarbeitslohn | payroll_account |
| `[accountRows.taxMode]` | Besteuerungsart | payroll_account |
| `[accountRows.lohnsteuer]` | Lohnsteuer | payroll_account |
| `[accountRows.soli]` | Solidarit?tszuschlag | payroll_account |
| `[accountRows.kirchensteuer]` | Kirchensteuer | payroll_account |
| `[accountRows.taxBorneBy]` | Steuer getragen von | payroll_account |
| `[accountRows.levies]` | Umlagen U1/U2/U3 | payroll_account |
| `[accountRows.netPayout]` | Auszahlungsbetrag | payroll_account |
| `[questionnaire.year]` | Kalenderjahr der Erkl?rung | onboarding_questionnaire |

## Was das Plugin nicht kann – und warum

Einige Aufgaben lassen sich mit freier Software nicht oder nur mit Aufwand außerhalb des Projekts umsetzen:

| Aufgabe | Stand | Grund |
| :--- | :--- | :--- |
| DEÜV-Meldungen, Beitragsnachweis und UV-Jahresmeldung **direkt elektronisch** übermitteln | nicht möglich – manuelle Erfassung im SV-Meldeportal | Entgeltabrechnungsprogramme brauchen eine kostenpflichtige **Systemuntersuchung** (ITSG/GKV), einen verantwortlichen Hersteller und regelmäßige Nachprüfung. Jede veränderte Fassung wäre nicht mehr geprüft – das passt nicht zu frei veränderbarer Software ohne Firma dahinter. |
| Lohnsteuer-Anmeldung und Lohnsteuerbescheinigung **direkt an ELSTER** | nicht möglich – Erfassung in Mein ELSTER | Die Schnittstelle ERiC ist eine **nicht quelloffene** Bibliothek mit Herstellerregistrierung und eigenen Nutzungsbedingungen; sie kann nicht mit YaBS verteilt werden. |
| **ELStAM** (Steuerklasse, Freibeträge) abrufen | nicht möglich | Abruf nur über ELSTER mit ERiC und Zertifikat (siehe oben). |
| Individuelle Lohnsteuer nach dem **Programmablaufplan** berechnen | nicht umgesetzt | Technisch möglich (der PAP ist öffentlich), aber jährlich anzupassen und fehleranfällig; bis dahin den Betrag aus einem geprüften Lohnsteuerrechner übernehmen. |
| Import der Übergabedatei ins SV-Meldeportal | nicht möglich | Das Portal bietet keinen Dateiimport für diese Daten; die Werte werden abgetippt. Die Feldbezeichnungen der CSV sind nicht amtlich, bitte mit den aktuellen Formularen abgleichen. |
| Erstattungsanträge U1/U2 | nicht umgesetzt | Kommen bei kurzfristig Beschäftigten selten vor; Antrag im SV-Meldeportal. |
| Überweisung direkt ausführen | nicht umgesetzt | Das Plugin schreibt die SEPA-Datei; Freigabe und TAN bleiben im Online-Banking. |

Was das Plugin übernimmt: Prüfungen, Abrechnung, Entgeltunterlagen mit Prüfsummen, Lohnkonto, alle Werte für die Formulare mit Fristen, DATEV-Buchungen und die SEPA-Datei. Die Abgabe bei den Behörden bleibt ein Handgriff im jeweiligen Portal.

## Datenbank

| Tabelle | Inhalt |
| :--- | :--- |
| `payroll_statutory_rates` | Rechengrößen mit Gültigkeit |
| `short_term_employee` | Stammdaten, Status, Vorbeschäftigungen, Krankenversicherung |
| `short_term_contract` | Befristung oder Rahmenvertrag, Stundenlohn, Besteuerung, Sofortbedarf, BG |
| `short_term_work_log` | Arbeitszeiten (DRAFT / APPROVED / LOCKED) |
| `short_term_payroll_run` | Abrechnungen mit Beträgen, verwendeten Rechengrößen, Prüfergebnis und Prüfsumme |
| `short_term_entgeltunterlage` | archivierte Unterlagen mit SHA-256 und Zeitstempel |
| `short_term_audit_log` | GoBD-Änderungsprotokoll (Hash-Kette) |

DDL: [H2/Derby](https://github.com/anti43/openyabs/blob/master/plugins/kurzfristig/src/main/resources/org/openyabs/kurzfristig/db/V1__short_term_schema.h2.sql), [PostgreSQL](https://github.com/anti43/openyabs/blob/master/plugins/kurzfristig/src/main/resources/org/openyabs/kurzfristig/db/V1__short_term_schema.postgresql.sql), [Rechengrößen](https://github.com/anti43/openyabs/blob/master/plugins/kurzfristig/src/main/resources/org/openyabs/kurzfristig/db/V2__seed_statutory_rates.sql).
