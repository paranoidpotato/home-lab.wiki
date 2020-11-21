## Stuff to research
### `ich777` 
has java and bedrock versions -- specifically unraid friendly -- recommended to install through community applications plugin
* [unraid forum](https://forums.unraid.net/topic/79530-support-ich777-gameserver-dockers/)

***

### `itzg` 
has the most popular minecraft docker images 
* [java server docker](https://hub.docker.com/r/itzg/minecraft-server)
* [bedrock server docker](https://hub.docker.com/r/itzg/minecraft-bedrock-server)

***

## Setup
* going with `ich777` images

bedrock links: 
* https://hub.docker.com/r/ich777/minecraftbedrockserver/
* https://github.com/ich777/docker-minecraft-bedrock

java links: 
* https://hub.docker.com/r/ich777/minecraftbasicserver
* https://github.com/ich777/docker-minecraft-basic-server

***

## console commands
* https://minecraft.gamepedia.com/Commands
* regenerate world?
* ban players/ips
* set server password
* make myself admin?

## server properties
* https://minecraft.gamepedia.com/Server.properties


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