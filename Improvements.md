# Software, Hardware, and Configs

## Shortcomings

- sonarr/radarr rename failure (especially on anime)

## Improvements

### General
- Disable intel AMT (active management technology) on all devices (part of management engine) -- does this affect ipmi feature?

### Network
- how to monitor data usage >.< -- https://customer.xfinity.com/MyServices/Internet/UsageMeter
- create alerts when there's an outage in my zip -- https://www.xfinity.com/support/status-map/
- build new firewall - custom 2u box? what sort of cpu/mobo/ram/ssd/psu/nic?
- dumb switch upgrade - what could possibly be better?
- simplify wifi? no vlan/dmz?
- surveillance cameras -- on own dmz
- IOT things -- on own dmz, no internet access

### Unraid
- How to convert or replace ssd array to BRTFS RAID 10
- How to replace parity drives
- if a docker template gets updated - auto update the config backup to this repo
- if a new config file is exported - auto update it in this repo

**Hardware:**
* upgrade power supply to SeaSonic PRIME Ultra Titanium 650W 80+ Titanium ATX Power Supply - make sure 0db fan mode can be disabled - also enough for one pcie gpu and 4x nvme ssd, 24 hdd, hba, 100gbe, uber cpu, x8 fans.
* upgrade hdds to seagate exos, wd gold, or wd/hgst enterprise (what about wd red pro or ironwolf pro in comparison?) - what capacity? downsides to hamr/smr/helium/etc...? seagates smart reporting format weird?
* upgrade ssds to x4 samsung enterprise nvme - replace cache setup with x4 nvme ssds in raid 10, samsung dct 983 (or newer replacement)
* upgrade to mellanox 50GbE or 100GbE NIC (price depending) - (validate unraid support)
* upgrade to threadripper - things to consider: no numa nodes, official ecc ram support, adequate cpu cooling, make sure enough pcie slots, ipmi, m.2 slots, amd vt-d and vt-x equivalent.
* upgrade noctua fans to equivalent sized sterox counterparts (if they release some)

### Docker
**Template config location:** boot/config/plugins/dockerMan/templates-user

**New docker apps to explore**
- [nessus unofficial](https://hub.docker.com/r/stevemcgrath/nessus_scanner)
- [jenkins](https://hub.docker.com/r/jenkins/jenkins)
- [nginx linuxserver](https://hub.docker.com/r/linuxserver/nginx)
- [nginx official](https://hub.docker.com/_/nginx)