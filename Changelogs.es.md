# Registro de cambios de Linux Beginning Hyprland Dotfiles

> **Idiomas:** [English](./Changelogs) | [Español](./Changelogs.es)

## 📅 **Actualizado: 30 de septiembre de 2026**

# Registro de cambios (Changelog) — KoolDots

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
- Detección de versión mejorada en `copy.sh`
- Waybars duplicadas en el inicio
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
