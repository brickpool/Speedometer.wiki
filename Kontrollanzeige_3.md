# Lade- und Öldruckkontrollanzeige mit CMOS

Die diskret aufgebaute Lade- und Öldruckkontrollanzeige kann auch mit einem einzelnen NE555 und einem Dutzend passiver Komponenten realsiert werden. Aufgabe der Diskreten Schaltung ist es, die Generatorspannung zu überwachen und bei Unterspannung die Ladekontrolllampe mit 12V zu versorgen. Zusätzlich wird bei schalten des Öldruckschalter gegen Masse die Kontrolllampe ebenfalls zur Anzeige gebracht. 

## Auswahl des integrierten Schaltkreises
Der allgegenwärtige _Timer_-Baustein [NE555](http://de.wikipedia.org/wiki/NE555) ist ein sehr vielseitiger Chip. Es enthält zwei [Spannungsvergleicher](http://de.wikipedia.org/wiki/Komparator_(Analogtechnik)), die gegen eine interne oder über Pin 5 zugeführte Referenz vergleichen, ein [RS-FlipFlop](http://de.wikipedia.org/wiki/Flipflop#RS-Flipflop) und ein [Totem-Pole-Ausgang](http://de.wikipedia.org/wiki/Totem-Pole-Ausgang), der je nach IC-Ausführung bis zu 200 mA liefern bzw. aufnehmen kann. Alle diese Teile werden für die Realisierung einer Lade- und Ölkontrollanzeige verwendet. Folgend die Schematische Darstellung:

[[images/Kontrollanzeige_mit_555_1.png]]
>Abb. 1 - Timer NE555

Zur Anwendung kommt die CMOS-Variante TLC555I (Datenblatt: [tlc555.pdf](http://www.ti.com/lit/ds/symlink/tlc555.pdf)). An den Betriebsspannungsanschlüssen darf eine Spannung für Vcc (= Betriebsspannung) bis +18V (empfohlen 2 bis 15V, vergleiche 7.1 und 7.2) und an den Eingängen _Threshold_, _Trigger_, _Control Voltage_ und _Reset_ eine maximale Spannung gleich der Betriebsspannung angelegt werden. Der TLC555 mit I-Index hat im Gegensatz zum Standard Timer einen erweiterten Temperaturbereich von -40 bis 85°C (siehe 7.2). 

## Anwendung als Ladekontrollanzeige
Mit einer geeigneten [Referenzspannung](https://de.wikipedia.org/wiki/Referenzspannungsquelle) und geeignetem  [Spannungsteiler](http://de.wikipedia.org/wiki/Spannungsteiler), kann die Funktion der Ladekontrollanzeige inkl. [Hysterese](http://de.wikipedia.org/wiki/Schmitt-Trigger) erfüllt werden.

[[images/Kontrollanzeige_mit_555_2.png]]
>Abb. 2 - Kontrollanzeige 555

Grundsätzlich funktionieren die drei für die Ladekontrollanzeige verwendeten Eingänge _Trigger_, _Threshold_ und _Control Voltage_ vom NE555 wie folgt:
- Wenn die Spannung am _Trigger_-Pin 2 weniger als die Hälfte der Referenzspannung vom _Control Voltage_-Pin 5 des IC's beträgt, wird das interne RS-FlipFlop gesetzt und der Ausgang _Output_-Pin 3 geht auf _High_ (Spannung erreicht fast Vcc: Kontolllampe leuchtet).
- Wenn die Spannung am _Threshold_-Pin 6 mehr als die Referenzspannung vom _Control Voltage_-Pin 5 beträgt, wird das interne RS-FlipFlop zurückgesetzt und der Ausgang Pin 3 geht in den _Low_-Zustand (Spannung erreicht fast 0V: Kontolllampe erlischt).

Die Referenzspannung am Pin _Control Voltage_ hat im unbeschalteten Zustand 2/3 von Vcc. Der Timer benötigt also nur eine stabile Spannung, um die korrekten Umschaltpunkte für die zwei internen Komparatoren, welche zusätzlich mit den Pins _Trigger_ und _Threshold_ verbunden sind, zu erhalten. Alternativ kann eine mit Vorwiderstand angeschlossene Z-Diode an Pin _Control Voltage_ eine genügend genaue Spannungsreferenz sein. Mit Vcc = 5,1V beträgt die obere Schaltschwelle Vo = 3,4V und die untere Schaltschwelle Vu = 1,7V. Der Einsatz des Kondensator an Pin _Control Voltage_ schafft tzsätzlich Abhilfe gegen Störungen, speziell beim Wechsel vom Zustand _High_ in den Zustand _Low_.

Ein am Gleichrichter Klemme 61 bzw. D+ angeschlossener Spannungsteiler bestehend aus R2 und R3 wird so ausgelegt und an Pin _Trigger_ angeschlossen, dass die Spannung an _Trigger_ gleich die Hälfte von der Referenzspannung von _Control Voltage_ ist. Dies ist der gewünschte Unterspannungsschaltpunkt. Wenn die Spannung an Klemme 61 unter diesen Sollwert sinkt, geht die Spannung am Ausgang _Output_ auf [High](http://de.wikipedia.org/wiki/Logikpegel).

Der Spannungsteiler bestehend aus R1 und R2+R3 wird so ausgelegt und an _Threshold_ angeschlossen, dass die Spannung an _Threshold_ gleich der Spannung von _Control Voltage_ ist, wenn die Batteriespannung auf dem gewünschten Sollwert ist. Wenn die Spannung an Klemme 61 diesen Sollwert überschreitet, geht die Spannung an Pin  _Output_ auf [Low](http://de.wikipedia.org/wiki/Logikpegel).

Der Widerstand R3 wird einfach festgelegt. Betreffs der Größe vom Widerstand R3 kommt es ganz auf die Anwendung an. In der Praxis eignen sich gut Werte von 10k bis 100k. Der Widerstand R3 wird mit 10k festgelegt. Die untere Schaltschwelle soll bei ca. 11,8V und die obere bei ca. 13V liegen. Der Widerstand R2 wird Anhand der Hysterese (13,0V - 11,8V) nach folgender Formel berechnet:

    R2 = R3 * (2 * V0(low) / V0(high) - 1)
    R2 = 10k * (2 * 11,8V / 13,0V - 1)
    R2 = 8,2k

Der nächst passende Wert für R2 ist 8,2k. Der Widerstand R1 wird unter Verwendung der Referenzspannung (Vref = 3,4V) sowie R2 und R3 über die folgende Formel berechnet:

    R1 = R3 * (2 * V0(low) / Vref - 1) - R2
    R1 = 10k * (2 * 11,8V / 3,4V - 1) - 8,2k
    R1 = 51,2k

Für den Widerstand R1 wird ein Wert von 51,7k (R1a + R1b = 47k + 4,7k) genommen. Dieser definiert mit den oben genannten Widerständen R2 und R3 die nun _tatsächlichen_ Umschaltpunkte 11,8V (_Low_) und 13,0V (_High_). Für die Bestimmung der realen Umschaltpunkte können folgende Formeln genutzt werden:

    V(low) = Vref * (R1 + R2 + R3) / (R2 + R3)
    V(low) = 3,4V * (51,7k + 8,2k + 10k) / (8,2k + 10k)
    V(low) = 11,9V

    V(high) = Vref / 2 * (R1 + R2 + R3) / R3
    V(high) = 3,4V / 2 * (51,7k + 8,2k + 10k) / 10k
    V(high) = 13,1V

Die am Eingang befindlichen Dioden D1 und D2 dienen als Schutz des Timers vor Über- und Unterspannung. Um den Strom durch die Dioden zu begrenzen wurden diese nicht direkt am Eingang der Eingangsstufe plaziert. 

## Erweiterung Öldruckkontrollanzeige
Die Kontrollanzeige _La1_ soll (wie bei der Diskret aufgebauten Schaltung auch) bei Verlust des Öldrucks ebenfalls zur Anzeige kommen. Die Anschaltung des Sensors (Schalten der Masse bei Öldruckverlust) erfolgt einfach an dem _Threshold_ Eingang vom _Timer_-Baustein.

## Ausgangsstufe der Lade-/Öldruckkontrollanzeige
Da mir Versorgungsspannung von 12V geschaltet werden soll, erfolgt der Abgriff für die Kontrollanzeige nicht am Ausgang _Output_ sondern am [Open Collector Ausgang](http://de.wikipedia.org/wiki/Open-Collector-Ausgang) _Discharge_ des _Timer_-Bausteins. Das Datenblatt verrät, dass bei der CMOS-Variante TLC555, ein Strom von bis zu maximal 150mA in _Discharge_ fließen darf (siehe 7.1).

Um den Kontrollanzeige sicher zum Leuchten zu bringen, wird eine Gegentaktendstufe, bestehend aus NPN-Transistor und Diode, eingesetzt. Die gesamte Schaltung für die Kontrollanzeige erhält noch eine _Schutzschaltung_ bestehend aus Z-Diode (Vz = 3,3V) und Emitter-Widerstand (100 Ohm), um die Ausgangstufe gegen Kurzschluss abszusichern.

## Quellen und weiterführende Literatur

### Links
- Elektronik-Kompendium; [Pullup-, Pulldown-Widerstand , Massnahmen zur Entstoerung bei langer Leitung, Openkollektor - Wired-OR - Latchup-Risiken](http://www.elektronik-kompendium.de/public/schaerer/pullr.htm)
- Elektronik-Kompendium; [Ueberspannungsschutz von empfindlichen Verstaerkereingaengen](http://www.elektronik-kompendium.de/public/schaerer/ovprot.htm)
- Elektronik-Kompendium; [Timer NE555 und NE556](https://www.elektronik-kompendium.de/sites/bau/0206115.htm)
- Burton Lang; [NE555 Low Voltage Battery Disconnect Circuit](http://www.gorum.ca/lvdisc.html)
- [Das CMOS Kochbuch](https://www.amazon.de/Das-CMOS-Kochbuch-Don-Lancaster/dp/3883220027) von Don Lancaster; ISBN 3-88322-002-7

### Nächste Seite
Weiter geht's mit [Bezinstandsanzeige Ducati](Benzinstandsanzeige).
