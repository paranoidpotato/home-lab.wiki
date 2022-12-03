# Order of operations
### Essential
1. prep flash drive [Create Windows 11 Installation Media](https://www.microsoft.com/software-download/windows11)
1. update bios
1. configure bios
   * enable xmp II (aka amd AMP or DOCP)
   * disable or enforce power limits
   * disable armory crate
   * configure fans
   * disable csm
   * enable secure boot 
   * set post timeout to 1s
   * disable network pxe boot
   * enable virtualization
   * enable resizable bar (aka amd SAM)
   * enable intel GNA (ai coprocessor)
4. install windows
   * How to bypass network requirements
   1. `shift` + `f10`
   1. `OOBE\BYPASSNRO`
5. install drivers
## Optional
6. install applications (essential only)
7. update windows
8. configure windows
   1. see config steps here -> https://github.com/aesser11/windows-reimage-script/wiki/Manual-Steps

## Random FIxes
### How to get the Windows N media pack update (for "N" versions of windows)
- On Windows 10 N: Select the Start button, then select Settings > Apps > Apps and Features > Optional features > Add a feature. Find the Media Feature Pack in the list of available optional features.
- On Windows 11 N: Select the Start button, then select Settings > Apps > Optional features. Select View features next to Add an optional feature, and then select the Media Feature Pack in the list of available optional features.