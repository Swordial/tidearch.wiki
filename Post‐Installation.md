## 1 wifi

### 1.1 impala

open the `impala` application:

    impala

### 1.2 connect to wifi network

switch to network pane with `tab`.

connect to a wifi network.

enter the wifi network password.

### 1.3 exit

exit the `impala` application with `esc`.

### 1.4 test wifi network

ping a website to test the wifi network:

    ping ping.archlinux.org

stop the command with `ctrl + c`.

## 2 packages

### 2.1 aur helper

clone into repository of aur helper (i.e. `paru`):

    git clone https://aur.archlinux.org/aur-helper.git

change directory into aur-helper:

    cd aur-helper

make aur-helper package:

    makepkg -fsri

change directory into root:

    cd

### 2.2 chaotic aur

download `chaotic-aur` key:

    pacman-key --recv-key 3056513887B78AEB --keyserver keyserver.ubuntu.com

locally sign `chaotic-aur` key:

    pacman-key --lsign-key 3056513887B78AEB

install `chaotic-aur` keyring and mirrorlist:

```
pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst' 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'
```

edit `/etc/pacman.conf`:

```
[chaotic-aur]
Include = /etc/pacman.d/chaotic-mirrorlist
```

### 2.3 pkgit

clone into repository of `pkgit`:

    git clone https://github.com/dacctal/pkgit

change director into `pkgit`:

    cd pkgit

run the install script:

    ./install-system.sh

### 2.4 pmux

use `pkgit` to install `pmux` package manager:

    pkgit add https://github.com/Mjoyufull/pmux

install `pmux`:

    pkgit install pmux

### 2.4 installation

use the `pmux` package manager:

    pmux

install packages referring to `pkglist.md`.

## 3 preliminary configuration

### 3.1 text editor

configure text editor:

    text-editor

exit text editor.

edit text editor environment variable:

    export EDITOR=text-editor

edit visual editor environment variable:

    export VISUAL=text-editor

### 3.2 font

create `fontconfig` directory:

    mkdir -p ~/.config/fontconfig

open font configuration file:

    ox ~/.config/fontconfig/fonts.conf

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

### 3.3 user directories

update default directories:

    xdg-user-dirs-update

### 3.4 change shell

list available shells:

    chsh -l

change current shell:

    chsh -s /usr/bin/shell

### 3.5 remove packages

remove extra packages:

    sudo pacman -Rns package

### 3.6 reboot

reboot the device:

    sudo reboot

## 4 more configuration

### 4.1 starship

open starship configuration file:

    text-editor ~/.config/starship.toml

edit starship configuration file:

```
"$schema" = 'https://starship.rs/config-schema.json'
add_newline = true
[character]
success_symbol = '[➜](bold green)' 
[package]
disabled = true
```

### 4.2 shell

open shell configuration file:

    text-editor ~/.config/shell/configuration_file

edit shell configuration file:

    starship init fish | source

### 4.3 terminal

open terminal configuration file:

    text-editor ~/.config/terminal/configuration_file

edit terminal configuration file.

### 4.4 file manager

configure file manager:

    file-manager

delete unused files if needed.

### 4.5 browser

configure browser:

    browser

## 4.6 reboot

reboot the device:

    reboot