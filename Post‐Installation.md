## 1 wifi

### 1.1 nmtui

open the `nmtui` application:

    nmtui

### 1.2 connect to wifi network

select `activate a connection`.

connect to a wifi network.

enter the wifi network password.

### 1.3 exit

navigate to `quit` to exit the `nmtui` application.

### 1.4 test wifi network

ping a website to test the wifi network:

    ping ping.archlinux.org

stop the command with `ctrl + c`.

## 2 packages

### 2.1 pacman packages

install extra packages with the `pacman` tool:

    sudo pacman -S package

refer to `pkglist.md` and `expkglist.md` for more information.

### 2.2 install aur helper

clone into repository:

    git clone https://aur.archlinux.org/aur-helper.git

change directory into aur-helper:

    cd aur-helper

make aur-helper package:

    makepkg -fsri

change directory into root:

    cd

### 2.3 aur packages

install extra packages with the aur-helper tool from aur:

    aur-helper -S package

refer to `pkglist.md` and `expkglist.md` for more information.

### 2.4 uv packages

install extra packages with the `uv` tool from pypi:

    uv tool install package

refer to `pkglist.md` and `expkglist.md` for more information.

### 2.5 curl packages

install extra packages with the `curl` tool:

    curl -sS url | sh

refer to `pkglist.md` and `expkglist.md` for more information.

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