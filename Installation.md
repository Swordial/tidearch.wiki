# TideArch Installation

## 1 wifi

### 1.1 iwctl

NOTE: if you have ethernet, skip to the next section on formatting disks.

open the iwd tool:

    $ iwctl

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

## 2 formatting disks

### 2.1 wipe disk

list available drives (i.e. _sda_):

    $ lsblk

open the 'cfdisk' tool with the drive that you will boot archlinux on:

    $ cfdisk /dev/drive

navigate to [delete] for each existing partition.

### 2.2 write changes

navigate to [write] to write changes to disk.

navigate to [quit] to exit the 'cfdisk' utility.

### 2.3 efi system partition

open the 'cfdisk' tool with the same drive as the previous step:

    $ cfdisk /dev/drive

navigate to [new] and enter 1G for partition size.

navigate to [type] and select efi system.

### 2.4 swap partition

navigate to [new] and enter 4G for partition size.

navigate to [type] and select linux swap.

### 2.5 root partition

navigate to [new] and use remaining disk space with 'return' for partition size.

### 2.6 write changes

navigate to [write] to write changes to disk.

navigate to [quit] to exit the 'cfdisk' utility.