# Willkommen zum Ulanzi->Solaranzeige Connector Wiki!


### _**.....in Bearbeitung!.......**_

Hier gibt es demnächst Informationen, Beschreibungen und Anleitungen zum Ulanzi -> Solaranzeige Connector!

.....



# Voraussetzungen
## Was macht das Script
Wie kommen die Daten ins Ulanzi!?

Als erstes müssen wir in der Solaranzeige die/den "Regler" so konfigurieren das alle darzustellenden Daten unter einem gemeinsamen Topic an den internen (ein externer funktioniert auch!) MQTT Broker gesendet werden! ~~(Beispiel zur Konfiguration findet Ihr im Bereich Installation)~~
Das Script generiert einen MQTT Client und abboniert dieses Topic und bekommt somit alle Daten automatisch vorgesetzt. Jetzt müssen die entsprechenden Daten nur noch ausgewählt, etwas "schön" aufbereitet und in einem Format was unsere Ulanzi versteht, per HTTP Request an diese versendet werden! Details dazu später!


## Was wird benötigt!?

 - Hardware -> [Ulanzi TC001 Pixel Clock (Affiliate-Link)](https://www.ulanzi.de/products/ulanzi-pixel-smart-uhr-2882?_pos=1&_psq=pixel&_ss=e&_v=1.0&ref=z6pvugfl)

 - Software -> [aktuelle Solaranzeige Installation](https://solaranzeige.de)

   zusätzlich müssen folgende Softwarepakete installiert werden:
   - `sudo apt install pip`
   - `sudo pip3 install paho-mqtt`
   - `sudo pip3 install logging`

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
* `$MQTTAuswahl = "ulanzi/phocos/pv_leistung,ulanzi/phocos/wattstundengesamtheute,ulanzi/phocos/modus,ulanzi/phocos/batterie_strom";` hier werden die Werte angegeben welche an den Broker gesendet werden sollen. Die Werte werden mit vorangestelltem Inhalt aus "$MQTTGeraet" also in meinem Fall "ulanzi/phocos" einem "/" und dem Wert (zB. "pv_leistung") --> "/ulanzi/phocos/pv_leistung" eingegen. Mehrere Werte müssen durch "," getrennt werden!

Um zu testen ob überhaupt und auch die richtigen Daten ankommen empfehle ich den Einsatz des [MQTT Explorers](http://mqtt-explorer.com). Damit verbindet man sich einfach mit dem MQTT Broker auf Solaranzeige und kann recht komfortabel verfolgen was da so läuft. Es sollte nach einiger Zeit ein Topic `solaranzeige/ulanzi` mit den von uns konfigurierten Geräten und den entsprechenden Werten auftauchen.
Bei mir schaut das so aus:
 
![Ohne Titel](https://github.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/assets/136626582/59a4f2b1-4bfe-4f0b-a37d-d61d22489b97)

Zusätzlich zu dem oben in den Einstellungen verwendet Topic(Gerät) "phocos" ist hier noch ein 2. Topic "pylontech" vorhanden. Hier hole ich mir den Ladezustand (SOC) meiner Pylontech Akkus. Die Konfiguration weitere Topic's (Geräte) erfolgt wie oben beschrieben in der entsprechenden **_x.user.config.php_**!

## Script installieren
Ich beschreibe hier die Installation des Scriptes in einem Unterordner "Scripts" im Heimatverzeichnis des Users "pi", also lautet der Pfad für das Script `/home/pi/scripts`! Das ist nicht unbedingt 100% Linuxkonform (Linux erwartet solche "User" Scripte eigentlich unter "/usr/local/bin") funktioniert aber problemlos und gibt mir etwas mehr Übersichtlichkeit!

Als User "pi" einloggen und folgende Befehle auf der Konsole zur Installation des Scriptes abarbeiten.
* `mkdir /home/pi/scripts` Verzeichnis "scripts" im Homeordner erstellen!
* `cd /home/pi/scripts` in das Verzeichnis wechseln
* `wget https://raw.githubusercontent.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/main/ulanziconnect.py` Script herunterladen
* `chmod 755 /home/pi/scripts/ulanziconnect.py` Dateirechte anpassen
* falls noch nicht gemacht jetzt die benötigten Bibliotheken installieren!
   - `sudo apt install pip`
   - `sudo pip3 install paho-mqtt`
   - `sudo pip3 install logging`

Damit wäre die Installation soweit abgeschlossen! Bevor wir jedoch das Script das erste mal starten müssen wir es noch konfigurieren!

## Script konfigurieren

Dazu öffnen wir unser Script in einem Editor 
- `mcedit /home/pi/scripts/ulanziconnector.py`

und bearbeiten die folgende Einträge im oberen Teil des Scriptes:

`# div. Einstellungen festlegen`

`MQTT_HOST = "192.168.x.x"  # IP-Adresse oder Hostname des Brokers`
 
`MQTT_PORT = 1883  # Port des Brokers`

`MQTT_USER = ""  # Benutzername (falls nötig)`

`MQTT_PASSWORD = ""  # Passwort (falls nötig)`

`MQTT_TOPIC = "solaranzeige/ulanzi/#"  # Topic unter dem die Daten liegen`

`MQTT_CLIENTNAME = "Ulanzi-Anzeige"  # Client name`

`ULANZI_URL = "http://192.168.x.x" # Ulanzi URL`

`LOG_DATEI = "/home/pi/scripts/ulanzi.log"`

`LOG_LEVEL = "INFO"  # NOTSET =0, DEBUG =10, INFO =20, WARN =30, ERROR =40, and CRITICAL =50`


`REGLER1_TOPIC = "solaranzeige/ulanzi/xxxx" # Topic Regler 1`

`REGLER2_TOPIC = "solaranzeige/ulanzi/xxxx" # Topic Regler 2`




## Script Ausführung als Dienst automatisieren

# Konfiguration und Erweiterung

