# TideArch Post-Installation

## 1 wifi

### 1.1 nmtui

open the `nmtui` application:

    # nmtui

### 1.2 connect to wifi network

select `activate a connection`.

connect to a wifi network.

enter the wifi network password.

### 1.3 exit

navigate to `quit` to exit the `nmtui` application.

### 1.4 test wifi network

ping a website to test the wifi network:

    # ping ping.archlinux.org

stop the command with `ctrl + c`.

## 2 packages

### 2.1 pacman packages

install extra packages with the `pacman` tool:

    # sudo pacman -S package

### 2.2 install yay

clone into `yay` repository:

    # git clone https://aur.archlinux.org/yay.git

change directory into `yay`:

    # cd yay

make `yay` package:

    # makepkg -si

change directory into root:

    # cd

### 2.3 aur packages

install extra packages with the `yay` tool from aur:

    # yay -S package

## 3 change shell

### 3.1 chsh

list all available shells:

    # chsh -l

change shell with `chsh` (i.e. _fish_):

    # chsh -s /bin/shell

## 4 text editor

### 4.1 configuration

start configuration process:

    # text-editor

exit the text editor with `ctrl + q`.

### 4.2 set default editor

change default text editor:

    # export EDITOR=text-editor

change default visual editor:

    # export VISUAL=text-editor

## 5 file management

### 5.1 default directories

generate directories under home directory:

    # xdg-user-dirs-update

### 5.2 compositor configuration

create configuration directory for window manager:

    # mkdir -p ~/.config/compositor

copy default configuration:

    # cp /etc/compositor/configuration_file ~/.config/compositor/configuration_file

edit configuration file:

    # text-editor ~/.config/compositor/configuration_file

### 5.3 font configuration

create configuration directory for font:

    # mkdir -p ~/.config/fontconfig

edit configuration file:

    # text-editor ~/.config/fontconfig/fonts.conf

create font info cache:

    # fc-cache -fv

### 5.4 remove packages

remove unnecessary packages:

    # sudo pacman -Rns xdg-user-dirs nano

## 6 final steps

### 6.1 reboot

reboot the device:

    # sudo reboot
