# Registro de cambios de Linux Beginning Hyprland Dotfiles

> **Idiomas:** [English](./Changelogs) | [Español](./Changelogs.es)

## 📅 **Actualizado: 9 de noviembre de 2026**

# Registro de cambios (Changelog) — KoolDots

## v2.3.28.3

## Corregido:

- El idioma del teclado por ventana ya no se reinicia de forma impredecible
  - `Tak0-Per-Window-Switch.sh` podía iniciar procesos `--listener` duplicados
  - La comprobación con `pgrep` tenía una condición de carrera
  - Ocurría cuando dos atajos se activaban casi a la vez
  - Ahora el listener toma un `flock` y sale si ya hay uno en ejecución
  - Issue: [#168](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/168)

---

## v2.3.28.2

## Corregido:

- Los clientes que necesitan alfa vuelven a iniciar, p. ej. `kitty` en una VM
  - `quirks:skip_non_kms_dmabuf_formats` ahora tiene `false` por defecto
  - El valor anterior anunciaba solo los formatos de escaneo de la pantalla
  - En `virtio-gpu` (VirGL) eso dejaba solo `XRGB8888`
  - Así que no existía ningún `EGLConfig` con alfa para `kitty`
  - `kitty` fallaba con `EGL: No EGLConfigs returned`
  - GLFW pide `EGL_ALPHA_SIZE 8`, que ninguna configuración ofrecía
  - `lua/settings.lua` define `skip_non_kms_dmabuf_formats = false`
  - Las instalaciones existentes lo toman de la config del sistema, sin parche

## Actualizado:

- `hl.meta.lua` actualizado al stub que incluye Hyprland 0.57.0
  - Se genera aguas arriba con `meta/generateLuaStubs.py`
  - La copia instalada es `/usr/share/hypr/stubs/hl.meta.lua`
  - La copia incluida tenía 1252 líneas; el stub distribuido tiene 2015
  - Los editores marcaban `decoration.wobble.*`, que los dots ya definen
  - El nuevo árbol `HL.ConfigOpt` también tipa `hl.config({ ... })`

## Eliminado:

- Ajuste obsoleto `dwindle.special_scale_factor`
  - `hyprctl deprecated-config` lo señala en Hyprland 0.57
  - El espacio de trabajo especial se ajusta con una regla de workspace
  - La regla es un valor por defecto del sistema en `lua/workspaces.lua`
  - Sobrescríbela con una regla en `UserConfigs/workspaces.lua`
  - `gaps_out` son píxeles absolutos, no el antiguo factor `0.8`
  - Sube `gaps_out` en una pantalla mayor de 1080p
  - `special:scratchpad` no necesita regla: la terminal desplegable es flotante

---

## v2.3.28.1

## Corregido:

- `unbind(...)` funciona en instalaciones anteriores a la v2.3.26.2
  - De la v2.3.24 a la v2.3.26.1 se distribuía un `user_keybinds.lua` con solo `bind`
  - El helper exportaba `unbind` y `dispatch`, la plantilla nunca los tomaba
  - Una llamada era `attempt to call a nil value`, que aborta todo el archivo
  - `user_overrides.lua` lo reporta como un solo `[WARN]`, así que la tecla parecía inerte
  - Un `pcall(hl.unbind, ...)` escrito a mano sí funcionaba, saltándose el helper
  - Por eso el helper parecía no tener `unbind`, que es lo que se reportó
  - `copy.sh` solo AÑADE archivos `UserConfigs` que faltan, así que la v2.3.26.2 nunca llegó
  - `patches/90-user-keybinds-helper-locals.sh` añade las dos líneas que faltaban
  - Las añade después de las líneas del helper que el archivo ya tiene, y nada más
  - Issue: [#164](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/164)

---

## v2.3.28

## Corregido:

- Una edición de la tasa de refresco en `monitors.lua` sobrevive a `hyprctl reload`
  - `MonitorWatcher.sh` volvía a aplicar el diseño registrado en `configreloaded`
  - El registro aún tenía el modo anterior, así que la edición se deshacía en ~2 s
  - Ahora pregunta a `DisplayProfile.sh config-newer` y se detiene cuando el archivo fue editado
  - La comprobación compara las fechas de modificación con el diseño registrado
  - Cuentan `UserConfigs/monitors.lua`, `lua/monitors.lua` y `user_laptops.lua`
- `HDMI-A-1-HighRefreshRate` ya no cae a 1024x768
  - `mode = "highrr"` es la tasa de refresco más alta a cualquier resolución
  - Un panel de 1920x1080@75 también anuncia 1024x768@75.03, que era el que ganaba
  - El perfil ahora pide `1920x1080@75` explícitamente
  - `Monitor_Profiles/` se restaura desde la copia de seguridad, así que una instalación necesita un parche
  - `patches/85-monitor-profile-refresh-rate.sh` lo reemplaza cuando no ha sido editado
- Un monitor desactivado rompía el analizador de `nwg-displays`
- El gestor de red `nmtui` de `network#speed` en Waybar se movió a Modules
  - Estaba por barra y no era consistente
  - Gracias Leonardo Araujo @leolca
- Las llamadas heredadas a `hyprctl dispatch` ya no fallan en silencio
  - Desde Hyprland 0.55, `hyprctl dispatch` es una forma abreviada de `hl.dispatch(...)`
  - Un nombre de despachador con argumentos se analiza como Lua, así que `workspace e+1` falla
  - Los manejadores de desplazamiento de `waybar/ModulesWorkspaces` usan `hl.dsp.focus({ workspace = ... })`
  - Los 7 módulos llevaban el mismo par muerto, 14 manejadores en total
  - `raw_dispatch_cmd` emitía `hyprctl dispatch <name>`, que nunca podía ejecutarse
  - Ahora avisa una vez por nombre al cargar la configuración y devuelve `hl.dsp.no_op()`
  - Las dos copias son `system_keybinds.lua` y `user_keybinds_helper.lua`
  - `Logout.sh` elimina las variantes `exit 1` / `exit 0` / `exit x`
  - `exit` no acepta argumentos en ninguno de los dos modos, así que nunca podían funcionar
  - `Logout.sh` lanza hyprshutdown mediante `hl.dsp.exec_cmd(...)`
- Editar `UserConfigs/*.lua` se aplica al guardar, sin `hyprctl reload`
  - La recarga automática integrada de Hyprland sólo vigila el punto de entrada `hyprland.lua`
  - Los demás archivos que carga la configuración llegan mediante `dofile`, que nunca ve
  - Un archivo de `UserConfigs` guardado quedaba inerte hasta una recarga manual
  - `scripts/LuaConfigWatch.sh` vigila `lua`, `configs` y `UserConfigs` en busca de `*.lua`
  - Al guardar aplica un retardo y luego toca `hyprland.lua`, la ruta vigilada
  - Los guardados de archivos que no son `.lua` en esos directorios se ignoran
  - Una instancia por usuario; sale limpiamente con `SIGTERM` y elimina su pidfile
  - Recurre a `hyprctl reload` cuando `misc:disable_autoreload` está activado
  - Recurre a sondeo cada 1s donde no está instalado `inotify-tools`
  - Un error de sintaxis en un archivo guardado lanza una notificación
- Waybar ya no falla al arrancar en el inicio de sesión o tras el bloqueo de pantalla
  - `startup.lua` encadenaba `WallpaperDaemon.sh` y `WaybarStartup.sh` con `&&`
  - Un retraso o fallo del fondo de pantalla impedía que Waybar llegara a lanzarse
  - `WaybarStartup.sh` usaba `flock -n`, descartando reinicios concurrentes
  - `WallustSwww.sh` enviaba `SIGUSR2` mientras Waybar aún se estaba inicializando
  - `startup.lua` ahora los lanza como comandos de inicio separados
  - `WaybarStartup.sh` usa una espera acotada sobre su bloqueo, conservando los reinicios
  - `WaybarStartup.sh` descubre y exporta `HYPRLAND_INSTANCE_SIGNATURE`
  - `WallustSwww.sh` omite la señal mientras Waybar mantiene el bloqueo de inicio
- Barras de Waybar duplicadas al abrir la tapa del portátil
- Abrir la tapa vuelve a encender el panel del portátil
  - `user_laptops.lua` reproducía la regla guardada de `monitors.lua` tal cual
  - Una regla que omite `disabled` no vuelve a encender una salida
  - Así que el panel quedaba apagado y sus espacios de trabajo seguían en la pantalla externa
  - La rama ahora fija siempre `disabled = false`, conservando el modo guardado
  - `patches/83-user-laptops-lid-open.sh` corrige las instalaciones existentes
- La única pantalla se mantiene encendida, en el origen, cuando no hay nada más conectado
  - La rama sin monitores externos reproducía la regla guardada de `monitors.lua` tal cual
  - Una regla que omite `disabled` no vuelve a encender una salida
  - Una regla de un conjunto de monitores que tenía más conservaba su posición antigua
  - Así que la única pantalla podía volver apagada, o fuera del origen
  - La rama ahora fuerza `disabled = false` y `position = "0x0"`
  - También se conserva un `transform` guardado, que la rama descartaba
  - `patches/84-user-laptops-single-monitor.sh` corrige las instalaciones existentes
- La animación elegida en el menú ya no se restablece a los valores predeterminados
  - `copy.sh` copia el `UserConfigs` del repositorio antes de que se ejecute la migración
  - El `user_animations.lua` distribuido, sólo con comentarios, ya estaba en su sitio
  - La migración conservaba cualquier `user_animations.lua` existente, marcador incluido
  - En una instalación hyprlang la elección vive en `UserAnimations.conf`
  - `migrate-hypr-to-lua.sh` la convierte a Lua `hl.curve`/`hl.animation`
  - Un preajuste escrito por el menú Animations se deja intacto
- Las selecciones de Rofi y wlogout ya no se restablecen en una actualización
  - `copy_phase2` reemplaza `hypr/` y `wlogout/` por las copias del repositorio
  - La línea `@theme` de rofi y `wlogout/.current_theme` nunca se restauraban
  - `restore_hypr_assets` ahora traslada el tema activo de rofi a `config.rasi`
  - `restore_wlogout_selection` vuelve a aplicar el preajuste guardado de wlogout
  - `RofiWlogoutTheme.sh` lee `.current_theme` de vuelta en `CURRENT_PRESET`
- Los asistentes de restauración ya no buscan en el directorio de respaldo equivocado
  - Declaraban `local BACKUP_DIR`, ocultando el sufijo en caché
  - `get_backup_dirname` generaba entonces una marca de tiempo nueva en cada llamada
  - Una ejecución que cruzaba un cambio de minuto restauraba desde una ruta que nunca existió
- Los monitores ya no toman por defecto el modo más grande que anuncia un panel
  - `ds_generate` tomaba el modo más grande disponible, no el que estaba en uso
  - El `Virtual-1` de una VM quedaba fijado a `5120x2440@50` en cada arranque
  - Ahora conserva el modo que ya está en pantalla, la elección `preferred` del propio panel
- Un arranque ya no sobrescribe `UserConfigs/monitors.lua`
  - `DisplayProfile.sh auto` reescribía el archivo en cada inicio de sesión, no al aplicar
  - Las ediciones manuales se reemplazaban y la regla `Virtual-1` distribuida se anulaba
  - Ahora sólo lo escribe una aplicación explícita o un arrastre en nwg-displays
- El comodín de monitor distribuido por defecto es `preferred`, no `highres`
  - `lua/monitors.lua` encadenaba `preferred`/`highrr`/`highres` para `output = ""`
  - Gana la última regla que coincide, así que a cada salida se le pedía `highres`
  - `Monitor_Profiles/default.lua` tenía la misma cadena
- Los atajos de foco según el diseño ya no bifurcan un script por pulsación
  - `SUPER + j`/`k` y `SUPER + flecha` ejecutaban `LayoutKeybindDispatch.sh`
  - Generaba bash y de 4 a 8 procesos `hyprctl` y `jq` en cada pulsación
  - Portado a `lua/window_actions.lua` como `layout_cycle`/`layout_focus`
  - Prueba primero el mensaje del diseño y sólo recurre si el foco no se movió
  - El desplazamiento usa `hl.dsp.layout("focus l/r")`, el monocle `cyclenext`/`cycleprev`
  - Todo lo demás usa `hl.dsp.focus` y `hl.dsp.window.cycle_next`
- `ALT + Tab` y los atajos `cyclenext` del usuario ahora ciclan en el proceso
  - `LuaCycleWindow.sh` generaba bash, 2 `hyprctl` y un programa `jq` por pulsación
  - Portado a `lua/window_actions.lua` como `cycle_window`, con orden por dirección
  - `dispatch("cyclenext")` en las configuraciones de usuario caía en un nombre heredado muerto
  - `lua/user_keybinds_helper.lua` ahora lo asigna a la acción en proceso
- Waybar ya no sondea `hyprctl` con un temporizador
  - `custom/hypr_layout` ejecutaba `HyprLayoutModule.sh` cada 2s
  - Eso llegaba a `ChangeLayout.sh` y luego a `hyprctl -j activeworkspace | jq`
  - `custom/keyboard` ejecutaba `KeyboardLayout.sh status` cada 1s
  - Hace cuatro llamadas `hyprctl devices -j | jq` por ejecución
  - Unas 4,5 bifurcaciones de `hyprctl` + 4,5 de `jq` por segundo, durante toda la sesión
  - Ambas ahora se suscriben al socket de eventos de Hyprland en `HyprEventWatch.sh`
  - Sólo se vuelven a renderizar cuando el estado que muestran cambia de verdad
  - `HyprLayoutModule.sh` lee el diseño por el socket, no con `hyprctl`
- El zoom por gesto ya no congela el compositor
  - El deslizamiento de 3 dedos ejecutaba `io.popen("hyprctl ...")` en el hilo del compositor
  - `io.popen` espera al hijo, así que la sesión se bloqueaba durante el viaje de ida y vuelta
  - Además escribía mediante `hyprctl keyword`, la forma heredada de hyprlang
  - Ahora un único par `hl.get_config` / `hl.config` en proceso, limitado a 1.0-16.0
- El diseño de monitores del portátil ya no lanza procesos desde el compositor
  - `user_laptops.lua` usaba `io.popen` para el respaldo del estado de la tapa
  - `connected_drm_connectors()` ejecutaba un `io.popen("ls ...")` por tarjeta DRM
  - El estado de la tapa ahora lee rutas fijas de sysfs, los conectores usan lecturas de archivo simples
- La actualización de la etiqueta de diseño ahora pasa por el socket de Hyprland
  - Waybar sólo vuelve a ejecutar un módulo personalizado mientras el script no se está ejecutando
  - Ambos módulos de estado son bucles, así que `signal: 8` nunca se disparaba
  - La etiqueta quedaba obsoleta hasta el siguiente cambio de espacio de trabajo
  - `ChangeLayout.sh` y el menú de diseño ahora emiten `custom>>kool:layout`
  - `hypr_emit_event` en `HyprIPC.sh` lo envía; el escucha vuelve a renderizar con él
- `HyprLayoutModule.sh` había perdido su ruta `change_layout`
  - `set_layout` llamaba a una variable vacía, así que el menú de diseño no fijaba nada
- El icono de luz nocturna se actualiza al cambiar, en lugar de sondear cada 3s
  - `custom/nightlight` volvía a ejecutar bash + pgrep cada 3s por una etiqueta manual
  - `Hyprsunset.sh` envía RTMIN+9 al cambiar y lee su estado sin `cat`
  - El módulo mantiene un intervalo de 60s para cuando hyprsunset sale fuera del script
- Las instalaciones existentes nunca recibieron el limitador de refresco de diseño
  - `copy.sh` protege `UserConfigs`, así que las copias distribuidas conservaban el código antiguo
  - `patches/70-user-laptops-refresh-throttle.sh` lo inserta en su sitio
- Dos barras de Waybar ya no se matan entre sí sus escuchas de estado
  - La guarda estaba indexada sólo por nombre de módulo, así que una segunda barra la reemplazaba
  - Waybar entonces informaba `stopped unexpectedly` y lo volvía a ejecutar cada 10s
  - Ahora está indexada por la barra padre; un escucha sale cuando su barra lo hace
- Una tapa de portátil cerrada ya no apaga su única pantalla
  - `user_laptops.lua` desactivaba el panel interno cada vez que la tapa se cerraba
  - Sin monitor externo eso dejaba la sesión sin ninguna salida
  - El panel ahora permanece encendido a menos que otro monitor pueda mostrar la sesión
  - `patches/80-display-layouts.sh` aplica la misma corrección a las instalaciones existentes
- Un `MonitorWatcher.sh` terminado ya no deja su propio bloqueo colgado
  - El flujo de eventos se ejecuta en un subshell de sustitución de proceso que le sobrevive
  - `9>&-` en la llamada dentro de `<(...)` dejaba abierta la copia guardada del fd 9 de bash
  - Así que el subshell retenía el flock y ningún vigilante podía arrancar hasta que socat terminara
  - El subshell ahora cierra el fd 9 con `exec 9>&-` antes de iniciar el flujo
- Las instalaciones existentes conservaban el antiguo `Monitor_Profiles/README`
  - Al actualizar se restaura desde la copia de seguridad, así que la copia distribuida nunca llega
  - `patches/81-monitor-profiles-readme.sh` añade las notas actuales en su lugar
  - Añade en lugar de reemplazar, así que las notas propias del usuario allí sobreviven
- Waybar ya no desaparece tras un reinicio
  - Una barra que acaba de recibir una señal puede quedarse mientras vuelca su núcleo
  - `pgrep` seguía encontrándola, así que el relanzamiento creía que ya había una barra activa
  - Se saltaba su propio lanzamiento, así que la sesión quedaba sin barra hasta el siguiente intento
  - `is_waybar_running` ahora ignora `Z` (terminado) y `D` (volcando núcleo)
  - Una parada espera a que la barra se vaya, y un reinicio fuerza el lanzamiento
  - `LidSwitch.sh` hace la misma pregunta antes de señalizar una barra
  - Issue: [#158](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/158)
    - Gracias de nuevo a Angel Spano @jasueh por la información para encontrar el problema
- El menú de búsqueda de atajos omitía atajos que estaban activos
  - `KeyBinds.sh` aplicaba expresiones regulares a los archivos de atajos con `keybinds_parser.py`
  - Imprimía el texto de origen, así que no podía ver lo que derivan los asistentes
  - Faltaban 12: 10 variantes de `SUPER SHIFT + número`, 2 conmutadores de tapa
  - Las teclas multimedia se leían como `xf86audiomute` en lugar de `XF86AudioMute`
  - El menú ahora lista los atajos que el compositor realmente tiene
  - Así que no puede quedarse corto, y sigue una anulación o un desvinculado
- El módulo `network#speed` de Waybar ya no ignora el clic derecho
  - El bloque `network` definía `on-click-right`, `network#speed` no definía ninguno
  - Waybar busca `config["network#speed"]`, no el módulo padre
  - La instancia ahora ejecuta `WaybarScripts.sh --nmtui`, igual que `network`
  - Issue: [#161](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/161)

## Añadido:

- Preajuste de animación `END4-smooth.lua`
  - De los dotfiles actuales de END4
  - https://github.com/end-4/dots-hyprland
  - Elimina tres curvas `expressive*Spatial` que nada referenciaba
  - Añade `global` y `fade`, que la fuente deja sin definir
  - Afecta a `fadeSwitch`, `fadeShadow`, `fadeGlow`, `fadeDim`, `fadePopups*`
  - Esos ahora toman el tiempo del preajuste, no los valores de serie de Hyprland
  - Retemporizado: `windowsIn`/`fadeIn` 4.9, `windowsOut`/`fadeOut` 2.9
  - `workspaces` 30, así que el deslizamiento es visiblemente más lento que el 7 de la fuente
- Preajuste de animación `PR43`
  - https://github.com/43PR/dotfiles
- Indicador para marcar la animación actual
- Indicador para marcar el modo actual de bordes arcoíris
  - `Kool_Quick_Settings.sh` marca el modo en vigor y lo preselecciona
  - El marcador se elimina antes de usar la elección como modo
- Indicador para marcar la selección actual en los demás selectores
  - `Kitty_themes.sh`, `Ghostty_themes.sh`, `RofiThemeSelector.sh`
  - `ChangeStarshipPrompt.sh` y `ZshChangeTheme.sh` no tenían ninguno
  - `ThemeChanger.sh` marcaba el tema pero nunca preseleccionaba la fila
  - `select-hyprview-layout.sh`, `MonitorProfiles.sh`, nivel de desenfoque de wlogout
  - El marcador se elimina de nuevo antes de leer una elección como nombre o ruta
- `config/hypr/scripts/tests/test-migrate-animations.sh`
  - Cubre el traslado de la animación desde `UserAnimations.conf` a Lua
  - 11 comprobaciones, desde un `XDG_CONFIG_HOME` en sandbox sin sesión
- `config/hypr/scripts/tests/test-installer-selections.sh`
  - Cubre el traslado del `@theme` de rofi y la restauración del preajuste de wlogout
  - 20 comprobaciones, desde un `XDG_CONFIG_HOME` en sandbox sin sesión
- `config/hypr/scripts/tests/test-rainbow-borders-menu.sh`
  - Cubre el indicador de bordes arcoíris y la eliminación del marcador
  - 11 comprobaciones, desde un `XDG_CONFIG_HOME` en sandbox sin sesión
- Pruebas de marcador para los cuatro selectores de temas
  - `tests/test-kitty-theme-menu.sh`, `tests/test-ghostty-theme-menu.sh`
  - `tests/test-starship-prompt-menu.sh`, `tests/test-zsh-theme-menu.sh`
  - Cada una asegura que el marcador nunca llega a una configuración, a un enlace o a `ZSH_THEME`
  - 20 comprobaciones, desde un `XDG_CONFIG_HOME` en sandbox sin sesión
- `patches/82-monitors-lua-reset.sh` recupera una instalación actualizada
  - Elimina un `UserConfigs/monitors.lua` que generó una versión anterior
  - Conserva una copia `monitors.lua.generated-backup-<date>` junto a él
  - Los diseños guardados viven en `display-layouts.json` y no se tocan
  - Se ejecuta una vez, así que un diseño aplicado después nunca se elimina
- Validación de sintaxis Lua en Ajustes rápidos (`Kool_Quick_Settings.sh`)
  - Valida automáticamente los archivos `.lua` editados con `luac -p` al cerrar el editor
  - Envía notificaciones de escritorio para errores de sintaxis, comprobación correcta, o si `luac` no está instalado
- `scripts/HyprIPC.sh` y `scripts/HyprEventWatch.sh`
  - Asistentes de socket, más el escucha de eventos que usan los dos módulos de estado
- `patches/60-user-laptops-nonblocking.sh`
  - Elimina las llamadas bloqueantes a `io.popen` de un `user_laptops.lua` instalado
- `patches/70-user-laptops-refresh-throttle.sh`
  - Añade el limitador de refresco de diseño a un `user_laptops.lua` instalado
- `waybar/configs/Matt-Legacy-config` y `waybar/style/Matt-bright-style.css`
  - Un diseño de barra superior construido sobre los archivos de módulos del proyecto vía `include`
  - `custom/menu`, `custom/power` y `tray` vienen de esos archivos
  - `custom/swaync`, `custom/hint`, `custom/keyboard` son pares icono/texto
  - Sólo la mitad de texto de un par ejecuta un script, así que los escuchas no pueden chocar
  - El estilo incluye su paleta gruvbox, así que se distribuye como un solo archivo
- Diseños de pantalla multimonitor
  - Un diseño pertenece a un conjunto de monitores, indexado por dispositivo, no por puerto
  - `SUPER + ALT + D` abre el menú; `SUPER + ALT + W` aplica el diseño `Work`
  - Un diseño que aplicas se escribe en `UserConfigs/monitors.lua`, que Lua carga
  - Así un diseño sobrevive a una recarga, un reinicio y un evento de tapa
  - Por diseño: on/off, modo, escala, rotación, posición, primario, barras de Waybar
  - `nwg-displays` está puenteado, y una ejecución que inicies tú mismo también se importa
  - El vigilante observa el propio `monitors.conf` de nwg y lo importa cuando cambia
  - Una ejecución que el menú no inició no deja archivo de pausa, así que se encuentra por nombre
  - El manejo de la tapa sigue en `user_laptops.lua`, que lee el mismo archivo
  - 568 comprobaciones se ejecutan desde ficheros JSON sin monitores conectados
- `Monitor Profiles` usa el mismo almacén de diseños
  - Desde Ajustes rápidos (`SUPER + SHIFT + E`), lista los diseños de este conjunto
  - `Monitor_Profiles/*.lua` se ofrece como importación unidireccional al almacén
- `patches/80-display-layouts.sh` activa la función en las instalaciones existentes
  - `copy.sh` sólo añade archivos `UserConfigs` que faltan, así que las ediciones nunca llegaban
  - Inicia `MonitorWatcher.sh` y añade los dos atajos de pantalla
- `config/hypr/scripts/tests/test-lua-syntax.sh`
  - Analiza cada archivo `.lua` bajo la configuración con `luac -p`
  - Un solo error de sintaxis en cualquier sitio se lleva por delante toda la carga de la configuración
  - Los archivos de `UserConfigs` se cargan mediante un `pcall`, así que ese fallo es silencioso
  - También detecta una copia suelta de un archivo roto dejada en el árbol de configuración
  - Informa y pasa donde `luac` no está instalado
- `Monitor_Profiles/Work.lua`, un perfil distribuido para copiar o editar
  - Una regla `preferred` / `auto` / `1` por salida, emparejada por puerto
  - Cubre `eDP-1`, `DP-1`..`DP-3`, `HDMI-A-1` y `HDMI-A-2`
  - Aplícalo desde Choose Monitor Profiles, luego `SUPER + ALT + W` lo aplica
  - `preferred` en lugar de `highres`: la elección del propio panel, siempre utilizable
- `waybar/configs/TOP-Garuda`, `waybar/style/Garuda.css`, `waybar/launcher.png`
  - Una barra superior Nord portada de una Waybar de Garuda Linux
  - `modules-left` abre con `custom/menu`, el menú de aplicaciones de rofi
  - Los indicadores de espacios de trabajo son números (`hyprland/workspaces#numbers`)
  - `modules-right` termina con `custom/power`, el menú de wlogout
  - `custom/power` es el módulo del proyecto, incluido vía `include`
  - `custom/menu` se duplica localmente para dibujar la imagen del lanzador
  - Mantiene la misma acción de rofi; sólo `format` difiere
  - `launcher.png` está en la raíz de waybar, donde `url()` lo resuelve
  - El estilo incluye su paleta Nord, así que se distribuye como un solo archivo

## Actualizado:

- `docs/HOWTO-Upgrade-Dotfiles.md` explica qué conserva una actualización
  - El tema de rofi, el preajuste de wlogout y los diseños de pantalla guardados
  - La traducción `.es.md` se mantiene sincronizada
- No añadas `require("monitors")` a tu configuración de Hyprland
  - `nwg-displays` 0.4.3+ escribe un hermano Lua en `~/.config/hypr/monitors.lua`
  - Esta configuración nunca carga esa ruta, así que el hermano queda inerte a propósito
  - Añadir el `require` lo activa y compite con `monitors.lua`
  - Su propio README sugiere esa línea para Hyprland 0.55+; ignórala aquí
- La documentación de diseños de pantalla ya no dice que una ejecución directa de `nwg-displays` se pierde
  - `README-display-layouts.md` y la guía operativa lo cubren en su lugar
- Se eliminó el valor predeterminado de teclado "pc105" de `user_settings.lua`
- `docs/HOWTO-Change-Keybindgs.md` ahora cubre la resolución de `dispatch(...)`
  - Documenta el mapeo del asistente en proceso y la forma nativa `hl.dsp.*`
  - Corrige los ejemplos de `["repeat"]` y `dispatch("pin")`
  - Señala que `LayoutKeybindDispatch.sh` y `LuaCycleWindow.sh` ya no existen
  - La traducción `.es.md` se mantiene sincronizada

## Eliminado:

- Las rutas muertas de cierre/apertura de tapa en `scripts/LidSwitch.sh`
  - Nada las llamaba: `user_laptops.lua` vincula el conmutador de tapa él mismo
  - Cerrar apagaba el panel sin ningún monitor externo que mostrara la sesión
  - Abrir reproducía una regla sin `disabled = false`, así que el panel seguía apagado
  - `lua/laptop-lid.lua`, el ejemplo que las vinculaba, ahora es sólo un puntero
- `scripts/LayoutKeybindDispatch.sh` y `scripts/LuaCycleWindow.sh`
  - Ambos se reemplazan por acciones en proceso en `lua/window_actions.lua`
  - `docs/Keybinds.md` nombra las acciones en proceso en lugar de los scripts
- `scripts/keybinds_parser.py`
  - 528 líneas de expresiones regulares que leían los archivos de atajos como texto
  - `lua/keybind_index.lua` registra en su lugar cada `hl.bind()` en la VM de Lua
  - `KeyBinds.sh` pide a ese módulo que vuelva a generar la lista antes de cada ejecución
  - Sin `python3`, sin analizar archivos, y sin lista que deje atrás un cambio en vivo

---

## v2.3.27.7

## Corregido:

- El menú de diseño de Hyprview era casi el doble de ancho de lo necesario
  - Anulación de anchura añadida en `select-hyprview-layout.sh`
- `configs/system_keybinds.lua` estaba desincronizado con la plantilla `lua/`
- `cursor:no_hardware_cursors` ahora usa 2 (auto) por defecto en `lua/settings.lua`
  - Los sistemas NVIDIA e híbridos ponen 1, y las VM ponen 1 en `lib_detect.sh`
- Los atajos que usaban nombres de despachador heredados no hacían nada en silencio
  - Desde 0.55 los antiguos nombres de despachador de hyprlang no son globales de Lua, así que `hyprctl dispatch resizeactive -50 0` se evalúa como `hl.dispatch(resizeactive -50 0)` y da error, mientras que la ruta `hl.dsp.exec_raw("resizeactive -50 0")` lanzaba un proceso llamado `resizeactive`, que no existe - ambos eran fallos silenciosos
  - Afectaba a `SUPER SHIFT + flecha` (redimensionar), `SUPER ALT + flecha` (intercambiar), `SUPER CTRL + F9..F12` (mover espacio de trabajo al monitor), `ALT + Tab` (traer al frente), `SUPER CTRL + J/L/H` (mover en grupo) y `SUPER + M` (`splitratio`)
  - Redimensionar e intercambiar ahora vinculan objetos de despachador nativos directamente (`hl.dsp.window.resize({ ..., relative = true })` y `hl.dsp.window.swap({ direction })`), el resto recibe manejadores `hl.dsp.*` explícitos, y `raw_dispatch_cmd` recurre a `hyprctl dispatch` en lugar de `hl.dsp.exec_raw` tanto en `configs/system_keybinds.lua` como en `lua/user_keybinds_helper.lua`
- Los atajos de mantener pulsado nunca se repetían
  - La opción de enlace de Lua es `repeating`; `["repeat"] = true` se ignora en silencio, así que el volumen, el brillo y los atajos de redimensionar se disparaban una vez sin importar cuánto tiempo se mantuviera la tecla
- Los Ajustes rápidos podían abrir un archivo de atajos que Hyprland nunca carga
  - `resolve_system_keybinds_file()` en `Kool_Quick_Settings.sh` prefería `lua/keybinds.lua`, una plantilla huérfana que `hyprland.lua` no carga, así que "Edit System Default Keybinds" editaba un archivo sin efecto; `KeyBinds.sh` también se lo pasaba primero a `keybinds_parser.py`
  - Ambos ahora resuelven `configs/system_keybinds.lua` primero, con `UserConfigs/system_keybinds.lua` y luego la plantilla antigua como respaldos de último recurso

## Añadido:

- `AGENTS.md`: reglas de proyecto para agentes de IA
- `config/hypr/lua/window_actions.lua` - reemplazos en proceso de los scripts auxiliares `float.all.samesize.lua` y `ScrollCycleColumnWidth.sh`, sin llamadas a `hyprctl` y sin analizar JSON
- `docs/LuaScriptsMigrationPlan.md` - el plan de migración de bash a Lua, notas de API verificadas, cola de trabajo y registro de finalización de la entrega a agentes

## Eliminado:

- Scripts auxiliares de atajos muertos y la plantilla de atajos huérfana
  - `scripts/ResizeActive.sh`, `scripts/LuaMoveWindowDirectional.sh`, `scripts/LuaFocusWorkspaceRelative.sh`, `scripts/LuaMoveWindowWorkspaceRelative.sh` y `scripts/LuaFullscreenMaximized.sh` no tenían llamadas activas
  - `scripts/LuaSwapWindow.sh` (bash + 2 `hyprctl` + una prueba de solapamiento de 25 líneas con `jq`) se reemplaza por `hl.dsp.window.swap`, que ya es un no-op cuando no hay ventana en esa dirección
  - `scripts/float.all.samesize.lua` lanzaba `hyprctl` cuatro veces y llevaba un decodificador JSON hecho a mano; ahora es `lua/window_actions.lua` ejecutándose dentro de la VM de Lua de Hyprland
  - `scripts/LuaAutoReload.sh` es redundante: Hyprland recarga la configuración Lua automáticamente cuando se guarda un archivo
  - `lua/keybinds.lua` y `lua/keybind_helpers.lua` nunca los cargaba `hyprland.lua`; duplicaban `configs/system_keybinds.lua` y llevaban el mismo fallo de despachador heredado

## Actualizado:

- Para que sea más fácil de encontrar, actualicé las descripciones de:
  - reinicio de waybar `SUPER ALT R`
  - Hyprview `SUPER CTRL TAB`

---

## v2.3.27.6

## Corregido:

- `cursor:no_hardware_cursors` nunca se activaba, ni siquiera en sistemas solo con NVIDIA
  - `scripts/lib_detect.sh` clasifica las GPUs a partir de la salida de `lspci -k`, y la coincidencia de proveedor AMD era `amd|advanced micro devices|ati`; la alternativa suelta `ati` coincidía con el "ati" de "compatible", y lspci describe todos los dispositivos VGA como "VGA compatible controller"
  - Así que `has_amd` valía 1 en cualquier máquina con un dispositivo VGA, la rama "Hybrid GPU detected" ganaba siempre y `no_hardware_cursors` quedaba forzado a 0 - nunca se ponía a 1, de modo que los usuarios de NVIDIA nunca obtenían el apaño de cursor por software
  - Las coincidencias de proveedor ahora usan límites de palabra (`\bintel\b`, `\b(amd|ati)\b|advanced micro devices`), de modo que los sistemas solo con NVIDIA toman la rama `no_hardware_cursors = 1`, mientras que los híbridos reales Intel/AMD + NVIDIA siguen obteniendo 0
- Las máquinas virtuales perdieron el ajuste `no_hardware_cursors = 1`
  - `detect_vm_adjust()` sólo descomentaba `WLR_RENDERER_ALLOW_SOFTWARE`; la versión en Hyprlang también forzaba `no_hardware_cursors` a 1 en las VMs, y ese paso se perdió al eliminar los destinos `.conf`
  - Las GPUs virtuales (virtio, VMware, VirtualBox) renderizan mal los cursores por hardware, así que la rama de VM ahora pone `no_hardware_cursors = 1` igual que la ruta de NVIDIA
  - Se ejecuta después de `detect_nvidia_adjust`, así que una VM con una GPU NVIDIA en passthrough también queda activada

---

## v2.3.27.5

## Corregido:

- El modo de bordes arcoíris (Rainbow Borders) se perdía al cerrar sesión
  - El modo se guarda en `~/.config/hypr/UserScripts/rainbow-borders.mode`, pero nada lo aplicaba al iniciar sesión, y `RainbowBorders.sh` es de un solo uso
  - `scripts/WallustSwww.sh` es el último en escribir `general:col.active_border` en cada cambio de fondo de pantalla/tema, así que reemplazaba el borde arcoíris por la paleta de Wallust y la elección sólo sobrevivía hasta el siguiente cambio de fondo
  - Se añadió `config/hypr/scripts/RainbowBordersStartup.sh`, que lee el archivo de modo y aplica el script correspondiente: `rainbow` / `wallust_random` / `gradient_flow` -> `RainbowBorders.sh` de un solo uso, `low_cpu` -> `RainbowBorders-low-cpu.sh` animado (deteniendo antes cualquier instancia previa), `disabled` -> deja el borde de Wallust intacto
  - Resuelve un `WAYLAND_DISPLAY` / `HYPRLAND_INSTANCE_SIGNATURE` utilizables antes de llamar a `hyprctl` y se desacopla con `setsid`, por lo que funciona tanto desde el hook de inicio de sesión como desde la pasada del fondo de pantalla
  - `WallustSwww.sh` lo llama justo después de su propia escritura del borde, `Refresh.sh` y `RefreshNoWaybar.sh` delegan en él en lugar de sus propios bloques inline de Rainbow Borders, y `startup.lua` lo llama una vez para un inicio de sesión en el que no se resuelve ningún fondo de pantalla
  - Una sola implementación, para que los llamadores no puedan divergir; si no hay archivo de modo, un `RainbowBorders.sh` presente sigue activando los bordes arcoíris, igual que la detección de Quick Settings
- Los comandos de inicio podían ejecutarse antes de que la sesión estuviera lista
  - `exec_once` sólo esperaba al socket de Wayland y a que existiera el archivo del socket de Hyprland, pero el socket aparece antes de que Hyprland termine de arrancar, así que los clientes podían inicializarse contra un compositor sin salidas todavía
  - La puerta de disponibilidad ahora también espera a que `hyprctl -j monitors` informe al menos una salida (con límite), sustituyendo el `sleep N` ad-hoc que los comandos de inicio necesitaban para sortear esto
  - Los comandos ahora se lanzan mediante `hl.exec_cmd` - la misma ruta que usaba el `exec-once` nativo - en lugar de `os.execute`, así que los clientes GUI, los applets de bandeja y los servicios D-Bus reciben el entorno de la sesión, una máscara de señales limpia y su propia sesión; ya no hacen falta `&` / `disown`, y el wrapper ya no depende de un shell de inicio de sesión (`sh -lc` -> `sh -c`)
  - La comprobación del marcador por sesión usa `test -e`, no `[ -e ... ]`: `hl.exec_cmd` entrega el comando a la ruta de ejecución de Hyprland, que expande globs sobre la cadena, y un `[` sin comillas es un glob de clase de caracteres, así que `[ -e <marcador> ]` nunca se evaluaba como test y cada entrada se omitía en silencio (sin marcador, sin log y sin comando)
    - Síntoma: añadir una entrada a `UserConfigs/user_startup.lua` parecía no hacer nada, y ninguna de las entradas de inicio del sistema (`nm-applet`, `quickshell`, `hypridle`, el vigilante del portapapeles, ...) arrancaba tampoco
  - `lua/startup.lua` ya no conserva su propia copia de `exec_once`; ambas listas de inicio llaman al compartido `lua/user_startup_helper.lua`, de modo que las listas del sistema y del usuario no pueden volver a divergir
- Un terminal autoarrancado desde `UserConfigs/user_startup.lua` podía quedar oculto en el espacio de trabajo especial al iniciar sesión
  - `scripts/Dropterminal.sh --startup kitty` lanza su terminal desplegable y luego sondea la ventana que debe adoptar; cuando aún no se había mapeado ninguna ventana `kitty-dropterm`, recurría a "cualquier ventana que haya aparecido desde el lanzamiento" - una diferencia de direcciones sin ningún filtro de clase
  - Al iniciar sesión ese respaldo se ejecutaba mientras arrancaba la entrada `kitty` del propio usuario, así que adoptaba la ventana de kitty normal, la registraba como el terminal desplegable y la movía a `special:scratchpad`, lo que parecía exactamente como si la entrada nunca se hubiera ejecutado
  - El respaldo ahora sólo acepta una ventana cuya clase (o clase inicial) coincida con el terminal lanzado - `kitty-dropterm` para kitty, el nombre del binario para cualquier otro - de modo que la ventana de `kitty` normal se deja donde se abrió

## Actualizado:

- `docs/HOWTO-Add-Apps-To-user_startup.lua` (inglés y español): documenta la puerta de disponibilidad, la ruta de lanzamiento `hl.exec_cmd`, que `&` / `disown` son innecesarios, y que Rainbow Borders es un modo de Quick Settings y no una entrada de inicio

---

## v2.3.27.4

## Corregido:

- `copy.sh` abortaba una ejecución exprés/de actualización cuando se iniciaba con un shell distinto de bash
  - Síntoma: `adjust_qt_quick_controls_style:27: no matches found: /usr/lib/*-linux-gnu/qt*/qml`, tras lo cual el script salía antes de copiar nada
  - Causa raíz: `copy.sh` es exclusivo de bash (`BASH_SOURCE`, `shopt`, `[[ ]]`, arrays), pero puede lanzarse como `zsh copy.sh --express-upgrade` (o `sh copy.sh` cuando `sh` es zsh), y zsh trata un glob sin coincidencias como un error fatal (`nomatch`); las comprobaciones de QML de Qt en `adjust_qt_quick_controls_style()` sólo coinciden en sistemas que incluyen esas rutas
  - `copy.sh` ahora se re-ejecuta bajo bash siempre que `BASH_VERSION` no esté definido, y sale con un mensaje claro si bash no está en `PATH`
  - Las comprobaciones de QML de Qt en `scripts/lib_detect.sh` ahora se expanden a nada cuando no coinciden con ninguna ruta (`null_glob` en zsh, `nullglob` en bash, restaurados después), de modo que los directorios opcionales se omiten en lugar de terminar la ejecución
  - `config/hypr/scripts/Polkit.sh` tenía el mismo bucle de glob sin coincidencias en su respaldo de Kvantum y recibió el mismo tratamiento

## Añadido:

- Icono de Bluetooth para las ventanas de Blueman en el módulo de espacios de trabajo de Waybar
  - `config/hypr/waybar/ModulesWorkspaces` ahora asigna `blueman-manager` y `blueman-applet` al icono de Bluetooth; ambos recaían antes en `window-rewrite-default`
  - El patrón de `blueman-manager` es `[Bb]lueman-manager` para que coincidan tanto las clases de ventana `blueman-manager` como `Blueman-manager`, siguiendo la convención del archivo para otras aplicaciones GTK como `[Pp]avucontrol` y `[Ss]potify`

## Eliminado:

- Código muerto de compatibilidad con Hyprlang que quedaba de la migración a Lua
  - `config/hypr/lua/user_overrides.lua` ya no escanea `UserConfigs/*.conf` (`WindowRules.conf`, `LayerRules.conf`) en busca de reglas activas sólo para imprimir el aviso "not loaded in Lua mode", y el asistente `has_active_hyprlang_content()`, ya sin uso, desapareció con él
  - El importador heredado de `UserConfigs/UserKeybinds.conf` - que reproducía las líneas `bind`/`unbind` mediante `hyprctl keyword` cuando faltaba `user_keybinds.lua` - se ha eliminado tanto de `config/hypr/lua/user_overrides.lua` como del shim que genera `scripts/migrate-hypr-to-lua.sh`

---

## v2.3.27.3

## Corregido:

- Se eliminó la infraestructura Hyprlang `.conf` que ya no tenía ningún archivo sobre el que actuar
  - `WallpaperSelect.sh` eliminó `modify_startup_config()`, que reescribía `UserConfigs/Startup_Apps.conf`; los fondos de pantalla en video se configuran en `lua/startup.lua`, donde está documentada la entrada de `mpvpaper`
  - `lib_detect.sh` ahora escribe sólo los destinos Lua de los ajustes de NVIDIA/VM (`lua/env.lua`, `lua/settings.lua`); los `sed` sobre `configs/ENVariables.conf`, `configs/SystemSettings.conf` y `hypr/monitors.conf` eran código muerto, y la regla `Virtual-1` que descomentaban ya se distribuye activa en `lua/monitors.lua`
  - `lib_prompts.sh` escribe la distribución de teclado sólo en `UserConfigs/user_settings.lua` y `lua/settings.lua`; los pasos sobre `UserSettings.conf` y `SystemSettings.conf` no hacían nada
  - Se eliminó `scripts/fix-systemsettings-lua.sh`, un script sin llamadas que regeneraba `configs/system_settings.lua` desde el ya eliminado `SystemSettings.conf` (su salida es idéntica al archivo distribuido)
  - Se actualizaron comentarios obsoletos en `TouchPad.sh`, `WallpaperCmd.sh`, `update_WindowRules.sh` y `keybinds_parser.py` que aún apuntaban a `.conf` eliminados
- Los clics de Waybar (terminal / gestor de archivos / btop / nvtop / nmtui) no hacían nada
  - `WaybarScripts.sh` aún exigía `UserConfigs/01-UserDefaults.conf`, eliminado junto con los demás archivos Hyprlang, por lo que salía con 1 y el mensaje "Configuration file not found!", dejando sin función a cada acción de Waybar que lo llama
  - Ahora obtiene `term` y `files` de `UserConfigs/user_defaults.lua`, después de `lua/user_defaults.lua` y por último de `$TERMINAL` / `$FILE_MANAGER`
  - `--term` (y las cargas de `btop` / `nvtop` / `nmtui`) delega en `LaunchTerminal.sh`, y `--files` en `LaunchFileManager.sh`, de modo que ambos usan las cadenas de respaldo de terminal / gestor de archivos instalados
  - También se eliminó la rama muerta de `01-UserDefaults.conf` en `apply_editor_selection_to_userconfigs()` de `scripts/lib_apps.sh`; el editor predeterminado se escribe sólo en `user_defaults.lua`

## Actualizado:

- La documentación de la wiki ahora refleja la estructura de configuración en Lua
  - Página nueva: [Estructura de configuración y migración de Hyprlang a Lua](./HOWTO-Configuration-Structure.es)
  - Las preguntas frecuentes (KooL, Monitores, NVIDIA, Temas y decoraciones, Terminal, Fondo de pantalla), los Atajos y el theming de QT ahora apuntan a los archivos `UserConfigs/*.lua` y usan sintaxis Lua en sus ejemplos

---

## v2.3.27.2

## Corregido:

- La suspensión se retrasaba ~30 s en cada suspensión, causado por `hypridle`
  - `systemd-logind` registraba `Delay lock is active (UID 1000/... PID .../hypridle) but inhibitor timeout is reached`, así que logind esperaba todo el `InhibitDelayMaxSec` (30 s en Ubuntu, 5 s en el valor predeterminado) antes de suspender
  - Causa raíz: hypridle libera su inhibidor de suspensión de tipo "delay" de logind sólo cuando `before_sleep_cmd` termina, y `before_sleep_cmd = loginctl lock-session` se bloquea cuando el bloqueo de sesión nunca se confirma (una instancia obsoleta de `hyprlock` llevaba 42 horas en ejecución)
  - `before_sleep_cmd` ahora ejecuta el bloqueo en segundo plano para que el inhibidor se libere de inmediato; `patches/25-hypridle-suspend-delay.sh` migra las instalaciones existentes y deja intacto un comando personalizado
  - Verificado: el retraso pasó de ~30 s a ~0,5 s, sin el mensaje de tiempo de espera del inhibidor y con la sesión aún bloqueada al reanudar
- Demonios `hypridle` duplicados también podían retrasar la suspensión
  - Cada instancia registra su propio inhibidor de suspensión "delay" de logind, así que dos duplicaban el manejo del inhibidor en la ruta de suspensión; aparecía un segundo demonio cuando el `hypridle.service` de la distribución ya estaba activo y `startup.lua` también lanzaba un `hypridle` directo
  - `startup.lua` ahora llama a `HypridleStartup.sh`, que inicia hypridle una sola vez (prefiriendo la unidad de usuario de systemd) y termina cualquier demonio duplicado, conservando la instancia propiedad de la unidad
  - `patches/25-hypridle-suspend-delay.sh` instala ese asistente y lo ejecuta una vez, de modo que una sesión ya en ejecución se deduplica sin volver a iniciar sesión

---

## v2.3.27.1

## Corregido:

- La ruta de `swaync` no se corregía en las actualizaciones
  - El `style.css` de swaync es un archivo propiedad del usuario que nunca se sobrescribe al actualizar, así que la corrección del repositorio nunca llegaba a las instalaciones existentes y swaync volvía en silencio a sus colores predeterminados
  - Se añadió un parche (`patches/30-swaync-wallust-import.sh`) para reescribir el `@import` de Wallust en las actualizaciones
- Waybar conservaba los colores del fondo de pantalla anterior tras cambiar de fondo
  - Causa raíz: Waybar sólo vuelve a leer su hoja de estilos cuando se recarga, y `WallustSwww.sh` nunca lo notificaba - el script reescribía `colors-waybar.css` y aplicaba los bordes de Hyprland en el propio proceso, así que los bordes seguían el fondo de pantalla mientras la barra se quedaba con la paleta anterior
  - Se nota sobre todo en la rotación automática de fondos (`WallpaperAutoChange.sh` -> `RefreshNoWaybar.sh`, que por diseño no toca Waybar) y en `WallpaperEffects.sh` / `WallpaperDaemon.sh`, que no ejecutaban ninguna actualización
  - `WallustSwww.sh` ahora recarga la barra en ejecución cuando la paleta ya está escrita (`waybar-msg cmd reload`, con `SIGUSR2` como alternativa); si la barra no está en ejecución, el arranque se deja a `WaybarStartup.sh`, y la recarga es una señal, no un reinicio
- Importaciones obsoletas de Wallust en los estilos instalados de Waybar podían sobrevivir a las actualizaciones
  - `copy.sh` actualiza `~/.config/hypr/waybar` (con reparación automática de rutas obsoletas), pero la acción de actualización del menú sólo hace `pull` del repositorio y ejecuta los parches
  - Añadido `patches/40-waybar-wallust-import.sh`, que repara las rutas `@import` de Wallust heredadas o con doble anidamiento en los estilos instalados de Waybar: el mismo tipo de fallo que tenía swaync
- Las reglas explícitas por salida de monitor se sobrescribían al iniciar sesión y al conectar pantallas
  - `UserConfigs/user_laptops.lua` aplicaba un respaldo sintético "preferred" a toda pantalla que no estuviera listada en `UserConfigs/monitors.lua`, y esa pasada se ejecuta al final en `hyprland.start` / `monitor.added` / `monitor.removed`, así que reemplazaba en silencio reglas explícitas como `Virtual-1 = 1920x1080@60`
  - `user_laptops.lua` ahora resuelve primero las anulaciones del usuario y recurre después a las reglas explícitas por salida de `hypr/lua/monitors.lua`; los comodines del archivo del sistema se dejan a la cadena de respaldo propia de Hyprland
  - Añadido `patches/50-monitor-layout-override.sh`, que aplica el mismo cambio a las copias instaladas (`copy.sh` protege los archivos existentes de `UserConfigs`) y deja el archivo intacto si no coincide con la estructura esperada

## Actualizado:

- Documentación sobre el traslado de Waybar a `~/.config/hypr/waybar` y sus consecuencias
  - `docs/HOWTO-Migrate-Waybar-To-Hypr` (en inglés y español): profundidad correcta de `@import` para cada archivo, migración automática y manual, y por qué la barra necesita una recarga para tomar los colores nuevos
  - `docs/Patching-UserConfigs.md` ahora documenta que los parches pueden apuntar a cualquier archivo de configuración del usuario, no sólo a `hypr/UserConfigs` / `hypr/UserScripts`

---

## v2.3.27

## Corregido:

- Error de configuración de `ghostty` al arrancar
  - También se corrigieron temas faltantes
  - Añadido el cambio de desenfoque a `patches/`
  - Causa raíz: el `theme = "Catppuccin Mocha"` predeterminado distribuido se resuelve contra `~/.config/ghostty/themes` y `share/ghostty/themes`; las distribuciones que empaquetan Ghostty sin su colección de temas incorporada (Gentoo, algunas compilaciones mínimas/Flatpak) no instalan ninguna de las dos, así que el tema nunca podía resolverse
  - Se incluyó `Catppuccin Mocha` en `config/ghostty/themes/` y se instalan los temas incluidos en `~/.config/ghostty/themes` desde `copy.sh` (los temas del usuario nunca se sobrescriben)
  - Añadido `GhosttyThemeGuard.sh`: valida el tema activo y recurre a los colores del fondo de pantalla (wallust), o a los predeterminados simples, cuando no puede resolverlo, y luego indica a Ghostty que recargue. Se ejecuta al iniciar sesión desde `startup.lua` y es idempotente
  - `Ghostty_themes.sh` ahora sólo ofrece temas que realmente se resuelven en el sistema
  - Se reemplazó el obsoleto `background-blur-radius` por `background-blur` en las configuraciones distribuidas (Ghostty 1.3 lo renombró; se conserva la intensidad anterior)
  - Fuente predeterminada de Ghostty fijada a `JetBrainsMono Nerd Font Mono` con `Symbols Nerd Font Mono` como respaldo
  - `patches/20-ghostty-background-blur.sh` migra las instalaciones existentes en su sitio, sólo cuando la clave antigua está presente
  - `patches/21-ghostty-font.sh` actualiza las configuraciones existentes de Ghostty para usar JetBrainsMono Nerd Font Mono y migra las referencias a fuentes no estándar
- `copy.sh` sincronizaba correctamente las aplicaciones de quickshell sin sobrescribir las aplicaciones o widgets del usuario.
- Reemplazadas las llamadas a `io.open`/`io.popen` por la API de Lua
  - Esto evita bloqueos y congelamientos de Hyprland cuando el código está activo
    - Bloqueos/tirones observados en las transiciones de fondos de pantalla
    - El zoom (acercar/alejar) bloqueaba Hyprland
- Gesto de zoom con el ratón causaba el bloqueo de Hyprland
  - Gracias a Angel Spano `@jasueh`
- Restauradas las funciones del ratón en `overview` de Quickshell
  - Gracias a `@nettucui` por el código para solucionarlo
- El menú de wlogout era demasiado corto para mostrar todas las opciones
- Otra causa de waybars duplicadas
- NixOS instalaba el archivo de configuración incorrecto de fastfetch
- El color de fondo de Kitty era rojo brillante
- El servicio de Waybar no se reiniciaba con `Refresh.sh`
- Hyprland-Dock no se alternaba (on/off) de forma fiable
- Detección de versión mejorada en `copy.sh`
- Waybars duplicadas al iniciar sesión (aún reproducible en Ubuntu y Gentoo)
  - Causa raíz: un inicio de sesión en portátil dispara varios eventos `monitor.added`/`monitor.removed` a la vez
  - Cada evento ejecutaba `LidSwitch.sh refresh`, que recurría a `Refresh.sh` cuando Waybar aún no estaba activo
  - Esas ejecuciones concurrentes de `Refresh.sh` mataban y relanzaban Waybar sin ningún bloqueo compartido, así que ambas barras sobrevivían
  - `WaybarStartup.sh` ahora es dueño del ciclo de vida de Waybar y serializa cada arranque/reinicio en un único bloqueo, y gana un modo `--restart` además de una limpieza de instancias duplicadas
  - `Refresh.sh` delega en `WaybarStartup.sh --restart` en lugar de su propio kill+lanzamiento sin bloqueo
  - `LidSwitch.sh refresh` ahora agrupa las ráfagas de eventos y sólo señaliza una barra en ejecución (`SIGUSR2`), arrancándola mediante el script de inicio bloqueado cuando falta
  - `user_laptops.lua` limita los refrescos posteriores al diseño para que una ráfaga de inicio se reduzca a uno
- `LidSwitch.sh` usaba la forma heredada `hyprctl dispatch dpms on`
  - El analizador de Lua la rechaza, así que DPMS nunca llegaba a activarse durante el manejo de tapa/refresco
  - Cambiado al despachador `hl.dsp.dpms`
- El proceso `find` en `copy.sh` consumía disco y CPU excesivamente
  - El proceso ahora finaliza en 0.1ms
- Las animaciones no cambiaban realmente
- La variable de terminal `$term` no estaba entrecomillada adecuadamente, causando fallos al iniciar
- Configuración de `kitty` trasladada completamente a `.config/hypr/UserConfigs`
- Problema potencial con `lockscreen.sh` sin cerrar sesión
  - Si hypridle muere, el estado se actualiza pero no se activa el bloqueo
  - La actualización de información meteorológica también ha mejorado
  - Ya no se mata/reinicia hypridle, usando en su lugar la inhibición de wayland
    - Mantiene activo el servicio de hypridle
  - Gracias a `Jitendra dara @jitendradara12` por encontrar esto y proponer la solución
- Nuevos temas de wlogout no cerraban sesión correctamente
- Corregido tema de wlogout enviando notificaciones al iniciar sesión
- Corregido Hyprsunset permaneciendo activado tras reiniciar y fallando al alternar
  - Cambiado el manejo de alternancia para usar IPC de `hyprctl hyprsunset` para ajustes fluidos y sin parpadeos
  - Añadido asistente de terminación robusto con respaldo de `SIGKILL` para prevenir procesos bloqueados
  - Corregida la detección de estado de Waybar para respetar el archivo de estado en lugar de forzar 'on' siempre que el demonio esté ejecutándose
  - Añadida limpieza al inicio para asegurar que procesos remanentes de sesiones anteriores se restablezcan al estar desactivados
- `ALT + SHIFT` no funcionaba para cambiar la distribución del teclado
  - Actualizada la normalización de modificadores y atajos para usar modificadores y teclas canónicos
- Teclas multimedia `stop/pause/play` no funcionaban
  - Actualizado `system_keybinds.lua` para solucionar esto
- Fondo de pantalla negro al reanudar o abrir la tapa del portátil
  - Añadido refresco posterior al diseño en `user_laptops.lua` y `LidSwitch.sh refresh`
- Waybar no se mostraba en el monitor externo al cerrar/abrir la tapa ("espacio reservado pero sin barra")
  - Recarga Waybar mediante `SIGUSR2` tras cambios de diseño para actualizar coordenadas de superficie y recrear barras
- Solucionado respaldo de escala de monitor en `user_laptops.lua`
  - Utiliza `default_fallback.scale` / `auto` en lugar de fijar escala 1 para que las pantallas HiDPI/4K de portátiles conserven el escalado adecuado
- `copy.sh` recreaba el archivo eliminado `Startup_Apps.conf`
  - Actualizado `scripts/lib_apps.sh` para apuntar a `user_startup.lua` para `asusctl`, `blueman` y `ags`
  - Eliminada edición obsoleta del cursor en `Startup_Apps.conf` de `scripts/lib_detect.sh`
  - Protegido `WallpaperSelect.sh` cuando `Startup_Apps.conf` está ausente
  - Retirado el hook obsoleto `ensure_keybinds_init` para el flujo dinámico de atajos en Lua
- Corregido `awww` para aleatorizar transiciones realmente
- Gran retraso y bloqueo del IPC de Hyprland al cambiar temas
  - Código en hyprlang eliminado y reemplazado con Lua
  - Gracias a Angel Spano `@jasueh`
- Los scripts personalizados no se preservaban en las actualizaciones
- `WindowRules` no se migraban
- Soporte para `nwg-look` para configurar temas / iconos
  - ELIMINADOS `DarkLight.sh` y `ApplyThemeMode.sh`
  - Trabajo para simplificar enormemente la gestión de temas
  - Estas dos características introducían muchos problemas y complejidades
- Tema global ahora persistente
  - Opción agregada para volver al tema por fondo de pantalla
- Orden de carga de aplicaciones predeterminadas corregido
  - Variables de usuario ahora cargadas correctamente antes de los atajos de teclado
- Directorio de Wallust trasladado a `~/.config/hypr/wallust`
- `swaync` reiniciado con `SIG1`
  - `swaync` no tiene un manejador para esa señal
  - Añadido servicio `systemd --user` y recargas de IPC in-place en su lugar
  - Previene condiciones de carrera y bucles de bloqueo del servicio
  - Gracias a @hyperion-ak por encontrar y corregir esto
- `eDP-1` prefijado causaba que la restauración tras suspensión fallara y se perdieran configuraciones personalizadas
- Entradas prefijadas en scripts de retroiluminación
- Detección de touchpad, teclado numérico y deslizadores táctiles
  - Gracias a @goldyfruit por las correcciones
- `copy.sh` intentaba actualizar `~/.zprofile`
  - Sistemas NixOS con Home Manager utilizan enlaces físicos de solo lectura
  - Actualizado `copy.sh` para manejarlos y no salir con error
- Limpieza de lint de los scripts de shell — todos los `*.sh` ahora pasan `shellcheck --severity=error`
- `Polkit.sh` usaba `local` fuera de una función
  - Bash lo rechazaba, por lo que el respaldo de Kvantum QML nunca se ejecutaba
  - Ahora es una asignación simple para que `QT_STYLE_OVERRIDE=Fusion` se aplique cuando sea necesario
- `Polkit-Diag.sh` nunca reportaba errores al escribir el override
  - La redirección absorbía la salida del comando, así que `Details:` siempre quedaba vacío
- La lista de emojis de `RofiEmoji.sh` hacía que el script no fuera analizable
  - `bash -n`, shellcheck y shfmt fallaban con él
  - La lista se movió a un here-doc entrecomillado; contenido sin cambios
- `RofiThemeSelector-modified.sh` volvía a dividir rutas de temas con espacios
  - El flag del tema ahora se pasa como array en lugar de una cadena que se re-divide
- El mensaje de salida de `KeyboardLayout.sh` mezclaba `$@` dentro de una cadena entrecomillada
- Vistas previas de GIF en `HyprlockWallpaperSelect.sh` y `WallpaperSelect.sh`
  - `"$pic_path[0]"` ahora es `${pic_path}[0]` para que el selector de fotogramas de ImageMagick sea inequívoco

## Actualizado:

- Un sistema de parches para `UserConfig` y `UserScripts`: permitirá realizar actualizaciones importantes sin sobrescribir los cambios del usuario.
- `Cliphistory.sh` mejorado
  - Corregidos problemas de entrecomillado
  - Mejorado el manejo de errores y de imágenes
- El menú de Rofi Emoji muestra primero los más usados recientemente
  - Gracias a `@BenedettiLucca` por el PR
- Añadido `remember_window_size no` a `kitty.conf`
  - En Kitty v0.49+, la división de ventanas abre el terminal sin este ajuste
  - Gracias a `@卄乇尺ㄩ'ㄩ尺` por publicarlo
- Documento HOWTO sobre cambio de iconos y temas
  - Se corrigió información errónea sobre el uso de variables de entorno
- Añadida verificación de si `wallpaper-bank` ya está instalado y al día
  - Gracias a JoshuaRVLS por la corrección
- Actualización exprés (express upgrade) eliminó preguntas redundantes
  - Editores de texto y visuales
  - Ajuste de reloj Waybar 12/24h
- Actualización completa eliminó preguntas redundantes
  - Restauración de configuraciones basadas en hyprlang
- Eliminado código de hyprlang de `hypr/scripts`
- Iniciada la eliminación de archivos de configuración basados en hyprlang
- Kitty tenía un exploit remoto cuando `enable_remote_control = yes`
  - Ahora está deshabilitado por defecto
- Movido `$HOME/.config/waybar` a `$HOME/.config/hypr/waybar`
  - Scripts y temas actualizados
  - `copy.sh` ahora verifica enlaces rotos y los actualiza
- Brillo del teclado mejorado entre diferentes fabricantes
- Detección automática de hardware en touchpads
- Detección de luz de fondo en Waybar mejorada
- Detección de cambio de tapa de portátil mejorada con soporte para múltiples monitores
- Tema global ahora persistente
  - Opción de menú para desactivar y volver al tema según el fondo de pantalla
- `WindowRules.conf` no se utiliza en modo Lua
  - Archivo actualizado para apuntar al archivo .lua
  - También añadido `WindowRules.conf` al proceso de migración adecuadamente
- Movido `~/.config/wallust` a `~/.config/hypr/wallust`
  - Fase 2 del traslado de directorios comunes de configuración para Hyprland

## Añadido:

- Función auxiliar `submap` para facilitar la creación y gestión de submapas
- Gracias a `@Treinator` por el código
- `copy.sh`: la actualización rápida ahora copia los archivos de waybar.
- Indicador de submap activo en Waybar
  - Oculto cuando no está en uso
  - Muestra el nombre del submap activo
- Script `Fix-Fedora-45-overview.sh`
  - Las librerías de Qt requieren `quickshell-git` para resolver errores
    - `qs: symbol lookup error: qs: undefined symbol: _ZN23QUntypedPropertyBindingC1EP23QPropertyBindingPrivate, version Qt_6.11_PRIVATE_API`
- Tema de Wlogout - `hadi493` adaptado del repositorio `hadi493/wlogout`
  - Completamente acreditado en los archivos fuente
- Tema de Wlogout de `hadi493` pero con iconos de `LordWorm1996`
- Animación `Hyprland - OEM Default`
  - Animación ligera y de bajo consumo desde el archivo predeterminado de Lua
- Temas de `wlogout`
  - Gracias a `@Mr-Hasan-Hamid`
    - Por el código y ejemplos
    - Hay un menú para seleccionar el tema con `SUPER+CTRL+W`
- Menú Administrar aplicaciones predeterminadas (Manage User Defaults)
  - Desde el menú Ajustes rápidos (Quick Settings)
    - Establecer por defecto:
      - Editor de texto
      - Editor gráfico
      - Administrador de archivos (thunar, etc.)
      - Motor de búsqueda predeterminado para el atajo de búsqueda
        - Menú desplegable con lista de motores comunes
        - No todos usan el mismo formato de URL
    - Valida que las aplicaciones estén instaladas
- Documentación:
  - Atajos de teclado (Bindings)
  - Reglas de ventanas (Window Rules)
  - Añadir aplicaciones al inicio
  - Cómo instalar y actualizar KoolDots
    - En inglés y español

---

## v2.3.26.5

- Corregido:
  - Selector de distribución de teclado `ALT + SHIFT`

---

## v2.3.26.4

- Corregido:
  - Atajos de teclado faltantes o incorrectos
    - Kitty
    - Agrupar/Desagrupar
  - Atajos de teclado rotos
    - SUPER-R (Preajustes de columna en diseño scrolling)
    - SUPER-G (Agrupar/Desagrupar)
    - SUPER-ALT-Rueda del ratón (zoom)
- Añadido:
  - Documentación para sobrescribir temas GTK e iconos
    - En inglés y español

---

## v2.3.26.3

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
- `system_keybinds.lua` no se copiaba en las actualizaciones
- `togglesplit` en modo Lua
- Puntos y coma faltantes en `style.css` de swaync
- `SUPER+CTRL L/R/U/D` actualizado a la API actual
- Código de preservación para `UserConfigs`
  - El código de migración era otra vía para sobrescribir archivos del usuario
- `hypridle` actualizado para comandos en Lua
- Compatibilidad con variantes y modelos de teclado

## Actualizado:

- Control mejorado de las unidades del clima
  - Ahora tiene una variable a nivel de sistema
  - El alternador de unidades de Waybar ahora lee el valor actual
  - Cambiar el valor reinicia la variable de entorno de systemd

## Añadido:

- Más código defensivo para la migración a Lua
- Más ejemplos en `.config/hypr/UserConfigs/user_keybinds.lua`

---

## v2.3.26.1

## Corregido:

- Código de preservación para `UserConfigs`
  - El código de migración era otra vía para sobrescribir archivos del usuario
- `copy.sh` no sobrescribe `monitors.lua`
- Resuelta condición de carrera en `awww-daemon`
- Limpieza de código obsoleto en `initial-boot.sh`
- Controles de brillo para teclados retroiluminados
- Gestos táctiles en el flujo de trabajo Lua

## Añadido:

- Atajos de teclado para subir/bajar el brillo
  - `CTRL+ALT+` con las teclas `-/+`
- Archivo `.luarc.json` en los subdirectorios de LUA
  - Algunos editores reportarán `undefined global hl`

## Actualizado:

- Se volvieron a añadir los atajos de brillo para portátiles

---

## v2.3.26

## Añadido:

- `docs/HOWTO-Upgrade-Dotfiles.md` y traducción al español
- `nwg-dock-hyprland` tematizado según el fondo de pantalla
- Script de Lua `float.all.samesize.lua` (`SUPER + CTRL + ESPACIO`)
- Guía para logotipo gráfico en `fastfetch`
- `docs/Keybinds.md` con todos los atajos de teclado predeterminados
- Soporte para `qs-hyprview` con selector de diseño en Rofi

## Corregido:

- La configuración o el estilo de Waybar se restablecían al actualizar (corrección 2)
- Eliminada una posible condición de carrera en `awww-daemon`
  - Gracias a: @hyperion-ak por las correcciones
- Eliminado código muerto de `initial-boot.sh`
  - Gracias a @silesai
- Al volver del `modo juego` no se restauraban los valores de decoración del usuario
- `remove master` en `master layout` generaba un error de ejecución de Lua
- Los colores de `cava` y del cava de `waybar` no se sincronizaban con el fondo de pantalla
- El cierre de sesión desde el menú de energía se quedaba en pantalla negra
- Mejorados `RofiBeats.sh`, `RofiCalc` y `RainbowBorders-low-cpu`
  - Más compatibles con Lua y con un endurecimiento mejorado
- Los temas de `OMZ` cambiaron. `copy.sh` los comprueba y los descarga
- `copy.sh` no reemplazaba los archivos de sistema de Lua cuando ya se estaba en el flujo de trabajo Lua
- Waybars duplicadas en Debian Forky+
- `Float-all-windows.sh` en modo Lua no alternaba entre flotante y mosaico
- Error tipográfico en el menú de cambio del prompt de starship
- `read` de más en `build-awww.sh`
- `Toggle-Active-Windown-Audio.sh`
  - Actualizado para funcionar en el flujo de trabajo Lua
- `Tak0-Per-Window-Switch.sh` para el flujo de trabajo Lua
- `ToggleOpactiy.sh` en el flujo de trabajo Lua
  - Añadidos más niveles de opacidad
  - Añadidas notificaciones de escritorio
- `ChangeBlue.sh` en el flujo de trabajo Lua necesitaba el flag `-r`
  - Añadidos niveles de desenfoque `Disbled, Low, Medium, High, Ultra`
  - En el flujo de trabajo Lua los enlaces existentes no funcionaban
- Corregido un segundo problema en yazi
- Variables de entorno no establecidas en el flujo de trabajo Lua
- El cierre de sesión no funcionaba en el flujo de trabajo Lua
- `togglesplit` en el flujo de trabajo Lua
- Waybar no se reiniciaba tras el tema oscuro/claro en Debian
  - Gracias a @tomirgang por la corrección
- No todos los relojes de Waybar alternaban correctamente entre 12 h y 24 h
  - Gracias a @tomirgang por la corrección
- `hyprpolkitagent` fallaba al arrancar en el inicio de sesión
  - Parcheado `Polkit.sh` para comprobar el servicio de systemd
  - Intentaba ejecutar el agente dos veces, provocando el fallo
- Corregido `ChangeBlur.sh` para ser compatible con el flujo de trabajo Lua
- Una corrección de Waybar provocaba dos barras en Debian. Corregida la corrección
- Arranque de Waybar retrasado en Fedora cuando no se usa la sesión `hyprland-uwsm`
  - Encontrados varios problemas con Fedora a causa de `waybar.service` en Fedora
  - Rehechas las secuencias de arranque
  - Añadida una comprobación condicional para `ags`, que provocaba errores cuando no estaba instalado
- Actualizadas las secuencias de arranque y los scripts de fondo de pantalla y tema para eliminar los retrasos de arranque de Waybar
- Archivo de arranque de Lua predeterminado actualizado para igualar los cambios de Hyprlang hechos para Waybar
- El script de migración a Lua edita correctamente `~/.config/hypr/UserConfigs/monitors.lua`
- El script de migración a Lua no traducía los monitores desactivados al formato Lua
  - Es decir, para las pantallas de portátil `eDP-1`
- Corregido `Spring-Curves.lua`
  - Hyprland v0.56+ cambió los tiempos de los muelles
- Corregido el script `RainbowBorders` para funcionar con la configuración Lua
- Corregido el script de migración a Lua para forzar `SHIFT` en mayúsculas
  - La API de Lua no permite `shift`
- Atajos de teclado duplicados
- `copy.sh` sobrescribía el fondo de sddm y el fondo de pantalla
  - También se eliminó la pregunta sobre restaurar `Hypridle`
- La imagen de fondo de rofi no se actualizaba en el flujo de trabajo Lua
- Algunos valores de bezier de animación fuera de rango
  - Corregidos los archivos de configuración tanto de hyprlang como de Lua

## Actualizado:

- Añadido margen inferior a `nwg-dock-hyprland`
- `nwg-displays` eliminado, se añade `Edit monitor config` en los ajustes rápidos
- Configuración de Yazi para soportar las nuevas APIs de la versión actual
  - Se respaldó el antiguo archivo `main.lua` para versiones anteriores de yazi
- El menú de diseños muestra los atajos actuales de cada diseño
- Acortado el tiempo de arranque de `waybar`
- `copy.sh`
  - Usa Lua por defecto en una instalación nueva
  - Las actualizaciones y la actualización exprés ahora migran Hyprlang a Lua
  - También convertirá `UserConfigs/*.conf` a Lua
- `qs-hyprview` movido a `alt - tab`
  - No entrará en conflicto con `alt - tab` usado en las aplicaciones
- `copy.sh` para no sobrescribir todas las configuraciones al actualizar
  - menú de rofi, tema de kitty/ghostty, waybar, fondo de pantalla, etc.
  - También se eliminan las opciones de restauración de kitty / ghostty
    - Esos archivos de configuración ahora están en UserConfigs
- Menú de Ajustes rápidos en submenús y enlaces rápidos
- Añadido un script para alternar `qs-hyprview`
  - Comprueba si está en ejecución y, si no lo está, lo reinicia
- Los archivos de configuración de Quickshell ahora son compatibles con todas las versiones de Debian
- Los archivos de configuración de QuickShell estaban bloqueados en Trixie
  - Trixie ahora soporta quickshell, se eliminó el bloqueo
- `overview` de QuickShell actualizado a la versión actual
  - Uno de los problemas corregidos es mover aplicaciones entre espacios de trabajo
  - `overview` no se ha actualizado en este proyecto desde hace mucho tiempo

## v2.3.25

## Corregido

- Los atajos de selección de panel fallan en la configuración de lua
- atajos duplicados para el terminal
- Creado script envoltorio para `thunar`
  - No siempre arrancaba en la configuración lua de Debian
- atajos de teclado en el diseño scrolling
- `copy.sh` no copiaba todos los archivos lua
- `WallpaperEffects.sh` en la configuración lua cambiaba el tema, no sólo el fondo de pantalla
- atajos de teclado del sistema en la configuración LUA
- manejo de SUPER-Q para cerrar la ventana activa en la configuración LUA
- manejo de atajos de teclado en la configuración LUA
- efectos de fondo de pantalla no restauraba el fondo de pantalla original
- selector de fondo de pantalla restablecía la hoja de estilo de waybar
- Refactorización del código de diseño:
  - Los diseños ahora son por monitor/espacio de trabajo
  - Cuando estableces un modo de diseño, p. ej. scrolling
  - Actualizará el archivo `~/.config/hypr/workspaces.conf`
  - Por lo tanto será persistente en el próximo inicio de sesión
  - El diseño actual se muestra en la esquina superior izquierda
  - Esto corrige el problema al establecer `workspaces.conf` manualmente
    - Cuando seleccionabas un diseño desde el menú, los atajos no coincidían
    - Además, antes el diseño se aplicaba globalmente
      - Gracias a `@aki` por encontrar y reportar este problema
- WIP: Corrigiendo problemas de espaciado de iconos en Waybar
- Waybar arrancaba y luego se reiniciaba al iniciar sesión
  - Cambiado el orden de inicio, `ThemeMode.sh` se ejecuta antes del arranque de waybar
  - Esto restaura la elección de tema claro/oscuro del usuario antes de que arranque waybar
- LUA: `QT_STYLE_OVERRIDE` en LUA estaba codificado a `kvantum`
- LUA: Corregido `LuaAutoReload.sh` no activaba los cambios al guardar
- LUA: `lua_user_overides.lua` no cargaba `system_keybinds.lua`
- `xdg-desktop-portal-hyprland` aparece como fallido tras una actualización de CachyOS
  - Un error de regresión en CachyOS está causando el problema
  - La compartición de pantalla no funciona como resultado
  - Creé un script para crear la anulación hasta que publiquen la corrección
    - En el directorio `Hyprland-Dots`
      - A menudo ubicado en `~/Arch-Hyprland=/Hyprland-Dots`
    - Ejecuta el script `config/hypr/scripts/Add-override-Hyprland-Portal.sh`
      - También subiré el script al servidor de Discord
- Los portátiles híbridos NVIDIA tienen problemas con los cursores y GDM
  - Añadido código más defensivo con respaldos
- El fondo de pantalla dinámico ahora también es por monitor

## Corregido:

- Deshabilitada la regla de capa para swaync
  - Causaba un desenfoque excesivo del fondo
- Regla de ventana para `qcalculate-gtk`
  - Tenía la misma regla que `gnome-calculator`, necesitaba su propio tamaño
- Mejoras en el traspaso del cursor en híbridos NVIDIA
  - Habilita respaldos de Xcursor y refresco opcional de setcursor en portátiles híbridos

## Añadido:

- Comprobación de instalaciones existentes de `KoolDots`
  - Las distros ahora distribuyen hyprland con flujo de trabajo LUA
  - El `copy.sh` anterior no deshabilitaba `~/.config/hypr/hyprland.lua`
  - Tras la instalación de KoolDots no arrancaba, resultando en pantalla negra
  - Ahora lo comprueba y hace una copia de seguridad del directorio `.config/hypr`
- Menú de Rofi para seleccionar el prompt de starship
  - Requiere que starship ya esté configurado y en ejecución
  - El menú está en el menú de Ajustes rápidos `SUPER SHIFT E`
- Menú `config/rofi/config-layout.rasi` para el menú Change Layout
- `.config/hypr/scripts/kooldots-add-ssh-agent.sh`
  - creará un servicio de usuario de `systemd` para almacenar claves ssh
- Archivos de configuración de ejemplo de `starship`
  - `copy.sh` ahora los copia a `.config/starship`
  - Se añadirá el menú más adelante
- Archivos de animación migrados de hyprlang a lua
- Scripts de lanzamiento para `$term` y `$files`
  - Los scripts comprueban la presencia o los fallos
  - Tiene varios respaldos para cada uno
    - kitty, ghostty, wezterm, alacritty, konsole, gnome-terminal
    - Thunar,dolphin,nautilus, $term -e yazi
- Añadidos los archivos UserConfig LUA adicionales
  - `user_settings.lua`
  - `Window_rules.lua`
  - `layer_rules.lua`
  - `user_laptops.lua`
  - `user_env.lua`
  - `user_defaults.lua`
  - Etc..
- El script de migración a LUA migrará los UserConfigs al formato LUA
- Atajo de teclado `SUPER + ALT + F` para maximizar la ventana en el diseño `scrolling`
- Atajo de teclado `SUPER+R` para alternar el ancho de columnas en el diseño `scrolling`
- Reglas de espacio de trabajo LUA de ejemplo para establecer el diseño por monitor/espacio de trabajo
  ```lua
      hl.workspace_rule({ workspace = "1", monitor = "HDMI-A-1", layout = "scrolling" })
      hl.workspace_rule({ workspace = "1", monitor = "HDMI-A-1", layout = "dwindle" })
      hl.workspace_rule({ workspace = "1", monitor = "HDMI-A-1", layout = "master" })
      hl.workspace_rule({ workspace = "1", monitor = "HDMI-A-1", layout = "monocle" })
  ```
- Versiones de ejemplo en `hyprlang` (.conf) también
  ```ini
      workspace = 1, monitor:HDMI-A-1, layout:scrolling
      workspace = 1, monitor:HDMI-A-1, layout:dwindle
      workspace = 1, monitor:HDMI-A-1, layout:master
      workspace = 1, monitor:HDMI-A-1, layout:monocle
  ```
- Elemento de menú en Ajustes rápidos, (SUPERSHIFT + E) para establecer el fondo de Hyprlock
- La alternancia de tema claro/oscuro ahora es persistente
  - Al inicio comprueba y restaura la selección
  - `config/hypr/scripts/DarkLight.sh`
  - añadido archivo de estado persistente:` ${XDG_STATE_HOME:-$HOME/.local/state}/hypr/theme_mode`
  - mantiene la sincronización heredada con` ~/.cache/.theme_mode` para compatibilidad
  - por defecto Dark cuando no existe estado guardado
  - añadidos flags:
  - `--apply-current`
  - `--mode Dark|Light`
  - `--no-notify`
  - `--preserve-wallpaper`
  - conservado el comportamiento normal de alternancia para uso manual
  - `config/hypr/scripts/ApplyThemeMode.sh`
  - asistente de inicio que ejecuta:
  - `DarkLight.sh --apply-current --preserve-wallpaper --no-notify`
  - `config/hypr/configs/Startup_Apps.conf`
  - añadida llamada de inicio para volver a aplicar el modo guardado:
  - `exec-once = sh -c 'sleep 4; sh $HOME/.config/hypr/scripts/ApplyThemeMode.sh'`
  - `config/hypr/lua/startup.lua`
  - añadido comando de inicio equivalente para el flujo de inicio de Lua

  ## Actualizado:
  - Movidos `UserScripts/Wallpaper*.sh` y `ZshChangeTheme.sh` a `$scriptsdir`
    - Son scripts del sistema no destinados a la modificación por el usuario
  - Archivado `UserScripts/Tak0-Autodispatch`
    - No está soportado y ya no es necesario
  - Restablecido el atajo para pantalla completa y maximizar
    - `SUPER + F` es maximizar
    - `SUPER + SHIFT + F` es pantalla completa
    - Ahora funciona en todos los diseños
  - Habilitado el temporizador de 12 min para apagar el monitor
    - Durante mucho tiempo ha estado deshabilitado por defecto
    - La opción de suspensión sigue deshabilitada
  - Cambiado `$HOME` a `${XDG_CONFIG_HOME:$HOME}`
    - Conforme al estándar, especialmente con `UWSM`

---

- `Hyprlock.conf` y `Hyprlock-1080.conf` fueron eliminados, vueltos a añadir

## v2.3.24

## Corregido:

- El valor predeterminado de `awww` no funcionaba para monitores de pantalla ancha
  - El valor predeterminado es `resize --crop`
  - Scripts de fondo de pantalla hechos deterministas respecto al monitor
    - Sólo anular el valor predeterminado no funcionará para pantallas no ultrapanorámicas
    - También añadida variable de anulación UserConfig para forzar el valor predeterminado si es necesario
  - Gracias a **CateDesu** por encontrar el problema y los parámetros correctos
  - Encontrados algunos casos límite y corregidos
- Tras la migración a LUA
  - Problemas de cierre de sesión:
    - el cierre de sesión dejó de funcionar
    - Larga demora de 20s+ para cerrar sesión al usar SDDM
  - Atajos de teclado duplicados
  - el código de persistencia del diseño falló
- Los colores de `cava` se recargan dinámicamente con el cambio de fondo de pantalla
- Actualizado `initial-boot.sh` para establecer `prefer-dark `
  - Esto pondrá las aplicaciones flatpak en oscuro
  - PortalHyprland ahora también tiene el código del portal de ubuntu
- Añadido el script `scripts/DisableWaybarService.sh`
  - Algunos SO / distros añaden un `waybar.service` para gestionar waybar
  - Esto rompe la tematización y los reinicios de waybar
- `scripts/lib_copy.sh` no conservaba el directorio `UserConfigs`
- Ruta de importación incorrecta en el archivo `.config/waybar/style/ML4W/glass.css`
- El script de migración no creaba correctamente el archivo `system_settings.lua`
- El cierre de sesión en NixOS.
  - Añadido respaldo si hyprshutdown no está instalado o falla
  - Corregidos problemas de rutas donde no todas las opciones de cierre de sesión usaban`Logout.sh`
- Eliminadas las sentencias sleep del inicio para recortar el tiempo de inicio de sesión
- Icono de red en waybar invisible
  - Cambiados los archivos CSS, está mejor pero habría que revisarlo
- Problemas de waybar en NixOS:
  - Servicio de waybar del usuario habilitado
    - `install.sh` lo comprueba y lo deshabilita al instalar
    - `Refresh.sh` ahora también soporta el servicio systemctl
      - En NixOS el arranque de waybar está envuelto, `Refresh.sh` también se encarga de eso
- El analizador de `UserConfigs` confundía el tamaño de borde 1 con un valor true/false
- `UserConfigs/user_decorations.lua` no se importaba correctamente
- Mis atajos de teclado personalizados se incluyeron en los valores predeterminados por error
  - Eliminados tanto de los archivos .lua como .conf
- Tema por fondo de pantalla y tema global
  - Ninguno actualizaba waybar ni los colores de los bordes
  - Ajustados los colores en la hoja de estilo `Wallust-Chrome-Fustion.css`
    - El espacio de trabajo actual se mostraba como una mancha de un solo color
- Migrate-hypr-to-lua a script lua
  - No manejaba correctamente la lista de variables `$scriptDir`
- Carga de `UserConfig/user_keybinds.lua`
- Importación duplicada de atajos de teclado
  - leía `lua/keybinds.lua` y `UserConfigs/configs`
  - Actualizado `Kool_Quick_Settings.sh`
    - Sólo lee los directorios `configs` y `UserConfigs`
- MonitorProfile para `eDP-1-disable.lua` incorrecto
  - Cambiado a `disable = true`
- `copy.sh`
  - No manejaba `hyprland.lua` correctamente
  - Volvía a copiar los archivos `*.conf` cuando LUA estaba habilitado
  - `monitors.lua` no se copiaba al directorio `UserConfigs`
  - `MonitorProfiles.sh` no estaba preparado para la configuración LUA
- `scrpts/migrate-hypr-to-lua.sh`
  - No convertía `monitors.conf` ni `workspaces.conf`
  - Resumen mejorado para mostrar lo convertido y lo que queda nativo
    - Es decir, `hyprlock.conf` y `hypridle.conf` siguen usando `.conf`
- `DropDownterminal`
  - Creado `silent-mode` para el inicio
    - Ahora va directamente a specialworkspace
  - Añadir soporte lua rompió el hyprlang heredado
  - Parte Dos: Corregida la corrección para funcionar en el flujo de trabajo lua
  - Parte Tres: `DropDownterminal.sh` salía al ocultar, no persistía
- El atajo de teclado de cierre de sesión y el cierre de sesión desde el menú no funcionan en la configuración LUA
- Problema de lógica en el script de migración
- Descripción actualizada para el atajo de teclado de cierre de sesión/salir
  - Sólo decía `exit`, si buscas `logout` no se devuelve nada
- Proceso de migración mejorado para hacer copia de seguridad y mover correctamente los archivos .lua
  - `/.config/hypr/lua` son los archivos fuente prístinos
  - El script de migración convertirá los archivos .conf a .lua
    - Luego mueve las configuraciones del sistema a `.config/hypr/configs`
    - Luego mueve las configuraciones del usuario a `.config/hypr/UserConfigs`
    - Conservando los cambios del usuario en actualizaciones posteriores
- El ancho del campo de `JavaManger.sh` cortaba la versión del JDK
- `Tak0-Autodispatch.sh`
  - Código reescrito para soportar la configuración LUA
- `Tak0-Per-Window-Switch.sh`
  - Tenía un error de sintaxis
  - Añadido soporte tanto para configuraciones Hyprlang como LUA
- Directorios XDGDATA incorrectos para flatpak
- `Gamemode.sh`
  - Soporta tanto configuraciones HYPRLANG como LUA
- `Float-all-windows.sh`
  - Funciona con HYPRLANG y LUA
- Script `MonitorProfiles.sh` para funcionar con LUA o HYPRLANG
  - Añadidos también perfiles adicionales
    - Virtual-1 1920x1080
    - Virtual-1 2560x1080
    - HDMI-A-1 High Refresh Rate
    - eDP-1 disable
- Importación heredada de `UserKeybinds.conf`
- Script `Toggle-Active-Windown-Audio` para funcionar con el flujo de trabajo LUA
- `layerrules` hacía que los menús se vieran terribles
- Manejo de quickshell vs. ags en `OverviewToggle.sh`

## Actualizado:

- OpenSuse ya no está soportado
- Actualizados los valores predeterminados de lua para deshabilitar el fondo de pantalla de hyprland al inicio
- `ENVariables.conf` y `env.lua`
- Script de migración para crear/conservar nombres correctos de reglas de ventana
- Función LUA para manejar el conmutador de la tapa y habilitar/deshabilitar la pantalla del portátil
- Gracias a `@star` en el servidor de Discord `TheBlackDons`
- Descripción del atajo de teclado de `hyprsunset` para incluir `hyprsunset`
  - Hace que sea más fácil de encontrar en la herramienta de búsqueda de atajos de teclado
- `ExternalBrightness.sh`
  - Tomado de código modificado por `@RAH-iĐ905`
  - Detecta monitores, y compatible con LUA

## Añadido:

- Elemento del menú del sistema para alternar el reloj de 12/24h de waybar
  - En Editar ajustes del sistema `SUPER + SHIFT + E`
  - Busca `waybar`
- Configuración de `yazi` en `copy.sh`
- Widget de Waybar para diseños
  - Muestra el diseño actual
    - `D` para `dwindle`
    - `S` para `scrolling`
    - `M` para `Monocole` (M mayúscula)
    - `m` para `master` (m minúscula en un círculo)
  - Al hacer clic en el icono aparece el menú para seleccionar el diseño
- Creados módulos lua auxiliares para los archivos lua de `UserConfigs`
  - `user_keybinds_helper.lua`
  - `user_startup_helper.lua`
  - `user_window_rules.lua`
  - `user_layer_rules.lua`
  - `user_decorations.lua`
    - Esto elimina los archivos lua básicos de configuración del usuario
    - El `user_keybinds.lua` generado ahora sólo tiene la configuración de atajos
    - Eliminar todo el código de configuración y las funciones facilita la edición
    - Además, cualquier actualización del código de atajos del usuario se hace fuera de `UserConfigs`
      - El directorio `UserConfigs` se conserva en las actualizaciones
- `SUPERCTRL + G` para el selector de temas de ghostty
- Selector de temas de Kitty en `Kool_Quick_Settings` para coincidir con la entrada de ghostty
- `.luarc.jsonc` y `hl.meta.lua` (Gracias a @Tony,btw) por este último
- Esto eliminará los errores `function not defined` en los LSP de editores que soportan LUA
- Y proporcionará información de funciones también con editores configurados correctamente
- Soporte para el editor `$VISUAL`
- Establecer la variable de entorno a tu editor gráfico anulará `$EDITOR`
- Puedes usar `neovide`, `code/codium`. `geany`, `emacs` etc
- Proporcionando un entorno más rico y más rápido.
- Creado un archivo `keybind_helpers.lua`
  - Movidas todas las funciones auxiliares que podrían necesitar edición
  - Esto limpia el archivo `keybinds.lua` para que sea más amigable y fácil de editar
- Editado `keybinds.lua` para que sea más fácil de entender y editar
  - Añadido un bloque de encabezado claro “Enlaces editables por el usuario”.
  - Atajos agrupados con etiquetas de sección:
  - Lanzadores de aplicaciones y scripts de utilidad
  - Controles de ventana/sesión
  - Controles de diseño y mosaico
  - Teclas de audio/multimedia/hardware
  - Atajos de captura de pantalla
  - Redimensionar/mover/intercambiar/agrupar ventanas
  - Navegación/asignación de espacios de trabajo
  - Atajos de arrastre/redimensionado con el ratón
- `Javamanger.sh`
  - Gestiona instancias de tiempo de ejecución de Java
  - Primera pasada, sólo probado para Arch
    - Añadido código para otras distros, necesita pruebas
- Script auxiliar `logout.sh` para llamar a `hyprshutdown`
  - Añadido pkill de `waybar`, `awww-daemon` y `swww-daemon` antes de `hyprshutdown`
- Opción de menú para `LayerRules` en el menú de Ajustes rápidos

## Eliminado:

- Archivos "-config-v3.conf" para
  - `WindowRules.conf/lua`
  - `LayerRules.conf/lua`
    - Ya no son necesarios
- Anulaciones de terminal de rofi codificadas en las configuraciones de temas
  - `themes/KooL_dwm.rasi`
  - `dwm-config-horiz.rasi`
  - `dwm-config-vert.rasi`
- Gracias a [@TeaJhay](https://github.com/TeaJhay) por encontrar esto

## Varios:

- Comenzada la planificación de cambios en el código de Wallust para soportar v4.0
- `wallust v4.0.0` no es retrocompatible
- Parece haber más opciones pero las paletas de colores son peores en mi opinión
- Se sugiere a los usuarios actuales fijar wallust en v3.5.2

## Relacionado con la migración a Lua:

- Mejorados el mover/redimensionar y el intercambio de ventanas usando llamadas nativas
  - Gracias a `TheAhumMaitra`
    - Su código LUA es mejor que el mío
    - Probablemente "tomaré prestado" más ;)
    - https://github.com/TheAhumMaitra/Aurora
    - https://github.com/TheAhumMaitra
- Reglas de capa movidas a su propio archivo `LayerRules.conf`
  - Añadidas reglas adicionales de `TheAhumMaitra`
  - Configuración LUA actualizada en consecuencia
- Comenzado el proceso de migración a LUA
  - Creado `scripts/migrate-hypr-to-lua.sh`
  - El script convierte `configs` y `UserConfigs` a LUA
  - Los respalda en directorios locales
  - Permite una opción de reversión para restaurar los archivos de configuración de hyprlang
- Haciendo que el script `Kool_Quick_Settings.sh` reconozca LUA/HYPRLANG
- Separados los archivos LUA de `hypr/configs` y `hypr/UserConfig`
- Añadido encabezado de proyecto a todos los archivos .LUA
- El script de migración añadirá eso también a los archivos .conf convertidos
- Analizador de atajos de teclado actualizado para soportar LUA
- Corregido el redimensionado por atajo de teclado, SUPERSHIFT= + teclas de flecha
- Luego modificado ese script para soportar el redimensionado con el ratón
  - SUPER + botón izquierdo del ratón para mover
  - SUPER + botón derecho del ratón para redimensionar

## v2.3.23

- Cambiado el GUI de `whiptail` a colores oscuros
  - Algunos terminales renderizaban incorrectamente y hacían el menú ilegible
- Añadidos más iconos a `ModulesWorkpaces`
- Eliminado lo siguiente de los ajustes de hyprland:
  - `vfr` -- Habilitado por defecto
  - `psuedotile` -- En el diseño `dwindle`
  - A partir de Hyprland v0.55 generarán errores de configuración
- `OverviewToggle.sh` no comprobaba correctamente el servicio quickshell
  - Encontrado por `@TeaJhay`
  - Se cambió el script para buscar `qs` en lugar de `quickshell`
- La versión mínima de Hyprland ahora es v0.54.x
  - La adición de scrolling y monocle requiere 0.54 o superior
  - Actualizado el banner de advertencia al ejecutar `copy.sh`
- Añadida comprobación de `kde-polkit`
  - Con KDE instalado, los usuarios reportaron fallos de escalada
  - `kde-polkit` se bloquea impidiendo la escalada de privilegios
- Añadido `.config/hyprland/scripts/Polkit-Diag.sh`
  - Ejecuta una serie de comandos de solo lectura para diagnosticar problemas de polkit
- Corregidos errores de sintaxis en algunos archivos CSS de waybar
  - Lo que debería haber sido `<TAB> color`
  - Era `\tcode` Causado por un mal buscar y reemplazar
  - Provocaba que waybar se bloqueara
- Actualizado `Keyhints.sh`
  - Faltaban los diseños `scrolling` y `monocle`
- Corregido el orden de visualización del atajo de cambio de diseño
  - Mostraba `master` después de `dwindle`
  - El orden correcto es `dwindle`, `scrolling`. `monocle`, `master`
- Añadida documentación sobre cómo hacer que el GUI de `ventoy` funcione correctamente
  - Parece ser un bug conocido
  - `https://github.com/ventoy/Ventoy/issues/3570`
- Corregido el problema de la larga pausa al iniciar la pantalla de bloqueo
  - En `~/.config/hypr/UserScripts/WeatherWrap.sh`
    - Puse la comprobación de la caché del clima en segundo plano
    - Acorté los tiempos de espera de red para ping y curl
- Cambiado `ERROR` por `NOTE` al instalar los dotfiles por primera vez
  - El directorio de copia de seguridad no existe pero se reporta como error
  - Gracias a `@moukhtar22` por encontrar y reportar esto
- Eliminado el tiempo de espera `grace` de los archivos `hyprlock*.conf`
  - Ahora solo es compatible en la línea de comandos
  - También se actualizó la salida de `#image` y `#label`
    - Requieren un espacio después del `#`
- Corregido: al establecer el fondo de pantalla por monitor al restaurar, ambos tienen el mismo fondo de pantalla
  - `WallpaperDaemon` solo rastreaba un fondo de pantalla
  - Añadido el fondo de pantalla actual por monitor
- Añadido: soporte para efectos de transición con `awww`
- Añadido: `rofi-ssh-menu` `SUPER + S`
  - Lee los hosts desde `$HOME/.ssh/config`
  - También puedes añadir claves SSH a ese archivo
  - Incluyendo solo para hosts locales y otro para tus repositorios, por ejemplo
- Eliminado: algunas referencias residuales de `Jakoolit`
- Añadido: regla de ventana e icono para `shelly`, instalador de aplicaciones unificado para arch
- Añadido: regla de ventana para la aplicación de control de audio `hyprwcenter`
- Actualizado: archivos CSS de Waybar para usar `font-size 14px`
  - Waybar v15.x no admite `font-size 99%`
- Añadido: script para deshabilitar la función Turbo de la CPU Intel
  - `$HOME/.config/hypr/scripts/disable.cpu.turbo.sh`
  - El turbo de la CPU a menudo pone el ventilador al máximo y luego baja lentamente
  - Muy ruidoso, ocurre aleatoriamente. Las generaciones 11.ª/12.ª son notorias por este problema
  - Debe añadirse al inicio del usuario según sea necesario
- Corregido: atajos de teclado duplicados
- Corregido: el atajo de teclado `rofi beats` no funcionaba

## v2.3.22

- Corregido: problema con la fuente de Kitty
  - Gracias a `@JasonNero` por la corrección
- Habilitado `touch on tablet` en `hypr/configs/SystemSettings.conf`
- Actualizado `copy.sh` para admitir `ghostty`
- El directorio de configuración de ghostty ahora se respalda
- Restauración de la configuración de ghostty añadida a las opciones de restauración
- [S3cBar0n](https://github.com/S3cBar0n) actualizó `WallpaperSelect.sh`
  - Muestra el nombre del archivo de la imagen aleatoria y el fondo de pantalla actual
  - ¡Gracias por el apoyo a Kooldots!
- El proyecto `SWWW` está archivado, se pasa a `AWWW`
  - Es compatible en funciones y sintaxis
  - Ya tiene algunas correcciones añadidas
  - Se creó un script de inicio para comprobar `awww-daemon` o recurrir a `swww-daemon`
  - Se sugiere que todos eliminen `swww` y lo reemplacen por `awww`
    - Esto ya se ha hecho en `NixOS-Hyprland`, pero tienes que actualizar a la compilación actual de la rama main
- Corregido: larga demora al actualizar los colores tras cambiar el fondo de pantalla
- Añadidos más iconos de aplicaciones para `WaybarWorkspaces`
  - Emacs
  - Nautilus
  - Se establece un nuevo icono predeterminado de terminal con una X roja si no hay icono disponible
- Corregida la demora en el script `ScreenShot.sh`
  - Eliminados los comandos `sleep` existentes
  - Se movió el audio `Sound.sh` a segundo plano
  - Esto se relaciona con el [problema](https://gitlab.freedesktop.org/pipewire/pipewire/-/issues/5155) de `pipewire`
- Corregida la demora en `Sounds.sh`
- Ahora usa `paplay` para los sonidos
- Reescrita la lógica central de `DropDownterminal.sh`
  - Ya no usa `specialworkspace`
  - Las actualizaciones de Hyprland parecen romper la lógica antigua
  - El desplegable parpadeaba al ocultarse
- Corregido el interruptor `all float`
  - El comando antiguo quedó obsoleto
  - Reemplazado por un script `Float-All-Windows.sh` en el archivo `Keybinds.conf`
- Corregido el nombre del paquete para `waybar-weather`
- Añadido el diseño `scrolling`
- Añadido el diseño `monocle`
- Experimentando con algunas reglas de capa adicionales
- Mejorando los temas basados en el fondo de pantalla
  - Resultados más consistentes
  - Reduciendo el tiempo para que el cambio surta efecto
- Corregidos varios archivos de estilo de waybar con colores inconsistentes
- Actualizado el script `ChangeLayout` para scrolling
  - Requiere Hyprland v0.54+
- Añadidos dos atajos de teclado para el diseño scrolling como inicio
  - `SUPERSHIFT + comma` -- Intercambiar columnas
  - `SUPERSHIFT + period` -- Moverse a la siguiente columna
  - `SUPERALT + H` -- Desplazamiento horizontal
  - `SUPERALT + V` -- Desplazamiento vertical
- Actualizado `togglesplit` a `layoutmsg,togglesplit`
  - El formato antiguo quedó obsoleto, con 0.54 no es compatible
    - Sin errores, simplemente no funciona
- Corregidos muchos de los problemas de color de las waybars basadas en WALLUST
  - Los colores de primer plano/fondo eran el mismo color claro
- Kitty ahora tiene una opción "Sin color/sin tema"
- Actualizados los encabezados de los scripts a:
  - KoolDots
  - Añadido el nombre del proyecto y la URL
  - También se añadió la información de licencia GPLv3 a cada archivo
- Añadidos nuevos temas de Rofi:
  - dwm Horizontal (antiguo estilo clásico de dmenu)
  - dwm Vertical (dmenu con una pequeña lista desplegable)
  - TokyoNight
- Cambiado el nombre de los dotfiles de `fastfetch` a `KoolDots`
- El archivo ENVvariables tenía variables de QT5CT y QT6CT
  ````#Added style ENV for kvantum
   env = QT_QPA_PLATFORMTHEME,qt6ct
   env = QT_STYLE_OVERRIDE,kvantum```
  ````

## v2.3.21

- Añadido script de `@ivy` y `@sl1ng` para alternar el audio en la ventana activa
  - `$HOME/.config/hypr/scripts/Toggle-Active-Window-Audio.sh`
  - El atajo de teclado es `SUPER + SHIFT + H` (hush)
  - Añadida comprobación de `pactl`, de lo contrario el atajo de teclado falla en silencio
- Añadida comprobación de ubunutu v26.04 en el inicio
  - Por razones aún desconocidas waybar no arranca sin esto
  ```
  exec-once = /usr/libexec/xdg-desktop-portal-hyprland &
  exec-once = /usr/libexec/xdg-desktop-portal &
  exec-once = waybar
  ```
- Actualizado `waybar-weather`
  - Creados archivos predeterminados en `.config/waybar-weather`
    - Puedes sobrescribir manualmente los ajustes o los proveedores
    - Los valores predeterminados deberían funcionar para la mayoría de usuarios
  - Añadida pregunta durante la instalación para establecer las unidades de temperatura `metric` o `imperial`
  - Añadido elemento de menú en Ajustes rápidos para alternar las unidades
    - Nota: tras cambiar las unidades, haz clic en el widget del clima para actualizarlas
- Actualizado el aspecto del archivo de configuración compacto de `fastfetch`
- Corregida la ausencia de tooltips cuando `waybar cava` está en ejecución
  - ¡Gracias a Max Gangel por la corrección!
- Añadida comprobación de `rsync` en `copy.sh`
- Corregidas dos hojas de estilo más con colores fijos que se rompían con el tema global
- Corregidas las reglas de ventana para `zapzap`
- Añadidas traducciones al francés
  - Documentación movida a las ubicaciones correctas de i18n
  - Gracias a @Loris383v
- Corregido que `waybar-cava` iniciara muchos procesos nuevos
  - Al cambiar de configuración de waybar, los procesos antiguos permanecían
  - Esto es especialmente malo con varios monitores
  - El nuevo código mata los procesos de `waybar-cava` al refrescar
- Corregido el establecimiento de los valores predeterminados de SDDM/fondo de pantalla/Waybar en actualizaciones/instalaciones
- Añadida regla de ventana para juegos de proton-launcher
- Añadida regla de ventana para CachyOS Kernel Manager
- Añadida regla de ventana para la aplicación CachyOS Hello
- Añadida regla de ventana para la aplicación CachyOS Package Installer
- Añadida la herramienta de captura de pantalla `Hyprshot` configurada para captura por región
  - `ALT + S` guarda en el portapapeles y en `~/Pictures/Screenshots/`
  - No todos los teclados tienen la tecla `PrtScr`
  - `hyprshot.sh` es rápido, sencillo, sin sonido de campana del sistema
- Corregido que las aplicaciones CLI iniciadas desde rofi como `htop`, `btop` se iniciaran con `xterm`
  - Esto hacía que las aplicaciones se ejecutaran en modo claro con fuentes diminutas
  - Ahora se inician con `kitty`
- Añadido `RainbowBorders-low-cpu.sh` alternativo
  - Basado en código de `DemiGoD`
  - Añadí variables para un control más fino
  - Algunos ajustes para reducir aún más la CPU
  - Añadido `-h/--help`
  - Añadido `--run-once` para establecer RainbowBorders pero sin animación
- Añadido 'TOP-ddubs-simple-bar'
- Corregido el formato CSS en `ML4W-Glass.css`
- Añadido atajo de teclado para "Static Rainbow border"
  - Ejecuta `RainbowBorders-low-cpu --exec-once` para establecer el borde arcoíris sin animación
  - Actualizada la regla `Picture-in-Picture`
    - Funciona correctamente con `Brave` y otros navegadores chromium
      - Gracias a `Goodborn` por la corrección

## v2.3.20

- Versión de corrección de errores
- Corregido problema con express-update
  - Omitía el código para eliminar duplicados entre sistema y usuario
  - Ahora comprueba duplicados en la versión <= 2.3.19
  - Mejorado el código de comprobación para un mejor emparejamiento entre sistema y usuario
  - Fusionada la actualización de `tak0dan` al script `Tak0-Autodispatch.sh`
  - Eliminada la configuración obsoleta de `nvim`. Nunca se copiaba, pero no era necesaria

## v2.3.19

- 2026-01-20
- Se corrigió el CSS para formatear el módulo `custom/nightlight`
- Se corrigió el padding en algunos archivos CSS

- 2026-01-19
- Se eliminó "Set wallpaper SDDM prompt"
- Al cambiar el fondo de pantalla ya no aparece un aviso para establecerlo en SDDM
- Ahora es una opción de menú dentro del menú Ajustes rápidos `SUPER SHIFT + E`
- Se corrigieron las hojas de estilo `Glass`

- 2026-01-16
- Se añadió `Rainbow Borders sub memu`
  - Código proporcionado por [brunoorsolon](https://github.com/brunoorsolon)
  - Ahora hay varios modos para la función Rainbow Borders
  - `Disabled`, `Wallust Color`, `Rainbow`, `Gradient flow`
  - Gracias por la contribución
- Se deshabilitó `RainbowBorders.sh` por defecto
- Usa el menú de ajustes rápidos `SUPERSHIFT + E` para habilitarlo y seleccionar el modo

- 2026-01-15
- Se crearon configuraciones de waybar para el estilo ML4W Glass
- `TOP & Bottom Summit - glass`
- `Default Laptop - Glass`
- `Everforest - Glass`
- Se corrigió el menú de express-update
- Se corrigió `Toggle Rainbow`, que marcaba el archivo equivocado

- 2026-01-13
- Se añadió la opción `Toggle Rainbow borders` al menú de ajustes
- En `SUPERSHIFT+E` busca `Rainbow`
- Alternará el estado actual y ejecutará `Refresh.sh` para iniciar o detener
  - Gracias a @Arkboi por sugerirlo.
  - Más adelante, si hay más ajustes como este, crearé un menú nuevo

- 2026-01-11
  - Se mejoró el tema `ML4W Glass`
    - Ahora tiene un aspecto de degradado 3D adecuado
    - Color de luz nocturna basado en el tema
  - `copy.sh` ahora es más modular
    - Scripts auxiliares en el directorio `scripts`, uno por función
    - Hace que `copy.sh` sea más pequeño (de 1200 líneas a 800 hasta ahora)
    - Más fácil de mantener en el futuro

- 2026-01-09
  - Corregido: latencia del analizador de atajos de teclado
    - Se cambió la lógica de análisis a python en lugar de bash
    - También se corrigieron los duplicados al desasignar y volver a asignar atajos de teclado
      - Ej. Cambiar el atajo de teclado de `file manger`
        - Tanto el atajo antiguo como el nuevo aparecían en el menú de atajos
  - Añadido: `--express-update` a `copy.sh`
    - `./copy.sh --express-update`
    - Esto omitirá algunas de las preguntas
      - Actualizar el fondo de pantalla de SDDM
      - Descargar el fondo de pantalla del repositorio
        - Es probable que ya se hiciera al instalar o en una actualización anterior
      - Restaurar las configuraciones del usuario :
        - `Weather.sh` y `Weather.sh`
        - `Rofibeats.sh`
        - etc.
      - Recorta automáticamente los directorios de copia de seguridad, dejando solo la última copia de seguridad
      - Esto reduce drásticamente el tiempo/esfuerzo para actualizar los dotfiles
        - La mayoría de los usuarios no restauran estos archivos personalizados en las actualizaciones

- 2026-01-08
- Corregido: la carátula de MPRIS en el centro de notificaciones de Sway solo medía 10 píxeles
  - Ajustada a 96 píxeles
  - Gracias a @godlyfas por corregirlo
- Corrección de scripts
  - `TouchPad.sh` nunca expande `$TOUCHPAD_ENABLED` (y no carga el archivo que lo define)
  - `Volume.sh` tiene varios errores de control del micrófono (argumentos `pamixer` incorrectos, nombre de función con errata, cargas útiles de notificación no válidas) que rompen la alternancia del micrófono y la respuesta del volumen.
  - `DarkLight.sh` borra las rutas de tema de Qt en cada ejecución porque las variables de paleta de `qt5ct/qt6ct` están comentadas.
  - `KooLsDotsUpdate.sh` contiene una cadena `notify-send` mal formada que hace fallar el script cuando no se detecta ninguna versión local.
  - `Distro_update.sh` ejecuta `sudo apt upgrade` fuera de la ventana de kitty, así que el flujo de Debian/Ubuntu nunca termina dentro del terminal.
  - `Hypridle.sh` ahora lanza `hypridle` en segundo plano (`& disown`) al habilitar el demonio, evitando que el comando de alternancia deje colgado Waybar.
  - `RofiSearch.sh` verifica que `jq` esté disponible, captura explícitamente la consulta del usuario y la codifica como URL mediante `jq` `@uri`,
    - abre el motor de búsqueda configurado con la consulta codificada en lugar de descartar el término.
  - `Sounds.sh` ahora prueba `pw-play`, luego `paplay` y después `aplay`, emitiendo un error claro si no hay ninguno instalado, así que el script ya no llama al inexistente pa-play.
  - `Tak0-Per-Window-Switch.sh` ahora registra el PID del escucha en `~/.cache/kb_layout_per_window.listener.pid` y lo reutiliza si sigue en ejecución, evitando múltiples escuchas en segundo plano, y notifica los sockets de Hyprland ausentes sin salir del script principal.
  - `WaybarScripts.sh` añade un asistente `launch_files()` que comprueba `$files` antes de la ejecución; si no está definida, muestra una notificación en lugar de ejecutar un comando vacío.
  - `sddm_wallpaper.sh` valida `~/.config/rofi/wallust/colors-rofi.rasi` antes de usarlo, extrae los colores mediante un asistente y aborta con una notificación si falta algún color necesario.
  - `WallustSwww.sh` ahora lee el archivo de caché del monitor enfocado (o analiza la consulta de swww por monitor) para elegir la ruta correcta del fondo de pantalla
    - Eliminando el error anterior de "gana la última línea" en configuraciones con varios monitores.
    - Los cambios de fondo de pantalla y de tema global ahora son drásticamente más rápidos
  - `PortalHyprland.sh` suprime los errores inofensivos de killall y lanza solo el primer binario de portal disponible en cada categoría (hyprland + general)
    - Evitando procesos duplicados cuando existen las variantes de `/usr/lib` y `/usr/libexec`.
  - `KillActiveProcess.sh` comprueba que Hyprland devolvió un PID numérico antes de llamar a kill
    - Notifica al usuario cuando no hay ninguna ventana activa disponible en lugar de lanzar errores de uso de kill.

- 2026-01-06
  - Se añadió el cambiador de tema global.
    - Hay muchos temas entre los que elegir
    - `SUPER + T`
  - Se añadió "Glass Style" tomado de los dotfiles de `ML4W`
    - Gracias a [TheAhumMaitra](https://github.com/TheAhumMaitra)
  - Se corrigieron más reglas de ventana
  - Se corrigieron los temas de rofi para que funcionen con el cambiador de temas
  - Se añadió el archivo de configuración del terminal `ghostty`, integrado con los temas
    - `ghostty` no se instala por defecto
    - El `COPR` ya está disponible para Fedora
      - `sudo dnf install ghostty`
  - El repositorio `COPR` para `wezterm` también está disponible
    - `sudo dnf install wezterm`
    - Ya hay un archivo de configuración disponible al instalarlo
    - La mayoría de las otras distros tienen estos terminales en su repositorio

- 2026-01-04
- Pantalla completa o maximizado salían al usar `ALT-TAB` (cycle next/bring-to-front)
  - El usuario `GoodBorn` encontró esta corrección

  ```
  misc {
   on_focus_under_fullscreen = 1
   # 0 - Default, no change
   # 1 - New focused window takes over fullscreen (Windows-like Alt-Tab)
   # 2 - New focused window stays behind the fullscreen one
   }
  ```

  > Nota: El cambio anterior solo funciona en Hyprland v0.53+.
  > Los usuarios con versiones inferiores tendrán que comentar esa línea.
  > `~/.config/hypr/UserSettings/SystemSettings.conf`

- Añadido: regla modal para que los diálogos emergentes, como `Save as` o `Open File`, se centren y floten por defecto
  - `windowrule = float on, center on, match:modal:1`

- 2026-01-01
- Se añadió más desenfoque y se habilitó xray
  - Gracias a [TheAhumMaitra](https://github.com/TheAhumMaitra)

- 2025-12-31
  - Se corrigió la regla de `Gnome Calculator`
    - Gracias a Warlord por encontrarlo/corregirlo
  - Se corrigió la regla de `yad`
    - El tamaño se sobrescribía con la etiqueta `settings`
  - `~/Pictures` ahora sigue `XDG dir` en lugar de una ruta fija
    - Gracias a Jaël Champagne Gareau por el código
  - Se corrigió `opache toggle`
  - `Weather.py` y `Weather.sh` actualizados y mejorados
    - Gracias a Lumethra
  - Se añadió una comprobación de red al script `WeatherWrap`
    - Gracias a Maximilian Zhu
  - Se añadieron reglas de espacio de trabajo de ejemplo para iniciar aplicaciones en espacios de trabajo concretos
    - Están comentadas, pero sirven de referencia

- 2025-12-29
  - Se corrigieron las rutas en el script de Wallust
    - Gracias a [Lumethra](https://github.com/Lumethra)

— 2025-12-22

- Añadido:
  - Atajo de teclado opcional para incrementar/decrementar el audio en pasos del 1% frente al 5%
    - Gracias a [rgarofono](https://github.com/rgarofano) por el código
- Corregido:
  - Switch Layout buscaba en la ubicación equivocada
  - SUPER - J/K no funcionaba en los diseños `master` ni `dwindle`
    - Además, recibes un mensaje de notificación al cambiar de diseño
    - Gracias a [@suresh466](https://github.com/suresh466) por corregirlo

## v2.3.18 — 2025-12-10

## CORREGIDO:

- Actualizado: el archivo WindowRules para 0.53+ ahora es el predeterminado
  - Ahora hay más distros ejecutando 0.53.1 que versiones anteriores
  - El archivo anterior sigue ahí para los usuarios que aún no están actualizados
- Corregido: la opacidad de `vscode` se configuraba varias veces
- Corregido: la `overview` de Quickshell no funcionaba, con el error "Quickshell or AGS not installed"
  - Si `shell.qml` existe en `~/.config/quickshell`, eso bloquea overview
  - Ese archivo no está configurado para overview
  - Sin ese archivo, buscará en el directorio `overview` y cargará el código QML
- Corregido: módulos de Waybar, la configuración regional no se incluía en el formato del reloj
  - Siempre mostraba US-EN
  - Gracias a albersonmiranda por encontrarlo y corregirlo
- Corregido: no todas las barras de Waybar tenían `custom/nightlight`
- Corregido: la caché de `Weather.py` no se actualizaba cuando UNITS cambiaba de C a F
- Corregido: los fondos de pantalla con puntos en el nombre se truncaban
  - https://github.com/LinuxBeginnings/Hyprland-Dots/pull/873
  - Gracias a @godlyfast por la corrección.
- Corregido: el atajo de teclado Overview Toggle SUPER + A ahora detecta correctamente QuickShell
  - Si la `overview` de QS falla o no está instalada, se iniciará en su lugar la `overview` de AGS
- Corregido: `Super J/K` (cycle next/prev) no funcionaba ni en master ni en dwindle
- Corregido: la ejecución puntual de `Weather.py`
- Eliminado: `Hyprsunset` del grupo de estado.
  - Crédito: Alberson Miranda
- Añadido: más iconos de aplicaciones para las barras de Waybar
- `Weather.py` se reescribió básicamente por completo para mejorar su aspecto y funcionalidad
  - Crédito: Prabin Panta
  - El equipo de Jak también contribuyó en gran medida a la reescritura
- Corregido: Waybar
  - Cambiar la configuración de Waybar con `SUPERALT + B` a veces había que hacerlo dos veces
  - Causa: las opciones estaban anotadas incorrectamente con "👉 ${name}"
- Corregido: `GameMode.sh` para que funcione de forma consistente
- Actualizado: la ruta del fondo de pantalla en `WalllustSwww.sh`
- Corregido: errata en Show Open Apps
- GameMode.sh / Refresh.sh
  - Habilitar / deshabilitar repetidamente daba lugar a varias barras de Waybar
  - Se añadieron comandos `sleep` adicionales en `GameMode.sh` y `Refresh.sh`
  - Resuelve [Issue 870](https://github.com/LinuxBeginnings/Hyprland-Dots/issues/870)

## CAMBIOS:

- ChangeLayout.sh sigue reasignando dinámicamente cuando se alternan los diseños.
  - Créditos: [Suresh Thagunna](https://github.com/suresh466)
  - Por identificar la discrepancia y proponer un enfoque de alineación automática.

- Orden de configuración en el inicio:
  - cargar primero Startup_Apps y WindowRules de los valores predeterminados del sistema
  - Después las superposiciones del usuario, restaurando los inicios automáticos de referencia sin perder las adiciones del usuario.
- Pantalla de bloqueo:
  - El reloj ahora es horizontal y más pequeño
  - Se ajustaron los márgenes de espaciado de los distintos campos
  - Pequeños cambios en las variables de color, intentando equilibrar los colores
  - Se corrigieron las configuraciones de 1080 y 2K+
- `UserConfigs/Startup_App.conf` ahora se carga en `hyprland.conf`
  - Se estaba cargando dos veces
- Algunos scripts no eran ejecutables
  - `scripts/Battery.sh`
  - `scripts/ComposeHyprConfigs.sh`
  - `scripts/OverviewToggle.sh`
  - `scripts/sddm_wallpaper.sh`
- Actualizado: SWWW a v0.11.2
  - Corrige numerosos problemas
  - Sobre todo en monitores en vertical
  - SWWW ya no recibe mantenimiento. En el futuro se cambiará a AWWWW
- Añadido: un mensaje antes de instalar los fondos de pantalla, indicando que algunos son generados o mejorados con IA
- Cambiado: `/usr/bin/bash` por `/usr/bin/evn bash` para una mejor portabilidad
- Ajustado: pequeño cambio en `DropDownterminal.sh`
  - Se aumentó el % del margen superior para centrarlo más
  - Se ensanchó.
  - Estas opciones se pueden configurar en el script.

## FUNCIONES:

- Hyprsunset conserva el último estado activado/desactivado
  - Crédito: Alberson Miranda
- Fastfetch ahora muestra la versión de los Jak Dotfiles
- `ChangeLayout.sh`
  - Asigna SUPER J/K dinámicamente según el diseño actual
  - Antes solo funcionaba en el diseño Master
  - Crédito: Suresh Thagunna
  - Junto con eso, el script `KeybindsLayoutInit` lee el diseño predeterminado actual
  - Después ajusta los atajos de teclado SUPER J/K en consecuencia
- Se añadió el sistema de música dinámica RofiBeats
- Las asignaciones ahora incluyen descripciones.
  - Se cambió de `bind` a `bindd`
  - Mejora la usabilidad de la búsqueda de atajos de teclado
- Se añadió un nuevo gesto de portátil para el sistema de zoom.

Gracias a todos los que contribuyeron o reportaron problemas.

Colaboradores:

Alberson Miranda
TheAhumMaitra
Prabin Panta
Suresh Thagunna
@goldlyfast

## Octubre 2025

### ⌨️ Atajos de teclado

- Convertir los atajos de teclado de Hyprland a la forma con descripción (`bindd`, `bindld`, `binded`,
  `bindmd`, `bindlnd`) en `config/hypr/...`.
- Añadir descripciones concisas para cada atajo de teclado; conservar el nombre "powermenu".
- Actualizar `config/hypr/scripts/KeyBinds.sh` para analizar y mostrar las descripciones como:
  MODS+KEY — DESCRIPTION — DISPATCHER [PARAMS].

### 🐛 Correcciones

- Se actualizó `/bin/bash` a `/usr/bin/env bash`
- Corregir el error de sintaxis de `windowrule`.
- Asegurar que el selector de fondos de pantalla aplique el fondo de pantalla a SDDM.
- Actualizar los colores del tema cuando se selecciona un nuevo fondo de pantalla.

### 🖥️ La versión de los dotfiles de Jak ahora aparece en la salida de `fastfetch`.

### 🌦️ Weather.py

Cambios clave:

- 2ª actualización de Weather.py por prabinpanta0
- ♻️ Reescritura sustancial.
- ✨ Nuevo punto de entrada unificado para el clima (weatherWrap.sh)
  - Con ejecución prioritaria en Python
- 🔒 Actualizaciones automáticas del clima antes del bloqueo de pantalla
- 🚀 Inicialización de la caché del clima al iniciar la sesión
- 🛡️ Manejo de errores y mecanismos de respaldo mejorados
- 📍 Detección automática de la ubicación mediante geolocalización por IP
- 🎨 Mapeo de condiciones meteorológicas y salida JSON mejorados

### 🖥️ Soporte para instalaciones de debian y ubuntu

- Siempre que usen Hyprland 0.51.1 o superior

### 🖥️ Terminal desplegable

- 🔧 Iniciar en el inicio de sesión mediante `TerminalDropDown.sh` para que la primera invocación funcione.
- 🐱 Usar Kitty explícitamente en lugar de `$TERM` para un comportamiento consistente.

### 🌇 HyprSunset

- 🔧 Disponible desde waybar o`SUPER + N`

### 🖱️ Gestos

- 🔧 Actualizado para adaptarse a los cambios de Hyprland 0.5x.

### 👥 Colaboradores

- [prabinpanta0](https://github.com/prabinpanta0)
- [CharlyMH](https://github.com/CharlyMH)
- [ndeekshith](https://github.com/ndeekshith)
- [SherLock707](https://github.com/SherLock707)
- [SVIGHNESH](https://github.com/SVIGHNESH)

Si tienes alguna pregunta, no dudes en contactar a través de
[GitHub Discussions](https://github.com/LinuxBeginnings/Hyprland-Dots/discussions) o
[Through Discord Server](https://discord.gg/kool-tech-world)
