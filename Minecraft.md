## Stuff to research
* `ich777` has java and bedrock versions -- specifically unraid friendly -- recommended to install through community applications plugin

[unraid forum](https://forums.unraid.net/topic/79530-support-ich777-gameserver-dockers/)

[java server dockerhub](https://hub.docker.com/r/ich777/minecraftbasicserver/)

[bedrock server dockerhub](https://hub.docker.com/r/ich777/minecraftbedrockserver/)

***

* `clowrym` maintains a community plugin docker for mineos based off of the docker from `hexparrot` check that out for gui management

***

* `itzg` has the most popular minecraft docker images 

[java server docker](https://hub.docker.com/r/itzg/minecraft-server)

[bedrock server dockerhub](https://hub.docker.com/r/itzg/minecraft-bedrock-server)

https://www.reddit.com/r/unRAID/comments/ejusif/recommended_minecraft_server_docker/

```
version: '3'

services:
  skyblock:
    image: itzg/minecraft-server
    container_name: mc
    restart: unless-stopped
    ports:
      - "25565:25565"
      - "8123:8123" # dynmap
    volumes:
       - "/etc/minecraft/server:/data"
    command: --noconsole
    environment:
      EULA: "TRUE"
      ENABLE_RCON: "true"
      RCON_PASSWORD: "testing"
      RCON_PORT: 28016
      INIT_MEMORY: 1G
      MAX_MEMORY: 4G
      JVM_OPTS: -server
      OVERRIDE_SERVER_PROPERTIES: 'false'
      VERSION: 1.14.4
      SERVER_NAME: MyServer
      DIFFICULTY: hard
      WHITELIST: adminadmin
      OPS: adminadmin
      MAX_PLAYERS: 20
      ANNOUNCE_PLAYER_ACHIEVEMENTS: 'true'
      SNOOPER_ENABLED: 'false'
      MODE: survival
      MOTD: My Server Thing
      SPAWN_PROTECTION: 16
      TYPE: PAPER
      ONLINE_MODE: 'true'
```

## Setup
* 