## 1 wifi

### 1.1 impala

open the `impala` application:

    impala

### 1.2 connect to wifi network

switch to network pane with `tab`.

connect to a wifi network.

enter the wifi network password.

### 1.3 exit

exit the `impala` application with `ctrl + q`.

### 1.4 test wifi network

ping a website to test the wifi network:

    ping -c 3 ping.archlinux.org

## 2 packages

### 2.1 aur helper

clone into repository of aur helper (i.e. _paru_):

    git clone https://aur.archlinux.org/aur-helper.git

change directory into aur-helper:

    cd aur-helper

make aur-helper package:

    makepkg -fsri

change directory into home:

    cd

### 2.2 chaotic aur

download `chaotic-aur` key:

    sudo pacman-key --recv-key 3056513887B78AEB --keyserver keyserver.ubuntu.com

locally sign `chaotic-aur` key:

    sudo pacman-key --lsign-key 3056513887B78AEB

install `chaotic-aur` keyring and mirrorlist:

```
sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst' 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'
```

edit the `/etc/pacman.conf` file:

    sudo nano /etc/pacman.conf

add the following lines:

```
[multilib]
Include = /etc/pacman.d/mirrorlist

[chaotic-aur]
Include = /etc/pacman.d/chaotic-mirrorlist
```

### 2.3 base

use aur helper to install `pacsea` and `mango`:

    aur-helper -Syyu pacsea-bin mangowm

use `pacman` package manager to install terminal, nerd font, and xwayland:

    sudo pacman -S terminal font xorg-xwayland

## 3 preliminary configuration

### 3.2 font

create `fontconfig` directory:

    mkdir -p ~/.config/fontconfig

open font configuration file:

    nano ~/.config/fontconfig/fonts.conf

edit font configuration file:

```
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
    <alias>
        <family>serif</family>
        <prefer><family>font</family></prefer>
    </alias>
    <alias>
        <family>sans-serif</family>
        <prefer><family>font</family></prefer>
    </alias>
    <alias>
        <family>monospace</family>
        <prefer><family>font</family></prefer>
    </alias>
</fontconfig>
```

exit text editor.

rebuild font cache:

    fc-cache -fv

### 3.3 mangowm

create `mango` directory:

    mkdir -p ~/.config/mango

copy default configuration file:

    cp /etc/mango/config.conf ~/.config/mango/config.conf

open mango configuration file:

    nano ~/.config/mango/config.conf

edit mango configuration file.

### 3.5 reboot

reboot the device:

    sudo reboot

## 4 more configuration

### 4.1 packages

use `pacsea` tool:

    pacsea

install packages referring to `pkglist.md`.

use the `uv` tool:

    uv tool install package

install packages referring to `pkglist.md`.

### 4.2 environment variables

set default text editor:

    set -Ux EDITOR text-editor

set default visual editor:

    set -Ux VISUAL text-editor

remove fish greeting:

    set -Ux fish_greeting

set default fish cursor:

    set -Ux fish_cursor_default line blink

add additional path for uv:

    fish_add_path -P ~/.local/bin

set starship configuration path:

    set -Ux STARSHIP_CONFIG ~/.config/starship/config.toml

### 4.3 alias

define configuration aliases (i.e. _cmango_):

    alias alias='command'

save the alias:

    funcsave alias

define file list alias:

    alias ls='eza -al --icons=always --group-directories-first'

save the alias:

    funcsave ls

### 4.4 user directories

update default directories:

    xdg-user-dirs-update

### 4.5 shell

open shell configuration file:

    text-editor ~/.config/fish/config.fish

edit shell configuration file:

    starship init fish | source

### 4.6 terminal

open terminal configuration file:

    text-editor ~/.config/terminal/configuration_file

edit terminal configuration file.

### 4.7 prompt

create `starship` directory:

    mkdir -p ~/.config/starship

open starship configuration file:

    text-editor ~/.config/starship/config.toml

edit starship configuration file.

### 4.8 app launcher

create `otter-launcher` and `fsel` directories.

    mkdir -p ~/.config/otter-launcher ~/.config/fsel

open otter-launcher configuration file:

    text-editor ~/.config/otter-launcher/config.toml

edit otter-launcher configuration file.

open fsel configuration file:

    text-editor ~/.config/fsel/config.toml

edit fsel configuration file.

### 4.9 file manager

configure file manager:

    file-manager

delete unused files if needed (i.e. _.bashrc_).

### 4.10 browser

configure browser:

    browser

install tabby cat extension.

install stylus extension for further configuration.