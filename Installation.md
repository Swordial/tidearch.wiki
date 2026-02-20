# TideArch Installation

## 1 wifi

### 1.1 iwctl

open the iwd tool:

    # iwctl

### 1.2 list devices

list all wifi devices (i.e. _wlan0_):

    [iwd]# device list

### 1.3 connect to wifi network

scan for wifi networks:

    [iwd]# station name scan

list all available networks:

    [iwd]# station name get-networks

connect to a wifi network:

    [iwd]# station name connect network

enter the wifi network password.

### 1.3 exit 

exit the iwd tool with `ctrl + d`.

## 2 partition disk

### 2.1 wipe disk

list available drives (i.e. _sda_):

    # lsblk

open the `cfdisk` tool with the drive that you will boot archlinux on:

    # cfdisk /dev/drive

navigate to [delete] for each existing partition.

### 2.2 write changes

navigate to [write] to write changes to disk.

navigate to [quit] to exit the `cfdisk` utility.

### 2.3 efi system partition

open the `cfdisk` tool with the same drive as the previous step:

    # cfdisk /dev/drive

navigate to [new] and enter 1G for partition size.

navigate to [type] and select efi system.

### 2.4 swap partition

navigate to [new] and enter 4G for partition size.

navigate to [type] and select linux swap.

### 2.5 root partition

navigate to [new] and use remaining disk space with `return` for partition size.

### 2.6 write changes

navigate to [write] to write changes to disk.

navigate to [quit] to exit the 'cfdisk' utility.

## 3 format partitions

### 3.1 root partition

create an `ext4` filesystem on the root partition:

    # mkfs.ext4 /dev/root_partition

### 3.2 swap partition

initialize the swapspace on the swap partition:

    # mkswap /dev/swap_partition

### 3.3 efi system partition

create an 'fat32' filesystem on the efi system partition:

    # mkfs.fat -F 32 /dev/efi_system_partition

## 4 mount filesystems

### 4.1 root partition

mount the root partition to `/mnt`:

    # mount /dev/root_partition /mnt

### 4.2 efi system partition

mount the efi system partition to `/mnt/boot/efi`:

    # mount --mkdir /dev/efi_system_partition /mnt/boot/efi

### 4.3 swap partition

enable the swapspace:

    # swapon /dev/swap_partition

## 5 pacstrap

### 5.1 install archlinux system

install linux kernel, firmware, and text editor:

    # pacstrap -K /mnt base base-devel linux linux-firmware sof-firmware grub efibootmgr networkmanager nano

## 6 configure system

### 6.1 genfstab

write genfstab to `/mnt/etc/fstab`:

    # genfstab -U /mnt >> /mnt/etc/fstab

### 6.2 chroot

change root into `/mnt`:

    # arch-chroot /mnt

### 6.3 time

set the timezone:

    # ln -sf /usr/share/