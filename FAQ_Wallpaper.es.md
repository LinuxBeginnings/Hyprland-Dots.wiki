## Preguntas frecuentes sobre fondos de pantalla

> **Idiomas:** [English](./FAQ_Wallpaper) | [Español](./FAQ_Wallpaper.es)

## Agregar sus propios fondos de pantalla

Agregue sus fondos de pantalla en `~/Pictures/wallpapers` y elíjalos con `SUPER + W`.  
Los fondos dinámicos claros y oscuros se almacenan en `~/Pictures/wallpapers/Dynamic-Wallpapers/`.

## Carga lenta del menú de fondos de pantalla

Rofi debe cargar cada imagen antes de mostrarla, lo que puede demorar un poco.  
Administradores de fondos de terceros como `waypaper` o `waytrogen` pre-almacenan en caché las imágenes para una carga más rápida. Para utilizar uno, instálelo y actualice los atajos en `~/.config/hypr/UserConfigs/user_keybinds.lua`.

## Cambiar el fondo de Hyprlock

Para cambiar el fondo de Hyprlock a un fondo de pantalla específico, configúrelo usando `SUPER + W`.

Alternativamente, edite `~/.config/hypr/hyprlock.conf` y actualice la variable `path` bajo la sección `background`. Consulte la [documentación de Hyprlock](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/) para detalles de configuración.

Para hacer que el fondo de Hyprlock siga siempre su fondo de pantalla actual, actualice `~/.config/hypr/hyprlock.conf` y configure `path` como:  
`path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_current`

## Cambio automático de fondo de pantalla

Esta función está deshabilitada por defecto. Para habilitarla:
1. Edite `~/.config/hypr/lua/startup.lua`.
2. Descomente la entrada de `WallpaperAutoChange.sh` (`-- exec_once(scriptsDir .. "/WallpaperAutoChange.sh " .. wallDir)`).

Por defecto, el fondo de pantalla cambia cada 30 minutos. Los cambios automáticos refrescan los colores de Wallust y recargan Waybar en el sitio, así que la barra sigue la nueva paleta; presione `SUPER + ALT + R` si desea una recarga completa de todos modos.
