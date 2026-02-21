# TideArch Configuration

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

```
# sudo pacman -S shell terminal application-launcher clipboard-manager color-picker email-client fetch-tool file-manager gamma-tool graphics-driver keyboard-tester notification-daemon output-configuration-tool power-menu screen-lock-tool screen-mirror screen-recording-tool screen-sharing-tool screenshot-tool wallpaper-manager web-browser widget-bar
```

### 2.2 install yay

clone into `yay` repository:

    # git clone https://aur.archlinux.org/yay.git

change directory into `yay` folder:

    # cd yay

make `yay` package:

    # makepkg -si

change directory into root:

    # cd

### 2.3 aur packages

install extra packages with the `yay` tool from aur:

```
# yay -S package
```

## 3 change shell

### chsh

list all available shells:

    # chsh -l

change shell with `chsh` (i.e. _fish_):

    # chsh -s /bin/shell

## file management