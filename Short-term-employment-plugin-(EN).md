*Deutsch: [Plugin Kurzfristige Beschäftigung](Kurzfristige-Beschaeftigung-Plugin)*

# Short-term employment plugin

The plugin **openyabs-kurzfristige-beschaeftigung** (ID `org.openyabs.kurzfristig`) manages temporary staff in German **short-term employment** (kurzfristige Beschäftigung): master data, contracts, daily working times, monthly payroll with the 25 % flat-rate wage tax, payroll records kept according to GoBD and the Beitragsverfahrensverordnung (BVV), and the hand-over to the **SV-Meldeportal**, **Mein ELSTER** and **DATEV**. It ships with YaBS as **`plugins/openyabs-kurzfristige-beschaeftigung.jar`** ([source](https://github.com/anti43/openyabs/tree/master/plugins/kurzfristig)). The user interface is German.

![Workbench of the plugin with key figures and the employees tab](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-uebersicht.png)

The workflow with screenshots of every view and assistant is shown in **[Short-term employment – step by step](Short-term-employment-step-by-step-(EN))**.

> **Note:** YaBS is not a lawyer or tax adviser. The checks and calculations of the plugin are aids without warranty and no legal or tax advice. Check the results yourself and clarify doubtful cases with your tax adviser or the Minijob-Zentrale.
>
> The plugin does not transmit anything to social insurance or tax authorities (no certified reporting interface). It calculates and prepares; registrations, the contribution statement and the wage tax return are entered by you in the SV-Meldeportal and Mein ELSTER. Individual wage tax by ELStAM is not calculated; it is taken from a certified wage tax calculation.

## Installation

1. Install `openyabs-kurzfristige-beschaeftigung.jar` with *Settings › Plugin manager › Import Java plugin...*. Requires YaBS **2.0.10** or newer.
2. On start the plugin creates its tables (versioned migrations in `short_term_schema_version`) for H2, Derby, MySQL and PostgreSQL.
3. *Settings › Plugins › Kurzfristige Beschäftigung*: employer, **Betriebsnummer** (company number), tax number, number of employees (for U1), church tax procedure, accident insurance (Berufsgenossenschaft: company number of the BG, membership number, rate), payout account for the SEPA file (prefilled from the YaBS bank accounts) and accounts (SKR03/SKR04).

## Commands and assistants

| Command | Content |
| :--- | :--- |
| *Kurzfristige Beschäftigung* | Workbench with the tabs employees, working times, payroll runs, payroll records and statutory values |
| *Kurzfristig: Aushilfe einstellen* | Hiring assistant: person → status (pupil, student, pensioner …, prior employment) → contract → checks (time limits, framework agreement, minimum wage, flat tax) → registrations & records (immediate registration, registration 10/20, questionnaire, status proof) |
| *Kurzfristig: Monat abrechnen* | Payroll assistant: month and contract → record and approve working times → calculation with all checks → lock (payslip and time sheet are created and archived) |
| *Kurzfristig: Monatsabschluss* | Month-end assistant: status of the runs → DEÜV registrations and contribution statement → wage tax return → export DATEV + hand-over report, optionally a SEPA credit transfer file for the net wages |
| *Kurzfristig: Jahresabschluss* | Year-end assistant: year and status (open months, working days per person) → accident insurance (UV annual report, wage statement to the BG) → wage tax (month reconciliation, values for tax certificates) → archive payroll accounts and export the year overview |

In the *Beschäftigte* tab, *Lohnkonto …* creates the payroll account of a person for one year as PDF.

Also: employees are found by the YaBS search, a journal export *DATEV Aushilfslöhne* (also in the tax adviser package, folder `Lohn/`), and the fields `[employee.*]` in all YaBS templates of a contact linked to an employee.

## Checks

| Check | Rule | Result |
| :--- | :--- | :--- |
| Time limit | 70 working days per calendar year (all employers, prior employment counts); 3 months = 90 calendar days for fixed-term work on at least 5 days a week | warning from 60 days / 75 calendar days, blocked above 70 / 90 |
| Framework agreement | at most 12 months, at least 2 months between two agreements | blocked |
| Professional employment (Berufsmäßigkeit) | professional and pay above the marginal employment limit (603 € in 2026, 633 € in 2027) | blocked – not short-term employment |
| Minimum wage | 13.90 €/h (2026), 14.60 €/h (2027); not for under-18s without vocational training | blocked |
| Flat tax 25 % | at most 18 consecutive working days, hourly wage ≤ 19 €, daily wage ≤ 150 € (not for an unforeseeable emergency hire) | otherwise switch to individual taxation by ELStAM |
| Working time | ArbZG (over 10 h, breaks), JArbSchG for minors | warning |

Flat tax: 25 % wage tax, 5.5 % solidarity surcharge, flat church tax (simplified procedure with the state rate, or proof procedure). Health, care, pension and unemployment insurance are 0 (person group 110, contribution group 0000). Levies to the Minijob-Zentrale: **U1** 0.80 % only with at most 30 employees **and** employment of more than 4 weeks, **U2** 0.22 %, **insolvency levy (U3)** 0.15 %.

## Statutory values

All values are versioned in `payroll_statutory_rates` (column `valid_from`) and applied by date. New values are added in the tab *Rechengrößen*; existing values are never overwritten, and locked runs keep a copy of the values used.

| Key | 2026 | 2027 |
| :--- | ---: | ---: |
| `min_wage_hourly` | 13.90 | 14.60 |
| `geringfuegigkeitsgrenze_monthly` | 603 | 633 |
| `flat_tax_rate` | 0.25 | 0.25 |
| `soli_rate` | 0.055 | 0.055 |
| `flat_tax_max_consecutive_days` | 18 | 18 |
| `flat_tax_max_daily_wage` | 150 | 150 |
| `flat_tax_max_hourly_wage` | 19 | 19 |
| `umlage_u1_rate` | 0.0080 | 0.0080 |
| `umlage_u2_rate` | 0.0022 | 0.0022 |
| `insolvenzgeldumlage_rate` | 0.0015 | 0.0015 |
| `short_term_max_working_days` / `short_term_max_calendar_days` | 70 / 90 | 70 / 90 |

## GoBD and payroll records

* All tables have `created_at` and `updated_at`; every change is logged in `short_term_audit_log` with a SHA-256 hash chain.
* Working times go *draft → approved → locked*. Locking a payroll run stores a checksum over amounts and working times and locks the working times. Corrections are made in the following month.
* Payroll records (`short_term_entgeltunterlage`): read-only file in the plugin folder `entgeltunterlagen/`, with SHA-256, timestamp and retention period (payslip 8 years, other records 6 years to the end of the year). *Alle prüfen* compares the files with the stored checksums.

## Hand-over to SV-Meldeportal, Mein ELSTER and DATEV

The month end writes two files:

* **`Uebergabe_SV-Meldeportal_ELSTER_<YYYY-MM>.csv`** (semicolon, UTF-8): DEÜV registrations with reason **20** (immediate), **10** (registration), **30** (deregistration), **40** (registration and deregistration), PGS 110, BGS 0000; contribution statement to the Minijob-Zentrale (company number **98000006**) with U1/U2/U3, to be submitted by the fifth-last and due on the third-last bank working day; wage tax return with the codes 86, 42, 41, 49, 47, 61, 62, due on the 10th of the following month.
* **`EXTF_Buchungsstapel_Lohn_<from>_<to>.csv`**: DATEV Buchungsstapel in the same format as the [DATEV export](DATEV-export-(EN)) (adviser and client number from its settings):

| Booking | SKR03 | SKR04 |
| :--- | :--- | :--- |
| Temporary wages to wages payable | 4190 → 1740 | 6030 → 3720 |
| Flat taxes (borne by employer) to wage tax payable | 4199 → 1741 | 6040 → 3730 |
| Tax passed on to the employee | 1740 → 1741 | 3720 → 3730 |
| Levies U1/U2/U3 to social security payable | 4130 → 1742 | 6110 → 3740 |

## SEPA transfer of net wages

The last step of the month end can also write **`SEPA_Ueberweisung_Aushilfen_<YYYY-MM>.xml`**: a batch credit transfer in **pain.001.001.09** format (category and purpose `SALA`) for all locked payroll runs of the month with a payout above 0. Remittance: *Lohn MM/YYYY name personnel no.*; one end-to-end reference per run. Upload the file in online banking or your banking software and authorise it there – the plugin has no bank access itself. Missing or invalid IBANs are reported beforehand. Ask your bank whether it accepts pain.001.001.09 (some older accesses still expect pain.001.001.03).

## Year end

The assistant *Kurzfristig: Jahresabschluss* (default: the previous year until March) counts only locked payroll runs and reports open months. It shows:

* **UV annual report** (DEÜV reason **92**) per employee: period, hazard class, accident insurance wage, hours worked – entered in the SV-Meldeportal by **16 February** of the following year.
* **Digital wage statement** to the Berufsgenossenschaft: wages, hours and persons per hazard class – also by **16 February**. It needs the company number of the BG and the membership number from the settings.
* **Wage tax**: reconciliation of the twelve months (codes 42, 41, 49, church tax, U1–U3) with the returns filed; values for the **wage tax certificate** only for wages taxed individually by ELStAM (there is none for flat-rate tax) – due by the end of February.
* **Working days** per person including prior employment against the 70-day limit.

The last step archives the **payroll accounts** (template `payroll_account`) of all employees as payroll records (a second run creates a *new version* only on request) and exports the overview as **`Jahresabschluss_Aushilfen_<YYYY>.csv`**.

## Templates

Four ODF templates (FODT) are built in and produced as PDF:

* `payslip_short_term` – payslip
* `timesheet_milog` – time sheet for the minimum wage (the row with `[workLogs.*]` is repeated for every working day)
* `onboarding_questionnaire` – personnel questionnaire for short-term employees
* `payroll_account` – payroll account per person and year (landscape; the row with `[accountRows.*]` is repeated for every payroll run)

*Vorlagen zum Anpassen exportieren* in the settings copies them to the plugin folder `vorlagen/`; edited files there replace the built-in ones. Placeholders are English keys in square brackets; visible texts are German.

### Placeholder reference

The second column is the German form or payroll field.

| Placeholder (key) | German field | Templates |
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

## What the plugin cannot do – and why

Some tasks cannot be done by free software, or only with effort outside the project:

| Task | State | Reason |
| :--- | :--- | :--- |
| Transmit DEÜV registrations, contribution statements and the UV annual report **electronically** | not possible – entered manually in the SV-Meldeportal | Payroll programs need a paid **system examination** (ITSG/GKV), a responsible manufacturer and regular re-examination. Every modified build would no longer be examined – this does not fit freely modifiable software without a company behind it. |
| Wage tax return and wage tax certificate **directly to ELSTER** | not possible – entered in Mein ELSTER | The ERiC interface is a **closed-source** library with manufacturer registration and its own terms of use; it cannot be distributed with YaBS. |
| Retrieve **ELStAM** (tax class, allowances) | not possible | Only via ELSTER with ERiC and a certificate (see above). |
| Calculate individual wage tax by the official **Programmablaufplan** | not implemented | Technically possible (the PAP is public), but it changes every year and is error-prone; until then take the amount from a certified wage tax calculator. |
| Import the hand-over file into the SV-Meldeportal | not possible | The portal has no file import for this data; the values are typed in. The CSV field names are not official – compare them with the current forms. |
| U1/U2 refund claims | not implemented | Rare for short-term employees; file them in the SV-Meldeportal. |
| Execute the transfer directly | not implemented | The plugin writes the SEPA file; authorisation and TAN stay in online banking. |

What the plugin does: checks, payroll, payroll records with checksums, payroll account, all values for the forms with their deadlines, DATEV bookings and the SEPA file. Filing with the authorities remains a manual step in the respective portal.

## Database

| Table | Content |
| :--- | :--- |
| `payroll_statutory_rates` | statutory values with validity |
| `short_term_employee` | master data, status, prior employment, health insurance |
| `short_term_contract` | fixed term or framework agreement, hourly wage, taxation, emergency hire, BG |
| `short_term_work_log` | working times (DRAFT / APPROVED / LOCKED) |
| `short_term_payroll_run` | payroll runs with amounts, values used, check results and checksum |
| `short_term_entgeltunterlage` | archived records with SHA-256 and timestamp |
| `short_term_audit_log` | GoBD change log (hash chain) |

DDL: [H2/Derby](https://github.com/anti43/openyabs/blob/master/plugins/kurzfristig/src/main/resources/org/openyabs/kurzfristig/db/V1__short_term_schema.h2.sql), [PostgreSQL](https://github.com/anti43/openyabs/blob/master/plugins/kurzfristig/src/main/resources/org/openyabs/kurzfristig/db/V1__short_term_schema.postgresql.sql), [statutory values](https://github.com/anti43/openyabs/blob/master/plugins/kurzfristig/src/main/resources/org/openyabs/kurzfristig/db/V2__seed_statutory_rates.sql).
