### Modified configs
`./KF2Server.bat`
```
start .\Binaries\win64\kfserver kf-bioticslab
```
`./KFGame/Config/LinuxServer-KFGame.ini`
```
[Engine.GameInfo]
DefaultGame=KFGameContent.KFGameInfo_Survival
DefaultServerGame=KFGameContent.KFGameInfo_Survival
bAdminCanPause=true
MaxPlayers=12
GameDifficulty=1.000000
MaxSpectators=6
DefaultGameType=KFGameContent.KFGameInfo_Survival

[Engine.AccessControl]
AdminPassword=in pwd manager
GamePassword=in pwd manager

[Engine.GameReplicationInfo]
ServerName=Snarftastic Killing Floor 2 Server
ShortName=SnarfKFServer
```

`./KFGame/Config/KFWeb.ini`
```
[IpDrv.WebServer]
bEnabled=true
```

ports
udp game 7777
udp query 27015
tcp web admin 8080:8888
udp steam 20560


***
### Sources
* https://forums.unraid.net/topic/79530-support-ich777-gameserver-dockers/
* https://hub.docker.com/r/ich777/steamcmd/

* tripwire wiki https://wiki.killingfloor2.com/index.php?title=Dedicated_Server_(Killing_Floor_2)

