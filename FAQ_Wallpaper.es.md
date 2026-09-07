## Preguntas frecuentes sobre fondos de pantalla

> **Idiomas:** [English](./FAQ_Wallpaper) | [Español](./FAQ_Wallpaper.es)

## Agregar sus propios fondos de pantalla

Agregue sus fondos de pantalla en `~/Pictures/wallpapers` y elíjalos con `SUPER + W`.  
Los fondos dinámicos claros y oscuros se almacenan en `~/Pictures/wallpapers/Dynamic-Wallpapers/`.

## Carga lenta del menú de fondos de pantalla

Rofi debe cargar cada imagen antes de mostrarla, lo que puede demorar un poco.  
Administradores de fondos de terceros como `waypaper` o `waytrogen` pre-almacenan en caché las imágenes para una carga más rápida. Para utilizar uno, instálelo y actualice los atajos en `~/.config/hypr/UserConfigs/UserKeybinds.conf`.

## Cambiar el fondo de Hyprlock

Para cambiar el fondo de Hyprlock a un fondo de pantalla específico, configúrelo usando `SUPER + W`.

Alternativamente, edite `~/.config/hypr/hyprlock.conf` y actualice la variable `path` bajo la sección `background`. Consulte la [documentación de Hyprlock](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/) para detalles de configuración.

Para hacer que el fondo de Hyprlock siga siempre su fondo de pantalla actual, actualice `~/.config/hypr/hyprlock.conf` y configure `path` como:  
`path = $HOME/.config/hypr/wallpaper_effects/.wallpaper_current`

## Cambio automático de fondo de pantalla

Esta función está deshabilitada por defecto. Para habilitarla:
1. Edite `~/.config/hypr/UserConfigs/Startup_Apps.conf`.
2. Descomente la línea `exec-once = $SwwwRandom $WallpaperPath`.

Por defecto, el fondo de pantalla cambia cada 30 minutos. Tenga en cuenta que los cambios automáticos de fondo no recargan Waybar automáticamente. Para aplicar los nuevos colores de `wallust` a Waybar, presione `SUPER + ALT + R`.
