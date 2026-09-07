# WIP

> **Languages:** [English](./Nix_OS) | [Español](./Nix_OS.es)

To update your dots, you simply just add necessary packages in your `packages-fonts.nix` and then ran the `copy.sh` as per above.

# 🗒️ Manual copy (not recommended for newbies) as I may have missed something

- Make sure you have the necessary packages as stated [HERE](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/Packages_Required)
- Backup your existing directories in ~/.config (advisable)
- copy all contents of configs into ~/.config, overwriting all
- copy contents of wallpapers into ~/Pictures/wallpapers/ (create wallpapers directory if required)
- make the Hyprland scripts executable

```bash
chmod +x $HOME/.config/hypr/scripts/*
chmod +x $HOME/.config/hypr/UserScripts/*
```

- Make sure to execute initial symlinks else some apps will fail to launch

```bash
ln -sf "$HOME/.config/waybar/configs/<any waybar config of choice>" "$HOME/.config/waybar/config"
ln -sf "$HOME/.config/waybar/style/<any waybar style of choice>" "$HOME/.config/waybar/style.css"
```

- NOTE: for the above commands, you should navigate in waybar configs & styles directories and choose layout and styles of choice. YOu can symlink any of the configs and styles of choice.

- after that initialize wallust with

```bash
wallust run path/wallpaper
```

- create a symlink for rofi themes into .local directory (necessary so rofi themes can be detected by Rofi-Theme-Selector)

```bash
ln -snf ~/.config/rofi/themes/* ~/.local/share/rofi/themes/
```

Log out and Re-log in
