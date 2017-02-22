#Inhalt

* [Betriebssystem RASPBIAN JESSIE LITE](#betriebssystem-raspian-jessie-lite)
* [WiFi-Verbindung](#wifi-verbindung)
* [Softwarepakete](#softwarepakete)
    * [Apache Server](#apache-server)
    * [PHP 5](#php-5)
    * [RRD-Tool](#rrd-tool)
    * [pip](#pip)
    * [Sht-Sensor](#sht-sensor)
    * [Adafruit_DHT](#adafruit_dht)
    * [Wiring Pi](#wiring-pi)
* [Programm Reifeschranksteuerung](#programm-reifeschranksteuerung)


# Betriebssystem RASPBIAN JESSIE LITE

Download [RASPBIAN JESSIE LITE](https://www.raspberrypi.org/downloads/raspbian/)

Das Image muss nun auf die SD-Karte geschrieben werden.

Dafür laden wir uns das Programm [Win 32 Disk Imager von Sourceforge](http://sourceforge.net/projects/win32diskimager/) herunter und installieren dieses.

Entpacken beide Downloads

Legen mind. eine 8GB SD Karte in einen Kartenleser ein und wartet bis Windows diese erkannt hat.

Danach starten wir den »Win32DiskImager.exe« und wählen das Image [_Image File_] und den Laufwerksbuchstaben [_Device_] der Speicherkarte aus

![Win32DiskManager GUI](https://sourceforge.net/p/win32diskimager/screenshot/win32-imagewriter.png)

und starten den Schreibvorgang mit einem Klick auf [_Write_] --> ACHTUNG nicht das falsche Laufwerk!

Wenn der Vorgang abgeschlossen ist, werfen wir die Speicherkarte in Windows aus.

Die Speicherkarte stecken wir in den Raspberry PI und schließen eine USB Tastatur, einen HDMI Monitor (Fernseher) und ein mind. 1A starkes Micro USB Netzteil an. Sofern der Raspberry PI einen Netzwerkanschluss hat, schließen wir zudem ein Netzwerk-Kabel an. 

Danach wird das USB Netzteil an den Strom angeschlossen.

Der Raspberry Pi startet nun und auf dem Monitor sollte der Vorgang sichtbar sein.

Einloggen mit (**!!!!Achtung Tastatur noch falsch konfiguriert [z=y]!!!!**):

> Benutzername: pi

> Passwort: raspberry

Danach führen wir den Assistenten aus

    sudo raspi-config (Achtung! Tastatur noch falsch konfiguriert [-=ß])

und richten folgende Einstellungen ein:

    7 Advanced Options
        A0 Update
    1 Expand Filesystem
    2 Change User Password
    4 Internationalisation Options
        I1 Standard Locale »de_DE.UTF-8 UTF-8« hinzufügen und als Standard auswählen
        I2 Als Zeitzone »Europe / Berlin« auswählen
        I3 Als Tastatur "Generic 105-key (Intel) PC" bestätigen und als Sprache "other" / "German" auswählen, alle anderen Optionen auf Standardwerten belassen
        I4 DE als WiFi auswählen
    5 Interface Options
        P2 SSH »enable«
        P6 Serial »disable« (Also auf NEIN klicken!!)
    9 Advanced Options
        A2 Hostname ändern auf z.B. »rpi-Reifeschrank«
        A3 Memory Split auf »8« damit mehr RAM für die Ausführung der Dienste zur Verfügung steht
    Finish

Danach sollten wir gefragt werden, ob wir neu starten wollen. Dies beantworten wir mit Ja.

Sollte die Frage nicht gestellt werden müssen wir den Raspberry manuell starten.

    sudo sync
    sudo reboot

Ab jetzt ist es Möglich auch mittels PC und Zusatzprogramm wie z.B. [Putty](http://www.putty.org/) auf den Raspberry PI zuzugreifen. Dafür müssen wir in unserem Router nachsehen, welche IP vergeben wurde. Mitels dieser können wir uns dann per Putty verbinden. Der Port ist 22

Sobald wir uns wieder eingeloggt haben, machen wir ein Update (Sofern kein LAN-Kabel angeschlossen ist, oder kann (Bsp.Rapberry PI zero zuerst die Anleitung [WiFi-Verbindung](#wifi-verbindung) weiter unten befolgen!)

    sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get dist-upgrade

Jetzt aktivieren wir den "root" User:

    sudo passwd

Und falls wir uns mittels SSH als root einloggen wollt dann müssen wir die config noch anpassen:

    sudo nano /etc/ssh/sshd_config

Hier suchen wir nach folgender Zeile:

    #Authentication:
    LoginGraceTime 120
    PermitRootLogin without-password
    StrictMode yes

und ändert diese wie folgt ab

    #Authentication:
    LoginGraceTime 120
    PermitRootLogin yes
    StrictMode yes

Jetzt Speichern wir mit "_STRG+o_", "_RETURN_" und schließen mit "_STRG+x_"

Einmal noch neu starten

    sudo sync
    sudo reboot

[nach oben](#inhalt)

# WiFi-Verbindung

Den USB-WIFI-Stick nur anstecken, wenn der PI ausgeschaltet ist oder wir einen aktiven USB HUB verwenden --> sonst startet der Raspberry PI durch den Spannungseinbruch unschön von selbst...

Wenn der USB-WIFI-Stick angesteckt und der PI hochgefahren ist, geben wir folgendes ein um zu sehen, ob er als USB-Device  erkannt wurde:

    lsusb

Es sollte dann in etwa dieses angezeigt werden:

    Bus 001 Device 002: ID 0424:9512 Standard Microsystems Corp.
    Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp.
    Bus 001 Device 004: ID 046a:0023 Cherry GmbH CyMotion Master Linux Keyboard
    Bus 001 Device 005: ID 0bda:8176 Realtek Semiconductor Corp. RTL8188CUS 802.11n WLAN Adapter

Danach testen wir ob der Stick auch als USB-WIFI-Stick erkannt wurde:

    iwconfig wlan0

Es sollte in etwa so aussehen:

    wlan0     unassociated  Nickname:"<WIFI@REALTEK>"
              Mode:Managed  Frequency=2.412 GHz  Access Point: Not-Associated
              Sensitivity:0/0
              Retry:off   RTS thr:off   Fragment thr:off
              Power Management:off
              Link Quality:0  Signal level:0  Noise level:0
              Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
              Tx excessive retries:0  Invalid misc:0   Missed beacon:0


Mit folgendem Befehl können wir die verfügbaren Netzwerke auflisten:

    iwlist wlan0 scanning

Zum Schreiben des WLAN Keys sind höhere Rechte notwendig (root)

    sudo su -

Nun geben wir folgendes ein und passen die ESSID und die PASSPHRASE für unser WLAN an.

**!!!!ACHTUNG bei Leerzeichen muss die ESSID und/oder die Passphrase maskiert werden.**

**(Bsp. "MEINE ESSID MIT LEERZEICHEN" "MEINE PASSPHRASE MIT LEERZEICHEN"!!!!**


    wpa_passphrase ESSID PASSPHRASE >> /etc/wpa_supplicant/wpa_supplicant.conf

mit [_STRG_] + [_D_] kehren wir wieder zum Benutzer PI zurück. Nun können wir uns ansehen, ob das WLan auch eingetragen wurde :

    sudo cat /etc/wpa_supplicant/wpa_supplicant.conf

Ergebnis in etwa so:

    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    network={
            ssid="ESIID"
            #psk="BlaBla-Echter Key"
            psk=lksdfj09o4pokpofdgkpß0jppkspdfkpsß09i4popok
    }

Nun aktivieren wir die WLAN-Konfiguration und sehen, ob es geklappt hat:

    sudo ifdown wlan0
    sudo ifup wlan0

Ergebnis:

    ioctl[SIOCSIWAP]: Operation not permitted
    ioctl[SIOCSIWENCODEEXT]: Invalid argument
    ioctl[SIOCSIWENCODEEXT]: Invalid argument


Eingabe

    iwconfig wlan0

Ergebnis in etwa:

    wlan0     IEEE 802.11bgn  ESSID:"PK-NEW"  Nickname:"<WIFI@REALTEK>"
              Mode:Managed  Frequency:2.412 GHz  Access Point: DC:9F:DB:FD:E7:A0
              Bit Rate:150 Mb/s   Sensitivity:0/0
              Retry:off   RTS thr:off   Fragment thr:off
              Power Management:off
              Link Quality=83/100  Signal level=50/100  Noise level=0/100
              Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
              Tx excessive retries:0  Invalid misc:0   Missed beacon:0

Eingabe:

    ifconfig wlan0

Ergebnis in etwa:

    wlan0     Link encap:Ethernet  Hardware Adresse 64:70:02:23:ef:11
              inet Adresse:192.168.0.52  Bcast:192.168.200.255  Maske:255.255.255.0
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metrik:1
              RX packets:10 errors:0 dropped:17 overruns:0 frame:0
              TX packets:4 errors:0 dropped:0 overruns:0 carrier:0
              Kollisionen:0 SendewarteschlangenlÃ¤nge:1000
              RX bytes:2001 (1.9 KiB)  TX bytes:1036 (1.0 KiB)

Wenn wir eine IP aus eurem DHCP Bereich seht, haben wir es geschafft und können uns ab sofort auch über WLAN verbinden.

[nach oben](#inhalt)

# Softwarepakete

## Apache Server
Zuerst aklualisieren wir die Pakete, da ohne dem die Installation fehlschlagen wird.

    sudo apt-get update
    
Jetzt installieren wir Apache

    sudo apt-get install apache2

Die Frage ob wir das wirklich wollen, beantworten wir mit ja.

Jetzt testen wir die Installation

Dazu geben wir in unserem Browser die IP Adresse unseres Raspberry PI ein. Folgendes solltet wir sehen:

![Apachestart](https://www.howtoforge.com/images/install-apache-with-php-and-mysql-on-debian-jessie/big/apache_default_index.png)    

Zur Info: Unsere Website finden wir derzeit in folgendem Verzeichnis /var/www/html.

[nach oben](#inhalt)

## PHP 5

Jetzt installieren wir PHP5

    sudo apt-get install php5

Die Frage ob wir das wirklich wollen beantworten wir mit ja.

Jetzt testen wir die Installation, indem wir uns die phpinfo anzeigen lassen. Dazu erstellen wir, wie folgt, eine Datei auf dem Server:

Als erstes wechseln wir in das Verzeichnis (/var/www/html)

    cd /var/www/html

Nun erstellen wir die Datei phpinfo.php

    sudo nano phpinfo.php

Mit dem Nano Editor schreiben wir nun folgenden Text in die Datei 

    <?php
    phpinfo();
    ?>

und speichern dies mittels "_STRG+o_", "_RETURN_" und schließen mit "_STRG+x_"

Jetzt geben wir in unserem Browser die IP Adresse + /phpinfo.php ein.

und sehen in etwa dies:
![phpinfo](http://www.php-kurs.com/bilder/phpinfo-localhost.png)

Somit ist PHP erfolgreich auf unserem Raspberry PI installiert

[nach oben](#inhalt)


## RRD-Tool

Jetzt installieren wir das RRDtool für die  und  das Python Interface für RRDtool

    sudo apt-get install rrdtool python-rrdtool

Die Frage ob wir das wirklich wollen beantworten wir mit ja.

[nach oben](#inhalt)


## pip

Nun wird pip installiert

    sudo apt-get install python-pip

Die Frage ob wir das wirklich wollen beantworten wir mit ja.

mit dem wir dann .Json installieren

[nach oben](#inhalt)


## .Json

.Json wird mittels pip installiert

    sudo pip install simplejson

[nach oben](#inhalt)

## Sht-Sensor

jetzt benötigen wir noch die Ansteuerung für die SHT-Sensoren

    sudo pip install sht-sensor

[nach oben](#inhalt)

## Adafruit_DHT

jetzt installieren wir noch die Unterstützung für die DHT-Sensoren

zuerst benötigen wir git um das Repository zu klonen

    sudo apt-get install git

Die Frage ob wir das wirklich wollen beantworten wir mit ja.

Danach geht es mit dem Klonen weiter

    git clone https://github.com/adafruit/Adafruit_Python_DHT.git
    cd Adafruit_Python_DHT

    sudo apt-get update
    sudo apt-get install build-essential python-dev python-openssl

Die Frage ob wir das wirklich wollen beantworten wir mit ja.

    sudo python setup.py install


damit sind unsere Installationsvorbereitungen abgeschlossen und wir können uns nun der Reifeschranksteuerung widmen

[nach oben](#inhalt)

# Wiring Pi

Nun intsallieren wir noch Wiring Pi. Dies ist ein nützliches Framework, um die GPIO Ein-und Ausgänge am Raspberry Pi zu schalten.

    git clone git://git.drogon.net/wiringPi
    cd wiringPi
    ./build

[nach oben](#inhalt)

# Programm Reifeschranksteuerung

Wir erstellen einen Ordner (RSS1.0) im Verzeichniss /opt:

    sudo mkdir /opt/RSS1.0

Wir laden nun die hier im GitHub zur Verfügung gestellten Dateien herunter und entpacken diese.

[Download](https://github.com/Tronje-the-Falconer/Reifeschrank/archive/master.zip)

Auf unserem PC installieren wir uns eine FTP Software (z.B. [FileZilla](https://filezilla-project.org/)), mit der wir eine Verbindung zu unserem Raspberry Pi aufbauen.

Wir verbinden uns mit dem Benutzer root und dem dazugehörigen Passwort

und kopieren dann die Dateien aus dem Verzeichnis RSS1.0 in den gleichnamigen Ordner auf dem Raspberry Pi unter /opt.

Je nachdem welcher Sensor genutzt wird, muss die entsprechende Rss.py verwendet werden.

Die Dateien aus dem www-Ordner kopieren wir nach /var/www/html/

Jetzt müssen wir noch ein paar Schreibrechte über Putty auf bestimmten Dateien vergeben:

    cd /var/www/html
    sudo chmod 666 current.json
    sudo chmod 666 settings.json
    sudo chmod 666 style.css

und das ganze noch so berechtigen, das wir dies auch über die Website machen können:

als erstes erstellen wir ein Shellscript unter var/

    sudo nano /var/sudowebscript.sh

hier tragen wir die Sudo Befehle ein, die über die Website abgesetzt werden sollen

    #!/bin/bash
    #
    # sudo web script allowing user www-data to run commands with root privilegs
    
    case "$1" in
        startrss)
            python /opt/RSS1.0/Rss.py > /dev/null 2>/dev/null &
        ;;
        stoprss)
            pkill -f Rss.py
        ;;
        startsalami)
            python /opt/RSS1.0/salami.py > /dev/null 2>/dev/null &
        ;;
        stopsalami)
            pkill -f salami.py
        ;;
        r22)
            /usr/local/bin/gpio -g read 22
        ;;
        r27)
            /usr/local/bin/gpio -g read 27
        ;;
        r18)
            /usr/local/bin/gpio -g read 18
        ;;
        r23)
            /usr/local/bin/gpio -g read 23
        ;;
        r24)
            /usr/local/bin/gpio -g read 24
        ;;
        grsalami)
            ps ax | grep -v grep | grep salami.py
        ;;
        grrss)
            ps ax | grep -v grep | grep Rss.py
        ;;
        reb)
            reboot
        ;;
        shut)
            shutdown -h now
        ;;
        *) echo "ERROR: invalid parameter: $1 (for $0)"; exit 1
        ;;
    esac
    
    exit 0

das Shellscript müssen wir nun in /etc/sudoers eintragen. Da ich nano einfacher zum bearbeiten finde, setzen wir diesen zuerst als Standard-Editor

    export EDITOR=nano

öffnen dann etc/sudoers mit

    EDITOR=nano sudo -E visudo
    
und tragen dann in sudoers folgendes nach 

    #User privilege specification
    root    ALL=(ALL:ALL) ALL

ein

    www-data ALL=NOPASSWD:/var/sudowebscript.sh

Und speichern mittels _STRG+O_ und beenden mit _STRG+X_

danach machen wir das Script ausführbar und machen die ganze Sache noch sicherer, indem wir die Schreibrechte auf der Datei entfernen

    sudo chmod 555 /var/sudowebscript.sh

Der Benutzer 'pi' ist Standardmäßig Mitglied in der Gruppe 'gpio' und hat daher Zugriff auf die virtuellen Dateien /sys/class/gpio/ ... Der Webserver läuft aber als Benutzer 'www-data' und ist nicht Mitglied in dieser speziellen Gruppe. Um das zu ändern muss man also den 'www-data' Benutzer der Gruppe 'gpio' hinzufügen und den Webserver neu starten:

    sudo usermod -G gpio -a www-data
    sudo service apache2 restart

jetzt fahren wir den Raspberry Pi mittels

    sudo shutdown -h now

herunter und ziehen den Stecker vom Netzteil.

Nun wird der Sensor am Raspberry Pi angeschlossen. Siehe dazu die [Bau- und Anschlussanleitung](https://github.com/Tronje-the-Falconer/Reifeschrank/wiki/3.i-Bau-und-Anschluss-des-Feuchtigkeits-und-Temperatursensors)

Sobald dies erfolgt ist, können wir den Raspberry wieder starten, indem wir den Netzstecker wieder anschließen.

nach erneutem Login wechseln wir in das Verzeichnis RSS1.0 und starten

    cd opt/RSS1.0
    sudo python Rss.py

starten um zu sehen, ob es läuft. Dies können wir dann mittels _Strg + C_ wieder beenden.

Wenn wir nun die Webiste http://IPADRESSE/index.php aufrufen, sollte alles funktionieren.

[nach oben](#inhalt)