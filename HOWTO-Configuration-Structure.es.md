# Estructura de configuración (Lua) y migración de Hyprlang a Lua

> **Idiomas:** [English](./HOWTO-Configuration-Structure) | [Español](./HOWTO-Configuration-Structure.es)

Desde v2.3.26 los Dots de KooL configuran Hyprland con **Lua**. Los antiguos archivos Hyprlang `.conf` ya no existen: su contenido se convirtió a Lua y los originales se archivaron, así que siempre hay forma de revertir.

## Dónde vive la configuración

Todo está en `~/.config/hypr/`:

| Ruta | Qué es |
|---|---|
| `hyprland.lua` | El punto de entrada que carga Hyprland |
| `lua/` | Módulos del sistema que se cargan por usted: `env.lua`, `settings.lua`, `decorations.lua`, `animations.lua`, `keybinds.lua`, `window_rules.lua`, `layer_rules.lua`, `monitors.lua`, `workspaces.lua`, `startup.lua`, `laptops.lua`, `user_overrides.lua` |
| `configs/` | Valores predeterminados del sistema: `system_env.lua`, `system_settings.lua`, `system_keybinds.lua`, `system_window_rules.lua`, `system_layer_rules.lua`, `system_startup.lua`, `system_laptops.lua` — normalmente no se editan a mano |
| `UserConfigs/` | **Sus** archivos; se conservan en cada instalación y actualización |
| `UserScripts/` | Sus scripts; se conservan |
| `wallust/` | Configuración y plantillas de Wallust |
| `LegacyConfigs/<timestamp>/` | Archivo de sus `.conf` anteriores a la migración; se puede eliminar sin riesgo |

## Sus archivos (`~/.config/hypr/UserConfigs/`)

| Archivo | Para qué se usa |
|---|---|
| `user_env.lua` | variables de entorno — `hl.env("CLAVE", "VALOR")` |
| `user_settings.lua` | entrada, teclado y ajustes generales |
| `user_decorations.lua` | bordes, redondeo, desenfoque, opacidad |
| `user_animations.lua` | animaciones |
| `user_keybinds.lua` | sus atajos de teclado |
| `user_window_rules.lua` | reglas de ventanas |
| `user_layer_rules.lua` | reglas de capas |
| `user_startup.lua` | comandos de inicio automático |
| `laptops.lua` | comportamiento por equipo y de la tapa |
| `monitors.lua` | reglas de monitores |
| `workspaces.lua` | reglas y diseños de espacios de trabajo |
| `user_defaults.lua` | aplicaciones predeterminadas — terminal, gestor de archivos, editor, buscador |

La mayoría también están disponibles en el menú: `SUPER + SHIFT + E` → **Quick Settings**.

## Archivo antiguo → archivo nuevo

| Antiguo (Hyprlang) | Nuevo (Lua) |
|---|---|
| `UserConfigs/01-UserDefaults.conf` | `UserConfigs/user_defaults.lua` |
| `UserConfigs/ENVariables.conf` | `UserConfigs/user_env.lua` (sistema: `configs/system_env.lua`) |
| `UserConfigs/UserSettings.conf` | `UserConfigs/user_settings.lua` (sistema: `configs/system_settings.lua`) |
| `UserConfigs/UserKeybinds.conf` | `UserConfigs/user_keybinds.lua` (sistema: `configs/system_keybinds.lua`) |
| `UserConfigs/UserAnimations.conf` | `UserConfigs/user_animations.lua` |
| `UserConfigs/UserDecorations.conf` | `UserConfigs/user_decorations.lua` |
| `UserConfigs/WindowRules.conf` | `UserConfigs/user_window_rules.lua` (sistema: `configs/system_window_rules.lua`) |
| `UserConfigs/LayerRules.conf` | `UserConfigs/user_layer_rules.lua` (sistema: `configs/system_layer_rules.lua`) |
| `UserConfigs/Startup_Apps.conf` | `UserConfigs/user_startup.lua` (sistema: `configs/system_startup.lua`) |
| `UserConfigs/Laptops.conf`, `LaptopDisplay.conf` | `UserConfigs/user_laptops.lua` (sistema: `configs/system_laptops.lua`) |
| `UserConfigs/WorkSpaceRules.conf` | `UserConfigs/workspaces.lua` |
| `monitors.conf` | `UserConfigs/monitors.lua` (sistema: `lua/monitors.lua`) |
| `hyprland.conf` | `hyprland.lua` + `lua/` |

### Archivos que siguen siendo `.conf`

`hypridle.conf`, `hyprlock.conf`, `hyprview-layout.conf`, `kitty.conf`, `ghostty.conf` y `application-style.conf` no forman parte de la API Lua de Hyprland y conservan su formato `.conf` nativo.

## Migrar una instalación existente

`copy.sh` (actualización o express) pregunta si desea ejecutar la migración de Hyprlang a Lua — responda **sí** (es necesaria para Hyprland 0.55+). Después de restaurar los archivos ejecuta `scripts/migrate-hypr-to-lua.sh`, que:

1. convierte cada archivo de la tabla anterior en su destino Lua, manteniendo sus valores activos;
2. deja habilitado el punto de entrada Lua (`~/.config/hypr/hyprland.lua`);
3. mueve los `.conf` convertidos a `~/.config/hypr/UserConfigs/LegacyConfigs/<timestamp>/` y `~/.config/hypr/configs/LegacyConfigs/<timestamp>/`.

También puede ejecutarlo usted mismo desde el directorio clonado `Hyprland-Dots`:

```bash
scripts/migrate-hypr-to-lua.sh
```

Opciones: `--yes` sin preguntas, `--dry-run` mostrar lo que cambiaría, `--revert` revertir.

> [!TIP]
> Para revertir, ejecute `scripts/migrate-hypr-to-lua.sh --revert`. Restaura los `.conf` archivados más recientes en `UserConfigs`, `configs` y la raíz de `hypr`, y vuelve a deshabilitar el punto de entrada Lua.

## Relacionados

- [Aplicaciones predeterminadas (`user_defaults.lua`)](./HOWTO-user_defaults.lua.es)
- [Variables de entorno (`user_env.lua`)](./HOWTO-user_env.lua.es)
- [Ajustes de usuario (`user_settings.lua`)](./HOWTO-user_settings.lua.es)
- [Monitores (`monitors.lua`)](./HOWTO-monitors.lua.es)
- [Decoraciones de ventanas (`user_decorations.lua`)](./HOWTO-user_decorations.lua.es)
- [Reglas de ventanas (`user_window_rules.lua`)](./HOWTO-user_window_rules.lua.es)
- [Reglas de capas (`user_layer_rules.lua`)](./HOWTO-user_layer_rules.lua.es)
- [Añadir aplicaciones a `user_startup.lua`](./HOWTO-Add-Apps-To-user_startup.lua.es)
- [Cambiar atajos de teclado](./HOWTO-Change-Keybindgs.es)
- [Actualizar los dotfiles](./HOWTO-Upgrade-Dotfiles.es)
