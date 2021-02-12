### Note: Default size is `128M` 

### resize log partition
`mount -o remount,size=384m /var/log`

### how to see what is using all of the log size
`du -sm /var/log/*`