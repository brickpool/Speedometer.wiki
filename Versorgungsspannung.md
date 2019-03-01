# KFZ-Versorgungsspannung Eingangsschutz

Im normalen Betrieb liegen die Spannungen im Kfz-Bordnetz bei 12V (10V bis 15V). Kritische Spannungspegel von bis 60V in Folge eines massiven Masseversatzes entstehen vor allem dann, wenn Masseverbindungen wegkorrodiert sind oder die Batteriepolklemmung locker ist. Dem nicht genug, die Versorgungsspannung fällt bis auf 8V beim Anlassen ab, hat ca. 12,6 V sobald das Kfz abgestellt ist, erreicht 14,4 V beim Fahren, 28,8 V beim Jumpstart vom LKW und kennt auch Spannungsspitzen von kurzzeitig -100 V wenn ein Relais abfällt oder +100 V, wenn ein Kabel der Lichtmaschine einen Wackelkontakt hat. Elektrische Kfz-Anlagen/Bauteile werden daher nach einer ISO-Norm (ISO 16750) getestet.

Als Verpolungsschutz sollte eine Diode (z.B. BAV21/250mA, 1N4003/1A, BYV27-200/2A) eingesetzt werden, die den Betriebsstrom und die maximalen Spannungsimpulse (von 100V oder mehr) aushält. Ein Elko 4,7..220μF (je nach Stromstärke) puffert kurze Spannungseinbrüche. Damit der Elko beim Absinken der Versorgungsspannung nicht entladen wird, sollte er in Reihe nach der Diode eingebracht werden. Eine zusätzliche Sicherung oder ein Drahtwiderstand mit hoher Leistung (u.a. auch wegen der Spannungsfestigkeit) begrenzt den Strom.

Für einfache Anwendungen reicht es, nur gegen zerstörerische Spannungen abzublocken:

[[images/Versorgungsspannung_1.png]]
>Abb. 1 - KFZ-Versorgungsspannung

Um Störungen mit hohen Frequenzen von der Schaltung fernzuhalten, ist ganz vorne am Eingang ein Keramikkondensator von 1..10nF zwischen Versorgungsspannung und Masse sinnvoll, der diese Frequenzen dämpft. Um es noch _sauberer_ zu haben, könnte man anstatt den Sicherungswiderstand eine Drossel mit 47μH setzen.

Um länger höhere Spannungen von der Schaltung fernzuhalten, wird eine Überspannungsschutzdiode (TVS-Diode, Transil) vom Typ P6KE30A (Unidirektional) eingesetzt, die erst bei einer Spannung von 28,5V (Spannung für den [Jumpstart](https://en.wikipedia.org/wiki/Jump_start_(vehicle)) ist 26V und der [Load Dump](http://de.wikipedia.org/wiki/Load_Dump) wird mit 27V angesetzt) leitet und bei vollem Ableitstrom nicht mehr als die maximal erlaubte Spannung der Bauteile an die Schaltung lässt (das Maximum liegt bei 41,5V mit einem Stromimpuls von 14,4A, siehe Datenblatt: [P6KE.pdf](http://www.st.com/resource/en/datasheet/p6ke.pdf)).

Die TVS-Diode P6KE30A hat eine Durchbruchspannung von 28,5V, leitet sicher bei 31,5V und begrenzt die maximale Spannung, wenn die Quelle mehr liefert. Nachfolgende Bauteile sollten bis zu ca. 35V vertragen (der dann abzuleitende Strom ist dann schon so hoch, dass der Sicherungswiderstand vorher _auslöst_). Bei Einsatz einer TVS-Diode kann der Keramikkondensator am Eingang ein 1nF/50V und der Elko ein Kondensator mit z.B. 100μF/50V sein. Da höhere Ströme durch die P6KE30A abfließen können, wurde die Diode BYV27-200 (Datenblatt: [BYV27-200.pdf](https://www.vishay.com/docs/86042/byv27.pdf)) ausgewählt, die für ein Strom If bis 2A genutzt werden kann. Zudem hat Sie eine Sperrspannung bis 200V und weist eine Durchlassspannung UF von maximal 1V auf.

[[images/Versorgungsspannung_2.png]]
>Abb. 3 - KFZ-Versorgungsspannung

Der Spannungsausgang an Pin 9 gibt eine gegen Verpolung und Spannungsspitzen gesicherte aber nicht stabilisierte Spannung von ca. 12V aus.

## Quellen und weiterführende Literatur

### Links
- Mikrocontroller.net; [Kfz Spannungsspitzenkiller / Transientenschutz](http://www.mikrocontroller.net/articles/Kfz_Spannungsspitzenkiller_/_Transientenschutz)
- Mikrocontroller.net; [12V KFZ Versorgungs-Schaltung aus de.dse-faq](https://www.mikrocontroller.net/topic/392585)
- de.sci.electronics-FAQ; [F.23. Das KFZ-Bordnetz](http://www.dse-faq.elektronik-kompendium.de/dse-faq.htm#F.23)
- Elektronik-Kompendium; [PROTECTION STANDARDS APPLICABLE TO AUTOMOBILES](http://www.elektronik-kompendium.de/public/schaerer/FILES/sgs_pulsetest_auto.pdf)

### Nächste Seite
Weiter geht's mit [Spannungsregelung mit Z-Diode](Versorgungsspannung_2).
