# Shopify: Bestellungen übernehmen

*Kurzfassung – ausführlich auf Englisch: [Shopify-(EN)](Shopify-(EN)).*

*Systemsteuerung › Shopify* – YaBS übernimmt die neuen Bestellungen Ihres Shopify-Shops.

1. In Shopify: *Einstellungen › Apps und Vertriebskanäle › Apps entwickeln* → **App erstellen**; unter *Admin-API-Integration* **`read_orders`** und **`read_customers`** erlauben; **installieren** und den **Admin-API-Zugriffstoken** (`shpat_…`) kopieren.
2. In YaBS: **Shop-Adresse** (z.B. `mein-shop.myshopify.com`), **Zugriffstoken**, *Bestellungen werden* **Auftrag** oder **Rechnung** → **Verbindung testen**.
3. **Neue Bestellungen übernehmen**: jede Bestellung wird ein Auftrag bzw. eine Rechnung mit der nächsten YaBS-Nummer; der Kunde wird per E-Mail wiedergefunden oder aus der Rechnungsadresse angelegt; Positionen mit Artikelnummer (SKU), Titel, Menge, Nettopreis nach Rabatten und MwSt.-Satz; Versand als Position; bezahlte Bestellungen erhalten den Status *bezahlt*.
4. Die zuletzt übernommene Bestellung wird gespeichert – keine Bestellung wird doppelt übernommen.
