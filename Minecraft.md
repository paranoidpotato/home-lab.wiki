## setup
* using `ich777` images - [unraid forum](https://forums.unraid.net/topic/79530-support-ich777-gameserver-dockers/)
* install through the community applications plugin

bedrock links: 
* https://hub.docker.com/r/ich777/minecraftbedrockserver/
* https://github.com/ich777/docker-minecraft-bedrock

java links: 
* https://hub.docker.com/r/ich777/minecraftbasicserver
* https://github.com/ich777/docker-minecraft-basic-server

***

## java server setup checklist
#### `ops.json`
1. add usernames

#### `whitelist.json`
1. add usernames

#### `server.properties`
```
white-list=true
enforce-whitelist=true
pvp=false
view-distance=10 (3-32, default 10)
difficulty=easy
max-players=32
level-name=Snarftastic
enable-rcon=true
rcon.password=saved in password manager
online-mode=true
motd=Snarftastic
```

## bedrock server setup checklist
#### `ops.json`
1. add usernames

#### `whitelist.json`
1. add usernames

#### `server.properties`
```

```

*** 

## notes and references

## console commands
* https://minecraft.gamepedia.com/Commands
* https://www.ign.com/wikis/minecraft/Admin_and_Server_Commands#All_Minecraft_Server_Commands
***
* regenerate world?
* ban players/ips
* set server password
* make myself admin?

## server properties
* https://minecraft.gamepedia.com/Server.properties

***

### `itzg` 
has the most popular minecraft docker images 
* [java server docker](https://hub.docker.com/r/itzg/minecraft-server)
* [bedrock server docker](https://hub.docker.com/r/itzg/minecraft-bedrock-server)