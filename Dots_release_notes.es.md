# Creado para referencia rápida en lugar de revisar cada lanzamiento individual

> **Idiomas:** [English](./Dots_release_notes) | [Español](./Dots_release_notes.es)

# v2.3.16

¡Hola a todos!  
Han pasado 2 meses desde el lanzamiento de la última versión.

Como muchos usuarios sabían, he estado muy ocupado con el trabajo.  
Aun así, estoy muy agradecido con la comunidad por enviar Merge Requests, reportes de errores, etc.

El cambio principal en esta versión fue la incorporación de Quick Shell para la vista general del escritorio (Desktop Overview). Disculpas a los usuarios de Debian y Ubuntu, aún sigo investigando cómo empaquetar e instalar quickshell en todas las distribuciones basadas en Debian como Ubuntu y Kali.

Muchas gracias a @SherLock707, autor original de AGS Desktop Overview, por compartir su vista general en quickshell.

> Novedades y cambios

- Introducción de quickshell (alternativa a AGS overview)
- Ajustes en `copy.sh` para el nuevo quickshell
- Deshabilitado `explicit_sync` por defecto
- Información de batería en Hyprlock (solo para portátiles)
- Añadido `hyprpicker` en Waybar (sin incluirlo en la lista de instalación obligatoria)
- Mejora en la respuesta del script de brillo del monitor
- Ajustes en `copy.sh` para compatibilidad con `simple_sddm_2`
- Integración de colores `wallust` para el tema SDDM `simple_sddm_2`
- Mejoras en el selector de temas de Rofi (añadida vista previa)
- Mejoras en los selectores de estilo y configuración de Waybar en Rofi

> Agradecimientos a donadores y patrocinadores

- zotrix, EdvardMajakari, ThreeFatPandas, mayf, Josh Mc, Vitalij, Scott G, Joel, Bruno Correia, Chris Paine, Wang.w

---

# v2.3.15

Muchas gracias a @dwilliam62 por supervisar los cambios y dedicar grandes esfuerzos a correcciones de errores.

- Añadido soporte para `mpvpaper`.
- Añadido `WindowRules-new.conf` en preparación para la transición a nuevas reglas de ventana.
- Añadido `WaybarScripts.sh` para que los módulos de Waybar utilicen la terminal predeterminada.
- Añadido selector de temas de Kitty en la configuración de KooL (`SUPER + SHIFT + E`).
- Movido `Kitty-wallust-colors` a los temas de Kitty (`01-Wallust`).
- Ajustado `copy.sh` para compatibilidad con shells como fish.
- Actualizada la configuración de Hyprlock.

---

# v2.3.14

- Estilo predeterminado de Rofi configurado en Style-4.
- Reemplazo de pyprland en favor de herramientas nativas de Hyprland.
- Zoom del escritorio asignado a `SUPER + ALT + Rueda del ratón`.
- Terminal desplegable mantenida en `SUPER + SHIFT + Enter`.
- Añadido estilo de Waybar `[Extra] Neon Circuit` y `[Extra] ML4W`.
- Desactivado `hardware_cursor` en presencia de GPU NVIDIA.

---

# v2.3.13

- El menú de configuración de KooL Hyprland (`SUPER + SHIFT + E`) se trasladó al directorio de scripts.
- Introducción del archivo `01-UserDefaults.conf` en `UserConfigs` para configurar terminal, explorador de archivos y buscador predeterminados.
- Añadido estilo de Waybar Prismatic Glow.
- Añadido script universal Distro-Hyprland.

---

# v2.3.12

- Mejoras visuales en el menú de fondos de pantalla de Rofi.
- Ajustes en la pantalla de bloqueo Hyprlock.
- Estilo clásico de wlogout restaurado para pantallas >1080p.
