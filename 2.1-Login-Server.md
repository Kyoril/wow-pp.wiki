## Infos
* The login servers provides the login mechanism for the World of Warcraft Game Client and can be compared to the realmd service of MaNGOS
* You have to enter the ip address of the login server in your client's realmlist.wtf file in order to connect

For development, you may use the login server hosted at 85.25.119.181. You can create a new account [here](http://85.25.119.181/signup.php).

## Configuration
When you start the login server for the first time, a sample config file named wowpp_login.cfg is created in the same folder. You then need to adjust it's settings accordingly before you can start the login server again.

In the mysqlDatabase section you need to provide infos about your login database. You need to create this database yourself and apply the batch file "data/sql/wowpp-login-struct.sql" to create the db structure.
```
mysqlDatabase = 
(
	port = 3306
	host = "127.0.0.1"
	user = "root"
	password = ""
	database = "wowpp_login"
)
```

In the playerManager section you need to configure how many game clients can connect to this server and on what port this server accepts client connections. The default settings should fit.
```
playerManager = 
(
	port = 3724
	maxCount = 18446744073709551615
)
```

In the realmManager section, you define how many realm servers can connect to the login server and what network port is used to accept incoming realm server connections. The default settings should fit. Only realms that are connected to the login server will appear in the realm list.
```
realmManager = 
(
	port = 6279
	maxCount = 18446744073709551615
)
```

### Account creation
Warning: The password is created by sha1-hashing ACCOUNTNAME:PASSWORD, whereas both have to be provided entirely in capital letters. The result is, that both, the account name and the password are case insensitive.
```
INSERT INTO wowpp_login.`account` (username,password) VALUES ('GHOST', SHA1('GHOST:TEST'));
```

### Register a realm server
In order for the login server to accept an incoming realm connection, each realm has to authenticate itself. This is done by a simple username/password combination. You first need to create a new entry in the database for each realm.
```
INSERT INTO wowpp_login.`realm` (internalName,password) VALUES ('Frostwolf','secret');
```
Keep in mind that the id that is generated for the realm is important. For more infos, see the Realm Server section of this wiki.