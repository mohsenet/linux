### [1] Expand Ubuntu Disk Space in VMware Workstation

```bash

# Unmount Filesystems and Disable Swap
# Unmount all mounted partitions on /dev/sda
sudo umount /dev/sda1
sudo umount /dev/sda2
sudo umount /dev/sda3
# Disable swap (if it’s using /dev/sda)
sudo swapoff -a
# Verify that nothing is mounted
lsblk

# Proceed with fdisk
# Delete and Recreate the Partition
sudo fdisk /dev/sda
    d  # Press d and then 3 to delete /dev/sda3
    n  # Press n to create a new partition
       # Do you want to remove the signature? [Y]es/[N]o:  N
    w  # Write the changes in fdisk by pressing w

sudo reboot

# Resize the Filesystem
sudo resize2fs /dev/sda3

# Verify the Changes
df -h
```

---

### [2] Expand Disk capacity in VMWare (Recommended)

`In VMWare:`

`Ctl + d` -> `Hard Disk` -> `Expand ...` -> increase disk capacity

in during Ubuntu loading, `press escape`.

in the apear list select `Advance option for Ubuntu`

in the next list select `recovery mode`

in the recovery menu select `root`

in the terminal type following command:

for `` partition: Standard ext4 partition
```bash
sudo apt install cloud-guest-utils
sudo growpart /dev/sda 2
```

```bash
lsblk
df -hT /
```

Expand Ubuntu filesystem from 147 GB to 246 GB
```bash
mount -o remount,rw /
resize2fs /dev/sda2
df -hT /
```

```bash
sync
reboot
```
