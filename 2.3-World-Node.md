## Infos
* World-Nodes können 1-n Maps (z.b. Östliche Königreiche oder Todesmienen) hosten
* World-Nodes verbinden beim Start auf den konfigurierten Realm
* World-Nodes führen Berechnungen, Scripte, Synchronisation zwischen den Spielern usw. durch
* World-Nodes können auf mehrere Realms gleichzeitig verbunden sein und somit eine Cross-Realm-Map/Instanz darstellen
* stürzt ein World-Nodes ab, so fliegen alle Spieler die sich auf diesem befunden haben aus dem Spiel
* wird ein zweiter World-Node zu einer Map gestartet, so verbleiben die Spieler die auf der Map waren auf dem alten Node, während Spieler die die Map betreten auf dem neuen Node landen

## Konfiguration
Im Ordner world/ befindet sich die Ausführbare Datei "world". Beim ersten Start wird eine Beispiel-Config im gleichen Ordner erzeugt. Diese heißt "wowpp_world.cfg" und muss angepasst werden.

Die world-DB wird aktuell noch nicht verwendet.
```
mysqlDatabase = 
(
	port = 3306
	host = "127.0.0.1"
	user = "root"
	password = ""
	database = "wowpp_world"
)
```

Hier wird konfiguriert auf welchem Realm-Node welche Maps registriert werden sollen. Im Beispiel werden alle Maps auf dem lokalen Realm-Node registriert und 3 Maps auf dem "nagrand.eu" Testrealm. Tritt jetzt ein Spieler dem Nagrand-Realm bei, so würde er entsprechende Maps auf unserem lokalen World-Node spielen.
Da 0, 1 und 530 von unserem World-Node auf 2 verschiedenen Realm-Nodes registriert ist sind diese Maps Cross-Realm Maps.
```
realms = 
{
    (address = "127.0.0.1", port = 6280, maxCount = 4294967295, hosted_maps = { 0, 1, 13, 25, 29, 30, 33, 34, 35, 36, 37, 42, 43, 44, 47, 48, 70, 90, 109, 129, 169, 189, 209, 229, 230, 249, 269, 289, 309, 329, 349, 369, 389, 409, 429, 449, 450, 451, 469, 489, 509, 529, 530, 531, 532, 533, 534, 540, 542, 543, 544, 545, 546, 547, 548, 550, 552, 553, 554, 555, 556, 557, 558, 559, 560, 562, 564, 565, 566, 568, 572, 580, 582, 584, 585, 586, 587, 588, 589, 590, 591, 593, 598 })
    (address = "nagrand.eu", port = 6280, maxCount = 4294967295, hosted_maps = { 0, 1, 530 })
}
```

Hier muss wieder der Pfad zum "data"-Order des lokalen Klons angegeben werden.
```
game = 
(
	dataPath = "/home/user/workspace/wow-pp/data"
)
```

Es ist möglich verschiedene configs anzulegen und somit von einem Server mehrer World-Node instanzen zu starten. Dazu muss beim start ein Parameter angegeben werden:
```
./world -c kalimdor.cfg
```