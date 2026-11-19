# Skripte (Skriptmanager)

*Kurzfassung – ausführlich auf Englisch: [Scripts-(EN)](Scripts-(EN)).*

*Systemsteuerung › Skriptmanager* – kleine Groovy-Skripte für eine Art von Datensatz und eine Gruppe. Links alle Skripte, rechts der Editor. Für Vorlagenfelder der bevorzugte Weg: **ein Skript für „Alle Belege“** gilt für jede Rechnung, jedes Angebot, jeden Auftrag, jede Gutschrift … – nichts je Datensatz einzutragen.

- **Für**: *Alle Belege*, eine Belegart (Rechnung, Angebot, …; nach der Art des Belegs), *Alle Kontakte*, Kunde / Lieferant / Hersteller (Kontakte mit dieser Rolle), Artikel, Bestellung, Mahnung … **Gruppe**: *Alle Gruppen* oder eine Gruppe – dann für diese Gruppe **und ihre Untergruppen**. Gelten mehrere Skripte, gewinnt bei Feldern gleichen Namens das speziellere (Belegart vor *Alle Belege*, tiefere Gruppe vor *Alle Gruppen*); Hooks laufen alle.
- **Beliebiger Name**, z.B. `anrede`: Vorlagenfeld **`<item.property.anrede>`** (Belege), bei Kontaktskripten **`<item.contact.property.anrede>`** in Belegen und `<contact.property.anrede>` im Kontaktdatenblatt, bei Artikeln `<product.property.anrede>` – mit dem Ergebnis des Skripts; die Daten werden **nicht** geändert.
- **`modifyOnSave`**: vor dem Speichern, kann die Daten **ändern**. **`executeAfterSave`** / **`executeAfterCreate`**: nach dem Speichern / Anlegen. **`modifyOnDelete`**: vor dem Löschen (eine Exception verhindert es).
- **`IntItemLabel`** / **`IntRevenueLabel`**: Name von Belegen / Einnahmen in Listen.
- Im Skript heißen die Felder **wie in der Vorlage, ohne `<>`** (Rohwerte): `item.cnumber`, `item.netvalue`, `item.contact.cname`, `item.contact.ismale`, `contact.cname`, `contact.iscompany`, `product.cnumber` …; außerdem `dbo` = der Datensatz, `getObject('contact', 'Name')`, `getFormField('item.netvaluef')`. Der letzte Wert ist das Ergebnis; mehrzeilige Skripte sind möglich, aber ohne `#`.
- Beispiel *Alle Belege*, Name `anrede`: `item.contact.iscompany ? "Sehr geehrte Damen und Herren," : (item.contact.ismale ? "Sehr geehrter Herr " : "Sehr geehrte Frau ") + item.contact.cname + ","` → in jeder Belegvorlage `<item.property.anrede>`.
- **Beispiel einfügen…**: fertige Skripte für die gewählte Art (Anrede, Text je nach Betrag, Kundennummer, Datumsformat, Beschreibung kürzen, Name in Listen).
- **Mit einem Datensatz testen…** führt das Skript für einen gewählten Datensatz aus und zeigt das Ergebnis und **alle Variablen des Datensatzes**, wie sie im Skript heißen.
- **Werkzeugleisten-Aktionen…** (früher *Ansicht › Werkzeugleiste anpassen*): eigene Schaltflächen, die ein Skript ausführen (`MPView`, `Application`, `QueryHandler`); nach einem Neustart.
