## FAQ for Wallpapers

> **Languages:** [English](./FAQ_Wallpaper) | [Español](./FAQ_Wallpaper.es)

## Adding your own wallpaper

Add your wallpapers to `~/Pictures/wallpapers` and choose them with `SUPER + W`.  
Dark and Light dynamic wallpapers are stored in `~/Pictures/wallpapers/Dynamic-Wallpapers/`.

## Slow loading of the Wallpaper Menu

Rofi must load each picture before displaying it, which can take time.  
Third-party wallpaper managers like `waypaper` or `waytrogen` pre-cache images for faster loading. To use one, install it and update the keybinds in `~/.config/hypr/UserConfigs/user_keybinds.lua`.

## Changing the Hyprlock background

To change the Hyprlock background to a specific wallpaper, set it using `SUPER + W`.

Alternatively, edit `~/.config/hypr/hyprlock.conf` and update the `path` under the `background` section. Refer to the [Hyprlock documentation](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/) for configuration details.

To make the Hyprlock background always follow your current wallpaper, update `~/.config/hypr/hyprlock.conf` and change the `path` to:  
`path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_current`

## Automatic wallpaper change

This feature is disabled by default. To enable it:
1. Edit `~/.config/hypr/lua/startup.lua`.
2. Uncomment the `WallpaperAutoChange.sh` entry (`-- exec_once(scriptsDir .. "/WallpaperAutoChange.sh " .. wallDir)`).

By default, the wallpaper changes every 30 minutes. Automatic changes refresh the Wallust colors and reload Waybar in place, so the bar follows the new palette; press `SUPER + ALT + R` if you want a full refresh anyway.
