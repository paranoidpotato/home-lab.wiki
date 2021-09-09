## Setup steps here
- startup with docker template

- `/wireguard/wg0.conf` -> change `Endpoint` to any of the following: (the list is generated in the logs on startup)
```
[info] ca-toronto.privacy.network
[info] ca-montreal.privacy.network
[info] ca-vancouver.privacy.network
[info] ca-ontario.privacy.network
```

- copy `/rtorrent/config/rtorrent.rc` (disable dht/pex, enable 1mbps up cap, set dirs, enable watch)

- torrents are located in /conf/torrents?

### References
- https://github.com/binhex/arch-rtorrentvpn