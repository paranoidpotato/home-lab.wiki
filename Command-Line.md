## Power down cleanly
shutdown `powerdown`
restart `powerdown -r`

## clear/reset network config
delete /boot/config/network.cfg and restart

## restart networking daemon
`/etc/rc.d/rc.inet1 restart`

or

`/etc/rc.d/rc.inetd restart`
## Check/update the current active bonded interfaces
#### check
`cat /sys/class/net/bond0/bonding/active_slave`
#### update to eth0
`echo eth0 > /sys/class/net/bond0/bonding/active_slave`