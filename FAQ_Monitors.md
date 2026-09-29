<!--toc:start-->
- [Monitors and Display Configuration](#monitors-and-display-configuration)
  - [Adjusting Monitor Resolution, Refresh Rate, etc](#adjusting-monitor-resolution-refresh-rate-etc)
  - [Monitor Config Syntax](#monitor-config-syntax)
    - [Special values](#special-values)
    - [Disabling a monitor](#disabling-a-monitor)
    - [Catch-all for unknown monitors](#catch-all-for-unknown-monitors)
  - [Multi-Monitor Setup](#multi-monitor-setup)
  - [Fractional Scaling (HiDPI)](#fractional-scaling-hidpi)
    - [HiDPI recommended workflow](#hidpi-recommended-workflow)
  - [Monitor Rotation](#monitor-rotation)
  - [Extra Arguments](#extra-arguments)
  - [Assigning Workspaces to Monitors](#assigning-workspaces-to-monitors)
  - [Saving Monitor Profiles](#saving-monitor-profiles)
  - [Closed-Lid Laptops May Wake Display After Settings or Wallpaper Changes](#closed-lid-laptops-may-wake-display-after-settings-or-wallpaper-changes)
  - [Laptop Brightness Control May Need Driver-Specific Tweaks](#laptop-brightness-control-may-need-driver-specific-tweaks)
<!--toc:end-->

## Monitors and Display Configuration

> **Languages:** [English](./FAQ_Monitors) | [Español](./FAQ_Monitors.es)

> [!NOTE]
> This page covers common monitor configuration questions for KooL's Hyprland Dots.  
> For the full official reference, see the [Hyprland Wiki — Monitors](https://wiki.hypr.land/Configuring/Monitors/).

### Adjusting Monitor Resolution, Refresh Rate, etc

You can manually edit `~/.config/hypr/UserConfigs/monitors.lua` or use `nwg-displays`.  
Launch `nwg-displays` via the Rofi Menu (`SUPER + D`) or via the KooL Settings Menu (`SUPER + SHIFT + E`).

### Monitor Config Syntax

The general format for a monitor entry is:

```lua
hl.monitor({
    output = "name",
    mode = "resolution",
    position = "position",
    scale = "scale",
})
```

A common single-monitor example:

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@144",
    position = "0x0",
    scale = "1",
})
```

This sets `DP-1` to 1920×1080 at 144 Hz, positioned at the top-left corner, with a scale of 1 (unscaled).

To list all available monitors (including inactive ones), run:

```bash
hyprctl monitors all
```

#### Special values

| Value | Description |
|---|---|
| `preferred` | Use the monitor's preferred resolution and refresh rate |
| `highres` | Use the highest available resolution |
| `highrr` | Use the highest available refresh rate |
| `maxwidth` | Use the widest available resolution |
| `auto` | Automatically assign position (places monitor to the right of existing ones) |
| `auto-left`, `auto-right`, `auto-up`, `auto-down` | Auto-position relative to other monitors |
| `auto` (scale) | Let Hyprland pick a scale based on PPI |

Example using special values:

```lua
hl.monitor({
    output = "DP-1",
    mode = "preferred",
    position = "auto",
    scale = "1",
})
```

#### Disabling a monitor

```lua
hl.monitor({
    output = "HDMI-A-1",
    disabled = true,
})
```

> [!NOTE]
> This removes the monitor from the layout entirely, moving all windows elsewhere.  
> To just turn off the display (screensaver-style), use the `dpms` dispatcher instead.

#### Catch-all for unknown monitors

```lua
hl.monitor({
    output = "",
    mode = "preferred",
    position = "auto",
    scale = "1",
})
```

This ensures any newly connected monitor gets a sane default instead of being ignored.

### Multi-Monitor Setup

For a dual-monitor setup side by side (DP-1 on the left, HDMI-A-1 on the right):

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@144",
    position = "0x0",
    scale = "1",
})

hl.monitor({
    output = "HDMI-A-1",
    mode = "1920x1080@60",
    position = "1920x0",
    scale = "1",
})
```

The position `1920x0` places the second monitor immediately to the right of the first.  
Positions are in **logical pixels** (i.e. after scaling is applied).

For a vertical stack (DP-1 on top, HDMI-A-1 below):

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@144",
    position = "0x0",
    scale = "1",
})

hl.monitor({
    output = "HDMI-A-1",
    mode = "1920x1080@60",
    position = "0x1080",
    scale = "1",
})
```

> [!TIP]
> Use `nwg-displays` (`SUPER + D` → search for it, or `SUPER + SHIFT + E` → Monitor Profiles) to set up multi-monitor layouts graphically. It writes directly to `~/.config/hypr/UserConfigs/monitors.lua`.

### Fractional Scaling (HiDPI)

Set the `scale` value. Common values:

```lua
-- 2× scaling (HiDPI, e.g. 4K display at effective 1080p)
hl.monitor({ output = "DP-1", mode = "3840x2160@60", position = "0x0", scale = "2" })

-- 1.5× scaling
hl.monitor({ output = "DP-1", mode = "2560x1440@144", position = "0x0", scale = "1.5" })

-- 1.25× scaling
hl.monitor({ output = "HDMI-A-1", mode = "1920x1080@60", position = "0x0", scale = "1.25" })
```

> [!WARNING]
> Fractional scaling (non-integer values like 1.25, 1.5) may cause blurry XWayland apps.  
> Hyprland uses `xwayland:force_zero_scaling` to mitigate this — see `~/.config/hypr/UserConfigs/user_settings.lua`.

#### HiDPI recommended workflow

1. Set `scale` in `UserConfigs/monitors.lua` to your preferred value (e.g. `1.5` or `2`)
2. Adjust GTK font size/DPI with `nwg-look`
3. Tune font scaling in the **Font** tab of `nwg-look`
4. For Qt apps, use `qt5ct` / `qt6ct` and `Kvantum`
5. Adjust Waybar font sizes in `~/.config/hypr/waybar/style/`
6. For Kitty, edit `~/.config/kitty/kitty.conf`

### Monitor Rotation

Use the `transform` field:

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@60",
    position = "0x0",
    scale = "1",
    transform = "1",
})
```

| Value | Rotation |
|---|---|
| `0` | Normal (no rotation) |
| `1` | 90° clockwise |
| `2` | 180° |
| `3` | 270° clockwise (90° counter-clockwise) |
| `4` | Flipped |
| `5` | Flipped + 90° |
| `6` | Flipped + 180° |
| `7` | Flipped + 270° |

### Extra Arguments

Extra arguments are additional fields in the same table:

```lua
hl.monitor({
    output = "name",
    mode = "resolution",
    position = "position",
    scale = "scale",
    -- keyword = value, ...
})
```

Common extra fields:

| Field | Example | Description |
|---|---|---|
| `mirror` | `mirror = "DP-1"` | Mirror another monitor onto this one |
| `vrr` | `vrr = "1"` | Enable Variable Refresh Rate (FreeSync / G-Sync) |
| `bitdepth` | `bitdepth = "10"` | Enable 10-bit color |
| `transform` | `transform = "1"` | Rotate the monitor |

Example combining multiple fields:

```lua
hl.monitor({
    output = "DP-1",
    mode = "2560x1440@165",
    position = "0x0",
    scale = "1.5",
    bitdepth = "10",
})
```

> [!NOTE]
> For advanced extra args (color management, ICC profiles, HDR, `monitorv2` syntax, etc.), see the [official wiki](https://wiki.hypr.land/Configuring/Monitors/).

### Assigning Workspaces to Monitors

Use `hl.workspace_rule({...})` entries in `~/.config/hypr/UserConfigs/workspaces.lua`:

```lua
hl.workspace_rule({ workspace = "1", monitor = "DP-1" })
hl.workspace_rule({ workspace = "2", monitor = "DP-1" })
hl.workspace_rule({ workspace = "3", monitor = "HDMI-A-1" })
hl.workspace_rule({ workspace = "4", monitor = "HDMI-A-1" })
```

### Saving Monitor Profiles

After you have adjusted your monitors, copy `~/.config/hypr/UserConfigs/monitors.lua` into  
`~/.config/hypr/Monitor_Profiles/` and name it as you wish.  
Reload profiles via the KooL Settings Menu (`SUPER + SHIFT + E`) → **Monitor Profiles**.

> [!TIP]
> Do NOT delete `~/.config/hypr/Monitor_Profiles/default.lua` so you can always revert to it.

### Closed-Lid Laptops May Wake Display After Settings or Wallpaper Changes

See `~/.config/hypr/UserConfigs/user_laptops.lua` for the closed-lid behaviour  
One solution if you have an external monitor: mirror your laptop display to the external monitor.

### Laptop Brightness Control May Need Driver-Specific Tweaks

This might work for you especially if you have NVIDIA: [`LINK`](https://github.com/jakoolit/Arch-Hyprland/issues/82#issuecomment-2129291707)  
Or this might help: [Arch Wiki — Backlight](https://wiki.archlinux.org/title/Backlight)

---

> [!NOTE]
> For the full official Hyprland monitor configuration reference, visit:  
> **[https://wiki.hypr.land/Configuring/Monitors/](https://wiki.hypr.land/Configuring/Monitors/)**
