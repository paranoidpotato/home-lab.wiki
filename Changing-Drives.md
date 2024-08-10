## Replacing a failed Data Drive
* https://docs.unraid.net/legacy/FAQ/replacing-a-data-drive/
1. Stop the array
1. Unassign the old drive if still assigned (to unassign, set it to `No Device`)
1. Power down
1. [ Optional ] Pull the old drive (you may want to leave it installed for Preclearing or testing)
1. Install the new drive
1. Power on
1. Assign the new drive in the slot of the old drive
1. Go to the `Main` → `Array` Operation section
1. Put a check in the Yes, I'm sure checkbox (next to the information indicating the drive will be rebuilt), and click the `Start` button
1. The rebuild will begin, with hefty disk activity on all drives, lots of writes on the new drive and lots of reads on all other drives 

## Re-enabling a disabled disk
1. Stop the array
1. Unassign the disk from the slot
1. Start the array in maintenance mode
1. Stop the array again
1. Reassign the drive to the same slot. 

This will trigger a Data-Rebuild

The idea is to start the array temporarily with the drive "missing" so it changes from "disabled" to "emulated" status, then to stop it and "replace" the drive to get it back to "active" status.


## Removing a drive from the array aka shrink array
* [#the-remove-drives-then-rebuild-parity-method](https://docs.unraid.net/legacy/FAQ/shrink-array/#the-remove-drives-then-rebuild-parity-method)
* [#the-clear-drive-then-remove-drive-method](https://docs.unraid.net/legacy/FAQ/shrink-array/#the-clear-drive-then-remove-drive-method)

## Replacing a parity drive
* https://wiki.unraid.net/The_parity_swap_procedure

## Replacing Multiple Data Drives with a Single Larger Drive
* https://wiki.unraid.net/index.php/Replacing_Multiple_Data_Drives_with_a_Single_Larger_Drive

## Replace A Cache Drive
* https://wiki.unraid.net/Replace_A_Cache_Drive
