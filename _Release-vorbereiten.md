Vorraussetzungen:
- Virtuelle oder native Linux Maschine
- GParted, fdisk und truncate

## Vor Image erzeugen

Bevor das Image erzeugt wird, muss das [setup_pi-ager.sh](https://github.com/Tronje-the-Falconer/Pi-Ager/tree/resources/noobimage) in  /root/ abgelegt und ausführbar gemacht werden


    sudo chmod 755 /root/setup_pi-ager.sh

die service-Datei [setup_pi-ager.service](https://github.com/Tronje-the-Falconer/Pi-Ager/tree/resources/noobimage) muss in /etc/systemd/system/ abgelegt werden und für den nächsten Start eingetragen werden. 

    sudo systemctl enable setup_pi-ager

In Datei cmdline.txt in /boot muss folgendes am Ende ergänzt werden

    quiet init=/usr/lib/raspi-config/init_resize.sh

Die [setup.txt](https://github.com/Tronje-the-Falconer/Reifeschrank/tree/wiki/noobimage) wird in /boot/ abgelegt.

Diese muss der User vor dem Starten editieren!


Standardmäßig sind die User wie folgt:

    pi=raspberry
    root=raspberry
    settings.php
        pi-ager=raspberry
    phpliteadmin.php
        raspberry


## Image erzeugen

Jetzt kann mittels WIN32 Manager das Image der SD-Karte gezogen werden und auf einen USB-Stick kopiert werden.

Wir wechseln nun auf die virtuelle Maschine

## virtuelle Maschine

bei der virtuellen Maschine muss das USB Laufwerk mit dem Image freigegeben werden

## Loop Laufwerk anlegen

Loop aktivieren

    sudo modprobe loop

neues Laufwerk anlegen

    sudo losetup -f

Gibt den Pfad zurück Bsp. /dev/loop0

Das Image wird gemounted

    sudo losetup /dev/loop0 myimage.img

Da wir die Partitionen ändern wollen, müssen wir den Kernel dazu bringen dies zu laden:

    sudo partprobe /dev/loop0

Das gibt uns das Laufwerk /dev/loop0p1, das die erste Partition des Images repräsentiert. Das braucht GParted.

## Partition mit Gparted verkleinern

Als nächstes laden wir das Laufwerk mit Gparted

    sudo gparted /dev/loop0


Dort selektieren wir die Partition und wählen Resize/Move. Verschieben dann den rechten Bereich soweit wie möglich nach Links

Danach speichern wir dies und gelangen wieder zum Standartfenster. Hier sollte ein Bereich auf unlocated stehen.

Wir klicken dann auf Anwenden und es wird neu berechnet.

Loop laufwerk wird nun nicht mehr benötigt:

    sudo losetup -d /dev/loop0

## Image verkleinern

Wir benutzen dafür fdisk

    fdisk -l myimage.img

Hier sieht man folgendes:

    Disk myimage.img: 6144 MB, 6144000000 bytes, 12000000 sectors
    Units = sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disk identifier: 0x000ea37d

          Device Boot      Start         End      Blocks   Id  System
    myimage.img1            2048     9181183     4589568    b  W95 FAT32

Zwei Dinge sind in der Ausgabe zu beachten:

* Die Partition endet bei Block 9181183 (Zu sehen bei End)
* Die block-size ist 512 bytes (zu sehen an den Sektoren von 1 * 512)

Jetzt werden die Blöcke nach dem belegten Bereich entfernt

    truncate --size=$[(9181183+1)*512] myimage.img

_Englische Version: [http://softwarebakery.com/shrinking-images-on-linux](http://softwarebakery.com/shrinking-images-on-linux)_