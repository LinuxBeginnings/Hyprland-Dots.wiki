<!--toc:start-->
- [Bienvenido a las preguntas frecuentes, consejos y trucos de KooL's Dots](#bienvenido-a-las-preguntas-frecuentes-consejos-y-trucos-de-kools-dots)
- [Instalación y Configuración](#instalación-y-configuración)
  - [Las configuraciones se dividen en archivos Lua modulares](#las-configuraciones-se-dividen-en-archivos-lua-modulares)
  - [El soporte para máquinas virtuales (VM) es variable; QEMU/Libvirt funciona mejor](#el-soporte-para-máquinas-virtuales-vm-es-variable-qemulibvirt-funciona-mejor)
  - [El bloqueo automático de pantalla está habilitado por defecto](#el-bloqueo-automático-de-pantalla-está-habilitado-por-defecto)
  - [Quick Editor utiliza su EDITOR predeterminado y se puede cambiar](#quick-editor-utiliza-su-editor-predeterminado-y-se-puede-cambiar)
  - [Conflictos de atajos de teclado](#conflictos-de-atajos-de-teclado)
  - [Se pueden agregar distribuciones de teclado adicionales en User Settings](#se-pueden-agregar-distribuciones-de-teclado-adicionales-en-user-settings)
- [Personalización](#personalización)
  - [Tema del cursor](#tema-del-cursor)
  - [Los bordes arcoíris son opcionales y fáciles de desactivar](#los-bordes-arcoíris-son-opcionales-y-fáciles-de-desactivar)
  - [Las animaciones de Hyprland se controlan por menú y son personalizables](#las-animaciones-de-hyprland-se-controlan-por-menú-y-son-personalizables)
  - [Pokemon colorscripts](#pokemon-colorscripts)
  - [Gestor de portapapeles](#gestor-de-portapapeles)
  - [Rofi Beats y Emoticonos](#rofi-beats-y-emoticonos)
- [Rendimiento y Compatibilidad](#rendimiento-y-compatibilidad)
  - [El uso de CPU/GPU se puede reducir para una mayor duración de batería](#el-uso-de-cpugpu-se-puede-reducir-para-una-mayor-duración-de-batería)
  - [Los problemas con Cava suelen relacionarse con el micrófono silenciado o paquetes](#los-problemas-con-cava-suelen-relacionarse-con-el-micrófono-silenciado-o-paquetes)
  - [Pueden surgir problemas con KWallet si se instala junto a Plasma](#pueden-surgir-problemas-con-kwallet-si-se-instala-junto-a-plasma)
<!--toc:end-->

## Bienvenido a las preguntas frecuentes, consejos y trucos de KooL's Dots

> **Idiomas:** [English](./FAQ_KooL) | [Español](./FAQ_KooL.es)

> [!TIP]
> Antes de modificar cualquier archivo o configuración, es recomendable crear una copia de seguridad para poder revertir fácilmente a la configuración original si algo sale mal.

Ejemplo: `cp archivo.conf archivo.bak`

---

## Instalación y Configuración

### Las configuraciones se dividen en archivos Lua modulares

Colocar todo en un solo archivo generaría miles de líneas, dificultando la navegación. En su lugar, divido los componentes — variables de entorno, configuraciones, decoraciones, animaciones, etc. tienen su propio archivo.

Desde v2.3.26 la configuración de Hyprland es en Lua. `~/.config/hypr/hyprland.lua` es el punto de entrada, `~/.config/hypr/lua/` contiene los módulos del sistema, `~/.config/hypr/configs/` los valores predeterminados (`system_*.lua`) y `~/.config/hypr/UserConfigs/` sus propios archivos, que las actualizaciones nunca sobrescriben:

- `user_env.lua` — variables de entorno
- `user_settings.lua` — entrada, teclado y ajustes generales
- `user_decorations.lua` — bordes, desenfoque, opacidad
- `user_animations.lua` — animaciones
- `user_keybinds.lua` — sus atajos de teclado
- `user_window_rules.lua`, `user_layer_rules.lua` — reglas de ventanas y de capas
- `user_startup.lua` — comandos de inicio automático
- `laptops.lua`, `monitors.lua`, `workspaces.lua` — configuración por equipo y monitores
- `user_defaults.lua` — aplicaciones predeterminadas (terminal, gestor de archivos, editor, buscador)

Los nombres son autoexplicativos y lo que se añade al final tiene prioridad. Consulte **[Estructura de configuración y migración de Hyprlang a Lua](./HOWTO-Configuration-Structure.es)** para el diseño completo, la correspondencia de archivos y el proceso de migración.

Los archivos de configuración de *Hyprland* están en `~/.config/hypr/`. Puede verlos con `SUPER + SHIFT + E`.

### El soporte para máquinas virtuales (VM) es variable; QEMU/Libvirt funciona mejor

El rendimiento en máquinas virtuales puede variar. Sin embargo, si decide probarlo, asegúrese de tener **habilitada la aceleración 3D**.  
¡NOTA! VMware y VirtualBox tienen un soporte deficiente de aceleración 3D.  
Si desea probar en una máquina virtual, se recomienda usar QEMU con Libvirt.  
Aquí hay una lista de clientes libvirt para gestionar virtualización en QEMU: [Enlace a Arch Wiki](https://wiki.archlinux.org/title/Libvirt#Client).

### El bloqueo automático de pantalla está habilitado por defecto

Por defecto, la pantalla se bloqueará tras 10 minutos de inactividad.  
Para cambiar esta configuración, edite `~/.config/hypr/hypridle.conf`.  
Si no desea el bloqueo automático de pantalla:  
comente la entrada `HypridleStartup.sh` en `~/.config/hypr/lua/startup.lua`.  
Alternativamente, active el inhibidor de inactividad en su Waybar (el icono correspondiente).

### Quick Editor utiliza su EDITOR predeterminado y se puede cambiar

Configure su editor de texto predeterminado:  
Edite `~/.config/hypr/UserConfigs/user_defaults.lua` y ajuste `KOOLDOTS_DEFAULTS.edit = "vim"`, reemplazando `vim` con su editor de texto preferido. Los mismos valores están disponibles en `SUPER + SHIFT + E` → **Manage User Defaults**.

### Conflictos de atajos de teclado

Asegúrese de que sus atajos no entren en conflicto con otros predefinidos en `~/.config/hypr/configs/system_keybinds.lua`.  
Si considera que se debe modificar algún atajo predefinido debido a conflictos con atajos globales, coméntelo en GitHub o en nuestro servidor de Discord.  
Agregue sus propios atajos en `~/.config/hypr/UserConfigs/user_keybinds.lua`.

### Se pueden agregar distribuciones de teclado adicionales en User Settings

`SUPER + SHIFT + E` - User Settings  
`kb_layout = us, es` (Ejemplo para agregar distribución de EE. UU. y España).  
Asegúrese también de tener habilitado el locale correspondiente en su sistema.

---

## Personalización

### Tema del cursor

A partir de Hyprland-Dots v2.3.8, si opta por el tema GTK, se utilizará por defecto el cursor Bibata Ice con hyprcursor.  
Para cambiar el cursor, descargue y extraiga un cursor en `~/.icons` y configúrelo con `nwg-look`.  
Si también utiliza hyprcursor, edite `~/.config/hypr/UserConfigs/user_env.lua` y configure las siguientes líneas:

```lua
hl.env("HYPRCURSOR_THEME", "Bibata-Modern-Ice")
hl.env("HYPRCURSOR_SIZE", "24")
```

Consulte [`HyprCursor - Hyprland wiki`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprcursor/).

### Los bordes arcoíris son opcionales y fáciles de desactivar

En KooL's Dots v2.3.4, los colores del arcoíris solo se muestran en la ventana activa. Si desea colores arcoíris en todas las ventanas como antes, edite `~/.config/hypr/UserScripts/RainbowBorders.sh`.  
La forma más sencilla de desactivarlos es renombrar `~/.config/hypr/UserScripts/RainbowBorders.sh` a `~/.config/hypr/UserScripts/RainbowBorders.bak.sh`. Luego comente (o elimine) la entrada `RainbowBorders.sh` en `~/.config/hypr/lua/startup.lua`.  
Para restaurar la función, vuelva a renombrar el archivo a `RainbowBorders.sh` y presione `SUPER + ALT + R` para recargar.

### Las animaciones de Hyprland se controlan por menú y son personalizables

A partir de Hyprland Dots v3.3.10 se introdujo el menú de animaciones.  
Presione `SUPER + SHIFT + A` para abrir el menú.  
Puede agregar sus propias animaciones en `~/.config/hypr/animations/` y seleccionarlas mediante `SUPER + SHIFT + A`.  
También puede editar `~/.config/hypr/UserConfigs/user_animations.lua` o usar `SUPER + SHIFT + E` → Animations.

### Pokemon colorscripts

Puede desinstalarlo o editar `~/.zshrc`.  
Para desinstalarlo, navegue a su directorio descargado `<distro>-Hyprland`, busque pokemon-colorscripts, ingrese al directorio y ejecute `./uninstall.sh`.  
Si solo desea desactivarlo, edite `~/.zshrc` y comente (`#`) la sección correspondiente.

### Gestor de portapapeles

`SUPER + ALT + V`: Abre el menú Rofi del gestor de portapapeles.<br>
> Haga clic para seleccionar una entrada y pegue normalmente (`CTRL + V` o menú de clic derecho).<br>
> Acciones adicionales: `CTRL + Supr` elimina esa entrada individual; `ALT + Supr` borra todo el historial.

### Rofi Beats y Emoticonos

ROFI BEATS o Música online (`SUPER + SHIFT + M`) (nota: puede necesitar instalar `yt-dlp` o `youtube-dl`). Puede editar los enlaces que prefiera en `~/.config/hypr/UserScripts/RofiBeats.sh`.

---

## Rendimiento y Compatibilidad

### El uso de CPU/GPU se puede reducir para una mayor duración de batería

Hyprland cuenta con animaciones fluidas que consumen CPU, GPU y memoria RAM.  
En estos dots puede desactivar la animación `borderangle` en los ajustes de animaciones de Hyprland.  
También puede desactivar el desenfoque (*blur*), reducir sombras, etc.  
Consulte la [`Wiki de Hyprland`](https://wiki.hyprland.org/FAQ/#how-do-i-make-hyprland-draw-as-little-power-as-possible-on-my-laptop).

### Los problemas con Cava suelen relacionarse con el micrófono silenciado o paquetes

Asegúrese de reactivar el micrófono si está silenciado.  
Para Arch Linux y derivadas, pruebe cambiar a `cava-git`.  
Para soluciones adicionales, consulte [Problemas conocidos](./Known_Issues.es).

### Pueden surgir problemas con KWallet si se instala junto a Plasma

Si instala Hyprland junto a KDE Plasma, podría experimentar problemas con paquetes que utilizan KWallet.  
En esta [publicación de blog](https://blog.geoffcorey.com/hyprland-arch-linux/) de Geoff Corey se detalla cómo solucionar ese inconveniente.
