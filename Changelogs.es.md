# Registro de cambios de Linux Beginning Hyprland Dotfiles

> **Idiomas:** [English](./Changelogs) | [Español](./Changelogs.es)

## 📅 **Actualizado: 30 de agosto de 2026**

# Registro de cambios (Changelog) — KoolDots

## v2.3.6.3

## Corregido:

- Tema global ahora persistente
  - Opción agregada para volver al tema por fondo de pantalla
- Orden de carga de aplicaciones predeterminadas corregido
  - Variables de usuario ahora cargadas correctamente
- Directorio de Wallust trasladado a `~/.config/hypr`
- `swaync` reiniciado con `systemd --user`
  - Evita posibles condiciones de carrera
- Detección de touchpad, teclado y pantallas de portátiles mejorada
- `copy.sh` actualizado para manejar enlaces de solo lectura en NixOS Home Manager

## Actualizado:

- Brillo del teclado mejorado entre diferentes fabricantes
- Detección automática de hardware en touchpads
- Detección de luz de fondo en Waybar mejorada
- `WindowRules.conf` actualizado para el flujo de trabajo en Lua
- Migración de directorios de configuración de Hyprland

---

## v2.3.26.2

## Corregido:

- Terminal desplegable no cambia de espacio de trabajo
- Cambios en `user_keybinds.lua` ahora se aplican correctamente
- Puntos y coma faltantes en `style.css` de swaync
- `SUPER+CTRL L/R/U/D` actualizado a la API actual
- Código de preservación para `UserConfigs`
- `hypridle` actualizado para comandos en Lua
- Compatibilidad con variantes y modelos de teclado

## Añadido:

- Más ejemplos en `.config/hypr/UserConfigs/user_keybinds.lua`

---

## v2.3.26.1

## Corregido:

- Código de preservación para `UserConfigs`
- `copy.sh` no sobrescribe `monitors.lua`
- Resuelta condición de carrera en `awww-daemon`
- Limpieza de código obsoleto en `initial-boot.sh`
- Controles de brillo para teclados retroiluminados
- Gestos táctiles en el flujo de trabajo Lua

---

## v2.3.26

## Añadido:

- `docs/HOWTO-Upgrade-Dotfiles.md` y traducción al español
- `nwg-dock-hyprland` tematizado según el fondo de pantalla
- Script de Lua `float.all.samesize.lua` (`SUPER + CTRL + ESPACIO`)
- Guía para logotipo gráfico en `fastfetch`
- `docs/Keybinds.md` con todos los atajos de teclado predeterminados
- Soporte para `qs-hyprview` con selector de diseño en Rofi
