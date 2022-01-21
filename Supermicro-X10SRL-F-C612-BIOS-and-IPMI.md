## IPMI Settings
after bmc reset change the following located in configuration tab (uncheck all 3 preserve options to update cleanly)

* Date and Time
* Network
* Users (update pwd)
* Fan Mode

## BIOS Settings
(uncheck all 3 preserve options to update cleanly)
* main
  * set date/time
* advanced
  * advanced power management configuration
    * power technology - `energy efficient` if `custom` refer to below settings (fyi pretty sure c-states are causing stability issues with v3.4 bios, many linux threads indicate to disable c-states)
    * energy performance tuning - `disable`
    * energy performance bias setting - `performance`
    * energy efficient turbo - `disable`
    * cpu p state control
      * eist (p-states) - `enable`
      * turbo mode - `enable`
      * p-state coordination - `hw_all`
    * cpu hwpm state control
      * enable cpu hwpm - `hwpm native mode`
      * enable cpu autonomous cstate - `disable`
    * cpu c state control
      * package c state limit - `C6 (Retention) state`
      * cpu c3 report - `disable`
      * c6 report - `enable`
      * enhanced halt state (c1e) - `enable`
    * cpu t state control
      * acpi t-states - `enable`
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

## Using ipmitool with linux to fix fan thresholds on bios/ipmi update

https://github.com/ipmitool/ipmitool

`sudo apt-get install automake gcc git libreadline-dev libssl-dev libtool make wget`

`sudo apt-get install musl-dev`

`./bootstrap && ./configure && make && sudo make install`

`./configure`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor list all | grep FAN`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor thresh FAN1 lower 100 200 300`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor thresh FAN2 lower 100 200 300`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor thresh FAN3 lower 100 200 300`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor thresh FAN4 lower 100 200 300`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor thresh FAN5 lower 100 200 300`

`ipmitool -I lan -U ADMIN -H 192.168.1.70 sensor thresh FANA lower 100 200 300`

# YOU MUST PERFORM A COLD BOOT FOR IPMI TO RE-INITIALIZE!

## IPMI key reverse engineering
* https://peterkleissner.com/2018/05/27/reverse-engineering-supermicro-ipmi/

can also use this script
``` bash
#!/bin/bash
read -p "IPMI MAC: " macaddr
echo -n $macaddr | xxd -r -p | openssl dgst -sha1 -mac HMAC -macopt hexkey:8544E3B47ECA58F9583043F8 | awk '{print $2}' | cut -c 1-24 | sed 's/./&-/4;s/./&-/9;s/./&-/14;s/./&-/19;s/./&-/24;'
```

## IPMI SSH commands 
* update fan thresholds (might be outdated)
```
FAN1: /system1/sensors1/sensor017
FAN2: /system1/sensors1/sensor018
FAN3: /system1/sensors1/sensor019
FAN4: /system1/sensors1/sensor020
FAN5: /system1/sensors1/sensor021
FANA: /system1/sensors1/sensor022
```
`cd /system1/sensors1/`
`show sensor017

`cd sensor017` -- not sure about this one

`set [-options] [target] <property name => <value>` -- help for the **show** command but can't use set on fan sensors


## references: 
https://www.supermicro.com/manuals/other/IPMI_Users_Guide.pdf

https://www.dinotools.de/en/2020/01/21/use-supermicros-ipmi-and-ssh-to-power-on-a-server/

https://calvin.me/quick-how-to-decrease-ipmi-fan-threshold

https://forums.servethehome.com/index.php?resources/supermicro-x9-x10-x11-fan-speed-control.20/