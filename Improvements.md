# Software, Hardware, and Configs

## Shortcomings

- sonarr/radarr rename failure (especially on anime)

## Improvements

### General
- Disable intel AMT (active management technology) on all devices (part of management engine)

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

### Docker
**Template config location:** boot/config/plugins/dockerMan/templates-user

**New docker apps to explore**
- [nessus unofficial](https://hub.docker.com/r/stevemcgrath/nessus_scanner)
- [jenkins](https://hub.docker.com/r/jenkins/jenkins)
- [nginx linuxserver](https://hub.docker.com/r/linuxserver/nginx)
- [nginx official](https://hub.docker.com/_/nginx)