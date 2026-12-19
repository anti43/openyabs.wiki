# EPC-QR-Code (GiroCode) auf Rechnungen

*Kurzfassung – ausführlich auf Englisch: [QR-code-(EN)](QR-code-(EN)).*

YaBS druckt auf Rechnungen einen **EPC-QR-Code** („GiroCode“, „Zahlen mit Code“). Ihr Kunde scannt ihn mit der Banking-App, die SEPA-Überweisung ist ausgefüllt: Empfänger, IBAN, BIC, Betrag und Verwendungszweck.

- **Inhalt**: Empfänger = Feld **Kontoinhaber** der Firmeninformation (leer: Firmenname, sonst Vor- und Nachname) – bei weiteren Konten deren Kontoinhaber. Banken prüfen bei SEPA-Überweisungen den Empfängernamen gegen das Konto (Empfängerüberprüfung), tragen Sie den Namen daher so ein, wie er bei der Bank hinterlegt ist; IBAN/BIC = das dem Kontakt zugeordnete Konto, sonst das Konto der Firmeninformation; Betrag = Bruttobetrag der Rechnung; Verwendungszweck = Art und Nummer, z.B. `Rechnung RE-00042`.
- **Wann**: bei Rechnungen, Abschlags- und Anzahlungsrechnungen, wenn in der Firmeninformation eine **IBAN** eingetragen ist. Sonst wird der Platzhalter aus dem Dokument entfernt.
- **In eigene Vorlagen einfügen** (ODT): in Writer ein beliebiges Bild einfügen, Rechtsklick → *Eigenschaften* → Register *Optionen* → **Name**: `QRCode.img`, Größe ca. 3 × 3,2 cm. Vorlage speichern und unter *Systemsteuerung → Vorlagen-Manager* neu hochladen.
- Die mitgelieferte Vorlage `DE-Yabs-2.0.odt` (Neuinstallationen) enthält den Code bereits unter den Zahlungsbedingungen.
