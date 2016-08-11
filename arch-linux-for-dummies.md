Welcome to arch linux for dummies. I hope this tutorial can help new folks (like me) getting things working.

**Note:** _This tutorial is based on [Arch Linux Beginners' Guide](https://wiki.archlinux.org/index.php/beginners'_guide). But I will try to make things easier for you dummies._

# Arch

A basic installation with all `base` packages should take less than 800 MB of disk space. The last arch linux version can be downloaded at [archlinux.org/download](https://www.archlinux.org/download/) (BitTorrent download recommended).
The image can be burned to a CD, mounted as an ISO file, or be directly written to a USB stick using a utility like `dd` ([Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) on Windows). If arch is been installed in a virtual machine (like [VirtualBox](https://www.virtualbox.org/)), just create your disc, and start it from the `ISO` file. The ISO image supports both 32bit and 64bit systems.

After booting into the installation media, you will be automatically logged in as the _root_ user and presented with a `zsh` shell prompt. For modifying or creating configuration files, `nano` will be used. Fell free to use `vim` in case you have experience with it.

### UEFI mode
This tutorial will consider that you have a [UEFI](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface) motherboard with UEFI mode enabled. To verify you are booted in UEFI mode, check that the following directory is populated:
```
$ ls /sys/firmware/efi/efivars
```
**Note:** _If arch is been installed in a VM, remember to change the motherboard settings to support UEFI/efivars._

### Preparation

Make sure your internet connection is working (it probably should):
```
$ ping google.com
```
If no connection is available, see [Network configuration](https://wiki.archlinux.org/index.php/Network_configuration).

Make sure your system clock is accurate:
```
$ timedatectl set-ntp true
$ timedatectl status
```

## Partitioning

This section is based on [Partitioning](https://wiki.archlinux.org/index.php/Partitioning), [GPT](https://wiki.archlinux.org/index.php/GUID_Partition_Table), [GNU Parted](https://wiki.archlinux.org/index.php/GNU_Parted), [EFI](https://wiki.archlinux.org/index.php/EFI_System_Partition) and [Swap](https://wiki.archlinux.org/index.php/Swap).
Identify the devices where the new system will be installed:
```
$ lsblk
```
**!Note:** _In this section, the "sd**xy**" notation will be used, where **x** represents device and **y** represents partition (eg. sd**a1**, sd**a2**, sd**b1**, etc...)._


