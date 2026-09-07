## Lanzador Rofi

> **Idiomas:** [English](./FAQ_Rofi) | [Español](./FAQ_Rofi.es)

## El tema predeterminado de Rofi se alteró con Rofi Theme Selector

Edite `~/.config/rofi/config.rasi` y elimine la última línea.  
Por ejemplo, borre una línea similar a: `@theme "/usr/share/rofi/themes/xxxx.rasi"`

## Rofi no obtiene foco automático u otros problemas

Asegúrese de tener instalado `rofi-wayland` en lugar de la versión para X11.  
[Repositorio de Rofi-Wayland](https://github.com/lbonn/rofi)

Rofi-Wayland también es compatible con X11. Revise la sección "Known Issues" en los scripts de instalación de Distro-Hyprland para ver las instrucciones de desinstalación e instalación.

## Las aplicaciones Flatpak no aparecen en Rofi

Pruebe cerrar sesión y volver a ingresar. Si el problema persiste, [este comentario](https://github.com/LinuxBeginnings/Debian-Hyprland/issues/72#issuecomment-2118682548) puede resultarle útil.
