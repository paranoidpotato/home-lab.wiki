### Settings to change
1. Create virtual IP in pfsense for the .11 network - [GUIDE](https://pon.wiki/guides/accessing-the-ont/#source-nat)
1. Configure ONT settings 
   1. PON Serial Number (ONT ID) `NOKA...` (found on the BGW)
   1. Equipment ID | `iONT320505X`
   1. Hardware Version | `BGW320-505_2.2`
   1. Sync Circuit Pack Version | `check`
   1. Software Version A | `<current version from AT&T BGW device page 6.34.7`
   1. Software Version B | `<current version from AT&T BGW device page 6.34.7`
   1. MIB File | `/etc/mibs/prx300_1U.ini`
   1. ISP Fixes tab -> enable Fix VLANs 

### How to flip over network from AT&T BGW320-505 to XGS PON stick
1. Unplug the AT&T BGW from the pfSense WAN port
1. Release dhcp lease in pfSense - https://192.168.1.1/status_interfaces.php
1. Spoof the BGW MAC address on the WAN interface - https://192.168.1.1/interfaces.php?if=wan
1. plug the fiber into the ONT and the ONT into the pfsense WAN port


### Verify ONT connectivity and authentication 
1. https://pon.wiki/guides/masquerade-as-the-att-inc-bgw320-500-505-with-the-was-110/#verify-ont-connectivity
1. https://pon.wiki/guides/masquerade-as-the-att-inc-bgw320-500-505-with-the-was-110/#validate-olt-authentication


## References: 
- https://exen.sh/products/x-onu-sfpp-was-110-alternative
- https://pon.wiki/xgs-pon/ont/potron-technology/x-onu-sfpp/
- https://pon.wiki/guides/accessing-the-ont/
- https://pon.wiki/guides/masquerade-as-the-att-inc-bgw320-500-505-with-the-was-110/
- https://pon.wiki/guides/troubleshoot-connectivity-issues-with-the-was-110-or-x-onu-sfpp/