## Preguntas frecuentes sobre notificaciones

> **Idiomas:** [English](./FAQ_Notification) | [Español](./FAQ_Notification.es)

## SwayNC

Si solo desea utilizar la función básica de notificaciones de SwayNC, edite `~/.config/swaync/config.json`.  
En la sección `widgets`, deshabilite los elementos no deseados comentándolos con `/* widget */` (ej. `/*"buttons-grid",*/`) o eliminando la línea correspondiente.  
Recargue con `SUPER + ALT + R`.

## SwayNC no muestra control de brillo de pantalla

Es posible que no tenga instalado `intel_backlight` o el controlador correspondiente. Consulte [este reporte](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/118) para más detalles.
