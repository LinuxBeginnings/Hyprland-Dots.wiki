<!--toc:start-->
- [Setup & Configuration](#setup--configuration)
  - [Settings go in modular Hyprland config files](#settings-go-in-modular-hyprland-config-files)
  - [VM support is hit-or-miss; QEMU/Libvirt works best](#vm-support-is-hit-or-miss-qemulibvirt-works-best)
    - [Keyboard passthrough for VM](#keyboard-passthrough-for-vm)
  - [Automatic screen lock is enabled by default](#automatic-screen-lock-is-enabled-by-default)
  - [Quick Editor uses your default EDITOR and can be changed](#quick-editor-uses-your-default-editor-and-can-be-changed)
  - [Keybind conflicts](#keybind-conflicts)
  - [Additional keyboard layouts can be added in User Settings](#additional-keyboard-layouts-can-be-added-in-user-settings)
- [Display & Hardware](#display--hardware)
  - [Font size and scaling](#font-size-and-scaling)
  - [Cursor theme](#cursor-theme)
  - [Closed-lid laptops may wake display after settings or wallpaper changes](#closed-lid-laptops-may-wake-display-after-settings-or-wallpaper-changes)
  - [Laptop brightness control may need driver-specific tweaks](#laptop-brightness-control-may-need-driver-specific-tweaks)
- [Customization](#customization)
  - [Rainbow borders are optional and easy to disable](#rainbow-borders-are-optional-and-easy-to-disable)
  - [Hyprland animations are menu-driven and customizable](#hyprland-animations-are-menu-driven-and-customizable)
  - [Pokemon colorscripts](#pokemon-colorscripts)
  - [Clipboard manager](#clipboard-manager)
  - [Rofi Beats and Emoticons](#rofi-beats-and-emoticons)
- [Performance & Compatibility](#performance--compatibility)
  - [CPU/GPU usage can be reduced for better battery life](#cpugpu-usage-can-be-reduced-for-better-battery-life)
  - [Cava issues are usually mic mute or package related](#cava-issues-are-usually-mic-mute-or-package-related)
  - [KWallet issues can appear when installed alongside Plasma](#kwallet-issues-can-appear-when-installed-alongside-plasma)
<!--toc:end-->

## Welcome to my KooL's Dots FAQ, Tips and Tricks

> [!TIP]
> Before changing any files or configuration, it is advisable to create a back-up. So you can easily revert back to original settings if things goes sideways.

i.e. `cp fileName.conf fileName.bak`

---

## Setup & Configuration

### Settings go in modular Hyprland config files

Putting everything in one file would result in thousands of lines, making it hard to navigate. Instead, I split things up — variables, settings, decorations, animations, etc. each have their own file.

The file names are self-explanatory: `WindowRules.conf` is for window rules, `UserAnimations.conf` is for animations, and so on.  
There are also notes in hyprland.conf to help guide you.

If you're still unsure where to add something, you can always append it to the end of `~/.config/hypr/hyprland.conf` Hyprland loads it all, and anything added last takes priority.

*Hyprland* configuration files are in `~/.config/hypr/`. Can view using `SUPER + SHIFT + E`.  

### VM support is hit-or-miss; QEMU/Libvirt works best

It's Hit and Miss. However, if you decided to try, make sure you have **3D Acceleration enabled**  
NOTE!!! VMware and Virtualbox have poor 3D acceleration support.  
If you want to try in a VM, recommend it to try using QEMU with Libvirt.  
Here are the list of libvirt clients which manages QEMU virtualization [Arch Wiki link](https://wiki.archlinux.org/title/Libvirt#Client)  

#### Keyboard passthrough for VM

kb_passthrough is disabled by default. To re-enable, edit `~/.config/hypr/UserConfigs/UserKeybinds.conf` At the bottom you will see the Keyboard passthrough

### Automatic screen lock is enabled by default

By default, it is configured that screen will lock in 10 mins.  
To change this settings, edit `~/.config/hypr/hypridle.conf`  
If you don't want automatic screen locking,
Edit `~/.config/hypr/UserConfigs/Startup_Apps.conf` and comment out or delete the line `exec-once = hypridle -q`
Alternatively, activate the idle inhibitor on your waybar. Thats the `  ` icon.

### Quick Editor uses your default EDITOR and can be changed

Set your default EDITOR
Edit `~/.config/hypr/UserConfigs/01-UserDefaults.conf` edit the line `env = EDITOR, vim` and replace `vim` with your preferred text editor
Above sample is making `vim` as default editor

### Keybind conflicts

Make sure that it does not conflict with other pre-defined keybinds in `~/.config/hypr/configs/Keybinds.conf`.  
If you think that I should change the pre-defined Keybinds due to conflict with i.e Global Shortcuts, let me know through github or on my Discord Server. Make sure to present a valid argument  
Add your own keybinds in `~/.config/hypr/UserConfigs/UserKeybinds.conf`  

### Additional keyboard layouts can be added in User Settings

`super + shift + e` - User Settings  
`kb_layout = us, jp` (This is example for adding us and japan kb layout).  
Of course you also need to make sure additional locale is enabled, etc.

---

## Display & Hardware

### Font size and scaling

- `nwg-look` is a very good app. Use it to adjust your own preference.
- for qt-apps, use `qt5ct` and/or `qt6ct` and `Kvantum`
- HiDPI users, I suggest you do the following to have a better appearance.
- > adjust scaling according to your taste by editing `~/.config/hypr/monitors.conf` or use `nwg-displays`
- > adjust font size using nwg-look (GTK Settings)
- > You can tweak the fonts scaling in Font tab in nwg-look
- > Lastly, if desired, adjust waybar fonts sizes in `~/.config/waybar/styles/` . NOT the styles.css since that is only a symlink to the styles in waybar styles directory
- to adjust Kitty fonts, edit `~/.config/kitty/kitty.conf`.

### Cursor theme

Starting Hyprland-Dots v2.3.8, by default, if you opt for GTK theme, it will also default to Bibata Ice Cursor with hyprcursors.  
to change the cursor, download and extract a cursor to ~/.icons , set the cursor using `nwg-look`  
If you have hyprcursor as well, edit `~/.config/hypr/UserConfigs/ENVariables.conf` and set the following lines separately:

```ini
env = HYPRCURSOR_THEME,Bibata-Modern-Ice
env = HYPRCURSOR_SIZE,24
```

see [`HyprCursor - Hyprland wiki`](https://wiki.hyprland.org/Hypr-Ecosystem/hyprcursor/)

### Closed-lid laptops may wake display after settings or wallpaper changes

See notes on Laptops.conf and LaptopDisplay.conf in `~/.config/hypr/UserConfigs/`  
One solution if you have an external monitor, mirror your laptop display to the external monitor :)  

### Laptop brightness control may need driver-specific tweaks

This might work for you especially if you have nvidia [`LINK`](https://github.com/jakoolit/Arch-Hyprland/issues/82#issuecomment-2129291707)  
or this might help ['Arch Wiki Backlight'](https://wiki.archlinux.org/title/Backlight)

---

## Customization

### Rainbow borders are optional and easy to disable

KooL's Dots v2.3.4, rainbow colors will only be on active or focused window. If you wanted rainbow colors in all window as before, edit `~/.config/hypr/UserScripts/RainbowBorders.sh`  
Simplest way is to delete `~/.config/hypr/UserScripts/RainbowBorders.sh` or rename to `~/.config/hypr/UserScripts/RainbowBorders.bak.sh`. Then edit `~/.config/hypr/UserConfigs/Startup_Apps.conf`. Comment (add #) or remove the line `exec-once = $UserScripts/RainbowBorders.sh`.  
if you want to restore rainbow borders function, rename `~/.config/hypr/UserScripts/RainbowBorders.bak.sh` to `~/.config/hypr/UserScripts/RainbowBorders.sh` . Press `SUPER ALT R` to refresh and to take effect.  

### Hyprland animations are menu-driven and customizable

Starting Hyprland Dots v3.3.10, animation menu is introduced.
`SUPER SHIFT A` to launch the menu  
You can add your own animations in `~/.config/hypr/animations/` & Choose via `SUPER SHIFT A`  
You also edit `~/.config/hypr/UserConfigs/UserAnimations.conf` or `SUPER SHIFT E Animations`. After you edit, you can copy in `~/.config/hypr/animations/` so you can load later on again if desired.  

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
