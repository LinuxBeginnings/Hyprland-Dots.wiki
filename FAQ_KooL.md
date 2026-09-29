<!--toc:start-->
- [Welcome to my KooL's Dots FAQ, Tips and Tricks](#welcome-to-my-kools-dots-faq-tips-and-tricks)
- [Setup & Configuration](#setup-configuration)
  - [Settings go in modular Lua config files](#settings-go-in-modular-lua-config-files)
  - [VM support is hit-or-miss; QEMU/Libvirt works best](#vm-support-is-hit-or-miss-qemulibvirt-works-best)
  - [Automatic screen lock is enabled by default](#automatic-screen-lock-is-enabled-by-default)
  - [Quick Editor uses your default EDITOR and can be changed](#quick-editor-uses-your-default-editor-and-can-be-changed)
  - [Keybind conflicts](#keybind-conflicts)
  - [Additional keyboard layouts can be added in User Settings](#additional-keyboard-layouts-can-be-added-in-user-settings)
- [Customization](#customization)
  - [Cursor theme](#cursor-theme)
  - [Rainbow borders are optional and easy to disable](#rainbow-borders-are-optional-and-easy-to-disable)
  - [Hyprland animations are menu-driven and customizable](#hyprland-animations-are-menu-driven-and-customizable)
  - [Pokemon colorscripts](#pokemon-colorscripts)
  - [Clipboard manager](#clipboard-manager)
  - [Rofi Beats and Emoticons](#rofi-beats-and-emoticons)
- [Performance & Compatibility](#performance-compatibility)
  - [CPU/GPU usage can be reduced for better battery life](#cpugpu-usage-can-be-reduced-for-better-battery-life)
  - [Cava issues are usually mic mute or package related](#cava-issues-are-usually-mic-mute-or-package-related)
  - [KWallet issues can appear when installed alongside Plasma](#kwallet-issues-can-appear-when-installed-alongside-plasma)
<!--toc:end-->

## Welcome to my KooL's Dots FAQ, Tips and Tricks

> **Languages:** [English](./FAQ_KooL) | [Español](./FAQ_KooL.es)

> [!TIP]
> Before changing any files or configuration, it is advisable to create a back-up. So you can easily revert back to original settings if things goes sideways.

i.e. `cp fileName.conf fileName.bak`

---

## Setup & Configuration

### Settings go in modular Lua config files

Putting everything in one file would result in thousands of lines, making it hard to navigate. Instead, I split things up — environment variables, settings, decorations, animations, etc. each have their own file.

Since v2.3.26 the Hyprland configuration is Lua-based. `~/.config/hypr/hyprland.lua` is the entrypoint, `~/.config/hypr/lua/` holds the system modules, `~/.config/hypr/configs/` holds the system defaults (`system_*.lua`) and `~/.config/hypr/UserConfigs/` holds **your** files, which updates never overwrite:

- `user_env.lua` — environment variables
- `user_settings.lua` — input, keyboard and general settings
- `user_decorations.lua` — borders, blur, opacity
- `user_animations.lua` — animations
- `user_keybinds.lua` — your keybinds
- `user_window_rules.lua`, `user_layer_rules.lua` — window and layer rules
- `user_startup.lua` — autostart commands
- `laptops.lua`, `monitors.lua`, `workspaces.lua` — per-device and monitor setup
- `user_defaults.lua` — default applications (terminal, file manager, editor, search)

The file names are self-explanatory, and anything you add last takes priority. See **[Configuration structure & Hyprlang → Lua migration](./HOWTO-Configuration-Structure)** for the full layout, the old-to-new file mapping and the migration process.

*Hyprland* configuration files are in `~/.config/hypr/`. Can view using `SUPER + SHIFT + E`.  

### VM support is hit-or-miss; QEMU/Libvirt works best

It's Hit and Miss. However, if you decided to try, make sure you have **3D Acceleration enabled**  
NOTE!!! VMware and Virtualbox have poor 3D acceleration support.  
If you want to try in a VM, recommend it to try using QEMU with Libvirt.  
Here are the list of libvirt clients which manages QEMU virtualization [Arch Wiki link](https://wiki.archlinux.org/title/Libvirt#Client)  

### Automatic screen lock is enabled by default

By default, it is configured that screen will lock in 10 mins.  
To change this settings, edit `~/.config/hypr/hypridle.conf`  
If you don't want automatic screen locking,
comment out the `HypridleStartup.sh` entry in `~/.config/hypr/lua/startup.lua`
Alternatively, activate the idle inhibitor on your waybar. Thats the `  ` icon.

### Quick Editor uses your default EDITOR and can be changed

Set your default EDITOR
Edit `~/.config/hypr/UserConfigs/user_defaults.lua` and set `KOOLDOTS_DEFAULTS.edit = "vim"`, replacing `vim` with your preferred text editor.
The sample above makes `vim` the default editor. The same values are available from `SUPER + SHIFT + E` → **Manage User Defaults**.

### Keybind conflicts

Make sure that it does not conflict with other pre-defined keybinds in `~/.config/hypr/configs/system_keybinds.lua`.  
If you think that I should change the pre-defined Keybinds due to conflict with i.e Global Shortcuts, let me know through github or on my Discord Server. Make sure to present a valid argument  
Add your own keybinds in `~/.config/hypr/UserConfigs/user_keybinds.lua`  

### Additional keyboard layouts can be added in User Settings

`super + shift + e` - User Settings  
`kb_layout = us, jp` (This is example for adding us and japan kb layout).  
Of course you also need to make sure additional locale is enabled, etc.

---

## Customization

### Cursor theme

Starting Hyprland-Dots v2.3.8, by default, if you opt for GTK theme, it will also default to Bibata Ice Cursor with hyprcursors.  
to change the cursor, download and extract a cursor to ~/.icons , set the cursor using `nwg-look`  
If you have hyprcursor as well, edit `~/.config/hypr/UserConfigs/user_env.lua` and set the following lines separately:

```lua
hl.env("HYPRCURSOR_THEME", "Bibata-Modern-Ice")
hl.env("HYPRCURSOR_SIZE", "24")
```

see [`HyprCursor - Hyprland wiki`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprcursor/)

### Rainbow borders are optional and easy to disable

KooL's Dots v2.3.4, rainbow colors will only be on active or focused window. If you wanted rainbow colors in all window as before, edit `~/.config/hypr/UserScripts/RainbowBorders.sh`  
Simplest way is to delete `~/.config/hypr/UserScripts/RainbowBorders.sh` or rename to `~/.config/hypr/UserScripts/RainbowBorders.bak.sh`. Then comment out (or remove) the `RainbowBorders.sh` entry in `~/.config/hypr/lua/startup.lua`.  
if you want to restore rainbow borders function, rename `~/.config/hypr/UserScripts/RainbowBorders.bak.sh` to `~/.config/hypr/UserScripts/RainbowBorders.sh` . Press `SUPER ALT R` to refresh and to take effect.  

### Hyprland animations are menu-driven and customizable

Starting Hyprland Dots v3.3.10, animation menu is introduced.
`SUPER SHIFT A` to launch the menu  
You can add your own animations in `~/.config/hypr/animations/` & Choose via `SUPER SHIFT A`  
You also edit `~/.config/hypr/UserConfigs/user_animations.lua` or `SUPER SHIFT E Animations`. After you edit, you can copy in `~/.config/hypr/animations/` so you can load later on again if desired.  

### Pokemon colorscripts

You can uninstall it and edit `~/.zshrc`.  
To uninstall, navigate to your downloaded <distro>-Hyprland directory, look for pokemon-colorscripts. cd into it. `chmod +x uninstall.sh` , then `./uninstall.sh`
or if you just want to disable it, edit your ~/.zshrc . Comment out (#) the pokemon part.

### Clipboard manager

Super Alt V   *launch the rofi menu of clipboard manager*<br>
> click to select the clipboard. And paste as normal (CTRL V or right click menu)<br>
> additional actions at a clipboard entry: `CTRL + Del` deletes that single entry; `ALT + Del` clears all entries

### Rofi Beats and Emoticons

ROFI BEATS or ONLINE Music ( SUPER SHIFT M) (note: you may need to install yt-dlp or youtube-dl). You can edit the links of your choice. Script is located in `~/.config/hypr/UserScripts/RofiBeats.sh`

---

## Performance & Compatibility

### CPU/GPU usage can be reduced for better battery life

Hyprland has a nice animation but it cost cpu and gpu usages including ram usages.  
On this dots, you can disable the borderangle animation in Hyprland settings under animations.  
You can also disable blur, reduce the shadow etc  
You can also refer to [`Hyprland Wiki`](https://wiki.hyprland.org/FAQ/#how-do-i-make-hyprland-draw-as-little-power-as-possible-on-my-laptop)

### Cava issues are usually mic mute or package related

Unmute the mic  
For Arch Linux and Arch Linux based distros, try switching over to `cava-git`  
For additional Cava fixes, see [Known Issues](./Known_Issues).  

### KWallet issues can appear when installed alongside Plasma

If you install alongside Plasma, you might get an issue with packages that uses kwallet  
From a [BLOG POST](https://blog.geoffcorey.com/hyprland-arch-linux/) by geoffcorey is a nice how to fix that issue  
