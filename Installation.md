# TideArch Installation

## 1 iwd

### 1.1 iwctl

NOTE: if you have ethernet, skip to the next section.

open the iwd tool with:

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

exit the iwd tool with `ctrl + d`.

## 2 formatting disks