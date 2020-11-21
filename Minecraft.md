## console command quick reference
| command | description |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ban** `<playername> [reason]` | Blacklists the name playername from the server so that they can no longer connect. Note: Bans supersede any whitelisting in place. |
| **ban-ip** `<ip \| playername>` | Blacklists an IP address so that all subsequent connections from it are rejected. |
| **banlist** `[ips]` | Displays the banlist. To display banned IP addresses, use the command "banlist ips" |
| **deop** `<playername>` | Revokes a player's operator status. |
| **kick** `<playername> [reason]` | Forcibly disconnects playername from the server, displaying an optionalreason to them. |
| **list** | Shows the names of all currently-connected players (the same can be achieved when pressing tab) |
| **op** `<playername>` | Grants playername operator status on the server. |
| **pardon** `<playername>` | Removes playername from the blacklist, allowing them to connect again. |
| **pardon** `>` | Removes ip-address from the IP blacklist, allowing players from that IP address to connect to the server. |
| **save-all** | Forces the server to write all pending changes to the world to disk. |
| **save-off** | Disables the server writing to the world files. All changes will temporarily be queued. |
| **save-on** | Enables the server writing to the world files. This is the default behavior. |
| **stop** | Gracefully shuts down the server. |
| **whitelist** `<add \| remove> <playername>` | Adds or removes playername from the whitelist. |
| **whitelist** `list` | Displays all players in the whitelist. |
| **whitelist** `<on \| off>` | Enables/disables the server's use of a whitelist. Note: Server ops will alwaysbe able to connect when the whitelist is active, even if their names do not appear in the whitelist. |
| **whitelist** `reload` | Reloads the list of playernames in white-list.txt from disk (used when white-list.txt has been modified outside of Minecraft). |

## remote console access from command line
`docker exec -u minecraft -ti NAMEOFYOURCONTAINER screen -xS Minecraft`

to exit the screen session press `CTRL+A` and then `CTRL+D`

## installation
* using `ich777` images - [unraid forum](https://forums.unraid.net/topic/79530-support-ich777-gameserver-dockers/)
* install through the community applications plugin

#### java: 
* https://hub.docker.com/r/ich777/minecraftbasicserver
* https://github.com/ich777/docker-minecraft-basic-server

docker template modifications:
* Name: minecraftjava
* ServerFiles: /mnt/user/apps/docker/appdata/minecraft
* XMS Size: 8192
* XMX Size: 8192
* Accept EULA: true
* UDP - Game Port: 25565
* UID: 1011 (minecraftjavasvc)
* GID: 100

#### bedrock: 
* https://hub.docker.com/r/ich777/minecraftbedrockserver/
* https://github.com/ich777/docker-minecraft-bedrock

docker template modifications:
* Name: minecraftbedrock
* ServerFiles: /mnt/user/apps/docker/appdata/minecraftbedrockedition
* UID: 1010 (minecraftbedrocksvc)
* GID: 100

***

## java server setup checklist
#### ops.json
``` json
add usernames
```

#### whitelist.json
``` json
add usernames
```

#### server.properties
``` json
pvp=false
snooper-enabled=false
max-players=32
enforce-whitelist=true
white-list=true
difficulty=easy
level-name=snarftastic
enable-rcon=true
rcon.password=saved in password manager
online-mode=true
motd=snarf snarf
```

**might want to modify in the future:**

`view-distance=10` (3-32, default 10)

`network-compression-threshold=256`
By default it allows packets that are n-1 bytes big to go normally, but a packet of n bytes or more gets compressed down. So, a lower number means more compression but compressing small amounts of bytes might actually end up with a larger result than what went in.
-1 - disable compression entirely
0 - compress everything
Note: The Ethernet spec requires that packets less than 64 bytes become padded to 64 bytes. Thus, setting a value lower than 64 may not be beneficial. It is also not recommended to exceed the MTU, typically 1500 bytes.


## bedrock server setup checklist
#### ops.json
``` json
add usernames
```

#### whitelist.json
``` json
add usernames
```

#### server.properties
``` json

```

*** 

## references and additional notes
* console commands - https://minecraft.gamepedia.com/Commands
* server.properties reference - https://minecraft.gamepedia.com/Server.properties

***

`itzg` has the most popular minecraft docker images 
* https://hub.docker.com/r/itzg/minecraft-server
* https://hub.docker.com/r/itzg/minecraft-bedrock-server