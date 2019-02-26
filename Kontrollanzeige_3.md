# Lade- und Öldruckkontrollanzeige mit CMOS

Die diskret aufgebaute Lade- und Öldruckkontrollanzeige kann auch mit einem einzelnen NE555 und einem Dutzend passiver Komponenten realsiert werden. Aufgabe der Diskreten Schaltung ist es, die Generatorspannung zu überwachen und bei Unterspannung die Ladekontrolllampe mit 12V zu versorgen. Zusätzlich wird bei schalten des Öldruckschalter gegen Masse die Kontrolllampe ebenfalls zur Anzeige gebracht. 

## Schaltung Ladekontrollanzeige
Der allgegenwärtige _Timer_-Baustein [NE555](http://de.wikipedia.org/wiki/NE555) ist ein sehr vielseitiger Chip. Es enthält zwei [Spannungsvergleicher](http://de.wikipedia.org/wiki/Komparator_(Analogtechnik)), die gegen eine interne oder über Pin 5 zugeführte Referenz vergleichen, ein [RS-FlipFlop](http://de.wikipedia.org/wiki/Flipflop#RS-Flipflop) und ein [Totem-Pole-Ausgang](http://de.wikipedia.org/wiki/Totem-Pole-Ausgang), der je nach IC-Ausführung bis zu 200 mA liefern bzw. aufnehmen kann. Alle diese Teile werden für die Realisierung einer Ladekontrollanzeige mittels NE555 (bzw. Äquivalent) verwendet.

Mit einer geeigneten [Referenzspannung](https://de.wikipedia.org/wiki/Referenzspannungsquelle) und geeignetem  [Spannungsteiler](http://de.wikipedia.org/wiki/Spannungsteiler), kann die Funktion der Ladekontrollanzeige inkl. [Hysterese](http://de.wikipedia.org/wiki/Schmitt-Trigger) erfüllt werden. Folgend die Schematische Darstellung des Timers:

[[images/Kontrollanzeige_mit_555_1.png]]
>Abb. 1 - Timer 555

Grundsätzlich funktionieren die drei für die Ladekontrollanzeige verwendeten Eingänge _Trigger_, _Threshold_ und _Control Voltage_ vom NE555 wie folgt:
- Wenn die Spannung am _Trigger_-Pin 2 weniger als die Hälfte der Referenzspannung vom _Control Voltage_-Pin 5 des IC's beträgt, wird das interne RS-FlipFlop gesetzt und der Ausgang _Output_-Pin 3 geht auf _High_ (Spannung erreicht fast Vcc: Kontolllampe leuchtet).
- Wenn die Spannung am _Threshold_-Pin 6 mehr als die Referenzspannung vom _Control Voltage_-Pin 5 beträgt, wird das interne RS-FlipFlop zurückgesetzt und der Ausgang Pin 3 geht in den _Low_-Zustand (Spannung erreicht fast 0V: Kontolllampe erlischt).

Der Pin _Control Voltage_ benötigt eine stabile Spannung, um die korrekten Umschaltpunkte für die zwei internen Komparatoren, welche zusätzlich mit den Pins _Trigger_ und _Threshold_ verbunden sind, zu erhalten. Eine mit Vorwiderstand angeschlossene Zenerdiode an Pin _Control Voltage_ könnte eine genügend genaue Spannungsreferenz liefern. Die integrierten Widerstände vom Timer mit einer Pin _Control Voltage_ angeschlossenen Z-Diode bieten eine ausreichend genaue Referenzspannung. Die Referenzspannung am Pin _Control Voltage_ hat im unbeschalteten Zustand 2/3 von Vcc. Mit Vz = 6,2V beträgt die obere Schaltschwelle Vo = 6,2 und die untere Schaltschwelle Vu = 3,1V.

Der Einsatz des Kondensator C5 schafft Abhilfe gegen Störungen beim Wechsel vom Zustand _High_ in den Zustand _Low_. Aufgabe der PNP-Schaltstufe war es, die Versorgungsspannung zu schalten. Am Ausgang _Discharge_ des _Timer_-Bausteins wird eine NPN-Transistor als Gegentaktendstufe angeschlossen, um den Kontrollanzeige zum Leuchten zu bringen. Das Datenblatt verrät, dass der bis zu 150mA in _Discharge_ fließen dürfen. 

Ein am Gleichrichter Klemme 61 bzw. D+ angeschlossener Spannungsteiler bestehend aus R2 und R3 wird so ausgelegt und an Pin _Trigger_ angeschlossen, dass die Spannung an _Trigger_ gleich die Hälfte von der Referenzspannung von _Control Voltage_ ist. Dies ist der gewünschte Unterspannungsschaltpunkt. Wenn die Spannung an Klemme 61 unter diesen Sollwert sinkt, geht die Spannung am Ausgang _Output_ auf [High](http://de.wikipedia.org/wiki/Logikpegel).

Der Spannungsteiler bestehend aus R1 und R2+R3 wird so ausgelegt und an _Threshold_ angeschlossen, dass die Spannung an _Threshold_ gleich der Spannung von _Control Voltage_ ist, wenn die Batteriespannung auf dem gewünschten Sollwert ist. Wenn die Spannung an Klemme 61 diesen Sollwert überschreitet, geht die Spannung an Pin  _Output_ auf [Low](http://de.wikipedia.org/wiki/Logikpegel).

[[images/Kontrollanzeige_mit_555_2.png]]
>Abb. 2 - Kontrollanzeige 555

Der Widerstand R3 wird einfach festgelegt. Betreffs der Größe vom Widerstand R3 kommt es ganz auf die Anwendung an. In der Praxis eignen sich gut Werte von 10k bis 100k. Der Widerstand R3 wird mit 10k festgelegt. Die untere Schaltschwelle soll bei ca. 11,8V und die obere bei ca. 13V liegen. Der Widerstand R2 wird Anhand der Hysterese (13,0V - 11,8V) nach folgender Formel berechnet:

    R2 = R3 * (2 * V0(low) / V0(high) - 1)
    R2 = 10k * (2 * 11,8V / 13,0V - 1)
    R2 = 8,2k

Der nächst passende Wert für R2 beträgt 8,2k. Der Widerstand R1 wird unter Verwendung der Referenzspannung (Vref = 6,2V) sowie R2 und R3 über die folgende Formel berechnet:

    R1 = R3 * (2 * V0(low) / Vref - 1) - R2
    R1 = 10k * (2 * 11,8V / 6,2V - 1) - 8,2k
    R1 = 19,9k

Für den Widerstand R1 wird ein Wert von 20k (R1a + R1b = 10k + 10k) genommen. Dieser definiert mit den oben genannten Widerständen R2 und R3 die nun _tatsächlichen_ Umschaltpunkte 11,8V (_Low_) und 13,0V (_High_). Für die Bestimmung der realen Umschaltpunkte können folgende Formeln genutzt werden:

    V(low) = Vref * (R1 + R2 + R3) / (R2 + R3)
    V(low) = 6,2V * (20k + 8,2k + 10k) / (8,2k + 10k)
    V(low) = 11,8V

    V(high) = Vref / 2 * (R1 + R2 + R3) / R3
    V(high) = 6,2V / 2 * (20k + 8,2k + 10k) / 10k
    V(high) = 13,0V

## Erweiterung Öldruckkontrollanzeige
Die Kontrollanzeige _La1_ soll (wie bei der Diskret aufgebauten Schaltung auch) bei Verlust des Öldrucks ebenfalls zur Anzeige kommen. Die Anschaltung des Sensors (Schalten der Masse bei Öldruckverlust) erfolgt einfach an dem _Trigger_ Eingang vom _Timer_-Baustein, denn beim NE555 reagiert _Trigger_ bevorzugt zu _Threshold_.

## Gesamtschaltung Lade-/Öldruckkontrollanzeige
Zur Anwendung kommt der Timer-Baustein SA555 (Datenblatt: [sa555.pdf](http://www.ti.com/lit/ds/symlink/ne555.pdf)), welcher im Gegensatz zum NE555 für einen Temperaturbereich von -40 bis 85°C vorgesehen ist. An den Betriebsspannungsanschlüssen darf eine Spannung für Vcc (= Betriebsspannung) bis +18V (empfohlen 4,5 bis 16V) und an den Eingängen _Threshold_, _Trigger_, _Control Voltage_ und _Reset_ eine maximale Spannung gleich der Betriebsspannung angelegt werden. 

Die gesamte Schaltung für die Kontrollanzeige erhält noch eine (bereits bekannte) _Schutzschaltung_ zur Anschaltung der Lampe La1 (siehe [hier](kontrollanzeige_1.html)). Der Abgriff erfolgt wie weiter oben beschrieben nicht am Ausgang _Output_ sondern mittels eines NPN-Transistors am [Open Collector Ausgang](http://de.wikipedia.org/wiki/Open-Collector-Ausgang) _Dicharge_:

[[images/Schalten_der_Versorgungsspannung_3.png]]
>Abb. 5 - Schalten der Versorgungsspannung

## Quellen und weiterführende Literatur

### Links
- Elektronik-Kompendium; [Pullup-, Pulldown-Widerstand , Massnahmen zur Entstoerung bei langer Leitung, Openkollektor - Wired-OR - Latchup-Risiken](http://www.elektronik-kompendium.de/public/schaerer/pullr.htm)
- Elektronik-Kompendium; [Ueberspannungsschutz von empfindlichen Verstaerkereingaengen](http://www.elektronik-kompendium.de/public/schaerer/ovprot.htm)
- Elektronik-Kompendium; [Timer NE555 und NE556](https://www.elektronik-kompendium.de/sites/bau/0206115.htm)
- Burton Lang; [NE555 Low Voltage Battery Disconnect Circuit](http://www.gorum.ca/lvdisc.html)
- [Das CMOS Kochbuch](https://www.amazon.de/Das-CMOS-Kochbuch-Don-Lancaster/dp/3883220027) von Don Lancaster; ISBN 3-88322-002-7

### Nächste Seite
Weiter geht's mit [Bezinstandsanzeige Ducati](Benzinstandsanzeige).
