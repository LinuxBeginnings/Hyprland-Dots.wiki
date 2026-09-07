## Problemas conocidos y soluciones

> **Idiomas:** [English](./Known_Issues) | [Español](./Known_Issues.es)

## Configuración del fondo de pantalla en SDDM

Si tiene problemas al establecer el fondo de pantalla en SDDM:

- **Corregido en v2.3.11.** Consulte este [commit](https://github.com/LinuxBeginnings/Hyprland-Dots/commit/4f20f0630fb41bcf53a6801d01c94e39593cce08).

## Waybar Cava

- Los tooltips (información emergente) en Waybar pueden quedar ocultos cuando Cava se está ejecutando.
- Actualmente Cava solo reproduce en un único monitor.

## Error de colores en Cava

Si experimenta un error donde los colores de Cava no cargan correctamente, asigne colores estáticos en lugar de dinámicos en `~/.config/cava/config`:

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

Adicionalmente, modifique estos archivos:

1. `~/.config/hypr/scripts/Refresh.sh` y `~/.config/hypr/scripts/RefreshNoWaybar.sh`: Comente o elimine las secciones referentes a Cava.
2. `~/.config/wallust/wallust.toml`: Bajo la sección de plantillas (*templates*), comente o borre las líneas de Cava.
