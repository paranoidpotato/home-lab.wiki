#### Settings
* main
  * set date/time
* advanced
  * sata configuration
    * ssd ports as ssd
  * pci bus settings
    * all modes to efi
    * disable network stack
* security
  * disable CSM (validate that this doesn't break anything, shouldn't bc unraid is set to boot in uefi mode)
* boot
  * boot mode select = uefi
  * reorder boot menu to only include flash drive (1) and application (2) boot order

### fixing fan controller thresholds
* 