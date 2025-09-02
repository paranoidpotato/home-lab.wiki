## Setting Up A New Machine (Windows)
1. Enable Wake On LAN (aka whatever Asus called it)
1. Install OpenSSH Server - Settings -> System -> Optional features -> Search and add `OpenSSH Server` - [Windows Guide](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-11)
   1. Configure NIC to "Private network"
   1. Enable OpenSSH Server service to start automatically
   1. Setup OpenSSH public key and save on config file

# --- extras --- 
1. Set a computer name 
1. and DHCP Reservation in pfSense

## References
- https://github.com/kentonv/lanparty