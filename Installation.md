# TideArch Installation

## 1 wifi

### 1.1 iwctl

NOTE: if you have ethernet, skip to the next section on formatting disks.

open the iwd tool:

    $ iwctl

### 1.2 connect to network

list all wifi devices (i.e. _wlan0_):

    [iwd]# device list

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

### 2.1 wiping disk

list available drives (i.e. _sda_):

    $ lsblk

open the 'cfdisk' tool with the drive that you will boot archlinux on:

    $ cfdisk /dev/drive

navigate to [delete] for each existing partition.

navigate to [write] to write changes to disk.

navigate to [quit] to quit the 'cfdisk' utility.

### 2.2 efi system partition

open the 'cfdisk' tool with the same drive as the previous step:

    $ cfdisk /dev/drive

navigate to [new] and enter 1G for partition size.

navigate to [type] and select efi system.

### 2.3 swap partition

navigate to [new] and enter 4G for partition size.

navigate to [type] and select linux swap.

### 2.4 root partition

navigate to [new] and 