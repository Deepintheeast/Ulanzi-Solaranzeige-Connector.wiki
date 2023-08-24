# Willkommen zum Ulanzi->Solaranzeige Connector Wiki!



# **Achtung Wiki noch nicht an Version 0.40 angepasst !**

# **Achtung Wiki noch nicht an Version 0.40 angepasst !**

# **Achtung Wiki noch nicht an Version 0.40 angepasst !**

# **Achtung Wiki noch nicht an Version 0.40 angepasst !**

# **Achtung Wiki noch nicht an Version 0.40 angepasst !**

# **Achtung Wiki noch nicht an Version 0.40 angepasst !**



# Voraussetzungen
## Was macht das Script
Eine der wichtigsten Änderungen in der aktuellen Version des Scriptes besteht darin, das wir die anzuzeigenden Daten direkt aus der jeweiligen Datenbank holen!

Dann werden die Daten entsprechend "hübsch" aufbereitet und in einem Format was unsere Ulanzi versteht, per HTTP Request an diese versendet! 

Es können somit alle Daten eurer "Regler" wie ["in diesem Dokument beschrieben"](https://solaranzeige.de/phpBB3/viewforum.php?f=38)! auf der Ulanzi Clock darstellt werden!


## Was wird benötigt!?

 - Hardware -> [Ulanzi TC001 Pixel Clock (Affiliate-Link)](https://www.ulanzi.de/products/ulanzi-pixel-smart-uhr-2882?_pos=1&_psq=pixel&_ss=e&_v=1.0&ref=z6pvugfl)

 - Software -> [aktuelle Solaranzeige Installation](https://solaranzeige.de)

   zusätzlich müssen folgende Softwarepakete installiert werden:
   - `pip`
   - `python module "logging", "bs4", "lxml"`

# Installation

## Ulanzi Firmware updaten

Um die, von Haus aus mit nicht unbedingt besonderen Fähigkeiten ausgestattete, Ulanzi für unsere Zwecke nutzen zu können bedarf es der Installation einer alternativen Firmware!
Diese "Awtrix-light" genannte Firmware wird uns von "Blueforcer" unter  [https://github.com/Blueforcer/awtrix-light](https://github.com/Blueforcer/awtrix-light) zur Verfügung gestellt!

**Vielen Dank auf diesem Wege für seine tolle Arbeit!** 👍

Das Flashen der neuen Firmware und die Einbindung der Ulanzi ins eigene Netzwerk wird [hier gut beschrieben!](https://blueforcer.github.io/awtrix-light/#/quickstart)

Auf der Ulanzi befinden sich einige Default "Anzeigen" wie "Uhrzeit" usw.. Alle nichtgewünschten müssen über das Tastenmenü der Ulanzi deaktiviert werden. Des weiteren kann man hier auch Einstellungen zu "Laufgeschwindikeit", "Helligkeit der Anzeige" etc. eingestellt werden! [Details dazu "Hier"!](https://blueforcer.github.io/awtrix-light/#/onscreen)


## Script installieren
Ich beschreibe hier die Installation des Scriptes in einem Unterordner "Scripts" im Heimatverzeichnis des Users "pi", also lautet der Pfad für das Script `/home/pi/scripts`! Das ist nicht unbedingt 100% Linuxkonform (Linux erwartet solche "User" Scripte eigentlich unter "/usr/local/bin") funktioniert aber problemlos und gibt mir etwas mehr Übersichtlichkeit!

Los geht's!

Als User "pi" einloggen und folgende Befehle auf der Konsole zur Installation des Scriptes abarbeiten.
* `mkdir /home/pi/scripts` Verzeichnis "scripts" im Homeordner erstellen!
* `cd /home/pi/scripts` in das Verzeichnis wechseln
* `wget https://raw.githubusercontent.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/main/ulanziconnect.py` Script herunterladen
* `wget https://raw.githubusercontent.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/main/funktionen.py` 
* `chmod 755 /home/pi/scripts/ulanziconnect.py` Dateirechte anpassen
* falls noch nicht gemacht jetzt die benötigten Bibliotheken installieren!
   - `sudo apt install pip`
   - `sudo pip3 install logging` # Falls ein Fehler kommt bitte noch einmal durchlaufen lassen!
   - `sudo pip3 install bs4`
   - `sudo pip3 install lxml`

Damit wäre die Installation soweit abgeschlossen! Bevor wir jedoch das Script das erste mal starten müssen wir es noch konfigurieren!

## Script konfigurieren

Dazu öffnen wir unser Script in einem Editor 
`mcedit /home/pi/scripts/ulanziconnect.py`

und bearbeiten die folgende Einträge im oberen Teil des Scriptes:
```
solaranzeige_url = "http://192.168.x.x" # URL der Solaranzeige
ulanzi_url = "http://192.168.x.x" # URL der Ulanzi Pixelclock

werte = ("solaranzeige,PV,Leistung","solaranzeige,Summen,Wh_GesamtHeute")
```
Unter dem Punkt "werte" werden die anzuzeigenden Werte definiert! 
Standardmäßig wird die "PV_Leistung"(`"solaranzeige,PV,Leistung"`) und der "Gesamttagesertrag"(`"solaranzeige,Summen,Wh_GesamtHeute"`) dargestellt. Diese sollten, falls der Name der Datenbank (solaranzeige) nicht geändert wurde ohne weitere Anpassungen funktionieren. Eine Erweiterung um weitere Werte wird im weiteren der Anleitung beschrieben.
Für jeden darzustellenden Wert ist ein Eintrag in Form von 

`"NameDatenbank,MEASUREMENT,DATENPUNKT"`

 notwendig. Wie diese Werte heissen findet Ihr [hier beschrieben](https://solaranzeige.de/phpBB3/viewforum.php?f=38)! Zusätzlich darzustellende Werte werden einfach, durch Komma getrennt, angefügt.
Achtung, die Reihenfolge der Einträge bestimmt auch die Reihenfolge der Darstellung auf der Ulanzi.
```
start_zeit = "06:00" # Start der Darstellung der Werte auf Ulanzi-Clock
stop_zeit = "22:30" # Ende der Darstellung der Werte auf Ulanzi-Clock
log_datei = "/home/pi/scripts/ulanzi.log" # Pfad und Name der Logdatei
log_level = "INFO"  # NOTSET =0, DEBUG =10, INFO =20, WARN =30, ERROR =40, and CRITICAL =50`
```
Bei Loglevel **INFO** werden alle zur Fehlersuche wichtigen Informationen im Logfile gespeichert! Wenn Euer Script dann problemlos läuft hier dann **WARN** oder höher eintragen!

Für die Darstellung der "Icon's" müssen diese auf der Ulanziclock heruntergeladen und gespeichert werden!

![Icons](https://github.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/assets/136626582/2554d54c-a9b9-4272-9d41-cb8a25a0ec13)

Benötigt werden die Lametric Icons "27283" und "51301". Gern könnt ihr auch andere verwenden, eine "kleine" Auswahl findet Ihr z.Bsp.bei [Lametric](https://developer.lametric.com/icons). Möchtet ihr hier andere als die vom mir vorgegebenen Icons verwenden muss das entsprechend im Script angepasst werden! Wie das geht beschreibe ich im Bereich "Erweiterungen".

Habt Ihr das soweit fertig ist es an der Zeit das Script das erste Mal zu starten!
Gebt dazu auf der Konsole folgenden Befehl ein:

`/home/pi/scripts/ulanziconnect.py`

Habt Ihr alles richtig konfiguriert sollte auf der Konsole eine Ausgabe wie diese erscheinen und auf der Ulanzi das "Kino" beginnen:

![first_start](https://github.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/assets/136626582/a7fa13d9-69a4-4fda-a3f9-b73a146f0054)

Beenden könnt Ihr das Programm mit "Strg+C"!

## Script Ausführung als Dienst automatisieren

Um das Script automatisch im Hintergrund laufen zu lassen, und damit es beim Neustart des Rasperry's auch gleich automatisch mit gestartet wird, bietet es sich an das ganze als "Dienst" zu verpacken.
Wie das gemacht wird erkläre ich Euch hier:

Wir loggen uns als User pi auf einer Konsole ein und erstellen als erstes unter "/etc/systemd/system" eine "systemd" Datei.

`sudo mcedit /etc/systemd/system/ulanzi-connector.service`

in diese kopieren wir folgenden Inhalt:
```
[Unit]
Description=Ulanzi-Solaranzeige-Connector Service
After=multi-user.target

[Service]
Type=idle
User=pi
ExecStart=/usr/bin/python3 /home/pi/scripts/ulanziconnect.py /dev/null 2>&1
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
jetzt noch die Rechte anpassen:

`sudo chmod 644 /etc/systemd/system/ulanzi-connector.service`

den "systemd" daemon durch ein reload mitteilen das es da was neues gibt!

`sudo systemctl daemon-reload`

jetzt unseren neuen Dienst "scharfschalten"!

`sudo systemctl enable ulanzi-connector.service`

Jetzt ist unser Dienst soweit eingerichtet und sollte beim nächsten Neustart automatisch gestartet werden!
Möchte man den Dienst "händisch" starten gibt man folgenden Befehl ein:

`sudo systemctl start ulanzi-connector.service`

Ob der Dienst läuft oder nicht lässt sich über "status" abfragen.

`sudo systemctl status ulanzi-connector.service`

Des weiteren gibt es da noch `restart`, `stop` und noch ungefähr 22 weitere Parameter😉. Wer es genauer wissen will, dem empfehle ich einen Blick in die Man Page.
`man systemctl` 


## weitere Werte zur Anzeige hinzufügen
.....in Bearbeitung!.......

Ok, so weit so gut!

Die Anzeige läuft und wir sehen unsere ersten 2 Werte.
Aber wir wollen doch mehr!?

Kein Problem! Ich erkläre Euch jetzt an Hand von Beispielen wie sie bei mir laufen wie das geht!

**Ausgangslage:**
 - Wechselrichter: Phocos AnyGrid Regler 45,   Datenbankname `solaranzeige`
 - BMS Akku: Pylontech US 3000C Regler 41,   Datenbankname `Pylontech`

Als erstes Beispiel möchten wir den Ladezustand (SOC) unseres Akkus anzeigen:

Den dazu notwendigen Wert bekommen wir aus der Datenbank `Pylontech`, das Measurment was wir dazu benötigen heisst `Batterie` und der Datenpunkt `SOC`. Woher wissen wir das? Ganz einfach: ["Steht alles hier drin!"](https://solaranzeige.de/phpBB3/viewforum.php?f=38&start=25)

Weiter geht es:
Wie wir ja schon wissen stehen alle Werte, die wir aus der entsprechenden Datenbank auslesen möchten, in der Variable "`werte"` in unserem Script. Aktuell schaut das so aus:

`werte = ("solaranzeige,PV,Leistung","solaranzeige,Summen,Wh_GesamtHeute")`

Wie sollen da neue Werte hinzufügt werden, richtig das hatte wir auch schon:

`"NameDatenbank,MEASUREMENT,DATENPUNKT"` so sollte es ausschauen, für unseren "SOC" also:

`"Pylontech,Batterie,SOC"`

Das hängen wir nun einfach mit einem Komma als Trennzeichen an unseren Eintrag in ´werte` dran, schaut dann so aus:

`werte = ("solaranzeige,PV,Leistung","solaranzeige,Summen,Wh_GesamtHeute","Pylontech,Batterie,SOC")`

In der Reihenfolge der Einträge erfolgt auch später die Anzeige! Das kann also hier entsprechend geändert werten!

Um zu testen ob das soweit geklappt hat das Script von der Konsole aus starten. Falls Ihr es bereits als Dienst eigerichtet habt diesen erst beenden (`systemcl stop ulanzi-connector.service`)

`/home/pi/scripts/ulanziconnect.py`

Habt Ihr soweit alles richtig gemacht sollte eine Ausgabe wie diese erscheinen:

![Nope](https://github.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/assets/136626582/27284ab0-fc24-4e9a-b10c-fe92d8604aed)

Ok, die letzten beiden Zeilen sagen uns das die Abfrage der Datenbank funktioniert hat, aber es gibt noch keine Auswertung für unseren "neuen Wert"!

Und wie wir uns eine Auswertung dazu erstellen damit geht es weiter.

Was macht die "Auswertung"?

Ganz einfach, es wird aus den Rückgabewerten der Datenbankabfrage der von gewünschte Wert "herausgepickt", entsprechend aufgearbeitet und an unsere Ulanzi weitergeschickt! Das ganze passiert in der `Funktion loop()` in unserem Script.

Dazu werfen wir mal ein Blick auf die entsprechende Stelle unseres Scriptes:
```
def loop():
    wert = funktionen.db_abfrage(datenbank, measurement, datenpunkt, solaranzeige_url)
    logging.info({wert})

    ################################# Beginn Block Auswertung #################################

    if ((wert[0]) + "," + (wert[1]) + "," + (wert[2])) == "solaranzeige,PV,Leistung":
        print(wert[3])

        url = ulanzi_url + "/api/custom?name="+(wert[1])+(wert[2])

        data = {
            "text": str(int(float(wert[3]))) + " W",
            "icon": 27283,
            "rainbow": bool(1),
            # "lifetime": 20,
            "duration": 3
        }
        funktionen.ulanzi_senden(url, data)

    ################################## Ende Block Auswertung ##################################

    ################################# Beginn Block Auswertung #################################

    elif (wert[0]) + "," + (wert[1]) + "," + (wert[2]) == "solaranzeige,Summen,Wh_GesamtHeute":
        print(wert[3])

        url = ulanzi_url + "/api/custom?name="+(wert[1])+(wert[2])

        data = {
            "text": str(round((float((wert[3])) / 1000), 2)) + " kWh",
            "icon": 51301,
            "color": [252, 186, 3],
            # "lifetime": 20,
            # "pushIcon": 1,
            "duration": 4
        }
        funktionen.ulanzi_senden(url, data)

    ################################## Ende Block Auswertung ##################################


    else:
        logging.info('  Keine passende Abfrage oder Fehler in Abfrage!?')
        print("Nope, keine Auswertung verfügbar für " + str(wert[0]) + "," + str(wert[1]) + "," + (wert[2]))
# Ende Funktion Loop
````
Das ist also die Funktion loop(), ich habe einmal die Auswertungen als Blöcke markiert. Hier mal der Block welcher für die Auswertung des Wertes "PV-Leistung" zuständig ist:

```
1.     ################################# Beginn Block Auswertung #################################
2. 
3.     if ((wert[0]) + "," + (wert[1]) + "," + (wert[2])) == "solaranzeige,PV,Leistung":
4.         print(wert[3])
5. 
6.         url = ulanzi_url + "/api/custom?name="+(wert[1])+(wert[2])
7. 
8.         data = {
9.             "text": str(int(float(wert[3]))) + " W",
10.            "icon": 27283,
11.            "rainbow": bool(1),
12.            "duration": 3
13.        }
14.        funktionen.ulanzi_senden(url, data)
15.
16.    ################################## Ende Block Auswertung ##################################

```
Achtung! Die Nummerierung der Zeilen dient nur zur Erläuterung und darf so nicht in das eigentliche Script!

 - Zeile 3: Die von der Datenbank abgerufenen Daten werden hier mit "solaranzeige,PV,Leistung" verglichen, passt das geht es in der nächsten Zeile weiter, wenn nicht geht es zum nächsten "Abfrage-Block"
 - Zeile 4 Hier wird der eigentliche Wert zur Kontrolle auf der Konsole ausgegeben.
 - Zeile 6 Hier wird die URL in dem von der Ulanzi erwarteten Format zusammengebaut (Bitte nichts daran ändern!)
 - Zeile 8-13 Hier nun endlich wird angegeben "was" und "wie" es auf der Ulanzi angezeigt werden soll. Das ganze muss(wird) im Json Format erzeugt werden. Die einzelnen Wertepaare müssen dabei mit Kommas getrennt werden!

     * Zeile 9 `"text": str(int(float(WERT[3]))) + " W",`hier wird nach dem `"text":` der darzustellende Wert erwartet. In unserem Beispiel also die "PV-Leistung", den Wert bekommen wir aus `(WERT[3])`, aber warum steht da noch soviel drumrum? Ganz einfach der Wert wird uns als "Zeichenfolge(String)" mit 2 Nachkommastellen von der Datenbankabfrage zurückgegeben. Ich möchte aber eine Ausgabe ohne Kommastellen! Betrachten wir mal das gesamte Konstrukt vor dem "+" Zeichen -> `str(int(float(WERT[3])))`. Solche Verschachtelungen von Befehlen werden immer von "innen" nach "aussen" abgearbeitet! Also ganz innen steht unser String in der Variable `(WERT[3])`, damit wir daran irgendwelche mathematischen Aktionen durchführen können müssen wir erst einmal eine "Zahl" daraus machen, das passsiert hiermit `(float(WERT[3])`, jetzt liegt der Wert als Flieskommazahl vor, um daraus eine "ganze" Zahl ohne Kommastellen zu erstellen verwenden wir diesen Befehl `int(float(WERT[3]))`. Ok, Kommastellen sind jetzt weg, da aber im Ulanzi eine "Zeichenfolge" und keine Zahl erwartet wird muss das ganze wieder in einen String umgewandelt werden -> `str(int(float(WERT[3])))`. Das darauf folgende "+" verkettet unseren String mit dem nachfolgenden (in "") stehenden "Leerzeichen" und dem folgenden "W" als Einheit für Watt. -> `"text": str(int(float(WERT[3]))) + " W",` das Komma am Ende ist zur Trennung zum nächsten Wertepaar notwendig! Ein weiteres Beispiel für eine solche mathematische Bearbeitung unseres Wertes ist: `str(round((float((WERT[3])) / 1000), 2))` hier wird der Wert durch 1000 geteilt und mit 2 Nachkommastellen umgewandelt, zB. für die Ausgabe in "KW"!

     * Zeile 10 `"icon": 27183,` hier wird nach dem `"icon":` die Nummer des gewünschten Icons angegeben (speichern des Icons auf der Ulanzi nicht vergessen!)

     * Zeile 11 `"rainbow": bool(1),` im Beispiel wird damit die Schrift im "Rainboweffekt" dargestellt! Soll nur ein "einfacher" farbiger Text dargestellt werden den Eintrag komplett durch `"color": [252, 186, 3],` ersetzen. In den `[]` steht hierbei der R,G,B Wert der gewünschten Farbe! Diese kann man sich einfach zB. [hier erstellen](https://www.colorspire.com/rgb-color-wheel/) und anschließend die R G und B werte durch "," getrennt in die [] setzen!

     * Zeile 12 `"duration": 3` hier wird nach dem `"duration":` die Dauer der Anzeige in Sekunden angegeben, 3-5 ist ein guter Wert.

 - Zeile 14: die fertig bearbeiteten Daten werden an die Ulanzi gesendet

So, ich hoffe Ihr habt halbwegs "verstanden" wie das ganze funktioniert! Weiter geht es mit Beispielen zur Darstellung weiterer Werte auf Euer Ulanzi!


# Beispiel-Auswertungen

## SOC Batterieladezustand Beispiel 1

"Einfache" Auswertung für "solaranzeige,Batterie,SOC" hier z.Bsp für [KOSTAL Plenticore Wechselrichter [Regler 17]](https://solaranzeige.de/phpBB3/viewtopic.php?t=1999) und alle anderen die den entsprechenden Wert in der Datenbank "solaranzeige", dem Measurement "Batterie" und den Datenpunkt "SOC" finden! Alle anderen müssen diese 3 Werte entsprechend Ihrer Konfiguration anpassen!

Damit die Daten aus der Datenbank abgeholt werden muss die Variable 

`werte = ("solaranzeige,PV,Leistung","solaranzeige,Summen,Wh_GesamtHeute")` 

in unserem Script um folgenden Eintrag erweitert werden: **"solaranzeige,Batterie,SOC"**

Das schaut dann fertig so aus:

`werte = ("solaranzeige,PV,Leistung","solaranzeige,Batterie,SOC","solaranzeige,Summen,Wh_GesamtHeute")`

Der Eintrag wurde hier an zweiter Stelle eingefügt da auch eine Darstellung an 2. Stelle direkt nach der "aktuellen PV-Leistung erfolgen soll! Bitte dabei darauf achten das die einzelnen Einträge jeweils durch ein Komma "," getrennt sein müssen! (siehe Beispiel)

Um user Scipt um die dazugehörige "Auswertung" zu erweitern fügen wir den folgenden Codeblock an besten zwischen den bereits vorhanden Auswertungen (entspricht Zeile 108) ein. 

**Wichtig** ist dabei, das die **Einrückungen (Leerzeichen am Anfang der Zeilen) nicht verändert** werden und adäquat zu den vorhandenen "Auswertungen" sein müssen! 

```
    ################################# Beginn Block Auswertung #################################

    elif (wert[0])+","+(wert[1])+","+(wert[2]) == "solaranzeige,Batterie,SOC":
        print(wert[3])

        url = ulanzi_url + "/api/custom?name="+(wert[1])+(wert[2])

        data = {
            "text": (wert[3])+" %",
            "icon": 53451,
            "color": [0, 255, 0],
            "duration": 3
        }
        funktionen.ulanzi_senden(url,data)

    ################################## Ende Block Auswertung ##################################
```
Benötigt werden hierzu das "lametric" Icon 53451, bitte im Ulanzi download und speichern nicht vergessen!



## SOC Batterieladezustand Beispiel 2

Bei diesem Beispiel erfolgt die Anzeige des SOC etwas "verspielter"!
So werden je nach Ladezustand verschiedene, dem Ladezustand der Akkus angepasste, Icons angezeigt!

Dafür bitte den Eintrag in "werte=" wie im Beispiel 1 vornehmen und den folgenden Codeblock verwenden:
```
    ################################# Beginn Block Auswertung #################################

    elif (wert[0])+","+(wert[1])+","+(wert[2]) == "solaranzeige,Batterie,SOC":
        print(wert[3])

        url = ulanzi_url + "/api/custom?name="+(wert[1])+(wert[2])

        if int(wert[3]) >= 1 and int(wert[3]) <= 10:
            data = {
                "text": (wert[3]) + " %",
                "icon": 12832,
                "color": [154, 250, 10],
                "duration": 5
            }
            funktionen.ulanzi_senden(url,data)

        elif int(wert[3]) >= 11 and int(wert[3]) <= 30:
            data = {
                "text": (wert[3]) + " %",
                "icon": 6359,
                "color": [154, 250, 10],
                "duration": 5
            }
            funktionen.ulanzi_senden(url,data)

        elif int(wert[3]) >= 31 and int(wert[3]) <= 50:
            data = {
                "text": (wert[3]) + " %",
                "icon": 6360,
                "color": [154, 250, 10],
                "duration": 5
            }
            funktionen.ulanzi_senden(url,data)

        elif int(wert[3]) >= 51 and int(wert[3]) <= 70:
            data = {
                "text": (wert[3]) + " %",
                "icon": 6361,
                "color": [154, 250, 10],
                "duration": 5
            }
            funktionen.ulanzi_senden(url,data)

        elif int(wert[3]) >= 71 and int(wert[3]) <= 90:
            data = {
                "text": (wert[3]) + " %",
                "icon": 6362,
                "color": [154, 250, 10],
                "duration": 5
            }
            funktionen.ulanzi_senden(url,data)

        elif int(wert[3]) >= 91 and int(wert[3]) <= 100:
            data = {
                "text": (wert[3]) + " %",
                "icon": 6363,
                "color": [154, 250, 10],
                "duration": 5
            }
            funktionen.ulanzi_senden(url,data)

    ################################## Ende Block Auswertung ##################################
```
Benötigt werden hierzu die "lametric" Icon's 12832, 6359, 6360, 6361, 6362 und 6363 bitte im Ulanzi download und speichern nicht vergessen!


## Beispiel Anzeige Aussentemperatur 

Habt Ihr die Wetterdaten von "OpenWeatherMap.org", gemäß der [Anleitung](https://solaranzeige.de/phpBB3/download/Wetterdaten.pdf) in Euer System eingebunden, lassen sich diese Daten natürlich auch problemlos auf Euer Ulanzi darstellen.
Die entsprechenden Werte wie Temperatur, Luftdruck, Luftfeuchte , etc. findet Ihr in der Datenbank unter "solaranzeige,aktuellesWetter"!

Um wie im Beispiel die Temperatur anzuzeigen ergänzen wir als erstes unseren Parameter `"werte= "` um `"solaranzeige,aktuellesWetter,Temperatur"` Diesen Eintrag einfach durch ein "Komma" ans Ende der vorhanden Werte vor dem `"`anhängen. Damit weiss unser Script das es diese Daten aus der Datenbank holen und zur weiteren Auswertung zur Verfügung stellen soll.

Für die einfache Darstellung der Temperatur als durchlaufender Schriftzug "Aussentemp.: 28 °C" im "rainbow mode" bitte folgende Auswertung am Ende oder zwischen den vorhanden Auswertungsblöcken einfügen.

Selbstverständlich steht es Euch frei die Darstellung der Ausgabe an Eure Wünsche anzupassen! 

Eine Beschreibung aller dafür möglichen Parameter findet Ihr [hier.](https://blueforcer.github.io/awtrix-light/#/api)



```
    ################################# Beginn Block Auswertung #################################

    elif ((wert[0]) + "," + (wert[1]) + "," + (wert[2])) == "solaranzeige,aktuellesWetter,Temperatur":
        print(wert[3])

        url = ulanzi_url + "/api/custom?name="+(wert[1])+(wert[2])

        data = {
            "text": "Aussentemp.: "+str(round(float(wert[3])))+"°C",
            "repeat": 2,
            "rainbow": bool(1),
            #"duration": 5
        }
        funktionen.ulanzi_senden(url, data)

    ################################## Ende Block Auswertung ##################################
```

## Beispiel Anzeige "Status Laden" über "Indikator 1"

Indikator 1 das sind die 3 LED's welche die obere rechte Ecke des Displays bilden. Hier lassen sich recht einfach und vor allen "permanent" diverse Statusanzeigen darstellen.
Im Beispiel werten wir aus ob gerade ein Ladestrom fließt was ja gleichzeitig bedeutet das unser Akku geladen wird! Ist das der Fall dann blinken die LED's in Grün! Hier hat man noch viel Spielraum für weitere Optionen, zB. Blinkfrequenz abhängig vom Ladestrom, Anzeige in "Rot" wenn Akku entladen, etc..
```
    ################################# Beginn Block Auswertung #################################

    elif (wert[0]) + "," + (wert[1]) + "," + (wert[2]) == "solaranzeige,Batterie,Strom":
        print(wert[3])

        url = ulanzi_url + '/api/indicator1'

        if round(float(wert[3])) == 0:
            data = {
                "color": [0, 0, 0]
            }

            funktionen.ulanzi_senden(url, data)

        else:
            data = {
                "color": [0, 255, 0],  #Definition Farbe
                "blink": 1200.         #Definition Blinkfrequenz 
            }

            funktionen.ulanzi_senden(url, data)

    ################################## Ende Block Auswertung ##################################
```

## Beispiel Anzeige "Status Wechselrichter" über "Indikator 3" und Fehlermeldung über "Notifikation"

Indikator 3 das sind die 3 LED's welche die untere rechte Ecke des Displays bilden. Hier lassen sich recht einfach und vor allen "permanent" diverse Statusanzeigen darstellen. Bei der "Notifikation" handelt es sich um eine "permanent" über das Display laufende Mitteilung die in diesem Fall durch "drücken der mittleren Taste" am Display bestätigt und erst damit zurück gesetzt wird.
Angezeigt werden in diesem Beispiel folgende Zustände des WR. 

Indikator 3 
* -> in "blau" -> WR im Netzmodus, 
* -> in "grün" -> WR im Batteriemodus, 
* -> in "rot-blinkend" -> WR im Fehlermodus. 
Ist der WR im Fehlermodus wird gleichzeitig eine entsprechende "Notifikation" ausgegeben!


```
    ################################# Beginn Block Auswertung #################################

    elif (wert[0]) + "," + (wert[1]) + "," + (wert[2]) == "solaranzeige,Service,IntModus":
        print(wert[3])

        url = ulanzi_url + '/api/indicator3'

        if (wert[3]) == "3":  # Batteriemodus
            data = {
                "color": [0, 255, 0]
            }
            funktionen.ulanzi_senden(url, data)

        elif (wert[3]) == "4":  # Line(Netz)modus
            data = {
                "color": [0, 0, 255]
            }
            funktionen.ulanzi_senden(url, data)

        elif (wert[3]) == "5":  # Error(Fehler)modus
            data = {
                "color": [255, 0, 0],
                "blink": 100
            }
            funktionen.ulanzi_senden(url, data)

            url = ulanzi_url + '/api/notify'
            data = {
                "text": "Achtung! Wechselrichter befindet sich im Fehlermodus! Bitte überprüfen! ",
                "color": [255, 0, 0],
                "hold": bool(1)
            }
            funktionen.ulanzi_senden(url, data)

    ################################## Ende Block Auswertung ##################################
````


## Neue Übergangseffekte mit awtrix-light 0.72

https://github.com/Deepintheeast/Ulanzi-Solaranzeige-Connector/assets/136626582/6a199851-4b31-4e89-bb62-38726a2defce

