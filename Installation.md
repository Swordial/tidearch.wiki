## 1 wifi

### 1.1 iwctl

open the `iwd` tool:

    iwctl

### 1.2 list devices

list all wifi devices (i.e. _wlan0_):

    device list

### 1.3 connect to wifi network

scan for wifi networks:

    station name scan

list all available networks:

    station name get-networks

connect to a wifi network:

    station name connect network

enter the wifi network password.

### 1.4 exit 

exit the `iwd` tool with `ctrl + d`.

### 1.5 test wifi network

ping a website to test the wifi network:

    ping -c 3 ping.archlinux.org

## 2 partition disk

### 2.1 wipe disk

list all available drives (i.e. _sda_):

    lsblk

open the `cfdisk` tool with the drive that you will boot archlinux on:

    cfdisk /dev/drive

navigate to `gpt` if prompted for partition table type.

navigate to `[delete]` for each existing partition.

### 2.2 write changes

navigate to `[write]` to write changes to disk.

navigate to `[quit]` to exit the `cfdisk` utility.

### 2.3 efi system partition

open the `cfdisk` tool with the same drive as the previous step:

    cfdisk /dev/drive

navigate to `[new]` and enter 1G for partition size.

navigate to `[type]` and select efi system.

### 2.4 swap partition

navigate to `[new]` and enter 4G for partition size.

navigate to `[type]` and select linux swap.

### 2.5 root partition

navigate to `[new]` and use remaining disk space with `return` for partition size.

### 2.6 write changes

navigate to `[write]` to write changes to disk.

navigate to `[quit]` to exit the `cfdisk` utility.

## 3 format partitions

### 3.1 root partition

create an `ext4` filesystem on the root partition:

    mkfs.ext4 /dev/root_partition

### 3.2 swap partition

initialize the swapspace on the swap partition:

    mkswap /dev/swap_partition

### 3.3 efi system partition

create an `fat32` filesystem on the efi system partition:

    mkfs.fat -F 32 /dev/efi_system_partition

## 4 mount filesystems

### 4.1 root partition

mount the root partition to `/mnt`:

    mount /dev/root_partition /mnt

### 4.2 efi system partition

mount the efi system partition to `/mnt/boot/efi`:

    mount --mkdir /dev/efi_system_partition /mnt/boot/efi

### 4.3 swap partition

enable the swapspace:

    swapon /dev/swap_partition

## 5 build system

### 5.1 install archlinux

install linux kernel, headers, firmware, boot manager, `pacman` utilities, wifi, bluetooth, audio, display manager, git, text editor, and drivers (i.e. _nvidia-open-dkms_):

```
pacstrap -K /mnt base base-devel linux linux-headers linux-zen linux-zen-headers linux-firmware sof-firmware grub efibootmgr pacman-contrib reflector impala dhcpcd bluetui bluez bluez-utils pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber wiremix mpd ly fish git nano lua rust go clang ruby nim zig perl r driver driver-utils
```

## 6 configure system

### 6.1 genfstab

write genfstab to `/mnt/etc/fstab`:

    genfstab -U /mnt >> /mnt/etc/fstab

### 6.2 chroot

change root into `/mnt`:

    arch-chroot /mnt

### 6.3 time

list all available timezones:

    timedatectl list-timezones

set the timezone:

    ln -sf /usr/share/zoneinfo/Area/Location /etc/localtime

syncronize system clock:

    hwclock --systohc

## 7 localization

### 7.1 edit system locale

edit the `/etc/locale.gen` file to set your locale:

    nano /etc/locale.gen

uncomment line with your locale (i.e. _en_US.UTF-8_).

generate system locale:

    locale-gen

### 7.2 configure locale

edit the `/etc/locale.conf` file:

    echo 'LANG=locale' >> /etc/locale.conf

### 7.3 configure console keyboard layout

edit the `/etc/vconsole.conf` file:

    echo 'KEYMAP=keymap' >> /etc/vconsole.conf

## 8 profile

### 8.1 hostname

edit the `/etc/hostname` file:

    echo 'hostname' >> /etc/hostname

### 8.2 root password

set a root password:

    passwd

### 8.3 user

add a user:

    useradd -m -G wheel -s /usr/bin/fish user

### 8.4 user password

set a user password:

    passwd user

### 8.5 sudo permissions

edit the `/etc/sudoers` file to add wheel group:

    EDITOR=nano visudo

uncomment line with `%wheel ALL=(ALL:ALL) ALL`.

### 8.6 test permissions

substitute user in for root:

    su user

update archlinux packages:

    sudo pacman -Syu

exit the substitute user with `ctrl + d`.

## 9 startup services

### 9.1 enable services

enable `iwd` network manager:

    systemctl enable iwd

enable `dhcp` client:

    systemctl enable dhcpcd

enable bluetooth:

    systemctl enable bluetooth

enable `ly` display manager:

    systemctl enable ly@tty2

enable `timesyncd`:

    systemctl enable systemd-timesyncd

enable `mpd` daemon:

    systemctl enable mpd

enable `pipewire` audio service:

    systemctl --user enable pipewire

enable `pipewire-pulse` compatibility layer:

    systemctl --user enable pipewire-pulse

enable `wireplumber` session manager:

    systemctl --user enable wireplumber

## 10 grub

### 10.1 install grub

install grub bootloader:

    grub-install

### 10.2 configure grub

create the `/boot/grub/grub.cfg` file:

    grub-mkconfig -o /boot/grub/grub.cfg

exit the `/mnt` root with `ctrl + d`.

## 11 final steps

### 11.1 unmount partitions

unmount all partitions:

    umount -R /mnt

### 11.2 reboot

reboot the device:

    reboot

