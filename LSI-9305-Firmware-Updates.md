Extract the archive from that download link to a location on your Windows system. In the extracted folder are sub-folders called Firmware, sas3flash_win_x64_rel and sasbios_rel. Copy the SAS9305_24i_IT_P.bin, sas3flash.exe and mptsas3.rom files from each folder respectively to another folder, eg. create a folder on c:\ called Flash and copy those 3 files into it. The BIOS is optional - I don't bother flashing the BIOS as it's just one more delay during bootup. Change directory in the command prompt session to the folder containing those files, eg. cd c:\Flash if you used the name and location I suggested.

1. Validate that the sas3flash tool can see your 9305-24i with the command: `.\sas3flash.exe -listall`. If no adapters are found, you'll need to figure that out 1st.
1. Use the command: `.\sas3flash.exe -o -listsasadd` to retrieve the SAS adapter address, similar to a MAC address on a NIC. Record the SAS address for future reference.
1. Erase the existing flash firmware, BIOS and SAS address with the command: `.\sas3flash.exe –o –e 6`
1. Flash the IT firmware with the command: `.\sas3flash.exe -o -f SAS9305_24i_IT_P.bin`
1. Optional: Flash the BIOS with the command: `.\sas3flash.exe -b mptsas3.rom`
1. Re-program the SAS Address with the command: `.\sas3flash.exe –o –sasadd` `<sasaddress>` where <sasaddress> is the value you recorded in step 2.
   1. I get an unrecognized character error
1. Re-check the 9305-24i to make sure it was updated by using the same command used in step 1. You should see the new firmware listed.

## References
- latest firmware link for 9305-24i as of `2024-08-16` - https://docs.broadcom.com/docs/9305_24i_Pkg_P16.12_IT_FW_BIOS_for_MSDOS_Windows.zip
- https://forums.unraid.net/topic/122026-lsi-9305-24i-firmware-update-unraid-692/