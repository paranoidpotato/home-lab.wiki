### hardware to get
* Intel DC SSDs:
  * half height half length pcie - 3700, 3608, 4600

### Unraid Config
- Dashboard - n/a
- Main Disk Assignments
![main-disk-assignments](https://user-images.githubusercontent.com/9578875/78508245-db5fdf00-774a-11ea-8f81-65f7740767f2.PNG)
![main-disk-assignments](https://user-images.githubusercontent.com/9578875/107438731-9fc63c00-6af6-11eb-939f-2e53da36e7e8.PNG)
- - **Individual Disk Settings** 
- - Parity (temps) [config-img-here]()
- - Disk x (temps, utilization threshold) [config-img-here]()
- - Cache (temps, utilization threshold) [config-img-here]()
- - Flash (share only to hackerman rw hidden, enable uefi boot) [config-img-here]()
- Shares [config-img-here]()
- Users (no share permissions for svc accounts, hackerman rw to all)
- [Settings](https://github.com/aesser11/home-lab/wiki/Unraid-Setup#settings)
- [Plugins](https://github.com/aesser11/home-lab/wiki/Plugins)
- Docker ![config-img-here]()
- Tools ![config-img-here]()

#### CUSTOM 
- edit /boot/config/go file to enable write caching for SSDs --> `hdparm -W 1 /dev/sdb /dev/sdc`

### Settings
**System Settings**
- CPU Pinning ![config-img-here]()
- Date and Time ![config-img-here]()
- Disk Settings (note reconstruct turbo write) ![config-img-here]()
- Docker ![config-img-here]()
- Identification ![config-img-here]()
- Management Access ![config-img-here]()
- Network Settings ![config-img-here]()
- Global Share Settings ![config-img-here]()
- UPS Settings ![config-img-here]()
- VM Manager ![config-img-here]()
- 
**Network Services**
- AFP ![config-img-here]()
- NFS ![config-img-here]()
- SMB ![config-img-here]()
- FTP Server ![config-img-here]()
- Syslog Server ![config-img-here]()
- 
**User Preferences**
- Confirmations ![config-img-here]()
- Display Settings ![config-img-here]()
- Notification Settings ![config-img-here]()
- Scheduler ![config-img-here]()

**User Utilities**
- n/a
