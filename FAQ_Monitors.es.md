<!--toc:start-->
- [Configuración de monitores y pantallas](#configuración-de-monitores-y-pantallas)
  - [Ajustar resolución del monitor, tasa de refresco, etc.](#ajustar-resolución-del-monitor-tasa-de-refresco-etc)
  - [Sintaxis de configuración de monitores](#sintaxis-de-configuración-de-monitores)
    - [Valores especiales](#valores-especiales)
    - [Deshabilitar un monitor](#deshabilitar-un-monitor)
    - [Regla comodín para monitores desconocidos](#regla-comodín-para-monitores-desconocidos)
  - [Configuración multimonitor](#configuración-multimonitor)
  - [Escalado fraccional (HiDPI)](#escalado-fraccional-hidpi)
    - [Flujo de trabajo recomendado para HiDPI](#flujo-de-trabajo-recomendado-para-hidpi)
  - [Rotación de monitor](#rotación-de-monitor)
  - [Argumentos adicionales](#argumentos-adicionales)
  - [Asignar espacios de trabajo a monitores](#asignar-espacios-de-trabajo-a-monitores)
  - [Guardar perfiles de monitores](#guardar-perfiles-de-monitores)
  - [Portátiles con tapa cerrada pueden reactivar la pantalla tras cambios](#portátiles-con-tapa-cerrada-pueden-reactivar-la-pantalla-tras-cambios)
  - [El control de brillo del portátil puede requerir ajustes específicos](#el-control-de-brillo-del-portátil-puede-requerir-ajustes-específicos)
<!--toc:end-->

## Configuración de monitores y pantallas

> **Idiomas:** [English](./FAQ_Monitors) | [Español](./FAQ_Monitors.es)

> [!NOTE]
> Esta página cubre preguntas frecuentes sobre monitores para los Hyprland Dots de KooL.  
> Para la referencia oficial completa, consulte la [Wiki de Hyprland — Monitors](https://wiki.hypr.land/Configuring/Monitors/).

### Ajustar resolución del monitor, tasa de refresco, etc.

Puede editar manualmente `~/.config/hypr/UserConfigs/monitors.lua` o usar `nwg-displays`.  
Inicie `nwg-displays` desde el menú Rofi (`SUPER + D`) o mediante el Menú de configuración de KooL (`SUPER + SHIFT + E`).

### Sintaxis de configuración de monitores

El formato general para una entrada de monitor es:

```lua
hl.monitor({
    output = "nombre",
    mode = "resolución",
    position = "posición",
    scale = "escala",
})
```

Ejemplo común para un solo monitor:

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@144",
    position = "0x0",
    scale = "1",
})
```

Esto configura `DP-1` a 1920×1080 a 144 Hz, posicionado en la esquina superior izquierda (0x0) con una escala de 1 (sin escalado).

Para listar todos los monitores disponibles (incluyendo inactivos), ejecute:

```bash
hyprctl monitors all
```

#### Valores especiales

| Valor | Descripción |
|---|---|
| `preferred` | Usa la resolución y tasa de refresco preferidas del monitor |
| `highres` | Usa la resolución más alta disponible |
| `highrr` | Usa la tasa de refresco más alta disponible |
| `maxwidth` | Usa la resolución más ancha disponible |
| `auto` | Asigna posición automáticamente (a la derecha de los existentes) |
| `auto-left`, `auto-right`, `auto-up`, `auto-down` | Posiciona automáticamente respecto a otros monitores |
| `auto` (escala) | Permite a Hyprland elegir la escala según el PPI |

Ejemplo usando valores especiales:

```lua
hl.monitor({
    output = "DP-1",
    mode = "preferred",
    position = "auto",
    scale = "1",
})
```

#### Deshabilitar un monitor

```lua
hl.monitor({
    output = "HDMI-A-1",
    disabled = true,
})
```

> [!NOTE]
> Esto elimina el monitor del diseño por completo, moviendo todas las ventanas a otra pantalla.  
> Para simplemente apagar la pantalla (modo salvapantallas), use el despachador `dpms`.

#### Regla comodín para monitores desconocidos

```lua
hl.monitor({
    output = "",
    mode = "preferred",
    position = "auto",
    scale = "1",
})
```

Esto garantiza que cualquier monitor recién conectado obtenga una configuración predeterminada sensata en lugar de ser ignorado.

### Configuración multimonitor

Para una configuración de dos monitores lado a lado (DP-1 a la izquierda, HDMI-A-1 a la derecha):

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@144",
    position = "0x0",
    scale = "1",
})

hl.monitor({
    output = "HDMI-A-1",
    mode = "1920x1080@60",
    position = "1920x0",
    scale = "1",
})
```

La posición `1920x0` ubica el segundo monitor inmediatamente a la derecha del primero.  
Las posiciones se expresan en **píxeles lógicos** (después de aplicar el escalado).

Para una disposición vertical (DP-1 arriba, HDMI-A-1 abajo):

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@144",
    position = "0x0",
    scale = "1",
})

hl.monitor({
    output = "HDMI-A-1",
    mode = "1920x1080@60",
    position = "0x1080",
    scale = "1",
})
```

> [!TIP]
> Use `nwg-displays` (`SUPER + D` → búscalo, o `SUPER + SHIFT + E` → Monitor Profiles) para configurar monitores gráficamente. Escribe directamente en `~/.config/hypr/UserConfigs/monitors.lua`.

### Escalado fraccional (HiDPI)

Establezca el valor de `scale`. Valores comunes:

```lua
-- Escalado 2× (HiDPI, ej. pantalla 4K a 1080p efectivo)
hl.monitor({ output = "DP-1", mode = "3840x2160@60", position = "0x0", scale = "2" })

-- Escalado 1.5×
hl.monitor({ output = "DP-1", mode = "2560x1440@144", position = "0x0", scale = "1.5" })

-- Escalado 1.25×
hl.monitor({ output = "HDMI-A-1", mode = "1920x1080@60", position = "0x0", scale = "1.25" })
```

> [!WARNING]
> El escalado fraccional (valores no enteros como 1.25, 1.5) puede causar borrosidad en aplicaciones XWayland.  
> Hyprland utiliza `xwayland:force_zero_scaling` para mitigar esto — consulte `~/.config/hypr/UserConfigs/user_settings.lua`.

#### Flujo de trabajo recomendado para HiDPI

1. Establezca `scale` en `UserConfigs/monitors.lua` al valor deseado (ej. `1.5` o `2`).
2. Ajuste el tamaño de fuente y DPI de GTK con `nwg-look`.
3. Ajuste el escalado de fuentes en la pestaña **Font** de `nwg-look`.
4. Para aplicaciones Qt, utilice `qt5ct` / `qt6ct` y `Kvantum`.
5. Ajuste el tamaño de fuentes de Waybar en `~/.config/hypr/waybar/style/`.
6. Para Kitty, edite `~/.config/kitty/kitty.conf`.

### Rotación de monitor

Utilice el campo `transform`:

```lua
hl.monitor({
    output = "DP-1",
    mode = "1920x1080@60",
    position = "0x0",
    scale = "1",
    transform = "1",
})
```

| Valor | Rotación |
|---|---|
| `0` | Normal (sin rotación) |
| `1` | 90° en sentido horario |
| `2` | 180° |
| `3` | 270° en sentido horario (90° antihorario) |
| `4` | Invertido |
| `5` | Invertido + 90° |
| `6` | Invertido + 180° |
| `7` | Invertido + 270° |

### Argumentos adicionales

Los argumentos adicionales son campos extra en la misma tabla:

```lua
hl.monitor({
    output = "nombre",
    mode = "resolución",
    position = "posición",
    scale = "escala",
    -- palabra_clave = valor, ...
})
```

Campos extra comunes:

| Campo | Ejemplo | Descripción |
|---|---|---|
| `mirror` | `mirror = "DP-1"` | Reflejar otro monitor en este |
| `vrr` | `vrr = "1"` | Habilitar tasa de refresco variable (FreeSync / G-Sync) |
| `bitdepth` | `bitdepth = "10"` | Habilitar color de 10 bits |
| `transform` | `transform = "1"` | Rotar el monitor |

Ejemplo combinando varios campos:

```lua
hl.monitor({
    output = "DP-1",
    mode = "2560x1440@165",
    position = "0x0",
    scale = "1.5",
    bitdepth = "10",
})
```

> [!NOTE]
> Para opciones avanzadas (gestión de color, perfiles ICC, HDR, sintaxis `monitorv2`, etc.), consulte la [wiki oficial](https://wiki.hypr.land/Configuring/Monitors/).

### Asignar espacios de trabajo a monitores

Utilice entradas `hl.workspace_rule({...})` en `~/.config/hypr/UserConfigs/workspaces.lua`:

```lua
hl.workspace_rule({ workspace = "1", monitor = "DP-1" })
hl.workspace_rule({ workspace = "2", monitor = "DP-1" })
hl.workspace_rule({ workspace = "3", monitor = "HDMI-A-1" })
hl.workspace_rule({ workspace = "4", monitor = "HDMI-A-1" })
```

### Guardar perfiles de monitores

Después de ajustar sus monitores, copie `~/.config/hypr/UserConfigs/monitors.lua` dentro de  
`~/.config/hypr/Monitor_Profiles/` con el nombre que desee.  
Recargue perfiles desde el Menú de configuración de KooL (`SUPER + SHIFT + E`) → **Monitor Profiles**.

> [!TIP]
> NO elimine `~/.config/hypr/Monitor_Profiles/default.lua` para poder restaurarlo siempre si es necesario.

### Portátiles con tapa cerrada pueden reactivar la pantalla tras cambios

Consulte `~/.config/hypr/UserConfigs/user_laptops.lua` para el comportamiento con la tapa cerrada.  
Una solución si tiene monitor externo: duplique (mirror) la pantalla del portátil al monitor externo.

### El control de brillo del portátil puede requerir ajustes específicos

Esto podría servirle especialmente si tiene NVIDIA: [`ENLACE`](https://github.com/jakoolit/Arch-Hyprland/issues/82#issuecomment-2129291707)  
O consulte: [Arch Wiki — Backlight](https://wiki.archlinux.org/title/Backlight)

---

> [!NOTE]
> Para la referencia completa y oficial de configuración de monitores en Hyprland, visite:  
> **[https://wiki.hypr.land/Configuring/Monitors/](https://wiki.hypr.land/Configuring/Monitors/)**
