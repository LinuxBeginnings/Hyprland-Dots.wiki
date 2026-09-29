## Preguntas frecuentes sobre decoraciones y temas

> **Idiomas:** [English](./FAQ_Themes_and_Decorations) | [Español](./FAQ_Themes_and_Decorations.es)

## Temas de aplicaciones QT en Hyprland y Plasma

Si ha instalado Hyprland junto a KDE/Plasma, consulte la página [Personalización de temas para aplicaciones QT](./Customizing_QT_APPS_theming.es).

## Ajustar tamaños de fuente y escalado

Se recomienda `nwg-look` para la configuración de GTK. Para aplicaciones QT, utilice `qt5ct` o `qt6ct`.

Para usuarios de pantallas HiDPI:
- Ajuste el escalado en `~/.config/hypr/UserConfigs/monitors.lua` o use `nwg-displays`.
- Ajuste el tamaño de fuente usando `nwg-look` (Configuración GTK).
- Ajuste el escalado de fuentes en la pestaña **Font** en `nwg-look`.
- Ajuste los tamaños de fuente de Waybar en `~/.config/hypr/waybar/style/`.
- Ajuste el tamaño de fuente de Kitty en `~/.config/kitty/kitty.conf`.

## Temas de aplicaciones GTK y QT

- **GTK:** Utilice `nwg-look` (Configuración GTK). Tenga en cuenta que el script `DarkLight.sh` (`~/.config/hypr/scripts`) cambia los temas basándose en las palabras clave "Light" y "Dark" presentes en `~/.themes` y `~/.icons`.
- **QT:** Utilice `qt5ct`, `qt6ct` y **Kvantum Manager**. Por defecto, el tema de QT está configurado como Catppuccin-Mocha a través de Kvantum.

## Temas GTK en Flatpak

Si las aplicaciones Flatpak no respetan el cambio entre tema Claro/Oscuro, ejecute los siguientes comandos en su terminal:

```bash
sudo flatpak override --filesystem=$HOME/.themes
sudo flatpak override --filesystem=$HOME/.icons
```

## Personalización de la shell Zsh

Si utiliza Zsh, puede personalizar el tema con `SUPER + SHIFT + O` para abrir el menú de temas.  
Previsualice los temas en la [wiki de Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes).

## Cambio de color de Wallust en TTY o Kitty

Por defecto, los cambios de color de Wallust en TTY y Kitty están deshabilitados. Para hacerlos permanentes, edite `~/.config/kitty/kitty.conf` y descomente `include kitty-colors.conf`.  
Para cambiar los colores de TTY tras cambiar el fondo de pantalla, edite `~/.config/hypr/scripts/WallustSwww.sh` y elimine el indicador `-s` de `wallust run "$wallpaper_path" -s &`.

## Temas dañados o faltantes tras la instalación

Revise el contenido de `~/.themes` y `~/.icons`. Si están vacíos, descárguelos desde el [repositorio GTK Themes & Icons](https://github.com/LinuxBeginnings/GTK-themes-icons).  
Utilice el botón de tema claro/oscuro en Waybar o `nwg-look` para ajustar su configuración. Asegúrese de que sus temas e iconos personalizados incluyan la palabra "-Dark" o "-Light" si desea utilizar el script de cambio automático.

## Ajustar la opacidad

- Edite `~/.config/hypr/UserConfigs/user_decorations.lua` para cambiar `inactive_opacity` (por defecto 0.9).
- Deshabilite la opacidad por aplicación en `~/.config/hypr/UserConfigs/user_window_rules.lua`.
- Alterne temporalmente la opacidad de la ventana activa con `SUPER + ALT + O`.
- Cambie la opacidad de Kitty en `~/.config/kitty/kitty.conf`.

## Cambiar colores de bordes y decoraciones

Edite `~/.config/hypr/UserConfigs/user_decorations.lua`.  
Por defecto los colores provienen de `wallust`: `user_decorations_helper.lua` carga `~/.config/hypr/wallust/wallust-hyprland.conf` por usted. Para usar sus propios colores, reemplace `active_col` / `inactive_col` en los bloques `hl.config({...})` con valores hexadecimales. Consulte la [Wiki de Hyprland](https://wiki.hyprland.org/Configuring/Variables) para más detalles.

> [!NOTE]
> Debe desactivar los bordes arcoíris (Rainbow Borders) para que estos cambios surtan efecto.
