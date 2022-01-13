### Monitoring logs
`docker exec -it lancache tail -f /data/logs/access.log`

### Setup steps
- import saved docker template https://github.com/aesser11/home-lab/tree/master/unraid/docker-templates
  - see additional env variables here https://lancache.net/docs/containers/monolithic/variables/
- update host overrides in pfsense to point respective uklans CND domains to cache server
  - steam is officially supported by simply pointing `lancache.steamcontent.com` to cache server, however, on error the steam client will bypass the lancache for a timeout period. All CNDs in the unbound config are still required to bypass this issue at this time.

### Issues
- disable ipv6 in pfsense
- disable dnssec in pfsense
- NOTE `steam.cache.lancache.net` will not resolve if not using the lancache-dns container, it's just a goss test to show that the dns container is up.
- check http://diagnostics.lancache.net/ does not work on chromium, there is a CORS policy that blocks public names resolving to rfc1918 address space
- for dhcp dns redirect servers to work the clients MUST exist in the dhcp address range (i.e. no static mappings outside of the range even if it's in the same subnet).

error: `ipv6check-http.steamcontent.com could not be resolved (3: Host not found)`
non-issue - https://github.com/bntjah/lancache/issues/153

#### Log errors
```
star wars squadrons - normal cache entry
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:07:59 -0500] "GET /depot/1222731/chunk/1d1453eb7488b9b6561c258f87d7eb51c48ad181 HTTP/1.1" 200 1059232 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache25-iad1.steamcontent.com" "-"
bastion
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:01:32 -0500] "GET /depot/107101/chunk/73384c3f86db31332bcbddffef4a67f3fd250d09 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache3-sea1.steamcontent.com" "-"
star wars squadrons
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:08:12 -0500] "GET /depot/1222731/chunk/f4a415cb85d431ed3729df67f7a3db073a006d78 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache2-iad1.steamcontent.com" "-"
civ
[steam] 192.168.1.188 / - - - [01/Sep/2021:21:50:51 -0500] "GET /depot/8931/chunk/0ce23b67c7cbc5b99ee78484c0597eee7515c790 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache4-atl1.steamcontent.com" "-"
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:47:44 -0500] "GET /depot/8931/chunk/33d81ac1d2da07a0e04047e99dc1bae2813a0287 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache3-atl1.steamcontent.com" "-"
```

### Unbound custom config for steam as of `2021-08-12`
```
server:
# Configuration for steam
local-zone: "lancache.steamcontent.com" redirect
local-data: "lancache.steamcontent.com 30 IN A 192.168.1.69"
local-zone: "akamai.steamstatic.com" redirect
local-data: "akamai.steamstatic.com 30 IN A 192.168.1.69"
local-zone: "cm.steampowered.com" redirect
local-data: "cm.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content.steampowered.com" redirect
local-data: "content.steampowered.com 30 IN A 192.168.1.69"
local-zone: "cs.steampowered.com" redirect
local-data: "cs.steampowered.com 30 IN A 192.168.1.69"
local-zone: "edgecast.steamstatic.com" redirect
local-data: "edgecast.steamstatic.com 30 IN A 192.168.1.69"
local-zone: "hsar.steampowered.com.edgesuite.net" redirect
local-data: "hsar.steampowered.com.edgesuite.net 30 IN A 192.168.1.69"
local-zone: "steam-content-dnld-1.apac-1-cdn.cqloud.com" redirect
local-data: "steam-content-dnld-1.apac-1-cdn.cqloud.com 30 IN A 192.168.1.69"
local-zone: "steam-content-dnld-1.eu-c1-cdn.cqloud.com" redirect
local-data: "steam-content-dnld-1.eu-c1-cdn.cqloud.com 30 IN A 192.168.1.69"
local-zone: "steam-content-dnld-1.qwilted-cds.cqloud.com" redirect
local-data: "steam-content-dnld-1.qwilted-cds.cqloud.com 30 IN A 192.168.1.69"
local-zone: "steamcontent.com" redirect
local-data: "steamcontent.com 30 IN A 192.168.1.69"
local-zone: "cdn.mileweb.cs.steampowered.com.8686c.com" redirect
local-data: "cdn.mileweb.cs.steampowered.com.8686c.com 30 IN A 192.168.1.69"
local-zone: "cdn1-sea1.valve.net" redirect
local-data: "cdn1-sea1.valve.net 30 IN A 192.168.1.69"
local-zone: "cdn2-sea1.valve.net" redirect
local-data: "cdn2-sea1.valve.net 30 IN A 192.168.1.69"
local-zone: "client-download.steampowered.com" redirect
local-data: "client-download.steampowered.com 30 IN A 192.168.1.69"
local-zone: "clientconfig.akamai.steamtransparent.com" redirect
local-data: "clientconfig.akamai.steamtransparent.com 30 IN A 192.168.1.69"
local-zone: "content-origin.steampowered.com" redirect
local-data: "content-origin.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content1.steampowered.com" redirect
local-data: "content1.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content2.steampowered.com" redirect
local-data: "content2.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content3.steampowered.com" redirect
local-data: "content3.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content4.steampowered.com" redirect
local-data: "content4.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content5.steampowered.com" redirect
local-data: "content5.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content6.steampowered.com" redirect
local-data: "content6.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content7.steampowered.com" redirect
local-data: "content7.steampowered.com 30 IN A 192.168.1.69"
local-zone: "content8.steampowered.com" redirect
local-data: "content8.steampowered.com 30 IN A 192.168.1.69"
local-zone: "edge.steam-dns-2.top.comcast.net" redirect
local-data: "edge.steam-dns-2.top.comcast.net 30 IN A 192.168.1.69"
local-zone: "edge.steam-dns.top.comcast.net" redirect
local-data: "edge.steam-dns.top.comcast.net 30 IN A 192.168.1.69"
local-zone: "st.dl.bscstorage.net" redirect
local-data: "st.dl.bscstorage.net 30 IN A 192.168.1.69"
local-zone: "steam.apac.qtlglb.com" redirect
local-data: "steam.apac.qtlglb.com 30 IN A 192.168.1.69"
local-zone: "steam.apac.qtlglb.com.mwcloudcdn.com" redirect
local-data: "steam.apac.qtlglb.com.mwcloudcdn.com 30 IN A 192.168.1.69"
local-zone: "steam.cdn.on.net" redirect
local-data: "steam.cdn.on.net 30 IN A 192.168.1.69"
local-zone: "steam.eca.qtlglb.com" redirect
local-data: "steam.eca.qtlglb.com 30 IN A 192.168.1.69"
local-zone: "steam.ix.asn.au" redirect
local-data: "steam.ix.asn.au 30 IN A 192.168.1.69"
local-zone: "steam.naeu.qtlglb.com" redirect
local-data: "steam.naeu.qtlglb.com 30 IN A 192.168.1.69"
local-zone: "steamcdn-a.akamaihd.net" redirect
local-data: "steamcdn-a.akamaihd.net 30 IN A 192.168.1.69"
local-zone: "steampipe-kr.akamaized.net" redirect
local-data: "steampipe-kr.akamaized.net 30 IN A 192.168.1.69"
local-zone: "steampipe.akamaized.net" redirect
local-data: "steampipe.akamaized.net 30 IN A 192.168.1.69"
local-zone: "update1.csgo.wmsj.cn" redirect
local-data: "update1.csgo.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update1.dota2.wmsj.cn" redirect
local-data: "update1.dota2.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update2.csgo.wmsj.cn" redirect
local-data: "update2.csgo.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update2.dota2.wmsj.cn" redirect
local-data: "update2.dota2.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update3.csgo.wmsj.cn" redirect
local-data: "update3.csgo.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update3.dota2.wmsj.cn" redirect
local-data: "update3.dota2.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update4.csgo.wmsj.cn" redirect
local-data: "update4.csgo.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update4.dota2.wmsj.cn" redirect
local-data: "update4.dota2.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update5.csgo.wmsj.cn" redirect
local-data: "update5.csgo.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update5.dota2.wmsj.cn" redirect
local-data: "update5.dota2.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update6.csgo.wmsj.cn" redirect
local-data: "update6.csgo.wmsj.cn 30 IN A 192.168.1.69"
local-zone: "update6.dota2.wmsj.cn" redirect
local-data: "update6.dota2.wmsj.cn 30 IN A 192.168.1.69"
```
### Unbound custom config for all others
```
server:
# Configuration for arenanet
local-zone: "assetcdn.101.arenanetworks.com" redirect
local-data: "assetcdn.101.arenanetworks.com 30 IN A 192.168.1.71"
local-zone: "assetcdn.102.arenanetworks.com" redirect
local-data: "assetcdn.102.arenanetworks.com 30 IN A 192.168.1.71"
local-zone: "assetcdn.103.arenanetworks.com" redirect
local-data: "assetcdn.103.arenanetworks.com 30 IN A 192.168.1.71"
local-zone: "live.patcher.bladeandsoul.com" redirect
local-data: "live.patcher.bladeandsoul.com 30 IN A 192.168.1.71"

# Configuration for blizzard
local-zone: "cdn.blizzard.com" redirect
local-data: "cdn.blizzard.com 30 IN A 192.168.1.71"
local-zone: "blizzard.vo.llnwd.net" redirect
local-data: "blizzard.vo.llnwd.net 30 IN A 192.168.1.71"
local-zone: "blzddist1-a.akamaihd.net" redirect
local-data: "blzddist1-a.akamaihd.net 30 IN A 192.168.1.71"
local-zone: "blzddist2-a.akamaihd.net" redirect
local-data: "blzddist2-a.akamaihd.net 30 IN A 192.168.1.71"
local-zone: "blzddist3-a.akamaihd.net" redirect
local-data: "blzddist3-a.akamaihd.net 30 IN A 192.168.1.71"
local-zone: "blzddist4-a.akamaihd.net" redirect
local-data: "blzddist4-a.akamaihd.net 30 IN A 192.168.1.71"
local-zone: "dist.blizzard.com" redirect
local-data: "dist.blizzard.com 30 IN A 192.168.1.71"
local-zone: "dist.blizzard.com.edgesuite.net" redirect
local-data: "dist.blizzard.com.edgesuite.net 30 IN A 192.168.1.71"
local-zone: "edge.blizzard.top.comcast.net" redirect
local-data: "edge.blizzard.top.comcast.net 30 IN A 192.168.1.71"
local-zone: "edgecast.blizzard.com" redirect
local-data: "edgecast.blizzard.com 30 IN A 192.168.1.71"
local-zone: "level3.blizzard.com" redirect
local-data: "level3.blizzard.com 30 IN A 192.168.1.71"
local-zone: "llnw.blizzard.com" redirect
local-data: "llnw.blizzard.com 30 IN A 192.168.1.71"
local-zone: "nydus.battle.net" redirect
local-data: "nydus.battle.net 30 IN A 192.168.1.71"

# Configuration for cityofheroes
local-zone: "cdn.homecomingservers.com" redirect
local-data: "cdn.homecomingservers.com 30 IN A 192.168.1.71"
local-zone: "nsa.tools" redirect
local-data: "nsa.tools 30 IN A 192.168.1.71"

# Configuration for daybreak
local-zone: "pls.patch.daybreakgames.com" redirect
local-data: "pls.patch.daybreakgames.com 30 IN A 192.168.1.71"

# Configuration for epicgames
local-zone: "cdn.unrealengine.com" redirect
local-data: "cdn.unrealengine.com 30 IN A 192.168.1.71"
local-zone: "cdn1.epicgames.com" redirect
local-data: "cdn1.epicgames.com 30 IN A 192.168.1.71"
local-zone: "cdn1.unrealengine.com" redirect
local-data: "cdn1.unrealengine.com 30 IN A 192.168.1.71"
local-zone: "cdn2.unrealengine.com" redirect
local-data: "cdn2.unrealengine.com 30 IN A 192.168.1.71"
local-zone: "cdn3.unrealengine.com" redirect
local-data: "cdn3.unrealengine.com 30 IN A 192.168.1.71"
local-zone: "download.epicgames.com" redirect
local-data: "download.epicgames.com 30 IN A 192.168.1.71"
local-zone: "download2.epicgames.com" redirect
local-data: "download2.epicgames.com 30 IN A 192.168.1.71"
local-zone: "download3.epicgames.com" redirect
local-data: "download3.epicgames.com 30 IN A 192.168.1.71"
local-zone: "download4.epicgames.com" redirect
local-data: "download4.epicgames.com 30 IN A 192.168.1.71"
local-zone: "epicgames-download1.akamaized.net" redirect
local-data: "epicgames-download1.akamaized.net 30 IN A 192.168.1.71"
local-zone: "fastly-download.epicgames.com" redirect
local-data: "fastly-download.epicgames.com 30 IN A 192.168.1.71"

# Configuration for frontier
local-zone: "cdn.zaonce.net" redirect
local-data: "cdn.zaonce.net 30 IN A 192.168.1.71"

# Configuration for hirez
local-zone: "hirez.http.internapcdn.net" redirect
local-data: "hirez.http.internapcdn.net 30 IN A 192.168.1.71"

# Configuration for neverwinter
local-zone: "level3.nwhttppatch.crypticstudios.com" redirect
local-data: "level3.nwhttppatch.crypticstudios.com 30 IN A 192.168.1.71"

# Configuration for nexusmods
local-zone: "filedelivery.nexusmods.com" redirect
local-data: "filedelivery.nexusmods.com 30 IN A 192.168.1.71"

# Configuration for nintendo
local-zone: "hac.lp1.d4c.nintendo.net" redirect
local-data: "hac.lp1.d4c.nintendo.net 30 IN A 192.168.1.71"
local-zone: "hac.lp1.eshop.nintendo.net" redirect
local-data: "hac.lp1.eshop.nintendo.net 30 IN A 192.168.1.71"
local-zone: "wup.eshop.nintendo.net" redirect
local-data: "wup.eshop.nintendo.net 30 IN A 192.168.1.71"
local-zone: "wup.shop.nintendo.net" redirect
local-data: "wup.shop.nintendo.net 30 IN A 192.168.1.71"
local-zone: "ccs.cdn.wup.shop.nintendo.com" redirect
local-data: "ccs.cdn.wup.shop.nintendo.com 30 IN A 192.168.1.71"
local-zone: "ccs.cdn.wup.shop.nintendo.net" redirect
local-data: "ccs.cdn.wup.shop.nintendo.net 30 IN A 192.168.1.71"
local-zone: "ccs.cdn.wup.shop.nintendo.net.edgesuite.net" redirect
local-data: "ccs.cdn.wup.shop.nintendo.net.edgesuite.net 30 IN A 192.168.1.71"
local-zone: "ecs-lp1.hac.shop.nintendo.net" redirect
local-data: "ecs-lp1.hac.shop.nintendo.net 30 IN A 192.168.1.71"
local-zone: "geisha-wup.cdn.nintendo.net" redirect
local-data: "geisha-wup.cdn.nintendo.net 30 IN A 192.168.1.71"
local-zone: "geisha-wup.cdn.nintendo.net.edgekey.net" redirect
local-data: "geisha-wup.cdn.nintendo.net.edgekey.net 30 IN A 192.168.1.71"
local-zone: "idbe-wup.cdn.nintendo.net" redirect
local-data: "idbe-wup.cdn.nintendo.net 30 IN A 192.168.1.71"
local-zone: "idbe-wup.cdn.nintendo.net.edgekey.net" redirect
local-data: "idbe-wup.cdn.nintendo.net.edgekey.net 30 IN A 192.168.1.71"
local-zone: "receive-lp1.dg.srv.nintendo.net" redirect
local-data: "receive-lp1.dg.srv.nintendo.net 30 IN A 192.168.1.71"

# Configuration for origin
local-zone: "lvlt.cdn.ea.com" redirect
local-data: "lvlt.cdn.ea.com 30 IN A 192.168.1.71"
local-zone: "origin-a.akamaihd.net" redirect
local-data: "origin-a.akamaihd.net 30 IN A 192.168.1.71"

# Configuration for renegadex
local-zone: "eu-lux.buyvm.renegade-x.com" redirect
local-data: "eu-lux.buyvm.renegade-x.com 30 IN A 192.168.1.71"
local-zone: "mirror.us.tyrant.gg" redirect
local-data: "mirror.us.tyrant.gg 30 IN A 192.168.1.71"
local-zone: "mirror.usa.tyrant.gg" redirect
local-data: "mirror.usa.tyrant.gg 30 IN A 192.168.1.71"
local-zone: "rxmirror.ctgamehosts.uk" redirect
local-data: "rxmirror.ctgamehosts.uk 30 IN A 192.168.1.71"
local-zone: "rxp-de1.ts3-server.ch" redirect
local-data: "rxp-de1.ts3-server.ch 30 IN A 192.168.1.71"
local-zone: "rxp-lax2.cncfps.com" redirect
local-data: "rxp-lax2.cncfps.com 30 IN A 192.168.1.71"
local-zone: "us-lv.buyvm.renegade-x.com" redirect
local-data: "us-lv.buyvm.renegade-x.com 30 IN A 192.168.1.71"
local-zone: "us-ny.buyvm.renegade-x.com" redirect
local-data: "us-ny.buyvm.renegade-x.com 30 IN A 192.168.1.71"

# Configuration for riot
local-zone: "dyn.riotcdn.net" redirect
local-data: "dyn.riotcdn.net 30 IN A 192.168.1.71"
local-zone: "l3cdn.riotgames.com" redirect
local-data: "l3cdn.riotgames.com 30 IN A 192.168.1.71"
local-zone: "riotgamespatcher-a.akamaihd.net" redirect
local-data: "riotgamespatcher-a.akamaihd.net 30 IN A 192.168.1.71"
local-zone: "riotgamespatcher-a.akamaihd.net.edgesuite.net" redirect
local-data: "riotgamespatcher-a.akamaihd.net.edgesuite.net 30 IN A 192.168.1.71"
local-zone: "worldwide.l3cdn.riotgames.com" redirect
local-data: "worldwide.l3cdn.riotgames.com 30 IN A 192.168.1.71"

# Configuration for rockstar
local-zone: "patches.rockstargames.com" redirect
local-data: "patches.rockstargames.com 30 IN A 192.168.1.71"

# Configuration for sony
local-zone: "gs2-ww-prod.psn.akadns.net" redirect
local-data: "gs2-ww-prod.psn.akadns.net 30 IN A 192.168.1.71"
local-zone: "gs2.sonycoment.loris-e.llnwd.net" redirect
local-data: "gs2.sonycoment.loris-e.llnwd.net 30 IN A 192.168.1.71"
local-zone: "gs2.ww.prod.dl.playstation.net" redirect
local-data: "gs2.ww.prod.dl.playstation.net 30 IN A 192.168.1.71"
local-zone: "gs2.ww.prod.dl.playstation.net.edgesuite.net" redirect
local-data: "gs2.ww.prod.dl.playstation.net.edgesuite.net 30 IN A 192.168.1.71"
local-zone: "gs-sec.ww.np.dl.playstation.net" redirect
local-data: "gs-sec.ww.np.dl.playstation.net 30 IN A 192.168.1.71"
local-zone: "playstation4.sony.akadns.net" redirect
local-data: "playstation4.sony.akadns.net 30 IN A 192.168.1.71"
local-zone: "pls.patch.station.sony.com" redirect
local-data: "pls.patch.station.sony.com 30 IN A 192.168.1.71"
local-zone: "theia.dl.playstation.net" redirect
local-data: "theia.dl.playstation.net 30 IN A 192.168.1.71"
local-zone: "tmdb.np.dl.playstation.net" redirect
local-data: "tmdb.np.dl.playstation.net 30 IN A 192.168.1.71"

# Configuration for square
local-zone: "patch-dl.ffxiv.com" redirect
local-data: "patch-dl.ffxiv.com 30 IN A 192.168.1.71"

# Configuration for teso
local-zone: "live.patcher.elderscrollsonline.com" redirect
local-data: "live.patcher.elderscrollsonline.com 30 IN A 192.168.1.71"

# Configuration for uplay
local-zone: "cdn.ubi.com" redirect
local-data: "cdn.ubi.com 30 IN A 192.168.1.71"

# Configuration for warframe
local-zone: "content.warframe.com" redirect
local-data: "content.warframe.com 30 IN A 192.168.1.71"

# Configuration for wargaming
local-zone: "dl-wot-ak.wargaming.net" redirect
local-data: "dl-wot-ak.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wot-cdx.wargaming.net" redirect
local-data: "dl-wot-cdx.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wot-gc.wargaming.net" redirect
local-data: "dl-wot-gc.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wot-se.wargaming.net" redirect
local-data: "dl-wot-se.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wowp-ak.wargaming.net" redirect
local-data: "dl-wowp-ak.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wowp-cdx.wargaming.net" redirect
local-data: "dl-wowp-cdx.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wowp-gc.wargaming.net" redirect
local-data: "dl-wowp-gc.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wowp-se.wargaming.net" redirect
local-data: "dl-wowp-se.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wows-ak.wargaming.net" redirect
local-data: "dl-wows-ak.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wows-cdx.wargaming.net" redirect
local-data: "dl-wows-cdx.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wows-gc.wargaming.net" redirect
local-data: "dl-wows-gc.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl-wows-se.wargaming.net" redirect
local-data: "dl-wows-se.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl1.wargaming.net" redirect
local-data: "dl1.wargaming.net 30 IN A 192.168.1.71"
local-zone: "dl2.wargaming.net" redirect
local-data: "dl2.wargaming.net 30 IN A 192.168.1.71"
local-zone: "update-v4r4h10x.worldofwarships.com" redirect
local-data: "update-v4r4h10x.worldofwarships.com 30 IN A 192.168.1.71"
local-zone: "wg.gcdn.co" redirect
local-data: "wg.gcdn.co 30 IN A 192.168.1.71"
local-zone: "wgus-wotasia.wargaming.net" redirect
local-data: "wgus-wotasia.wargaming.net 30 IN A 192.168.1.71"
local-zone: "wgusst-eu.wargaming.net" redirect
local-data: "wgusst-eu.wargaming.net 30 IN A 192.168.1.71"
local-zone: "wgusst-na.wargaming.net" redirect
local-data: "wgusst-na.wargaming.net 30 IN A 192.168.1.71"

# Configuration for wsus
local-zone: "dl.delivery.mp.microsoft.com" redirect
local-data: "dl.delivery.mp.microsoft.com 30 IN A 192.168.1.71"
local-zone: "do.dsp.mp.microsoft.com" redirect
local-data: "do.dsp.mp.microsoft.com 30 IN A 192.168.1.71"
local-zone: "microsoft.com.edgesuite.net" redirect
local-data: "microsoft.com.edgesuite.net 30 IN A 192.168.1.71"
local-zone: "update.microsoft.com" redirect
local-data: "update.microsoft.com 30 IN A 192.168.1.71"
local-zone: "windowsupdate.com" redirect
local-data: "windowsupdate.com 30 IN A 192.168.1.71"
local-zone: "amupdatedl.microsoft.com" redirect
local-data: "amupdatedl.microsoft.com 30 IN A 192.168.1.71"
local-zone: "amupdatedl2.microsoft.com" redirect
local-data: "amupdatedl2.microsoft.com 30 IN A 192.168.1.71"
local-zone: "amupdatedl3.microsoft.com" redirect
local-data: "amupdatedl3.microsoft.com 30 IN A 192.168.1.71"
local-zone: "amupdatedl4.microsoft.com" redirect
local-data: "amupdatedl4.microsoft.com 30 IN A 192.168.1.71"
local-zone: "amupdatedl5.microsoft.com" redirect
local-data: "amupdatedl5.microsoft.com 30 IN A 192.168.1.71"

# Configuration for xboxlive
local-zone: "xboxone.loris.llnwd.net" redirect
local-data: "xboxone.loris.llnwd.net 30 IN A 192.168.1.71"
local-zone: "assets1.xboxlive.com" redirect
local-data: "assets1.xboxlive.com 30 IN A 192.168.1.71"
local-zone: "assets1.xboxlive.com.nsatc.net" redirect
local-data: "assets1.xboxlive.com.nsatc.net 30 IN A 192.168.1.71"
local-zone: "assets2.xboxlive.com" redirect
local-data: "assets2.xboxlive.com 30 IN A 192.168.1.71"
local-zone: "d1.xboxlive.com" redirect
local-data: "d1.xboxlive.com 30 IN A 192.168.1.71"
local-zone: "dlassets.xboxlive.com" redirect
local-data: "dlassets.xboxlive.com 30 IN A 192.168.1.71"
local-zone: "xbox-mbr.xboxlive.com" redirect
local-data: "xbox-mbr.xboxlive.com 30 IN A 192.168.1.71"
local-zone: "xboxone.vo.llnwd.net" redirect
local-data: "xboxone.vo.llnwd.net 30 IN A 192.168.1.71"
local-zone: "xvcf1.xboxlive.com" redirect
local-data: "xvcf1.xboxlive.com 30 IN A 192.168.1.71"
```

### Benchmarking
- battle.net saw best performance at ~8m slice size, but still only tops out at ~`200mbps`
- steam saw best performance at 1m or 2m slice size, but threw 504 errors when slice was configured to be 2m or greater
- haven't benchmarked other services, origin was slow -- similar to battle.net

## References
- https://lancache.net/
- https://github.com/lancachenet/monolithic
- https://github.com/uklans/cache-domains
- https://hub.docker.com/r/lancachenet/monolithic