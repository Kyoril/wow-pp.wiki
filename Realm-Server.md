## Infos
* A realm server has to connect to a login server
* Each connected realm will appear in the realm list at the game client
* A realm server stores all character specific data and handles character management
* Gameplay doesn't happen on the realm itself, but on the world nodes that need to connect to one or multiple realms
* If a player enters a world, the realm determines the right world node (if any) and sends the character data over to this node
* If a player leaves the node or disconnects from the realm, the data is received back from the world node and stored at the realm again

## Configuration
When you first start the realm server, a sample config file named wowpp_realm.cfg is created in the same folder. You need to adjust it's values.

The mysql database stores character specific data. You need to create it manually and apply the "data/sql/wowpp-realm-struct.sql" batch file. This can be compared to the characters database of MaNGOS servers.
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

The worldManager section defines on which network port the realm will accept incoming world node servers and how many nodes are accepted.
```
worldManager = 
(
	port = 6280
	maxCount = 18446744073709551615
)
```

In the playerManager section you define with which name the realm will appear in the realm list at the game client. It has to match the internal name from the loginConnector section, but may use a capital letter. You also define the ip address, where the game client will try to connect, and the network port.
```
playerManager = 
(
	host = "127.0.0.1"
	port = 8129
	maxCount = 18446744073709551615
	visibleName = "Frostwolf"
)
```

The loginConnector section is used to know the login server address and the login data with which this realm will try to authenticate itself. The internal name and the password are set at the login server and if you don't host the login server yourself as well, you will need to contact the administrator of the login server in order to be able to register your realm there. The internal name has to match the display name without spaces or special characters (for example: "Defias Brotherhood" -> "DefiasBrotherhood"). **This is needed in order for cross realm pvp features to work flawlessly.**
The realmID is also given by the login server. Each realm always has to have the same id, as it is used to encode object GUIDs. If the realm id changes, absolute guid values in the database will be invalid! This is especially required for the friend list and cross realm features.
```
loginConnector = 
(
	address = "85.25.119.181"
	port = 6279
	internalName = "Frostwolf"
	password = "geheim"
        realmID = 3
)
```

The game section contains game-specific settings. The most important one here is the dataPath setting. This path needs to point to the path of the wow-pp-data repository. Keep in mind that you also need to extract the BVH and MAP files using the extractor tool in order for the realm to work.
The motd setting contains the message of the day, which is displayed when entering a world node using this realm. You can use the "\n" escape sequence to write a new line. You can also use the following placeholders: $version and $lastchange. These will print out the current core version number and the date and time of the last commit.
```
game = 
(
	dataPath = "/home/user/workspace/wow-pp-data"
	motd = "Welcome to the WoW++ Realm!\nCore Version: $version\nLast Change: $lastchange"
)
```

The realm also starts an HTTP 1.0 compatible web server. This web server is used for game master and developer features and can be seen as some kind of remote console. You can use it to display realtime data on a website (via GET commands), or to execute game master commands (via POST commands).
```
webServer = 
(
	port = 8088
	ssl_port = 8089
	user = "wowpp-web"
	password = "test"
)
```

## Setup data
The [wow-pp-data](https://github.com/Kyoril/wow-pp-data) repository contains all static game data, compiled into binary files that have been created from a mysql database. Only the WoW++ editor works with mysql databases when it comes to static game data, whereas the server applications will only work with these binary files, that can be created by the WoW++ Editor. As a quick start, you should just clone the repository in order to be ready to go, but you won't be able to change static game data as you need.