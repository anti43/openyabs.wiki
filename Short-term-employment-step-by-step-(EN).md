*Deutsch: [Kurzfristige Beschäftigung – Schritt für Schritt](Kurzfristige-Beschaeftigung-Schritt-fuer-Schritt)*

# Short-term employment – step by step

This page walks through the [short-term employment plugin](Short-term-employment-plugin-(EN)) with screenshots: setting it up, hiring a temporary worker, monthly payroll, month end and year end. Rules, checks, statutory values and templates are described on the [main plugin page](Short-term-employment-plugin-(EN)).

The plugin's user interface is German; the German labels are given in *italics* with a translation. The screenshots show sample data (Café Sonnenschein GmbH, three temporary workers in November 2026). Names, numbers and amounts are made up.

**Contents**

1. [The workbench](#1-the-workbench)
2. [Setup](#2-setup)
3. [Hiring a temporary worker](#3-hiring-a-temporary-worker)
4. [Editing master data and contracts](#4-editing-master-data-and-contracts)
5. [Recording working times](#5-recording-working-times)
6. [Monthly payroll](#6-monthly-payroll)
7. [Month end: registrations, ELSTER, DATEV, SEPA](#7-month-end-registrations-elster-datev-sepa)
8. [Payroll records](#8-payroll-records)
9. [Year end](#9-year-end)
10. [Statutory values](#10-statutory-values)
11. [The month at a glance](#11-the-month-at-a-glance)

---

## 1. The workbench

The command *Kurzfristige Beschäftigung* opens the workbench.

![Workbench: header with key figures and buttons, below it the Beschäftigte tab](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-uebersicht.png)

- **Header:** the employer's name and the payroll month (until the 14th the previous month, from the 15th the current month).
- **Buttons on the right:** *Einstellungen* (settings) and the assistants *Jahresabschluss* (year end), *Monatsabschluss* (month end) and *Aushilfe einstellen* (hire). The blue main button *Monat abrechnen …* (run payroll) is also reachable with **Shift+Enter**.
- **Four key figures:**
  - **Beschäftigte:** active employees, and how many of them have a contract in the month.
  - **Abrechnungen:** locked payslips out of all payslips due; open ones are orange.
  - **Auszahlung:** total net pay and the employer's costs.
  - **Nächste Frist:** the next deadline. That is the wage tax return (10th of the following month), the contribution statement (fifth-last bank working day) or, in February, the annual accident insurance report. It turns orange three days ahead.
- **Notice bar:** if employer data or the Betriebsnummer (employer number) are missing, an orange notice appears above the tabs.
- **Tabs:** *Beschäftigte* (employees), *Arbeitszeiten* (working times), *Abrechnungen* (payslips), *Entgeltunterlagen* (payroll records) and *Rechengrößen* (statutory values).
- **Tables:**
  - The buttons above a table are enabled once a row is selected.
  - A double click opens the entry.
  - The *Zustand* (state) column is coloured: green for active, locked or complete, orange for draft or open.

As long as nothing has been recorded, each tab says what to do next:

![Empty workbench with "Noch keine Beschäftigten" and the button "Aushilfe einstellen"](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-leer.png)

## 2. Setup

Open *Einstellungen* in the workbench or *Settings › Plugins › Kurzfristige Beschäftigung*. The data appear in payslips, reporting aids and exports.

![Settings with the cards templates, employer, flat church tax, accident insurance, payout account and accounts](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellungen.png)

| Card | Content |
| :--- | :--- |
| *Vorlagen* (templates) | *Vorlagen exportieren …* copies the built-in templates to the plugin folder `vorlagen`; files changed there replace the built-in ones (see [Templates](Short-term-employment-plugin-(EN)#templates)). |
| *Arbeitgeber* (employer) | Name and address (pre-filled from the YaBS company data), **Betriebsnummer**, tax number, tax office, number of employees (for the U1 levy), private household. |
| *Pauschale Kirchensteuer* (flat church tax) | Simplified procedure (flat rate for all) or proof procedure, plus the flat rate of your federal state. |
| *Berufsgenossenschaft* (accident insurance) | Betriebsnummer of the BG, membership number and the contribution factor for the estimate. The year end needs these for the annual report and the wage statement. |
| *Auszahlungskonto* (payout account) | Account for the SEPA transfer file, pre-filled with the first bank account of the YaBS company data. |
| *Konten für den DATEV-Export* | SKR03 or SKR04 and the accounts for wages, flat taxes, levies and liabilities. |

**Speichern** (bottom right) saves the settings.

## 3. Hiring a temporary worker

*Aushilfe einstellen …* guides you through five steps. The bar at the top shows where you are; completed steps carry a ✓. *Weiter →* goes forward, *← Zurück* back, and *Abbrechen* discards everything. Missing required data is shown in red next to *Abbrechen*, and the assistant does not continue.

**Step 1 – Person.** Master data as in the personnel questionnaire. The tax ID, social insurance number and IBAN are checked for valid check digits. Grey text in empty fields shows the expected format (e.g. *TT.MM.JJJJ* = DD.MM.YYYY).

![Hiring assistant, step 1 Person](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-1-person.png)

**Step 2 – Status.** The status during employment (pupil, student, pensioner, homemaker …) decides how the "professional employment" (Berufsmäßigkeit) test is applied. The text below the field names the proof to archive. Then come health insurance (required in the registration), church tax and **previous employments** with other employers in the same calendar year. These count towards the limit of 70 working days or three months.

![Step 2 Status with health insurance, church tax and previous employments](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-2-status.png)

**Step 3 – Contract.**
- **Contract type:** fixed-term contract or framework agreement.
- **Start, end and working days per week:** below them the assistant shows the duration at once, and whether the job lasts longer than four weeks (then the U1 levy and continued pay in sickness apply).
- **Hourly wage:** pre-filled with the current minimum wage.
- **Taxation:** usually the 25 % flat rate.
- **Immediate registration (Sofortmeldung):** tick it for industries that require one.

![Step 3 Contract with duration, hourly wage and taxation](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-3-vertrag.png)

**Step 4 – Check.** A forward-looking assessment before work starts:
- **Errors (red)** must be fixed.
- **Warnings (orange)** should be reviewed.
- **Notes (blue)** explain which time limit applies and how many days are already used.

![Step 4 Check with a warning and a note on the time limit](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-4-pruefung.png)

**Step 5 – Registrations & documents.** The step lists what to register with the Minijob-Zentrale (person group 110, contribution group 0000), with the reason code, the deadline and, where needed, the immediate registration. On request the assistant creates the **personnel questionnaire** (Personalfragebogen) and opens it for signing. You can archive existing proofs here (questionnaire, status proof, contract, registration confirmation) or later in the *Entgeltunterlagen* tab. **Einstellen** saves the person and the contract.

![Step 5 Registrations and documents with the button "Einstellen"](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-einstellen-5-meldungen.png)

You enter the registrations themselves in the **SV-Meldeportal**; the plugin does not transmit anything.

## 4. Editing master data and contracts

In the *Beschäftigte* tab a double click (or *Stammdaten …*) opens the master data with the tabs *Person* and *Status & Steuer*:

![Master data of a temporary worker, Person tab](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-stammdaten.png)

The other buttons above the table:

| Button | Action |
| :--- | :--- |
| *Personalfragebogen* | creates the questionnaire again as a PDF |
| *Lohnkonto …* | creates the payroll account for a year |
| *Verträge …* | lists all contracts of the person |
| *Neuer Vertrag …* | starts the hiring assistant without the person step, e.g. for another job in the same year |

![Contracts of a temporary worker with state](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-vertraege.png)

A double click on a contract opens it. Here you can, for example, add the **hazard class** (Gefahrtarifstelle) of the accident insurance later; the year end needs it for the wage statement. Locked payslips are not changed by this.

![Editing a contract with the cards contract, pay and tax, and registrations, levies, accident insurance](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-vertrag.png)

## 5. Recording working times

In the *Arbeitszeiten* tab choose month, year and contract. The current payroll month is preselected.

![Working times tab with daily list, state and totals line](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-arbeitszeiten.png)

- *+ Tag erfassen* adds a working day: date, start, end, break, rate and note. The plugin calculates the net time and the pay.
- New days are **drafts** (Entwurf). *Alle Entwürfe freigeben* approves them; only **approved** days (Freigegeben) are paid.
- Payroll **locks** the days (Festgeschrieben); they can no longer be changed or deleted.
- The totals line at the bottom shows the working days, hours and pay of the month.

Working times can also be recorded directly in the payroll assistant (step 2).

## 6. Monthly payroll

*Monat abrechnen …* calculates one contract for one month and locks the result.

**Step 1 – Period & contract.** Every contract running in the month is listed with its state: *offen* (open), *Entwurf* (draft) or *festgeschrieben* (locked). The first contract not yet locked is preselected.

![Payroll step 1: list of contracts with state](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-1-vertrag.png)

**Step 2 – Working times.** The contract's days in the month, as in the *Arbeitszeiten* tab. Add missing days and approve drafts.

![Payroll step 2: working times of the month](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-2-arbeitszeiten.png)

**Step 3 – Calculation.**
- **Result:** working days and hours, gross pay, flat wage tax with solidarity surcharge and church tax, the levies U1/U2/U3, the accident insurance estimate, the payout and the employer's costs.
- **Notes below:** which time limit applies, how many days of the year are used, and what is missing (e.g. the hazard class).
- **Blocks:** violations of the minimum wage, the time limits or the limits for the flat rate are shown as errors and block locking.

![Payroll step 3: calculation with taxes, levies and payout](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-3-berechnung.png)

**Step 4 – Lock.** The summary says what locking does:
- The payslip is locked with a SHA-256 checksum.
- The working days are locked.
- The **payslip** (Entgeltabrechnung) and the **timesheet** (Arbeitszeitnachweis) are created as PDFs and archived as payroll records.
- Everything is noted in the GoBD change log.

Tick *Ich habe die Abrechnung geprüft* (I have checked the payslip) and click **Festschreiben**. Locking is final.

![Payroll step 4: lock with confirmation](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnen-4-festschreiben.png)

All payslips of a month are listed in the *Abrechnungen* tab. From there you can open the payslip and timesheet again; *Prüfsumme prüfen* shows whether a locked payslip is unchanged. The totals line shows the month's gross pay, payout and employer's costs.

![Payslips tab with taxes, levies, payout, employer's costs and state](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-abrechnungen.png)

## 7. Month end: registrations, ELSTER, DATEV, SEPA

Once all payslips of the month are locked, *Monatsabschluss …* guides you through the hand-over. While a payslip is still open, step 1 names it and the assistant does not continue.

**Step 1 – Month & status:** the payslips of the month.

![Month end step 1: all payslips locked](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-1-status.png)

**Step 2 – SV-Meldeportal:** all **DEÜV registrations** of the month with reason code and deadline (immediate registration, registration, deregistration), and the **contribution statement** to the Minijob-Zentrale (U1, U2, insolvency levy) with transmission and due date. Enter the values in the SV-Meldeportal and tick *erfasst* (entered).

![Month end step 2: DEÜV registrations and contribution statement](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-2-sv-meldeportal.png)

**Step 3 – Mein ELSTER:** the values of the **wage tax return** (Lohnsteuer-Anmeldung) by line number (Kz. 86, 42, 41, 49, 47, 61, 62), with the total and the due date. Enter them in the *Lohnsteuer-Anmeldung* form in Mein ELSTER and tick *übermittelt* (submitted).

![Month end step 3: line values for the wage tax return](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-3-elster.png)

**Step 4 – Export:** **Dateien speichern** (save files) writes to the chosen folder:
- the **DATEV booking batch** (EXTF) with wages, flat taxes and levies for the tax adviser;
- the **hand-over report** with all reporting values, as a view and as CSV;
- on request the **SEPA transfer file** (pain.001.001.09) for the net wages, to upload in online banking. The execution date can be chosen.

![Month end step 4: export with DATEV, hand-over report and SEPA](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-monat-4-export.png)

## 8. Payroll records

The *Entgeltunterlagen* tab shows all archived documents per person: type, title, file, archiving date, **retention period** and SHA-256 checksum.

![Payroll records tab with retention period and the list of missing documents](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-entgeltunterlagen.png)

- **At the bottom,** an orange line names the required documents still missing, e.g. the questionnaire, status proof, employment contract or DEÜV registration confirmation.
- **Unterlage archivieren …** adds a file, e.g. a scan of the signed questionnaire.
- **Alle prüfen** checks all files against their checksums.

## 9. Year end

*Jahresabschluss …* summarises the calendar year. Until the end of March the previous year is preselected.

**Step 1 – Year & status:** gross pay and payslips per month (open ones in red) and the working days per person, including previous employments, against the limit of 70 days.

![Year end step 1: payslips per month and working days per person](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-1-status.png)

**Step 2 – Accident insurance:** the **annual report** (UV-Jahresmeldung, reason code 92) per employee and the **digital wage statement** (Lohnnachweis) to the Berufsgenossenschaft per hazard class, due 16 February. If a contract has no hazard class, it says *fehlt* (missing).

![Year end step 2: annual report and wage statement](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-2-unfallversicherung.png)

**Step 3 – Wage tax:** the twelve wage tax returns compared with the payslips. Flat-taxed temporary workers need no wage tax certificate; for individual taxation (ELStAM) the step lists the values for it.

![Year end step 3: comparison of the wage tax returns](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-3-lohnsteuer.png)

**Step 4 – Payroll accounts & export:** **Jahresabschluss ausführen** (run year end) creates the **payroll accounts** (Lohnkonten) of all employees, archives them as payroll records and saves the annual overview as CSV. Payroll accounts archived before are kept; a new version is added only on request.

![Year end step 4: archive payroll accounts and export the annual overview](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-jahr-4-lohnkonten.png)

## 10. Statutory values

The *Rechengrößen* tab lists every value the plugin calculates with: minimum wage, limits of the flat rate, tax rates, levy rates and time limits, each with a **valid from** date (Gültig ab).

![Statutory values tab with valid-from date, value, unit and description](https://raw.githubusercontent.com/wiki/anti43/openyabs/images/kurzfristig-rechengroessen.png)

When a value changes (e.g. the minimum wage on 1 January), add a new row with *Neuer Wert ab Stichtag …*. Existing rows stay unchanged, so older payslips remain traceable. The values and their meaning are listed under [Statutory values](Short-term-employment-plugin-(EN)#statutory-values).

## 11. The month at a glance

| When | What | Where |
| :--- | :--- | :--- |
| before work starts | hire, immediate registration if needed | *Aushilfe einstellen*, SV-Meldeportal |
| ongoing | record and approve working days | *Arbeitszeiten* tab |
| end of month | run and lock payroll for each contract | *Monat abrechnen* |
| before the fifth-last bank working day | contribution statement to the Minijob-Zentrale | *Monatsabschluss*, SV-Meldeportal |
| by the 10th of the following month | wage tax return | *Monatsabschluss*, Mein ELSTER |
| after payroll | transfer net wages, DATEV batch to the tax adviser | *Monatsabschluss* (SEPA, DATEV) |
| by 16 February | annual accident insurance report and wage statement | *Jahresabschluss*, SV-Meldeportal |
| end of year | archive payroll accounts | *Jahresabschluss* |

The deadlines are aids without warranty; what counts are the instructions of the Minijob-Zentrale, the tax office and the Berufsgenossenschaft.
