## Setup steps here
- settings to change
- config location

### Nuances: 
- 504 connection resets when slice size was configured to be greater than 2m on steam
```
civ
[steam] 192.168.1.188 / - - - [01/Sep/2021:21:50:51 -0500] "GET /depot/8931/chunk/0ce23b67c7cbc5b99ee78484c0597eee7515c790 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache4-atl1.steamcontent.com" "-"
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:47:44 -0500] "GET /depot/8931/chunk/33d81ac1d2da07a0e04047e99dc1bae2813a0287 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache3-atl1.steamcontent.com" "-"
bastion
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:01:32 -0500] "GET /depot/107101/chunk/73384c3f86db31332bcbddffef4a67f3fd250d09 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache3-sea1.steamcontent.com" "-"
star wars squadrons
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:08:12 -0500] "GET /depot/1222731/chunk/f4a415cb85d431ed3729df67f7a3db073a006d78 HTTP/1.1" 504 192 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache2-iad1.steamcontent.com" "-"

normal cache entry - star wars squadrons
[steam] 192.168.1.188 / - - - [01/Sep/2021:22:07:59 -0500] "GET /depot/1222731/chunk/1d1453eb7488b9b6561c258f87d7eb51c48ad181 HTTP/1.1" 200 1059232 "-" "Valve/Steam HTTP Client 1.0" "MISS" "cache25-iad1.steamcontent.com" "-"

```
- battle.net saw best performance at ~8m slice size

## References
- https://lancache.net/
- https://github.com/lancachenet/monolithic
- https://github.com/uklans/cache-domains
- https://hub.docker.com/r/lancachenet/monolithic