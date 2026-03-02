## Known Issues and Fixes

## SDDM Wallpaper Setting

If you have issues setting the SDDM background:
- **Fixed in v2.3.11.** Refer to this [commit](https://github.com/LinuxBeginnings/Hyprland-Dots/commit/4f20f0630fb41bcf53a6801d01c94e39593cce08).

## Waybar Cava

- Tooltips on Waybar may be hidden when Cava is running.
- Cava currently only plays on a single monitor.

## Cava Error

If you encounter a Cava error where colors do not load correctly:

<img align="center" width="50%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Errors/cava.png" /> 

To fix this, assign static colors instead of dynamic ones in `~/.config/cava/config`:

```ini
gradient_color_1 = '#0a0702'
gradient_color_2 = '#925E30'
gradient_color_3 = '#907253'
gradient_color_4 = '#9D8B6E'
gradient_color_5 = '#cdc9c3'
gradient_color_6 = '#6F887C'
gradient_color_7 = '#9D8B6E'
gradient_color_8 = '#cdc9c3'
```

Additionally, modify these files:
1. `~/.config/hypr/scripts/Refresh.sh` and `~/.config/hypr/scripts/RefreshNoWaybar.sh`: Comment out or remove the Cava sections.
2. `~/.config/wallust/wallust.toml`: Under the templates section, comment out or delete the Cava lines.
