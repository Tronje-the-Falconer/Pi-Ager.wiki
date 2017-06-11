Zuerst ist der Kühlschrank noch heile:

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_ganz.jpg" alt="Kühlschrank ganz" width="300">

Dann messen wir uns die geeigneten Stellen für die Abluft oben und die Zuluft auf der gegenüberliegenden Seitenwand unten aus.

Damit der Lochbohrer gut geführt wird und das 100mm Loch nicht so arg ausgeschlagen wird, nieten wir uns an der Bohrstelle ein  ca. 80mm langes Winkelblech an, welches wir schon vorgebohrt haben.

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_lochbohren.jpg" alt="Loch bohren" width="300">


Das fertige Loch sieht dann recht schick aus:

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_fertiges_loch_1.jpg" alt="Fertiges Loch 1" width="300">
<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_fertiges_loch_2.jpg" alt="Fertiges Loch 2" width="100">

Jetzt können wir den Lüfter montieren:

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_lueftereinbau.jpg" alt="Lüftereinbau" width="300">

Die Kabelführung kann z.B. wie folgt gemacht werden: Man Bohrt neben dem Lüfter in Richtung Rückwand des Kühlschranks ein Loch von der Stärke des Kabels und führt dann das Kabel außen am Kühlschrank nach hinten. Das ganze kann man noch mit einem Stück Kabelkanal schick machen. Das Kabel führen wir bis zur Steuerungseinheit und schließen dies an Relais IN3 (Abluft) auf dem Relaisboard an.

Lüfter Innen:

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_luefter_innen.jpg" alt="Lüfter Innen" width="300">

Außen kann man einen Abluftstutzen mit Fallklappe montieren: 

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_luefter_aussen.jpg" alt="Lüfter außen" width="300">

Dadurch und durch einen Lüfter mit automatischen Jalousien kann weitestgehend Luft und Kälteverlust verhindert werden.

Ebenso kann unten der Lufteinlass "bestückt" werden. Hier montiert man innen am besten einen Durchlassverschluss mit Klappen

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_zuluft_innen.jpg" alt="Zuluft innen" width="300">

und außen ein Gitternetz. Dazwischen sollte ein Schwam oder runde Filter für eine Staubschutzmaske eingefügt werden. Diese kann man bequem von außen (durch Abnahme des Gitters) eingesetzt bzw. ausgetauscht werden.

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_zuluft_aussen.jpg" alt="Zuluft außen" width="300">

Als nächstes benötigen wir innen im Kühlschrank 2 Feuchtraumsteckdosen für den Befeuchter und die Heizspirale:

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_steckdoseneinbau.jpg" alt="Steckdoseneinbau" width="300">

Die Kabel führen wir nach hinten durch die Rückwand. Und schließen eins an das Relais IN5 (Luftbefeuchter) und IN1 (Heizkabel) an

Jetzt können wir den Befeuchter an der Steckdose, die an Relais IN5 am relaisboard hängt, anschließen.

<img src="https://github.com/Tronje-the-Falconer/Reifeschrank/blob/resources/wiki/kuehlschrank_mit_befeuchter.jpg" alt="kühlschrank mit Befeuchter" width="300">


Das Heizkabel schlingen wir durch eine Gitterablage des Kühlschranks. dadurch ist sie leicht entfernbar.
Diesen können wir an der Steckdose, die an Relais IN1 am Relaisboard hängt, anschließen.

An das Gitter können auch noch zusätzlich PC-Lüfter montiert werden, die über montierte Chinchkupplungen mit 12V Strom versorgt werden. Auch diese sollte man über dir Rückwand nach außen führen und dort ein geeignetes Netzteil anschließen. Dadurch kann die Luftverteilung im Kühlschrank optimiert werden.

Den kühlschrankeigenen Lüfter müssen wir abklemmen und ebenfalls zur Steuerung verlegen. Sofern es einen Schalter gibt, der den Lüfter beim Öffnen der Tür ausschaltet, sollte dieser mit eingebaut werden. Dies verhindert beim öffnen der Tür, dass das Klima zu sehr beeinflusst wird.
Angeschlossen wird der Lüfter an Relais IN4 auf dem Relaisboard, ebenso wie das Netzteil für die Zusätzlichen Lüfter.

Die Zuleitung für den Kompressor des Kühlaggregates wird abgeklemmt und an Relais IN" auf dem Relaisboard angeschlossen. Hierbei ist darauf zu achten, dass das Thermostat vom Kühlschrank möglichst nicht mehr im Schaltkreislauf ist, da dies sonst die Hysterese beeinflusst wird.

Das Sensorkabel verlegen wir ebenfalls durch die Rückwand und zur Steuerungseinheit. Hier schließen wir dies wie unter [Bau und Anschluss des Feuchtigkeits und Temperatursensors](https://github.com/Tronje-the-Falconer/Reifeschrank/wiki/Bau-und-Anschluss-des-Feuchtigkeits-und-Temperatursensors) beschrieben an den Raspberry Pi.