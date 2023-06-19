# Willkommen zum Ulanzi->Solaranzeige Connector Wiki!


### _**.....in Bearbeitung!.......**_

Hier gibt es demnächst Informationen, Beschreibungen und Anleitungen zum Ulanzi -> Solaranzeige Connector!

.....



# Voraussetzungen
## Was macht das Script
Wie kommen die Daten ins Ulanzi!?

Als erstes müssen wir in der Solaranzeige die/den "Regler" so konfigurieren das alle darzustellenden Daten unter einem gemeinsamen Topic an den internen (ein externer funktioniert auch!) MQTT Broker gesendet werden! ~~(Beispiel zur Konfiguration findet Ihr im Bereich Installation)~~
Das Script generiert einen MQTT Client und abboniert dieses Topic und bekommt somit alle Daten automatisch vorgesetzt. Jetzt müssen die entsprechenden Daten nur noch etwas "schön" aufbereitet werden und in einem Format was unsere Ulanzi versteht per HTTP Request an diese versendet werden! Details dazu später!


## Was wird benötigt!?

 - Hardware -> [Ulanzi TC001 Pixel Clock](https://www.ulanzi.de/products/ulanzi-pixel-smart-uhr-2882?_pos=1&_psq=pixel&_ss=e&_v=1.0&ref=z6pvugfl)

 - Software -> [aktuelle Solaranzeige Installation](https://solaranzeige.de)

   zusätzlich müssen folgende Softwarepakete installiert werden:
   - `sudo pip3 install paho-mqtt`
   - `sudo pip3 install requests`

 - Daten in Solaranzeige bereitstellen

# Installation

## Ulanzi Firmware updaten

Um die, von Haus aus mit nicht unbedingt besonderen Fähigkeiten ausgestattete, Ulanzi für unsere Zwecke nutzen zu können bedarf es der Installation einer alternativen Firmware!
Diese "Awtrix-light" genannte Firmware wird uns von "Blueforcer" unter  [https://github.com/Blueforcer/awtrix-light](https://github.com/Blueforcer/awtrix-light) zur Verfügung gestellt!

**Vielen Dank auf diesem Wege für seine tolle Arbeit!** 👍

Das Flashen der neuen Firmware und die Einbindung der Ulanzi ins eigene Netzwerk wird [hier gut beschrieben!](https://blueforcer.github.io/awtrix-light/#/quickstart)

## Daten in Solaranzeige bereitstellen

Um die Daten als Topic dem MQTT Broker zur Verfügung zu stellen, müssen folgende Einstellungen in der **_user.config.php_** bzw. beim Multi-Regler-Betrieb in der entsprechenden **_"x".user.config.php_** getätigt werden!

* `$MQTT = true;` hiermit schalten wir MQTT an
* `$MQTTBroker = "localhost";` unser Broker ist "localhost", also Solaranzeige selber
* `$MQTTPort = 1883;` das ist der Port unter dem der Broker erreichbar ist
* `$MQTTBenutzer = "";` bleibt in unseren Fall ungenutzt
* `$MQTTKennwort = "";` bleibt in unseren Fall ungenutzt
* `$MQTTSSL = false;` SSL benutzen wir ebenfalls nicht
* `$MQTTKeepAlive = 60;`
* `$MQTTGeraet = "ulanzi/phocos";` "ulanzi" ist der Topic unter dem unsere Daten liegen sollen, "phocos" ist hier der Name des Wechselrichters(PhocosAnygrid) muss entsprechend an euren "Regler" (Wechselrichter) angepasst werden
* `$MQTTAuswahl = "ulanzi/phocos/pv_leistung,ulanzi/phocos/wattstundengesamtheute,ulanzi/phocos/modus,ulanzi/phocos/batterie_strom";` hier werden die Werte angegeben welche an den Broker gesendet werden sollen. Die Werte werden mit vorangestelltem Inhalt aus "$MQTTGeraet" also in meinem Fall "ulanzi/phocos" einem "/" und dem Wert (zB. "pv_leistung") --> "/ulanzi/phocos/pv_leistung" eingegen. Mehrere Werte müssen duch ";" getrennt werden!


## Script installieren

## Script Ausführung als Dienst automatisieren

# Konfiguration

## Script installieren

## Script Ausführung als Dienst automatisieren

# Konfiguration