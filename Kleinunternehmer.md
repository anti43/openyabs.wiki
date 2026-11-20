# Kleinunternehmerregelung (§ 19 UStG)

*English: [Small business VAT exemption](Small-business-VAT-exemption-(EN))*

Kleinunternehmer berechnen keine Umsatzsteuer. YaBS unterstützt das mit einer
Einstellung in der Firmeninformation. Die meisten EU-Staaten kennen eine solche
Regelung (Art. 281 ff. MwSt-Systemrichtlinie); der Hinweistext richtet sich nach
dem Land der Firma.

## Einstellen

**Beim ersten Start** fragt YaBS nach den Firmendaten. „Kleinunternehmer“ ist dort
vorausgewählt. Dann ist „Demo - Rechnung Kleinunternehmer“ die Rechnungsvorlage:
ohne Umsatzsteuer, mit dem Hinweis und einem QR-Code zum Bezahlen. Die normale
Demo-Rechnung mit Umsatzsteuer ist ebenfalls installiert, aber nicht zugewiesen
(siehe [Vorlagen](Vorlagen)). Die nächste Seite fragt nach den Ordnern für
Dokumente, Belege, eingehende E-Rechnungen und Datensicherungen.

Später:
*Werkzeuge > Einstellungen > Firmeninformation*, Bereich **Kleinunternehmerregelung**:

| Feld | Bedeutung |
|---|---|
| **Kleinunternehmer** | Regelung an- oder abschalten. |
| **Hinweis auf Rechnungen** | Leer lassen für den gesetzlichen Wortlaut des Landes. Deutschland: „Gemäß § 19 UStG wird keine Umsatzsteuer berechnet (Kleinunternehmerregelung).“ Österreich: Hinweis auf § 6 Abs. 1 Z 27 UStG. Andere Länder: allgemeiner Hinweis. |
| **KU-IdNr.** | Nur für die EU-Kleinunternehmerregelung (§ 19a UStG); wird an den Hinweis angehängt. |

Eine **USt-IdNr. ist nicht nötig**: Für E-Rechnungen genügt die Steuernummer.

## Was sich ändert

- **Rechnungsvorlage:** Der Hinweis (§ 34a UStDV) steht als Feld
  `<companyinfo.smallbusinessnote>` zur Verfügung. Bitte einmal in die
  Rechnungsvorlage einfügen (in „Demo - Rechnung Kleinunternehmer“ ist es schon
  enthalten). Ohne Kleinunternehmerregelung bleibt das Feld leer.
  Zu Vorlagenfeldern siehe [Vorlagen](Vorlagen).
- **Positionen:** Alle Positionen mit **0 %**. Speichern Sie eine Rechnung mit
  Umsatzsteuer, warnt YaBS: Ausgewiesene Umsatzsteuer wird nach § 14c UStG
  geschuldet. Tipp: in den Benutzereinstellungen 0 % als Standardsteuersatz
  wählen.
- **E-Rechnung (XRechnung, ZUGFeRD):**
  - Positionen mit 0 %, Steuerkategorie `E` und dem Hinweis als Befreiungsgrund.
  - Der Hinweis steht zusätzlich als Bemerkung in der Rechnung.
  - Ohne USt-IdNr. wird die Steuernummer übernommen (BT-32, `schemeID="FC"`, und als Verkäuferkennung BT-29 für BR-CO-26).
  - Eine Position mit Umsatzsteuer verhindert die E-Rechnung.
  - Kleinunternehmer *müssen* keine E-Rechnungen ausstellen, dürfen es aber. Siehe [E-Rechnung](E-Rechnung).

## Umsatzgrenzen (Deutschland)

Seit 2025 gilt die Regelung, wenn der Umsatz

- im **Vorjahr** höchstens **25.000 €** betrug und
- im **laufenden Jahr** **100.000 €** nicht übersteigt.

Wird 100.000 € überschritten, beginnt die Regelbesteuerung **mit dem Umsatz, der
die Grenze überschreitet**. Diese Rechnung muss also bereits Umsatzsteuer ausweisen.

YaBS prüft beim Speichern einer **neuen Rechnung**:

- Lag der Umsatz des Vorjahres über 25.000 €, kommt ein Hinweis.
- Überschreitet der Umsatz des Jahres mit dieser Rechnung 100.000 €, kommt eine
  Warnung, *bevor* gespeichert wird.

Als Umsatz zählt die Summe der Nettobeträge aller Rechnungen des Jahres abzüglich
Gutschriften. Stornierte Rechnungen und der Papierkorb zählen nicht. Das ist eine
Hilfe, keine Steuerberatung: Maßgeblich ist der Gesamtumsatz nach § 19 UStG.

## Vereinsverwaltung-Plugin

Das [Vereinsverwaltung-Plugin](Vereinsverwaltung-Plugin) nutzt dieselbe
Einstellung. Sein Standard ist „Kleinunternehmer“. Wird die Einstellung im Plugin
gespeichert, gilt sie auch für die Firmeninformation (und umgekehrt).
