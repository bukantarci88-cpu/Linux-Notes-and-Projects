# Linux Lab 10. Manage Local Storage: Essentials

### **Lab 10.1 Creating Partitions and Filesystems**

STEP 1. Open a terminal window. 

STEP 2. Use the su command to switch to the root user.

STEP 3. Execute the ls /dev/sd* command to see the current hard disk devices. There should be a /dev/sda hard disk and two partitions: /dev/sda1 and /dev/sda2.

`lsblk -o NAME,SIZE,TYPE,MOUNTPOINT`

STEP 4. Execute the shutdown now command to power off the operating system.

`systemctl poweroff`

STEP 5. In the Oracle VM VirtualBox Manager program, right-click the CENTOS 7 - for class VM and then click Settings, as shown in the following graphic:

STEP 6. Click Storage and then click the Controller: SATA section to highlight that section. Then click the small add icon, as shown in the following graphic:

STEP 7. Click Add Hard Disk and then click Create New Disk in the dialog box that appears.

STEP 8. In the first Create Virtual Hard Disk dialog box, click the Next button to accept the default option, VDI.

STEP 9. In the second Create Virtual Hard Disk dialog box, click the circle next to Fixed Size and then click the Next button.

STEP 10. In the third Create Virtual Hard Disk dialog box, change the size from the default of 8GB to 100MB and then click the Create button.

STEP 11. Click the OK button to close the Settings dialog box. You should now have another hard disk for practicing partitioning.

STEP 12. Double-click the CENTOS 7 - for class VM to start the virtual machine.

STEP 13. After the boot process completes, log in as the student user.

STEP 14. Open a terminal window.

STEP 15. Use the su command to switch to the root user. 

STEP 16. Execute the ls /dev/sd* command to see the new hard disk device. The new device is the /dev/sdb file.

`ls -la /dev/nvme* /dev/vd* /dev/xvd* /dev/mmcblk* /dev/dm-* 2>/dev/null`

STEP 17. Execute the correct fdisk command to display the partition table of /dev/sda 
(which should display two partitions).

```bash
[root@burak ~]# fdisk -l
Disk /dev/nvme0n1: 1.86 TiB, 2048408248320 bytes, 4000797360 sectors
Disk model: SPCC M.2 PCIe SSD
Units: sectors of 1 * 512 = 512 bytes
```

STEP 18. Execute the correct fdisk command to display the partition table of /dev/sdb
(one of which should be empty).

`fdisk -l /dev/sdb`

STEP 19. Use the fdisk command to create a new primary partition on the /dev/sdb device. The size of this new partition should be 25MB.

`fdisk /dev/sdb`

STEP 20. Create an ext4 filesystem on the /dev/sdb1 partition.

`mkfs.ext4 /dev/sdb1`

STEP 21. Make a directory named /repo and mount the /dev/sdb1 partition under this directory.

`mkdir -p /repo && mount /dev/sdb1 /repo`

### **Lab 10.2 Mounting Filesystems at Boot**

Scenario: You now have a new partition (/dev/sdb1) with an ext4 filesystem mounted under /repo. Configure the system so this partition will automatically be mounted during the boot process. Use the following parameters:

Assign the label repo to the filesystem. Use the label, not the device name, to perform the mount.

For mount options, do not allow SUID programs on this filesystem.

For FSCK check, use the value 1.

For dump level, use the value 0.

Configure the system for this automatic mount and then test the mount before rebooting the system.

1. Label the `ext4` Filesystem. `e2label /dev/sdb1 repo`
2. Add the Entry to /etc/fstabcp. `/etc/fstab /etc/fstab.bak`
3. Test the `/etc/fstab` Configuration Before Rebooting.  

`mkdir -p /repo
umount /repo
mount -a`

1. Verify Persistence & Safety `systemctl daemon-reload`

### **Lab 10.3 Managing Swap Devices**

Scenario: Create two new swap devices. One swap device should be a 50MB file named /var/swapfile. The second swap device should be a swap partition (/dev/sdb2) that is 50MB in size. These swap devices should be automatically enabled during each
boot process. (Use the UUID of the partition for this.)

1. Create and Enable the 50 MB Swap File (`/var/swapfile`)

```bash
dd if=/dev/zero of=/var/swapfile bs=1M count=50
chmod 600 /var/swapfile
mkswap /var/swapfile
swapon /var/swapfile
```

2. Create and Enable the 50 MB Swap Partition (`/dev/sdb2`)

```bash
fdisk /dev/sdb
# Inside fdisk:
#   n       -> new partition
#   p       -> primary (or follow existing scheme)
#   2       -> partition number 2
#   <Enter> -> default first sector
#   +50M    -> 50 MB size
#   t       -> change partition type
#   2       -> partition 2
#   82      -> Linux swap / Solaris (or select Linux swap in GPT/fdisk menu)
#   w       -> write changes and exit
```

Inform the kernel if needed (`partprobe /dev/sdb`), format as swap, and activate it:

```bash
mkswap /dev/sdb2
swapon /dev/sdb2
#Look up the partition's UUID:
blkid /dev/sdb2
# or:
ls -l /dev/disk/by-uuid/

```

3. Persist Both Swap Devices in `/etc/fstab`

```bash
#Back up /etc/fstab first:
cp /etc/fstab /etc/fstab.bak
#replace <UUID-OF-SDB2> with the actual UUID from blkid
/var/swapfile                    none    swap    sw      0  0
UUID=<UUID-OF-SDB2>              none    swap    sw      0  0

```

4. Verify Active Swap & Boot Persistence

```bash
swapon --show
cat /proc/swaps
#Test fstab swap handling
systemctl daemon-reload
swapoff /var/swapfile /dev/sdb2
swapon -a
swapon --show
```
