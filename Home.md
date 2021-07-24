
# Bienenstockwaage

Unsere digitale Bienenstockwaage ist vergleichbar mit einer üblichen Personenwaage, welche das Gewicht eines Bienenstockes dauerhaft überwacht.
Die Waage ist sehr kompakt gehalten und wird einfach unter dem Bienenstock positioniert.
Regelmäßige Messungen werden per WLAN bereitgestellt und an eine externe Datenplattform übertragen.
Der einfache Aufbau und die digitale Vernetzung begünstigt den flexiblen Aufbau mehrerer Bienenstockwaagen.

Durch die digitale Integration kann die Entwicklung des Gewichtes über einen längeren Zeitraum beobachtet und unter allen Bienenstockwaagen vergleichen werden.
Bei auffälligen Änderungen oder beim Erreichen von Grenzwerten wird eine Nachricht gesendet. 

## Technischer Aufbau

Eine Bienenstockwaage hat ein Brett von der Fläche einer Zarge zur Basis.
An der Unterseite des Brettes sind Gewicht-Mess-Sensoren installiert, zusätzlich ist ein Mikrocontroller samt externer Stromversorgung zum Einsatz.
 
Zur Gewichtsmessung werden vier "Load Cell" Elemente an den vier Ecken des Brettes eingesetzt.
Diese sind in einer Wheatstone-Brücke verschaltet und an einem AD-Konverter "HX711" angeschlossen.
Das Brett liegt mit den Load Cells nach unten auf einer Grundplatte.
Der kombinierte Messbereich der Platte beträgt theoretisch 0..200kg.

Über I2C-Bus ist der HX711 mit einem Mikrocontroller "Wemos D1 mini" verbunden.
Der Mikrocontroller arbeitet mit der offenen Tasmota-Firmware und ist über WLAN in das Heimnetzwerk eingebunden.
Die Spannungsversorgung erfolgt mittels USB-Steckernetzteil.

Weiterführende Links:
- https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide/all
- https://circuitjournal.com/img/articles/10_50kg_load_cell/HX711_4x50kg_load_cell_diagram.jpg?v=19
- https://www.thingiverse.com/thing:4594801

**Vorteil:** geringer Preis, Material ca. 25EUR bei Verwendung einer Möbelspanplatte

**Nachteil:** Der Bienenstock steht direkt auf der Waageplatte. Bei nach unten offener Zarge sammelt sich dort das Gemüll. Die Platte ist für den Außeneinsatz ungeeignet.

## Datensammlung, Visualisierung und Alarmierung
 
Die Weiterverarbeitung der bereitgestellten Messungen ist vielfach möglich.
Im folgenden beschreiben wir die von uns genutzt Lösung.

Die Bienenstockwaagen sind in die Heimautomatisierungslösung "Home Assistant" auf einem Mini-Computer "Raspberry Pi" eingebunden.
Als Technologie zur Datenübertragung kommt das von Tasmota und Home Assistant unterstützte Protokoll MQTT.

Folgende Informationen und Meldungen werden momentan für alle Bienenstockwaagen bereitgestellt:
- Gewicht, aktuell und über die letzten 24 Stunden (graphisch)
- Aktivität über die letzten 24 Stunden
- Änderung gegenüber vor 24 Stunden
- Schwarmmeldung (schnelle Gewichtsänderung) als Push-Meldung

In die Heimautomation ist u.a. eine Wetterstation eingebunden und alle historischen Daten werden in einer externen Cloud gesammelt und können mit Grafana graphisch dargestellt werden.

## Bisherige Erfahrungen

Unsere momentan fünf Bienenstockwaagen sind seit dem 01.01.2021 in Betrieb und funktionieren einwandfrei.
Zusätzlich ist eine Waage mit einem Festgewicht am gleichen Standort im Betrieb.
Diese nutzen wir zur Bestimmung der Temperaturabhängigkeit der Messung und eventueller Langzeitdrift durch Materialermüdung.
Die gemessene Temperaturabhängigkeit kleiner 200g (-20grdC/+38grdC) ist für den laufenden Betrieb unerheblich und eine Drift konnte bisher nicht festgestellt werden.