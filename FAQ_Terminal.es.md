## Terminal (Kitty) y Oh My Zsh

> **Idiomas:** [English](./FAQ_Terminal) | [Español](./FAQ_Terminal.es)

## Tema de Oh My Zsh

Para cambiar el tema, elija uno de la [wiki de Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh/wiki/themes).  
Aplíquelo con `SUPER + SHIFT + O`, seleccione el tema y reinicie su terminal.

## Mostrar tanto pokemon-colorscripts como fastfetch

Edite `~/.zshrc`:
- Descomente la línea de `fastfetch`.
- NO comente la línea de `pokemon` si desea ver ambos al iniciar la terminal.

## Personalización de fastfetch

Consulte la [documentación de fastfetch](https://github.com/fastfetch-cli/fastfetch?tab=readme-ov-file#customization).  
El archivo de configuración se encuentra en `~/.config/fastfetch`.

## Cambiar Kitty por otro emulador de terminal

1. Aplique los cambios mostrados en [este commit](https://github.com/LinuxBeginnings/Hyprland-Dots/commit/51b04af8b39201a86d1c095bde51d4019ccef796).
2. Cambie la terminal predeterminada en `~/.config/hypr/UserConfigs/user_defaults.lua` (`KOOLDOTS_DEFAULTS.term = "ghostty"`).
3. Recargue Waybar e Hyprland con `SUPER + ALT + R`.

## Cursor animado en Kitty

Para desactivar el rastro de cursor animado, edite `~/.config/kitty/kitty.conf` y comente o elimine la línea `cursor_trails 1`.

## Temas de terminal Kitty

1. Presione `SUPER + SHIFT + E` y seleccione **Kitty Terminal Theme**.
2. Presione **Enter** para previsualizar y **CTRL + S** para aplicar el tema seleccionado.
