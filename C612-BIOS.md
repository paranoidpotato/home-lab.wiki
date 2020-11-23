## Settings
* main
  * set date/time
* advanced
  * sata configuration
    * disable hot plug (could cause issues with OS defaulting to write_caching)
    * ssd ports as ssd
  * pci bus settings
    * all modes to efi
    * disable network stack
* security
  * disable CSM (validate that this doesn't break anything, shouldn't bc unraid is set to boot in uefi mode)
* boot
  * boot mode select = uefi
  * reorder boot menu to only include flash drive (1) and application (2) boot order

## IPMI
### fixing fan controller thresholds
* ssh into ipmi box
* update fan thresholds

#### references: 
https://calvin.me/quick-how-to-decrease-ipmi-fan-threshold