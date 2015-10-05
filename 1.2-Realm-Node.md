## Infos
* Realm-Nodes müssen mit einem Login-Node verbinden
* Wenn mehrere Realm-Nodes mit einem Login-Node verbunden sind erscheinen diese Nodes in dem Realm-Auswahl Menü von WoW
* Realm-Nodes speichern praktisch alle Charaktere, Gilden, Arena-Teams...
* Der Realm-Node besteht aus 3 Threads: worldManager, playerManager und loginConnector

## Konfiguration
Im Ordner realm/ befindet sich die Ausführbare Datei "realm". Beim ersten Start wird eine Beispiel-Config im gleichen Ordner erzeugt. Diese heißt "wowpp_realm.cfg" und muss angepasst werden.

In der Datenbank werden Charaktere & co. gespeichert. Sie muss manuell erstellt werden und mit dem Struktur-Dump "data/sql/wowpp-realm-struct.sql" initialisiert werden.
```
mysqlDatabase = 
(
	port = 3306
	host = "127.0.0.1"
	user = "root"
	password = ""
	database = "wowpp_realm"
)
```

Auf dem World-Manager können sich die World-Nodes registrieren.
```
worldManager = 
(
	port = 6280
	maxCount = 18446744073709551615
)
```

Der Player-Manager liefert und speichert Daten von Spielern auf den World-Nodes. "visibleName" ist der Name des Realms in dem Realm-Auswahl Menü.
```
playerManager = 
(
	host = "127.0.0.1"
	port = 8129
	maxCount = 18446744073709551615
	visibleName = "Frostwolf"
)
```

Der Login-Connector verbindet sich unter dem "internalName" auf den Login-Node. Das Passwort verhindert dass Dritte ihre Realms auf dem Login-Node bereit stellen. Der Parameter "internalName" und das Kennwort werden am Loginserver vergeben bzw. in der dortigen Datenbank eingetragen. Der interne Name muss dem Angezeigten Namen ohne Leer- und Sonderzeichen entsprechen. So wird aus "Kult der Verdammten" intern "KultDerVerdammten".
```
loginConnector = 
(
	address = "nagrand.eu"
	port = 6279
	internalName = "Frostwolf"
	password = "geheim"
)
```

"dataPath" muss zu dem "data"-Ordner vom lokalen Klon führen. "motd" ändert die Willkommens-Nachricht die Spieler beim betreten der Welt erhalten. Bei "motd" können neue Zeilen mittels der Zeichenfolge "\n" eingegeben werden. Es ist hierbei zu beachten, dass wirklich nur ein Backslash (\) verwendet wird.
```
game = 
(
	dataPath = "/home/user/workspace/wow-pp/data"
	motd = "Welcome to the WoW++ Realm!\nCore Version: $version\nLast Change: $lastchange"
)
```

Der Realm startet außerdem einen HTTP 1.0-kompatiblen Webserver. Diese Schnittstelle kann benutzt werden, um Spielinformationen abzufragen und in Echtzeit z.B. einer Website zur Verfügung zu stellen, sowie mittels POST-Befehlen Befehle an den Spielserver zu senden (mit Authentifizierung).
```
webServer = 
(
	port = 8088
	ssl_port = 8089
	user = "wowpp-web"
	password = "test"
)
```

## wow-pp-data einrichten
Das Projekt [wow-pp-data](https://github.com/Kyoril/wow-pp-data) enthält alle Daten über NPC's, Zauber, Items...
Wow-pp-data sollte per Symlink in wow-pp eingebaut werden. Linux-Beispiel:
```
ln -s /home/user/workspace/wow-pp-data/wowpp/ /home/user/workspace/wow-pp/data/wowpp
```