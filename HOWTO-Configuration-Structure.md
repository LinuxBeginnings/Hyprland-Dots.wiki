# Configuration structure (Lua) and Hyprlang → Lua migration

> **Languages:** [English](./HOWTO-Configuration-Structure) | [Español](./HOWTO-Configuration-Structure.es)

Since v2.3.26 KooL's Dots configure Hyprland with **Lua**. The old Hyprlang `.conf` files are gone: their contents were converted to Lua and the originals were archived, so you always have a way back.

## Where configuration lives

Everything is under `~/.config/hypr/`:

| Path | What it is |
|---|---|
| `hyprland.lua` | The entrypoint Hyprland loads |
| `lua/` | System modules loaded for you: `env.lua`, `settings.lua`, `decorations.lua`, `animations.lua`, `keybinds.lua`, `window_rules.lua`, `layer_rules.lua`, `monitors.lua`, `workspaces.lua`, `startup.lua`, `laptops.lua`, `user_overrides.lua` |
| `configs/` | System defaults: `system_env.lua`, `system_settings.lua`, `system_keybinds.lua`, `system_window_rules.lua`, `system_layer_rules.lua`, `system_startup.lua`, `system_laptops.lua` — normally not edited by hand |
| `UserConfigs/` | **Your** files; preserved on every install and upgrade |
| `UserScripts/` | Your scripts; preserved |
| `wallust/` | Wallust configuration and templates |
| `LegacyConfigs/<timestamp>/` | Archive of your pre-migration `.conf` files; safe to delete |

## Your files (`~/.config/hypr/UserConfigs/`)

| File | Use it for |
|---|---|
| `user_env.lua` | environment variables — `hl.env("KEY", "VALUE")` |
| `user_settings.lua` | input, keyboard and general settings |
| `user_decorations.lua` | borders, rounding, blur, opacity |
| `user_animations.lua` | animations |
| `user_keybinds.lua` | your keybinds |
| `user_window_rules.lua` | window rules |
| `user_layer_rules.lua` | layer rules |
| `user_startup.lua` | autostart commands |
| `laptops.lua` | per-device and lid behaviour |
| `monitors.lua` | monitor rules |
| `workspaces.lua` | workspace rules and layouts |
| `user_defaults.lua` | default applications — terminal, file manager, editor, search |

Most of these are also reachable from the menu: `SUPER + SHIFT + E` → **Quick Settings**.

## Old file → new file

| Old (Hyprlang) | New (Lua) |
|---|---|
| `UserConfigs/01-UserDefaults.conf` | `UserConfigs/user_defaults.lua` |
| `UserConfigs/ENVariables.conf` | `UserConfigs/user_env.lua` (system: `configs/system_env.lua`) |
| `UserConfigs/UserSettings.conf` | `UserConfigs/user_settings.lua` (system: `configs/system_settings.lua`) |
| `UserConfigs/UserKeybinds.conf` | `UserConfigs/user_keybinds.lua` (system: `configs/system_keybinds.lua`) |
| `UserConfigs/UserAnimations.conf` | `UserConfigs/user_animations.lua` |
| `UserConfigs/UserDecorations.conf` | `UserConfigs/user_decorations.lua` |
| `UserConfigs/WindowRules.conf` | `UserConfigs/user_window_rules.lua` (system: `configs/system_window_rules.lua`) |
| `UserConfigs/LayerRules.conf` | `UserConfigs/user_layer_rules.lua` (system: `configs/system_layer_rules.lua`) |
| `UserConfigs/Startup_Apps.conf` | `UserConfigs/user_startup.lua` (system: `configs/system_startup.lua`) |
| `UserConfigs/Laptops.conf`, `LaptopDisplay.conf` | `UserConfigs/user_laptops.lua` (system: `configs/system_laptops.lua`) |
| `UserConfigs/WorkSpaceRules.conf` | `UserConfigs/workspaces.lua` |
| `monitors.conf` | `UserConfigs/monitors.lua` (system: `lua/monitors.lua`) |
| `hyprland.conf` | `hyprland.lua` + `lua/` |

### Files that stay `.conf`

`hypridle.conf`, `hyprlock.conf`, `hyprview-layout.conf`, `kitty.conf`, `ghostty.conf` and `application-style.conf` are not part of Hyprland's Lua API and keep their native `.conf` format.

## Migrating an existing install

`copy.sh` (upgrade or express) asks whether to run the Hyprlang → Lua migration — answer **yes** (it is required for Hyprland 0.55+). After the files are restored it runs `scripts/migrate-hypr-to-lua.sh`, which:

1. converts every file in the table above into its Lua target, keeping your active values;
2. leaves the Lua entrypoint enabled (`~/.config/hypr/hyprland.lua`);
3. moves the converted `.conf` files into `~/.config/hypr/UserConfigs/LegacyConfigs/<timestamp>/` and `~/.config/hypr/configs/LegacyConfigs/<timestamp>/`.

You can also run it yourself:

```bash
~/.config/hypr/../Hyprland-Dots/scripts/migrate-hypr-to-lua.sh --yes
```

Or from the cloned `Hyprland-Dots` directory: `scripts/migrate-hypr-to-lua.sh` (flags: `--yes` run without prompts, `--dry-run` show what would change, `--revert` roll back).

> [!TIP]
> To roll back, run `scripts/migrate-hypr-to-lua.sh --revert`. It restores the newest archived `.conf` files into `UserConfigs`, `configs` and the `hypr` root, and disables the Lua entrypoint again.

## Related

- [Default applications (`user_defaults.lua`)](./HOWTO-user_defaults.lua)
- [Environment variables (`user_env.lua`)](./HOWTO-user_env.lua)
- [User settings (`user_settings.lua`)](./HOWTO-user_settings.lua)
- [Monitors (`monitors.lua`)](./HOWTO-monitors.lua)
- [Window decorations (`user_decorations.lua`)](./HOWTO-user_decorations.lua)
- [Window rules (`user_window_rules.lua`)](./HOWTO-user_window_rules.lua)
- [Layer rules (`user_layer_rules.lua`)](./HOWTO-user_layer_rules.lua)
- [Add apps to `user_startup.lua`](./HOWTO-Add-Apps-To-user_startup.lua)
- [Change keybindings](./HOWTO-Change-Keybindgs)
- [Upgrade the dotfiles](./HOWTO-Upgrade-Dotfiles)
