This prototype serves as a platform to try out software and hardware modifications.

<img src="images/20180414_161749.jpg" width=500 alt="photo of prototype">

Diese Anleitung bezieht sich auf Version 3 der NodeMCU ([Hinweise zur Identifikation der NodeMCU Version](https://github.com/opendata-stuttgart/meta/wiki/Firmware-einspielen#identifizieren-der-version-des-nodemcu)). Für die Versionen 1 und 2 sind als VU und G die Anschlüsse VIN und GND neben dem MicroUSB-Anschluß zu nutzen.   
  
Für die Montage der einzelnen Komponenten empfehlen sich Dupont-Kabel mit ca. 20 cm Länge (siehe Bestellliste).
 
Wichtig! Bei Verwendung des SDS011 unbedingt vor dem Zusammenbau die Firmware aufspielen!
  
Damit haben dann die Ausgänge definierte Pegel.  
  
<img alt="Schaltplan SDS011 + DHT22" src="images/nodemcu-v3-circuit-sds011.jpg" width=500>

Optional, aber besser: DHT22-Pin1 (+) auch an 5V(VU an ESP), z.B. mit doppelt männlichem Dupont-Kabel auf VU Dupontbuchse hinten aufstecken (neben das Kabel, es ist eng und kann schwierig sein).

### Anschluß SDS011  
Pins sind von RECHTS nach LINKS nummeriert, beim Verbinden darauf achten, dass die Kabel wirklich auf den Pins stecken, da die meisten Dupont-Kabel auch "neben" die Pins passen

| SDS011        |                                      |   
|:--------------|-------------------------------------:|
| SDS011 Pin 1  | Pin D1 / GPIO5                       |
| SDS011 Pin 2  | Pin D2 / GPIO4                       |
| SDS011 Pin 3  | GND                                  |
| SDS011 Pin 4  | unused                               |
| SDS011 Pin 5  | VU (NodeMCU v3) / VIN (NodeMCU v1,v2)|
| SDS011 Pin 6  | unused                               |
| SDS011 Pin 7  | unused                               |

### Anschluß des DHT22  
Pins sind von LINKS nach RECHTS nummeriert, Vorderseite ist das "Gitter"

| DHT22      |                 |
|:-----------|----------------:|
| DHT22 Pin 1| Pin 3V3 (3.3V)  |
| DHT22 Pin 2| Pin D7 (GPIO13) |
| DHT22 Pin 3| unused          |
| DHT22 Pin 4| Pin GND         |