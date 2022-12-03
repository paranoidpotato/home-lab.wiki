# How to bypass network requirements
* `shift` + `f10`
* `OOBE\BYPASSNRO`

# See existing manual step documentation here (need migration to this wiki):
* https://github.com/aesser11/windows-reimage-script/wiki/Manual-Steps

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
3. install windows
* OOB setup
4. install drivers
### Optional
5. install applications
6. update windows
7. configure windows
- rename pc
- disable Windows Privacy Permissions settings manually
- download 3rd party software
- uninstall built in trash apps
- set file explorer to this pc, view hidden files, view file extensions
- set time zone
- disable sticky keys
- set comms attenuation
- disable mouse acceleration
- set power profile
- move taskbar to left
- default browser
- review default apps
- unpin default groups from start menu
- unpin default items from taskbar
- modify windows features (enable sandbox and windows subsystem for linux, then get ubuntu from the app store)
- install xbox accessories app for wireless controllers
- settings -> display -> enable hardware accelerated gpu scheduling
- settings -> display -> enable variable refresh rate
- settings -> display -> enable optimizations for windowed games
### App Configuration
- disable GeForce Experience game optimization (install bundled w/ nvidia drivers)
- disable GeForce Experience in-game overlay
- disable discord in-game overlay
- disable apps from running at boot
- 7zip: change file type associations, reduce context menus to `extract files...` and `add to archive...`
***

### How to get the Windows N media pack update (for "N" versions of windows)
- On Windows 10 N: Select the Start button, then select Settings > Apps > Apps and Features > Optional features > Add a feature. Find the Media Feature Pack in the list of available optional features.
- On Windows 11 N: Select the Start button, then select Settings > Apps > Optional features. Select View features next to Add an optional feature, and then select the Media Feature Pack in the list of available optional features.