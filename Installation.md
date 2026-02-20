# TideArch Installation

## 1 iwd

### 1.1 iwctl

NOTE: If you have ethernet, skip to the next section.

Open the iwd tool with:

    $ iwctl

### 1.2 connect to network

List all wifi devices:

    [iwd]# device list

Scan for wifi networks:

    [iwd]# station <i>name</i> scan

List all available networks:

    [iwd]# station _name_ get-networks

Connect to a wifi network:

    [iwd]# station _name_ connect _network_

Enter the wifi network password.

Exit the iwd tool with 'Ctrl + D'.