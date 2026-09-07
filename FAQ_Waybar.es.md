## Preguntas frecuentes sobre Waybar

> **Idiomas:** [English](./FAQ_Waybar) | [Español](./FAQ_Waybar.es)

> [!TIP]
> Cambie el nombre de sus configuraciones y estilos personalizados de Waybar para evitar que se sobrescriban durante las actualizaciones.

## Módulos faltantes en algunos diseños de Waybar

Cada diseño de Waybar es único. Si falta algún módulo, debe agregarlo manualmente o reorganizar los módulos a su gusto.  
Recuerde renombrar sus archivos modificados para poder restaurarlos fácilmente tras una actualización.

## Ajustar el tamaño de fuente en Waybar

Edite el tamaño de fuente (`font-size`) en los archivos de estilo ubicados en `~/.config/waybar/styles/`.  
Por defecto, el tamaño está configurado al `97%`. Puede modificar este valor (usando `%` o `px`) para adaptarlo a sus preferencias de escalado de fuentes GTK en `nwg-look`.

## Formato de reloj 12h vs 24h

Edite `~/.config/waybar/modules` y localice la entrada `clock`.

- **Formato 12h:** Utilice `%I:%M%P`
- **Formato 24h:** Utilice `%H:%M:%S`

Para más información sobre formatos de fecha y hora, consulte la [documentación de formatos de GNOME Gthumb](https://help.gnome.org/users/gthumb/stable/gthumb-date-formats.html.en).

## Editar diseños específicos

Algunos diseños de Waybar (por ejemplo, Peony, Chrysanthemum, Camellia) tienen los módulos integrados directamente en sus archivos de configuración en lugar de usar el archivo central de módulos.  
Edite estos archivos individualmente en `~/.config/waybar/configs`.

## Cambiar el módulo de distribución de teclado en Waybar

El módulo `custom/keyboard` lee el ajuste `kb_layout` de su `Settings.conf`.  
Para agregar múltiples distribuciones (ej. `kb_layout = us,es,ru`), edite el archivo y recargue Waybar con `SUPER + ALT + R`. Luego podrá alternar distribuciones haciendo clic izquierdo sobre el módulo de teclado.

## Eliminar módulos no deseados

- **Opción 1:** Edite `~/.config/waybar/modules` y comente el módulo con `//` o elimínelo.
- **Opción 2:** Solo se cargan los módulos definidos en su configuración activa de Waybar. Edite los archivos de configuración y estilo en `~/.config/waybar/configs` y `~/.config/waybar/styles`.

Para más detalles, consulte la página [Personalización de Waybar](./Customizing_waybar.es).

> [!NOTE]
> NO edite `~/.config/waybar/config` y `~/.config/waybar/style.css` directamente. Son enlaces simbólicos a los archivos en los directorios `configs/` y `styles/`.

## Espacios de trabajo en Waybar

Existen diversos estilos de espacios de trabajo (Circle, Roman, Kanji, etc.). Asigne su preferencia en su configuración de Waybar. Revise `~/.config/waybar/modules` para ver los nombres de los módulos (ej. `hyprland/workspaces#kanji`).

## Aplicación de clima para Waybar e Hyprlock

`Weather.py` es el script de clima predeterminado. Para alternar entre `Weather.sh` y `Weather.py`:

1. Edite `~/.config/waybar/ModulesCustom` en la entrada `custom/weather`.
2. Alterne las líneas `exec` para `.sh` o `.py`.
3. Si utiliza `Weather.sh`, descomente la línea `exec-if: ping wttr.in`.
4. Recargue con `SUPER + ALT + R`.

Para configurar su ubicación:

- **Weather.sh:** Edite `~/.config/hypr/UserScripts/Weather.sh` y agregue su ciudad. Elimine `~/.cache/rbn` y recargue Waybar.
- **Weather.py:** Detecta automáticamente su ubicación. Puede ajustarlo editando `~/.config/hypr/UserScripts/Weather.py`.

## Módulos de fondo de pantalla y estilos

- **CTRL + ALT + W:** Fondo aleatorio (o clic derecho en el módulo de fondo de Waybar).
- **SUPER + W:** Seleccionar fondo (o clic izquierdo en el módulo de fondo de Waybar).
- **Clic derecho en módulo de actualización:** Ciclar fondo mediante `swww`.

Los scripts de fondos de pantalla se ubican en `~/.config/hypr/UserScripts`.

## Problemas con Waybar-Cava

Si el módulo Cava no funciona, es posible que el locale del sistema no esté configurado correctamente.  
Asegúrese de que `/etc/locale.conf` contenga: `LANG=es_ES.UTF-8` o `LANG=en_US.UTF-8`.  
Alternativamente, ejecute: `sudo localectl set-locale LANG=es_ES.UTF-8`.

## Inhibidor de inactividad de Waybar

Consulte la [Wiki de Waybar](https://github.com/Alexays/Waybar/wiki/Module:-Idle-Inhibitor) para más información.

## Fuente de temperatura de CPU en Waybar

Para cambiar entre Celsius y Fahrenheit, edite `~/.config/waybar/modules` y actualice el formato de `temperature` a: `"format": "{temperatureC}°C {icon}"` o `"{temperatureF}°F {icon}"`.

Si la temperatura es incorrecta, actualice `hwmon-path` o `thermal_zone` en el mismo archivo.  
Para listar todas las zonas térmicas disponibles, ejecute:

```bash
for i in /sys/class/thermal/thermal_zone*; do echo "$i: $(<$i/type)"; done
```

Para buscar una fuente de temperatura específica (ej. `K10temp` para AMD o `coretemp` para Intel):

```bash
for i in /sys/class/hwmon/hwmon*/temp*_input; do echo "$(<$i/name): $(cat ${i%_*}_label 2>/dev/null || echo $(basename ${i%_*})) $(readlink -f $i)"; done
```

Luego actualice la variable `hwmon-path` con el resultado.
