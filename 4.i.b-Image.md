# Inhalt
1. [Image](#image)
1. [Noob Image](#noob-image)

# Image
Das Image unter müssen wir unter [Releases](https://github.com/Tronje-the-Falconer/Reifeschrank/releases) downloaden und auf die SD-Karte schreiben. Dafür laden wir uns das Programm [Win 32 Disk Imager von Sourceforge](http://sourceforge.net/projects/win32diskimager/) herunter und installieren dieses.

Entpacken den Download
 
Legen mind. eine 8GB SD Karte in einen Kartenleser ein und wartet bis Windows diese erkannt hat.
 
Danach starten wir den »Win32DiskImager.exe« und wählen das Image [Image File] und den Laufwerksbuchstaben [Device] der Speicherkarte aus
 
![Win32DiskManager GUI](https://camo.githubusercontent.com/f8720a4f5c9b32cb374ec2a64200d1cf07cf0d5b/68747470733a2f2f736f75726365666f7267652e6e65742f702f77696e33326469736b696d616765722f73637265656e73686f742f77696e33322d696d6167657772697465722e706e67)
 
und starten den Schreibvorgang mit einem Klick auf [Write] --> ACHTUNG nicht das falsche Laufwerk!

Wenn der Vorgang abgeschlossen ist, werfen wir die Speicherkarte in Windows aus.

Die Speicherkarte stecken wir in den Raspberry PI und schließen eine USB Tastatur, einen HDMI Monitor (Fernseher) und ein mind. 1A starkes Micro USB Netzteil an. Sofern der Raspberry PI einen Netzwerkanschluss hat, schließen wir zudem ein Netzwerk-Kabel an. Und wenn er später über einen USB-WLan-Stick betrieben werden soll auch diesen.

Danach wird das USB Netzteil an den Strom angeschlossen.

Der Raspberry Pi startet nun und auf dem Monitor sollte der Vorgang sichtbar sein.

Einloggen mit:

> Benutzername: pi
 
> Passwort: raspberry

Als erstes ändern wir die Passworte für die Benutzer pi und root

    sudo raspi-config

hier über Punkt 2 Change User Password das Passwort für Benutzer pi ändern

zudem Punkt 1 Expand Filesystem ausführen, um die gesamte SD-Karte verwenden zu können.

Für das ändern bei Benutzer root geben wir ein:

    passwd
 
Beim Betreiben mittels WiFi müssen wir nun unser WiFi konfigurieren.

Dafür geben wir folgendes ein um zu sehen, ob er als USB-Device  erkannt wurde:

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

Nun geben wir folgendes ein und passen die ESSID und die PASSPHRASE für unser WLAN an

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

Wenn wir eine IP aus eurem DHCP Bereich seht, habemn wir es geschafft und können uns ab sofort auch über WLAN verbinden.

jetzt fahren wir den Raspberry Pi mittels

    sudo shutdown -h now

herunter und ziehen den Stecker vom Netzteil.

Nun wird der Sensor am Raspberry Pi angeschlossen. Siehe dazu die [Bau- und Anschlussanleitung](https://github.com/Tronje-the-Falconer/Reifeschrank/wiki/3.i-Bau-und-Anschluss-des-Feuchtigkeits-und-Temperatursensors)

Sobald dies erfolgt ist, können wir den Raspberry wieder starten, indem wir den Netzstecker wieder anschließen.

Wenn wir nun die Webiste http://IPADRESSE/index.php aufrufen, sollte alles funktionieren.

[nach oben](#inhalt)

# Noob Image

Hier soll es eine noch einfachere Möglichkeit der Installation geben

[nach oben](#inhalt)