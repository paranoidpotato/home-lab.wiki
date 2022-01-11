## Unraid Settings
- Main Disk Assignments
![main-disk-assignments](https://user-images.githubusercontent.com/9578875/131881839-fa594583-dde5-415d-a0a0-45967931107c.png)
- [Plugins](https://github.com/aesser11/home-lab/wiki/Plugins)

## Issues
- sata ssd write caching fix
  - edit /boot/config/go file to enable write caching for SSDs --> `hdparm -W 1 /dev/sdb /dev/sdc`
