## remote console access from command line
`docker exec -u minecraft -ti minecraftjava screen -xS Minecraft`

`docker exec -u minecraft -ti minecraftbedrock screen -xS Minecraft`

to exit the screen session press `CTRL+A` and then `CTRL+D`

https://www.reddit.com/r/admincraft/comments/87i0hi/keeping_up_with_cant_keep_up_an_overloaded_guide/

https://www.reddit.com/r/feedthebeast/comments/b1wd7n/should_i_use_the_xxuseparallelgc_jvm_argument_or/

https://aikar.co/2018/07/02/tuning-the-jvm-g1gc-garbage-collector-flags-for-minecraft/

#### launch parameters
`screen -S Minecraft -L -Logfile ${SERVER_DIR}/masterLog.0 -d -m ${SERVER_DIR}/runtime/${RUNTIME_NAME}/bin/java ${EXTRA_JVM_PARAMS} -Xmx${XMX_SIZE}M -Xms${XMS_SIZE}M -jar ${SERVER_DIR}/${JAR_NAME}.jar nogui ${GAME_PARAMS}`

`/serverdata/serverfiles/runtime/jre1.8.0_261/bin/java -Xmx16384M -Xms16384M -jar /serverdata/serverfiles/server.jar nogui`

^^ check http://192.168.1.69/Tools/Processes for actual args that were passed

#### docker config change
* Xms change to `10240`
* Xmx change to `10240`

#### params to change later
* currently used `${EXTRA_JVM_PARAMS}`
* -server -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true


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
change from defaults
``` json
pvp=false
snooper-enabled=false
max-players=32
enable-rcon=true
rcon.password=saved in password manager
online-mode=true
motd=snarf snarf
spawn-protection=0
enforce-whitelist=true
white-list=true
```
set this if config allows
``` json
server-name=Snarftastic Java??? does java server support this option?
```
possibly change in the future
``` json
view-distance=10 [3-32]
network-compression-threshold=256 [-1,0,64-1500]
```

**network-compression-threshold** fyi
```
-1 - disable compression entirely
0 - compress everything
MTU max 1500
```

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
change from defaults
``` json
server-name=Snarftastic Bedrock
max-players=32
player-idle-timeout=0
max-threads=20
online-mode=true
white-list=true
```
possibly change in the future
``` json
view-distance=10
tick-distance=4 [4-12]
compression-threshold=1 [1-65535]
```
set this if config allows
``` json
motd=snarf snarf
```

*** 

## references and additional notes
* console commands - https://minecraft.gamepedia.com/Commands
* server.properties reference - https://minecraft.gamepedia.com/Server.properties

***

`itzg` has the most popular minecraft docker images 
* https://hub.docker.com/r/itzg/minecraft-server
* https://hub.docker.com/r/itzg/minecraft-bedrock-server