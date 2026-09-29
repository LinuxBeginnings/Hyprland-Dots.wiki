## Atajos de teclado (Keybindings)

> **Idiomas:** [English](./Keybinds) | [Español](./Keybinds.es)

> [!TIP]
> Los Dots de KooL incluyen una función de búsqueda de atajos mediante Rofi. Presione `SUPER + SHIFT + K` o haga clic derecho en el botón **HINTS** de Waybar para buscar.

## Ubicación de los atajos

Los archivos de configuración se encuentran en:

- `~/.config/hypr/configs/system_keybinds.lua` (Predeterminado)
- `~/.config/hypr/UserConfigs/user_keybinds.lua` (Definido por el usuario)

Para obtener más información sobre cómo agregar o editar sus propios atajos, consulte las [Preguntas frecuentes de KooL](./FAQ_KooL.es).

> [!NOTE]
> La **Tecla Super** hace referencia a la tecla Windows (`$mainMod`).

### Accesos directos de aplicaciones y lanzadores

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>D</kbd> | Lanzador de aplicaciones (Rofi drun, filebrowser, run, window) |
| <kbd>Super</kbd> + <kbd>Enter</kbd> | Terminal (`LaunchTerminal.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Enter</kbd> | Terminal desplegable (`Dropterminal.sh kitty`) |
| <kbd>Super</kbd> + <kbd>E</kbd> | Administrador de archivos (`LaunchFileManager.sh`) |
| <kbd>Super</kbd> + <kbd>B</kbd> | Navegador web predeterminado (`xdg-open`) |
| <kbd>Super</kbd> + <kbd>C</kbd> | Administrador de sesiones SSH (`rofi-ssh-menu.sh`) |
| <kbd>Super</kbd> + <kbd>S</kbd> | Búsqueda web (`RofiSearch.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>S</kbd> | Selector de ventanas (`rofi -show window`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>V</kbd> | Gestor de portapapeles (`ClipManager.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>E</kbd> | Menú de emojis (`RofiEmoji.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>C</kbd> | Calculadora (`RofiCalc.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> | Radio y música en línea (`RofiBeats.sh`) |
| <kbd>Super</kbd> + <kbd>H</kbd> | Hoja de ayuda / atajos (`KeyHints.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>K</kbd> | Buscador interactivo de atajos (`KeyBinds.sh`) |

</div>

### Apariencia / Temas / Fondo de pantalla / Zoom

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>T</kbd> | Cambiador de temas global usando Wallust (`ThemeChanger.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>R</kbd> | Selector de temas de Rofi (`RofiThemeSelector.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Selector modificado de temas de Rofi (`RofiThemeSelector-modified.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>K</kbd> | Selector de temas de Kitty (`Kitty_themes.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>G</kbd> | Selector de temas de Ghostty (`Ghostty_themes.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | Cambiar tema de Oh-My-Zsh (`ZshChangeTheme.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> | Menú de animaciones (`Animations.sh`) |
| <kbd>Super</kbd> + <kbd>W</kbd> | Seleccionar fondo de pantalla (`WallpaperSelect.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> | Efectos de fondo de pantalla (`WallpaperEffects.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>W</kbd> | Fondo de pantalla aleatorio (`WallpaperRandom.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>O</kbd> | Alternar opacidad de la ventana activa |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>O</kbd> | Alternar desenfoque (`ChangeBlur.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Borde arcoíris estático (`RainbowBorders-low-cpu.sh --run-once`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>Scroll Abajo</kbd> | Acercar zoom en el escritorio (`cursor:zoom_factor * 2.0`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>Scroll Arriba</kbd> | Alejar zoom en el escritorio (`cursor:zoom_factor / 2.0`) |

</div>

### Paneles / Menús / Waybar

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>A</kbd> | Vista general del escritorio (`OverviewToggle.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Menú de configuración rápida (`Kool_Quick_Settings.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>N</kbd> | Panel de notificaciones (`swaync-client -t -sw`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>B</kbd> | Alternar Waybar on/off (`pkill -SIGUSR1 waybar`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>B</kbd> | Menú de estilos de Waybar (`WaybarStyles.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>B</kbd> | Menú de diseño de Waybar (`WaybarLayout.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>R</kbd> | Recargar barra y menús (`Refresh.sh`) |

</div>

### Sesión / Controles del sistema

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Q</kbd> | Cerrar ventana activa (`killactive`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Q</kbd> | Terminar proceso activo (`KillActiveProcess.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>Supr</kbd> | Salir de Hyprland / menú de cierre de sesión (`Logout.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>L</kbd> | Bloquear pantalla (`LockScreen.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>P</kbd> | Menú de energía (`Wlogout.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> | Alternar silencio en la ventana activa (`Toggle-Active-Window-Audio.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> | Alternar modo juego (`GameMode.sh`) |
| <kbd>Super</kbd> + <kbd>N</kbd> | Alternar modo nocturno (`Hyprsunset.sh toggle`) |

</div>

### Estado de ventana / Flotante / Pantalla completa

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>F</kbd> | Maximizar ventana (`fullscreen 1`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | Pantalla completa (`fullscreen 0`) |
| <kbd>Super</kbd> + <kbd>Espacio</kbd> | Alternar ventana flotante actual (`togglefloating`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>Espacio</kbd> | Flotar todas las ventanas (`Float-all-Windows.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Espacio</kbd> | Flotar todas al mismo tamaño (`float.all.samesize.lua`) |

</div>

### Controles de disposición (Layouts)

#### Selección global de disposición

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>L</kbd> | Alternar disposiciones (`ChangeLayout.sh toggle`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>1</kbd> | Disposición Dwindle (`ChangeLayout.sh dwindle`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>2</kbd> | Disposición Master (`ChangeLayout.sh master`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>3</kbd> | Disposición Desplazamiento / Scrolling (`ChangeLayout.sh scrolling`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>4</kbd> | Disposición Monocle (`ChangeLayout.sh monocle`) |

</div>

#### Disposición Master

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>I</kbd> | Agregar master (`layoutmsg addmaster`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>D</kbd> | Quitar master (`layoutmsg removemaster`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Enter</kbd> | Intercambiar con master (`layoutmsg swapwithmaster`) |

</div>

#### Disposición Dwindle

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> | Alternar división (`layoutmsg togglesplit`) |
| <kbd>Super</kbd> + <kbd>P</kbd> | Alternar pseudo-mosaico (`pseudo`) |
| <kbd>Super</kbd> + <kbd>M</kbd> | Establecer proporción de división a 0.3 (`splitratio 0.3`) |

</div>

#### Disposición Scrolling

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>.</kbd> | Mover a columna derecha (`layoutmsg move +col`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>,</kbd> | Mover a columna izquierda (`layoutmsg move -col`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>,</kbd> | Intercambiar columnas hacia la izquierda (`layoutmsg swapcol l`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>.</kbd> | Intercambiar columnas hacia la derecha (`layoutmsg swapcol r`) |
| <kbd>Super</kbd> + <kbd>R</kbd> | Alternar ajuste preestablecido de ancho (`0.25`, `0.33`, `0.5`, `0.66`, `0.75`, `1.0`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>H</kbd> | Dirección de desplazamiento horizontal a la derecha (`scrolling:direction right`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>V</kbd> | Dirección de desplazamiento vertical hacia abajo (`scrolling:direction down`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>S</kbd> | Alternar dirección de desplazamiento (Horizontal / Vertical) |

</div>

### Foco / Mover / Redimensionar / Intercambiar

#### Foco

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>J</kbd> | Ciclar ventana siguiente (`LayoutKeybindDispatch.sh cycle-next`) |
| <kbd>Super</kbd> + <kbd>K</kbd> | Ciclar ventana anterior (`LayoutKeybindDispatch.sh cycle-prev`) |
| <kbd>Super</kbd> + <kbd>←/→/↑/↓</kbd> | Enfocar ventana por dirección (`LayoutKeybindDispatch.sh focus-*`) |
| <kbd>Alt</kbd> + <kbd>Tab</kbd> | Ciclar ventana siguiente (`LuaCycleWindow.sh next` / `cyclenext`) |

</div>

#### Mover ventanas

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>←/→/↑/↓</kbd> | Mover ventana por dirección (`movewindow l/r/u/d`) |

</div>

#### Intercambiar ventanas

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>←/→/↑/↓</kbd> | Intercambiar ventana por dirección (`LuaSwapWindow.sh l/r/u/d`) |

</div>

#### Redimensionar ventanas

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd> | Ancho -50 (`resizeactive -50 0`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>→</kbd> | Ancho +50 (`resizeactive 50 0`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>↑</kbd> | Alto -50 (`resizeactive 0 -50`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>↓</kbd> | Alto +50 (`resizeactive 0 50`) |

</div>

#### Controles de arrastre con el ratón

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Arrastre Clic Izquierdo</kbd> (`mouse:272`) | Mover ventana (`movewindow`) |
| <kbd>Super</kbd> + <kbd>Arrastre Clic Derecho</kbd> (`mouse:273`) | Redimensionar ventana (`resizewindow`) |

</div>

### Agrupación de ventanas

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>G</kbd> | Alternar grupo de ventanas (`togglegroup`) |
| <kbd>Super</kbd> + <kbd>Tab</kbd> | Ciclar grupo hacia adelante (`changegroupactive f`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Ciclar grupo hacia atrás (`changegroupactive b`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>J</kbd> | Mover a la izquierda en el grupo (`moveintogroup l`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>H</kbd> | Mover ventana fuera del grupo (`moveoutofgroup`) |

</div>

### Espacios de trabajo (Workspaces)

#### Navegación

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Tab</kbd> | Espacio de trabajo siguiente (`workspace e+1`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Espacio de trabajo anterior (`workspace e-1`) |
| <kbd>Super</kbd> + <kbd>Scroll Abajo</kbd> / <kbd>Super</kbd> + <kbd>.</kbd> | Espacio de trabajo siguiente (`workspace e+1`) |
| <kbd>Super</kbd> + <kbd>Scroll Arriba</kbd> / <kbd>Super</kbd> + <kbd>,</kbd> | Espacio de trabajo anterior (`workspace e-1`) |

</div>

#### Salto directo a espacio de trabajo

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>1..9</kbd>, <kbd>0</kbd> (`code:10..19`) | Ir a los espacios de trabajo `1..10` |

</div>

#### Mover ventana activa (Seguir foco)

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>1..9</kbd>, <kbd>0</kbd> (`code:10..19`) | Mover a los espacios de trabajo `1..10` |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>[</kbd> | Mover al espacio de trabajo anterior (`movetoworkspace -1`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>]</kbd> | Mover al espacio de trabajo siguiente (`movetoworkspace +1`) |

</div>

#### Mover ventana activa (Silencioso)

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>1..9</kbd>, <kbd>0</kbd> (`code:10..19`) | Mover silenciosamente a los espacios `1..10` (`movetoworkspacesilent 1..10`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>[</kbd> | Mover silenciosamente al espacio anterior (`movetoworkspacesilent -1`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>]</kbd> | Mover silenciosamente al espacio siguiente (`movetoworkspacesilent +1`) |

</div>

#### Espacio de trabajo especial y multimonitor

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>U</kbd> | Alternar espacio especial / scratchpad (`togglespecialworkspace`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> | Mover a espacio especial (`movetoworkspace special`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F9</kbd> | Mover espacio de trabajo al monitor izquierdo (`movecurrentworkspacetomonitor l`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F10</kbd> | Mover espacio de trabajo al monitor derecho (`movecurrentworkspacetomonitor r`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F11</kbd> | Mover espacio de trabajo al monitor superior (`movecurrentworkspacetomonitor u`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F12</kbd> | Mover espacio de trabajo al monitor inferior (`movecurrentworkspacetomonitor d`) |

</div>

### Vista general / Hyprview

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>A</kbd> | Vista general del escritorio (`OverviewToggle.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Tab</kbd> | Alternar Hyprview (`toggle-qs-hyprview.sh smartgrid`) |

</div>

### Capturas de pantalla

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Print</kbd> | Captura de pantalla completa inmediata (`ScreenShot.sh --now`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Print</kbd> | Captura de área seleccionada (`ScreenShot.sh --area`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Print</kbd> | Captura de pantalla en 5s (`ScreenShot.sh --in5`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Shift</kbd> + <kbd>Print</kbd> | Captura de pantalla en 10s (`ScreenShot.sh --in10`) |
| <kbd>Alt</kbd> + <kbd>Print</kbd> | Captura de la ventana activa (`ScreenShot.sh --active`) |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Captura de región con Hyprshot a `~/Pictures/Screenshots` |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Captura y edición con Swappy (`ScreenShot.sh --swappy`) |

</div>

### Multimedia / Audio / Teclas de hardware

#### Volumen y micrófono

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>XF86AudioRaiseVolume</kbd> | Subir volumen (`Volume.sh --inc`) |
| <kbd>XF86AudioLowerVolume</kbd> | Bajar volumen (`Volume.sh --dec`) |
| <kbd>Alt</kbd> + <kbd>XF86AudioRaiseVolume</kbd> | Subir volumen con precisión (`Volume.sh --inc-precise`) |
| <kbd>Alt</kbd> + <kbd>XF86AudioLowerVolume</kbd> | Bajar volumen con precisión (`Volume.sh --dec-precise`) |
| <kbd>XF86AudioMute</kbd> | Alternar silencio de audio (`Volume.sh --toggle`) |
| <kbd>XF86AudioMicMute</kbd> | Alternar silencio de micrófono (`Volume.sh --toggle-mic`) |

</div>

#### Controles de reproducción

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>XF86AudioPlayPause</kbd> / <kbd>XF86AudioPlay</kbd> / <kbd>XF86AudioPause</kbd> | Reproducir / Pausa (`MediaCtrl.sh --pause`) |
| <kbd>XF86AudioNext</kbd> | Pista siguiente (`MediaCtrl.sh --nxt`) |
| <kbd>XF86AudioPrev</kbd> | Pista anterior (`MediaCtrl.sh --prv`) |
| <kbd>XF86AudioStop</kbd> | Detener reproducción (`MediaCtrl.sh --stop`) |

</div>

#### Teclas de energía y dispositivos

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>XF86Sleep</kbd> | Suspender (`systemctl suspend`) |
| <kbd>XF86Rfkill</kbd> | Alternar modo avión (`AirplaneMode.sh`) |

</div>

### Cambio de distribución de teclado

<div align="left">

| Teclas | Acción |
| :--- | :--- |
| <kbd>Alt Izquierdo</kbd> + <kbd>Shift Izquierdo</kbd> (`ALT_L + SHIFT_L`) | Cambiar distribución de teclado globalmente (`KeyboardLayout.sh switch`) |
| <kbd>Shift Izquierdo</kbd> + <kbd>Alt Izquierdo</kbd> (`SHIFT_L + ALT_L`) | Cambiar distribución de teclado por ventana (`Tak0-Per-Window-Switch.sh`) |

</div>

---

- Todas las teclas multimedia y controles de brillo deberían funcionar por defecto.
- Presione `SUPER + SHIFT + E` para acceder al Menú de configuración rápida y atajos adicionales.

<div style="display: flex; justify-content: space-between; width: 100%;">
  <a href="https://github.com/LinuxBeginnings/Hyprland-Dots" style="text-align: left;">
    <kbd>Volver al repositorio 🔙</kbd>
  </a>
  <a href="Home.es" style="text-align: right;">
    <kbd>Volver al inicio 🏠</kbd>
  </a>
</div>
