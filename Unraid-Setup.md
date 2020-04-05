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
**Power Supply** | SeaSonic PRIME Ultra Titanium 650W 80+ Titanium ATX Power Supply

**config steps in unraid**
- dashboard
- main -- individual disk/array settings partiy 1, 2, disk 1-x, cache
- shares
- users -- permissions
- [Settings](https://github.com/aesser11/home-lab/wiki/Unraid-Setup#settings)
- [Plugins](https://github.com/aesser11/home-lab/wiki/Plugins)
- [Docker](https://github.com/aesser11/home-lab/wiki/Docker-Apps)
- - -> (docker template config location: .\flash\config\plugins\dockerMan\templates-user) - 
- tools

### Settings
- ups, smtp notifications, turbo write, array setup, network, more