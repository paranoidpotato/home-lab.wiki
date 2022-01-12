# Intel BIOS Settings
* xmp
* disable asus armory crate

## remove power/duration limits
#### Extreme tweaker\external digi+ power control
  * cpu current capability -> max

#### Extreme tweaker\internal cpu power management
  * Long duration package power limit -> max
  * Package power time window -> max
  * Short duration package power limit -> max

#### Extreme tweaker
  * cpu core/cache current limit max -> max

## other settings
* Enable vtd
* Enable vmx
* Primary display pcie
* Disable igpu
* Q-led to show cpu temp
* Fan config
* Disable USB power delivery in soft sleep s5 state
* Enable fast boot and set to 1 sec post delay
* Disable network stack (pxe boot)
* Set pch pcie_3 slot to x4 mode
* Disable csm
* Enable secure boot
* Enable 4g decoding and enable resizable bar (on pcie 4.0 and newer platforms)


## Others 
* xmp2 and maximums memory enhancement level 1 (lvl 1 for compatibility lvl 2 for overclocking), verify with spd settings - I set it to auto
