# Order of operations
### Essential
1. prep flash drive [Create Windows 11 Installation Media](https://www.microsoft.com/software-download/windows11)
1. update bios
1. configure bios
   * enable XMP II (AMD EXPO aka AMP or DOCP)
   * disable or enforce power limits
   * disable armory crate
   * set ASUS leds to normal when on and stealth when off
   * configure fans
   * disable csm
   * enable secure boot 
   * set post timeout to 1s
   * disable network pxe boot
   * enable virtualization (vtd and vmx)
   * enable resizable bar (aka amd SAM)
   * enable intel GNA (ai coprocessor)
   * disable onboard graphics (if desired)

4. install windows/OS
   * Disconnect from the network
   * Create a local account
   * How to bypass network requirements
     * `shift` + `f10`
     * `OOBE\BYPASSNRO`
   * Run through OOBE
5. install drivers
6. configure windows
   1. see config steps here -> https://github.com/aesser11/home-lab/wiki/Windows

## Random Fixes
### How to get the Windows N media pack update (for "N" versions of windows)
- On Windows 10 N: Select the Start button, then select Settings > Apps > Apps and Features > Optional features > Add a feature. Find the Media Feature Pack in the list of available optional features.
- On Windows 11 N: Select the Start button, then select Settings > Apps > Optional features. Select View features next to Add an optional feature, and then select the Media Feature Pack in the list of available optional features.