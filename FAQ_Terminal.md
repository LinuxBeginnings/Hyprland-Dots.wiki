## Terminal (Kitty) and Oh My Zsh

> **Languages:** [English](./FAQ_Terminal) | [Español](./FAQ_Terminal.es)

## Oh My Zsh theme

To change the theme, select a theme from the [Oh My Zsh wiki](https://github.com/ohmyzsh/ohmyzsh/wiki/themes).  
Apply it using `SUPER + SHIFT + O`, select the theme, and restart your terminal.

## Show both pokemon-colorscripts and fastfetch

Edit `~/.zshrc`:
- Uncomment the `fastfetch` line.
- Do NOT comment the `pokemon` line if you want to see both on terminal startup.

## Customizing fastfetch

Refer to the [fastfetch documentation](https://github.com/fastfetch-cli/fastfetch?tab=readme-ov-file#customization).  
The configuration file is located at `~/.config/fastfetch`.

## Changing Kitty to another terminal

1. Implement the changes shown in [this commit](https://github.com/LinuxBeginnings/Hyprland-Dots/commit/51b04af8b39201a86d1c095bde51d4019ccef796).
2. Change the default terminal in `~/.config/hypr/UserConfigs/user_defaults.lua` (`KOOLDOTS_DEFAULTS.term = "ghostty"`).
3. Refresh Waybar and Hyprland with `SUPER + ALT + R`.

## Animated cursor on Kitty

To disable the animated cursor trail, edit `~/.config/kitty/kitty.conf` and comment out or remove the line `cursor_trails 1`.

## Kitty terminal themes

1. Use `SUPER + SHIFT + E` and select **Kitty Terminal Theme**.
2. Press **Enter** to preview and **CTRL + S** to apply the selected theme.
