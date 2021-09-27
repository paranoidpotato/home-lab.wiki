## WiFi setup/settings to change
* set ssid and password
* wifi transmit power max
* band steering enabled
* enable auto ai tuning for channels and stuff

## Switch setup/settings to change
* make sure ports are set to run in dumb mode for now?
* any config for sfp28 port?

## Other setup/settings to change
* netmask to lan cidr block
* disable dhcp server or remove domain name if set automatically
* auto controller updates? (docker should take care of this)
* auto firmware updates

# How To
## adopt access point
* ssh into access point use command `set-default` to reset AP to be ready for adoption

## remove items from an old controller (if they weren't abandoned from that controller)


## references
* https://help.ui.com/hc/en-us/articles/205143490-UniFi-How-to-Reset-Devices-to-Factory-Defaults#3
