
## Reboot procedure

We need to setup a dedicated staging or dev environment, where on a test-system upgrades/updates are performed first before being tried on production servers.
This testing needs to done each and every kernel/flyd version that are currently running on production servers. Only when specific kernel/flyd version 
passes the test, we can proceed with those specific production servers. Always perform dry-run on staging or dev environment and verify everything is fine.

A good reboot procedure depends on the fact, there is reliable recovery mechanism is in-place to address failures. We should be quickly and automatically restore/revert
back to previously working state in case of boot issues/failure. 

	- Typically update are applied to a) Bootloader b) Kernel c) Root FS d) System applications. 	
	- Reduce current rootfs size from 1TB to <=100GB. New partition layout should be created and mount others like /opt, /srv etc at appropriate location.
	  Smaller rootfs partition will help to run filesystem check, faster snapshot etc.
	  
## Pre-Reboot Steps

*	 Backup critical data
* 	 Backup rootFS file permissions (getfacl -R /), kernel config, kernel modules etc	
* 	 Find appropriate time and schedule planned (depending on system-load on specific day/time eg: Sunday 18:00) reboot for each server. 
* 	 Examine whether CRIU (https://criu.org/) can be used to checkpoint process to disk which can be resumed after reboot.
* 	 Create rootfs snapshot (snap1) before and (snap2)after upgrade/updates. Run fsck on snap2 and verify it doesn't have any FS errors.
* 	 Setup Grub2 fallback mechanism (https://www.gnu.org/software/grub/manual/legacy/Booting-fallback-systems.html) so that any kernel update can be automatically reverted back in case of boot failure.
* 	 Explore A/B layout design like SteamOS. Where two copy of rootfs is maintained and updates applied to inactive rootfs. During next reboot, rootfs with latest  update will be used to boot, in case of failure, it will revert back to previous rootfs. Recovery is pretty straight forward but little complex to implement. (I was part of Valve/Collabora team which worked on seamless system upgrade for Steam-Deck which uses Arch + BTRFS)
* 	 If we need live migration for specific users, then we can use Firecracker snapshot API+ CRIU for live migration. I came across this fosdem talk https://archive.fosdem.org/2023/schedule/event/firecracer/ which uses OpenJDK with Firecrackers snapshot feature  https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md#snapshot-api 
   

## Reboot
* Stop any specific process  if necessary. Giving them time to save their data.
* Perform reboot   

## Post-Reboot Check
* Verify status using `server-check` script.
* If needed update `server-check` to compare backed-up FS permission,kernel config,kernel modules with currently running version.

## Recovery
* If its kernel update, most likely Grub2 fallback mechanism will automatically resolve boot issues.
* A/B design partition with two rootfs. BTRFS/ZFS can be helpful in implementing this with minimal effort because it supports features like CoW, Snapshot and Subvolume.
	  https://blog.elastocloud.org/2022/11/btrfs-seed-devices-for-ab-system-updates.html
	  
### Other interesting tech that can be explored are:
* Modify disk image using https://www.libguestfs.org/guestfish.1.html
* Expose device as raw block device using NDB https://github.com/NetworkBlockDevice/nbd/tree/master
