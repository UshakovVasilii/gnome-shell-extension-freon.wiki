# ![App icon](https://raw.github.com/UshakovVasilii/gnome-shell-extension-freon/master/img/freon-gpu-temperature-symbolic.png) freon

Freon is a fork of [gnome-shell-extension-sensors](https://github.com/xtranophilist/gnome-shell-extension-sensors), a GNOME Shell extension for displaying the temperatures of your CPU, storage drives, and video card, and the speed and voltage of your fans.

This extension supports GNOME Shell 3.12+ _(To check other versions, modify "shell-version" in "metadata.json")_

***

![App](https://raw.github.com/UshakovVasilii/gnome-shell-extension-freon/master/img/panel_menu.jpg)

# Preferences

![Prefs](https://raw.github.com/UshakovVasilii/gnome-shell-extension-freon/master/img/prefs-1.png)

# Installation

First install the [dependencies](Dependency).

## Installation from git

    git clone https://github.com/UshakovVasilii/gnome-shell-extension-freon.git
    cd gnome-shell-extension-freon
    mkdir -p ~/.local/share/gnome-shell/extensions
    cp -r freon@UshakovVasilii_Github.yahoo.com ~/.local/share/gnome-shell/extensions/.

restart GNOME Shell (`Alt+F2`, `r`, `Enter`) and enable the extension through gnome-tweak-tool.

## Installation from extensions.gnome.org

https://extensions.gnome.org/extension/841/freon/

## Installation from Fedora packages

``` bash
sudo dnf install gnome-shell-extension-freon
```