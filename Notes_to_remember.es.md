## Notas específicas por distribución

> **Idiomas:** [English](./Notes_to_remember) | [Español](./Notes_to_remember.es)

## OpenSUSE Tumbleweed

OpenSUSE puede instalar paquetes adicionales no requeridos durante las actualizaciones. Si nota actualizaciones de Waybar, OpenSUSE también podría instalar Sway y Swaybg.

Para evitar esto:

1. Elimine primero Waybar: `sudo zypper rm --clean-deps waybar`
2. Ejecute la actualización del sistema.
3. Antes de reiniciar, reinstale Waybar con el parámetro `--no-recommends`:  
   `sudo zypper in --no-recommends waybar`
