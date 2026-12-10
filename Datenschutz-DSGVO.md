# Datenschutz (DSGVO) und Aufbewahrungspflichten

*English: [Data protection (GDPR)](Data-protection-GDPR-(EN))*

Kunden können verlangen, dass ihre Daten gelöscht werden (Art. 17 DSGVO) oder eine Kopie erhalten (Art. 15, Art. 20 DSGVO). Gleichzeitig müssen Rechnungen und andere Unterlagen aufbewahrt werden. YaBS verbindet beides.

## Was aufbewahrt werden muss

| Unterlagen | Frist | Grundlage |
|---|---|---|
| Ausgestellte Rechnungen, Gutschriften, Abschlags- und Anzahlungsrechnungen, gebuchte Einnahmen | 8 Jahre | § 147 AO, § 14b UStG (seit 2025) |
| Handelsbriefe: Aufträge, Auftragsbestätigungen, Lieferscheine, angenommene Angebote, Tätigkeitslisten, Bestellungen | 6 Jahre | § 147 AO, § 257 HGB |

- Die Frist beginnt mit dem **Ende des Kalenderjahres** des Belegs. Beispiel: Rechnung vom 15.03.2026 → aufbewahren bis 31.12.2034.
- Ist eine Steuerfestsetzung noch offen, kann die Frist länger sein (§ 147 Abs. 3 AO). Im Zweifel die Steuerberatung fragen.
- Die Belege dürfen **nicht verändert** werden (GoBD). Deshalb bleiben auch Name und Anschriften des Kontakts, die auf den Belegen stehen.
- Für diese Daten gilt das Recht auf Löschung nicht (Art. 17 Abs. 3 lit. b DSGVO). Sie werden **gesperrt** (Einschränkung der Verarbeitung, Art. 18): nur noch für die Aufbewahrung, z.B. eine Betriebsprüfung.
- Entwürfe (nie ausgestellte Rechnungen) und nicht angenommene Angebote müssen nicht aufbewahrt werden.

## Kontakt löschen

*Kontakt öffnen > Löschen.*

**Ohne aufzubewahrende Belege:** wie bisher. Der Kontakt kommt mit seinen Entwürfen und Angeboten in den Papierkorb.

**Mit aufzubewahrenden Belegen:** der Kontakt kann nicht gelöscht werden. Ein Dialog zeigt:

- **Wird jetzt gelöscht:** Telefon, Fax, E-Mail, Website, Notizen, Bankverbindung, Gespräche, Dateien, Termine, Webshop-Verknüpfungen und eigene Felder des Kontakts, nicht angenommene Angebote und Rechnungsentwürfe.
- **Bleibt unverändert und gesperrt:** Name, Kundennummer, Anschriften und USt-IdNr. sowie alle aufzubewahrenden Belege, jeweils mit dem Ende ihrer Frist. Erhalten bleiben auch die Angaben, die für den erneuten Druck der Belege gebraucht werden (Leitweg-ID, Peppol-ID, EORI-Nummer, Incoterms, Währung, Skonto, Zahlungskonto).
- **Offene Rechnungen** (ausgestellt, weder bezahlt noch storniert): erst die Zahlung buchen oder stornieren. Eine offene Forderung ist ein Grund, die Daten zu behalten (Art. 17 Abs. 3 lit. e). Bis dahin ist „Sperren“ nicht möglich.

Schaltflächen:

- **Personenbezogene Daten exportieren …** – vorher, falls die Person eine Kopie verlangt hat (siehe unten).
- **Sperren und Rest löschen** – löscht wie oben beschrieben und sperrt den Kontakt bis zum Ende der letzten Frist. Das wird im Aktivitätsprotokoll vermerkt. Nicht rückgängig zu machen.

Ein gesperrter Kontakt ist in der Kontaktansicht rot markiert („Gesperrt (DSGVO)“). Für ihn können keine neuen Belege angelegt werden.

## Nach Ablauf der Frist

*Papierkorb > Frist abgelaufen* listet die gesperrten Kontakte, deren Belege nicht mehr aufbewahrt werden müssen, und löscht sie nach Rückfrage **endgültig mit allen Belegen**. Auch der Löschen-Dialog des Kontakts bietet dann „Endgültig löschen“ an.

## Papierkorb

- Ausgestellte Rechnungen innerhalb ihrer Frist und Kontakte mit aufzubewahrenden Belegen werden beim Leeren des Papierkorbs **nicht** endgültig gelöscht. YaBS sagt, warum. Früher löschte die Datenbank mit einem Kontakt auch alle seine Rechnungen.
- Datensätze im Papierkorb behalten ihre eigenen Felder (Eigenschaften), damit sie vollständig wiederhergestellt werden können. Diese werden erst beim Leeren gelöscht.

## Datenauskunft (Art. 15, Art. 20)

*Kontakt öffnen > Mehr ▾ > Personenbezogene Daten exportieren …* schreibt alles, was über die Person gespeichert ist, in eine ZIP-Datei:

- je Datenart eine JSON-Datei: Kontakt, Anschriften, Belege, Positionen, Zahlungen, Mahnungen, Einnahmen, Gespräche, Tätigkeitslisten, Bestellungen, Termine, eigene Felder;
- die Dateien des Kontakts (`files/`);
- die für die Belege geschriebenen Dateien (PDF, E-Rechnung) in `documents/`, sofern sie noch vorhanden sind.

Die Datei enthält personenbezogene Daten: sicher übergeben und die eigene Kopie danach löschen. Der Export wird im Aktivitätsprotokoll vermerkt.

*Hinweis: Dies ist eine Hilfe, keine Rechtsberatung.*
