## Rofi Launcher

> **Languages:** [English](./FAQ_Rofi) | [Español](./FAQ_Rofi.es)

## Default Rofi theme is messed up by Rofi Theme Selector

Edit `~/.config/rofi/config.rasi` and delete the last line.  
For example, delete a line like: `@theme "/usr/share/rofi/themes/xxxx.rasi"`

## Rofi not getting auto focus or other issues

Ensure you have `rofi-wayland` installed instead of the X11 version.  
[Rofi-Wayland Repository](https://github.com/lbonn/rofi)

Rofi-Wayland is compatible with X11 as well. Check the "Known Issues" section in the Distro-Hyprland install scripts for removal and installation instructions.

## Flatpak apps not showing in Rofi

Try logging out and back in. If the issue persists, [this comment](https://github.com/LinuxBeginnings/Debian-Hyprland/issues/72#issuecomment-2118682548) might help.
