# Spannungsreglung mit Z-Diode

Für einfachste Anwendungen mit wenig Strombedarf reicht im KFZ eine (gegen zerstörerische Spannungen abgeblockte) Spannungsregelung mittels Z-Dioden:

[[images/Versorgungsspannung_1.png]]
>Abb. 1 - Spannungsreglung mit Z-Diode

Die Schaltung gibt hat an Pin 9 eine nicht stabilisierte Spannung von ca. 12V aus und an Pin 7.1 eine bei wechselnder Eingsspannung bzw.wechselden  Laststrombedingungen stabile Spannung von ca. 5V ab. Der maximal benötigte Ausgangsstrom an Pin 7.1 kann bis zu 35mA betragen. Eine Stabilisierung mittels Vorwiderstand und Z-Diode (Datenblatt: [BZX85.pdf](http://www.vishay.com/docs/85607/bzx85.pdf)) ist einfach, aber nur bedingt effizient.

Indem ein Teil der Betriebsspannung am Widerstand R5 abfällt, werden Spannungen größer 5V heruntergeregelt. Die Leistungsaufnahme der Z-Diode beträgt laut Datenblatt 1,3 W. Am Vorwiderstand (2*68 Ohm) können aber bis zu 23V (siehe [Eingangsschutzschaltung](Versorgungsspannung)) abfallen, daher ist trotz kleiner Stromlast ein Widerstand mit hoher Leistung notwendig (2*2 Watt).

[[images/Versorgungsspannung_3.png]]
>Abb. 2 - Shuntregler mit Z-Diode

Da die Z-Diode beim _Versuch_ die Spannung zu stabilisieren, eine elektrische Welligkeit auf der Versorgung erzeugt, kommt ein zusätzlicher Entkopplungskondensator von 22μF/16V zum Einsatz, der kurze Lastspitzen abfängt und die Restwelligkeit der Ausgangsspannung reduziert.

[[images/Versorgungsspannung_4.png]]
>Abb. 3 - Eingangsschutzschaltung

Die Z-Diode ist zudem ein Teil der Schutzmaßnahme gegen Überspannung für alle Eingänge mit entsprechender Dioden-Schutzschaltung gegen Plus. Sobald an einem externen Eingang eine Überspannung erzeugt wird, die über eine Schutzdiodenschaltung nach Plus oder gegen Masse geleitet wird (siehe Abschnitt Kontrollanzeige), fließt ggf. ein genügend schädlicher Strom, der dazu führen kann, dass eines der Halbleiter Schaden nimmt. Die Z-Diode sorgt dafür, dass alle Spannungen von externen Eingängen die größer als die Betriebsspannung +0,7V sind (5,1V + 0,7V = 5,8V), sicher abgeleitet werden. Die Strombegrenzung erfolgt durch den Eingangswiderstand des jeweiligen externen Einganges.

## Quellen und weiterführende Literatur

### Links
- Elektronik-Kompendium; [Spannungsstabilisierung mit Z-Diode](http://www.elektronik-kompendium.de/sites/slt/1012151.htm)
- Das InterNetzteil- und Konverter-Handbuch von Dipl.-Ing Jörg Rehrmann; [3.1 Der Shunt-Regler](http://www.joretronik.de/Web_NT_Buch/Kap3/Kapitel3.html#3.1)
- Elektronik-Kompendium; [Ueberspannungsschutz von empfindlichen Verstaerkereingaengen](http://www.elektronik-kompendium.de/public/schaerer/ovprot.htm)

### Nächste Seite
Weiter geht's mit [Spannungsregler](Versorgungsspannung_3).
