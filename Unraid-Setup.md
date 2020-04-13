### Server Hardware List
[PCPartPicker List](https://pcpartpicker.com/user/Stiev0Kniev0/saved/B96HBm)
Type|Item
:----|:----
**CPU** | Intel Xeon E5-2650L V4 1.7 GHz 14-Core Processor
**CPU Cooler** | Noctua NH-U9DXi4 CPU Cooler
**Motherboard** | SuperMicro X10SRL-F LGA2011-3 Motherboard
**Memory** | Micron 32GB (4x8GB) DDR4-2400 ECC Registered Memory
**Storage** | LSI 9305-24i SAS HBA
**Storage** | SanDisk 16GB Ultra Fit USB 3.1 Flash Drive
**Storage** | x2 Seagate IronWolf NAS 960GB 2.5" Solid State Drive
**Storage** | x8 Western Digital Red 3TB 3.5" 5400RPM Internal Hard Drive
**Case**| SuperMicro 846A 4U Rack Mount Chassis
**Power Supply** | EVGA SuperNOVA G2 550W 80+ Gold ATX Power Supply

* upgrade power supply to SeaSonic PRIME Ultra Titanium 650W 80+ Titanium ATX Power Supply - make sure 0db fan mode can be disabled - also enough for one pcie gpu and 4x nvme ssd, 24 hdd, hba, 100gbe, uber cpu, x8 fans.
* upgrade hdds to seagate exos, wd gold, or wd/hgst enterprise (what about wd red pro or ironwolf pro in comparison?) - what capacity? downsides to hamr/smr/helium/etc...? seagates smart reporting format weird?
* upgrade ssds to x4 samsung enterprise nvme - replace cache setup with x4 nvme ssds in raid 10, samsung dct 983 (or newer replacement)
* upgrade to mellanox 50GbE or 100GbE NIC (price depending) - (validate unraid support)
* upgrade to threadripper - things to consider: no numa nodes, official ecc ram support, adequate cpu cooling, make sure enough pcie slots, ipmi, m.2 slots, amd vt-d and vt-x equivalent.
* upgrade noctua fans to equivalent sized sterox counterparts (if they release some)

### Unraid Config
- Dashboard - n/a
- Main Disk Assignments
![main-disk-assignments](https://user-images.githubusercontent.com/9578875/78508245-db5fdf00-774a-11ea-8f81-65f7740767f2.PNG)
- - **Individual Disk Settings** 
- - Parity (temps) [config-img-here]()
- - Disk x (temps, utilization threshold) [config-img-here]()
- - Cache (temps, utilization threshold) [config-img-here]()
- - Flash (share only to hackerman rw hidden, enable uefi boot) [config-img-here]()
- Shares [config-img-here]()
- Users (no share permissions for svc accounts, hackerman rw to all)
- [Settings](https://github.com/aesser11/home-lab/wiki/Unraid-Setup#settings)
- [Plugins](https://github.com/aesser11/home-lab/wiki/Plugins)
- Docker ![config-img-here]()
- Tools ![config-img-here]()

### Settings
**System Settings**
- CPU Pinning ![config-img-here]()
- Date and Time ![config-img-here]()
- Disk Settings (note reconstruct turbo write) ![config-img-here]()
- Docker ![config-img-here]()
- Identification ![config-img-here]()
- Management Access ![config-img-here]()
- Network Settings ![config-img-here]()
- Global Share Settings ![config-img-here]()
- UPS Settings ![config-img-here]()
- VM Manager ![config-img-here]()
- 
**Network Services**
- AFP ![config-img-here]()
- NFS ![config-img-here]()
- SMB ![config-img-here]()
- FTP Server ![config-img-here]()
- Syslog Server ![config-img-here]()
- 
**User Preferences**
- Confirmations ![config-img-here]()
- Display Settings ![config-img-here]()
- Notification Settings ![config-img-here]()
- Scheduler ![config-img-here]()

**User Utilities**
- n/a
