# Overview

Install drivers, and wine per the documentation below (pulled from Lutris docs).

Then install Lutris, and Steam. 

For any games that won't work -- install qemu-kvm with looking glass (docs coming for these)

#### Install Drivers
* https://github.com/lutris/docs/blob/master/InstallingDrivers.md#ubuntu
#### Install Wine
* https://github.com/lutris/docs/blob/master/WineDependencies.md#ubuntulinux-mintubuntu-derivatives
#### Install Lutris
* https://lutris.net/downloads/

---

# 1. Install Drivers
## Ubuntu

### Nvidia:

To get the latest Nvidia drivers it is necessary to add the [Proprietary GPU Drivers PPA](https://launchpad.net/~graphics-drivers/+archive/ubuntu/ppa):

    sudo add-apt-repository ppa:graphics-drivers/ppa

Enable 32 bit architecture (if you haven't already):

    sudo dpkg --add-architecture i386 

Update to refresh packages:

    sudo apt update

_**Warning**: Please ensure your graphics card is supported by the 465 driver before installing._
_For a list of supported GPUs click here: https://www.nvidia.com/Download/driverResults.aspx/163238/en-us

Install the 465 driver:

    sudo apt install nvidia-driver-465

Install support for Vulkan API (will be functional only if you have a [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)):

    sudo apt install libvulkan1 libvulkan1:i386

Reboot to apply changes.

### AMD / Intel:

Add [kisak-mesa PPA](https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa): 

    sudo add-apt-repository ppa:kisak/kisak-mesa

Enable 32 bit architecture (if you haven't already):

    sudo dpkg --add-architecture i386 

Upgrade your system:

    sudo apt update && sudo apt upgrade

Install support for 32-bit games:

    sudo apt install libgl1-mesa-dri:i386

Install support for Vulkan API (will be functional only if you have a [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)):    

    sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386


Reboot to apply changes.

_Note: Only Ubuntu 18.04 and higher is supported for AMD and Intel graphics._

_Note for Intel integrated graphics users: Only Skylake, Kaby Lake, and Coffee Lake offer full Vulkan support. Broadwell, Haswell and Ivy Bridge only offer partial support, which may not work with a lot of games. Sandy Bridge and older lack any Vulkan support whatsoever._

# 2. Install Wine
Although Lutris provides and uses its own Wine builds, we still recommend you install all of Wine's dependencies to ensure a working experience. The easiest way to get them is to install Wine system-wide through your package manager.

The version of Wine installed should not matter, it is not even required for Wine to be present as long as all dependencies are satisfied. Although, Lutris will display a warning message if it cannot detect an existing installation of Wine.

# Distribution-specific instructions

Below are a list of commands specific to your distribution. Please, follow them before asking for support.

## Ubuntu/Linux Mint/Ubuntu derivatives

Enable 32 bit architecture (if you haven't already): 

    sudo dpkg --add-architecture i386 

Download and add the repository key:

    wget -nc https://dl.winehq.org/wine-builds/winehq.key
    sudo apt-key add winehq.key

Add the repository:

|For this version: | Use this command:          
|------------------|--------------------------------
|Ubuntu 21.04      | sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ hirsute main'
|Ubuntu 20.10      | sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ groovy main'
|Ubuntu 20.04      | sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ focal main'
|Ubuntu 19.10      | sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ eoan main'
|Ubuntu 19.04      | sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ disco main'
|Ubuntu 18.10      | sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ cosmic main'
|Ubuntu 18.04<br>Linux Mint 19.x | sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'

**Only for Ubuntu 18.04:**
Add SDL2 Backports PPA (for Faudio package):

    sudo add-apt-repository ppa:cybermax-dexter/sdl2-backport

Update packages:

    sudo apt-get update
    sudo apt-get upgrade
    
Install Wine

    sudo apt-get install --install-recommends winehq-staging

If you receive this error: `The following packages have unmet dependencies`, execute following command instead:

    sudo apt-get install --install-recommends winehq-staging wine-staging wine-staging-i386 wine-staging-amd64

For compatibility reasons, install these additional libraries:

```
sudo apt-get install libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386 libxml2:i386 libasound2-plugins:i386 \
libsdl2-2.0-0:i386 libfreetype6:i386 libdbus-1-3:i386 libsqlite3-0:i386
```

These libraries may be used by games, launchers, or applications. E.g. Origin, Battle.net, Uplay etc. It's good practice to install these in addition to Wine.


# 3. Install Lutris
    sudo add-apt-repository ppa:lutris-team/lutris
    sudo apt update
    sudo apt install lutris

---
# Other Considerations
* install steam and enable steamplay in settings (this enables proton)
* install qemu-kvm
  * install looking glass