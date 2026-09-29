## Customizing QT Apps Theming

> **Languages:** [English](./Customizing_QT_APPS_theming) | [Español](./Customizing_QT_APPS_theming.es)

This guide explains how to customize QT apps when running Hyprland alongside KDE/Plasma.

## Using KDE/Plasma themes

By default, QT apps are styled via `Kvantum-Manager` through `qt5ct` or `qt6ct`. To use the themes set in your Plasma configuration, update the environment variables in `~/.config/hypr/UserConfigs/user_env.lua`.

### 1. Update platform theme

Modify the `QT_QPA_PLATFORMTHEME` lines:

```lua
hl.env("QT_QPA_PLATFORMTHEME", "kde")
-- hl.env("QT_QPA_PLATFORMTHEME", "qt5ct")
-- hl.env("QT_QPA_PLATFORMTHEME", "qt6ct")
```

### 2. Update desktop context

Set the `XDG_CURRENT_DESKTOP` and `XDG_SESSION_DESKTOP` environment variables:

```lua
hl.env("XDG_CURRENT_DESKTOP", "kde")
hl.env("XDG_SESSION_DESKTOP", "kde")
```

### 3. Apply style override (Optional)

You can also explicitly set the style:

```lua
hl.env("QT_STYLE_OVERRIDE", "Breeze")
```

> [!NOTE]
> Replace `Breeze` with the actual name of your preferred theme.

> [!TIP]
> You can also launch `Kvantum-Manager` directly to change themes.
