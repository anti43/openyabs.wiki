<strong>Spalten in xtable1:</strong>
 

Alt:
```
1: Count (Automatische Nummerierung der Positionen eines Templates für jede Zeile)
2: Quantity (Anzahl)
3: Measure (Einheit zB Kg, Liter, Stück – Definierbar in den Benutzereinstellungen)
4: Text (Die Beschreibung, welche man in der Eingabemaske eingibt)
5: Net (Nettoeinzelpreis)
6: Totalnet (Nettogesamt, wenn man zB mehr wie ein Stück liefert)
7: Taxrate (Steuersatz in Zahlen)
8: Tax (Steuerbezeichnung zB MwSt, USt)</ span>
9: Total (Gesamtwert, errechnet aus Anzahl, Netto/Nettogesamt, Steuer)
10:Link (Einbindung von URL’s)
11:Optional (Ein Feld zu individuellen Verwendung) 
12:Discount
```
<strong>Neu:</strong> <em>product.</em>


damit die neuen Spalten funktionieren, muss man die Funktion erstmal einschalten:

Control Panel->Globale Einstellungen

bestehenden key "org.openyabs.exportproperty.productsresolved" auf true setzen oder falls er nicht existiert, neuen key anlegen. Vom format her ändert sich nichts, man muss nur im Templatemanager die zusätzliche Spalten angeben:</ span>


```
13: CName
14: Cnumber
15: Dateadded
16: Defaultimage
17: Description
18: Ean
19: Externalnetvalue
20: Groupsids
21: Intaddedby
22: Internalnetvalue
23: Intinventorytype
24: Inttype
25: Manufacturersids
26: Measure
27: Productgroupsids
28: Productlistsids
29: Reference
30: Stockvalue
31: Suppliersids
32: Taxids
33: Thresholdvalue
34: Url
```