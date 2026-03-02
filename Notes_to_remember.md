## Distro-Specific Notes

## OpenSUSE Tumbleweed

OpenSUSE may install extra, unneeded packages during upgrades. If you notice Waybar updates, OpenSUSE may also install Sway and Swaybg.

To prevent this:
1. Remove Waybar first: `sudo zypper rm --clean-deps waybar`
2. Run an upgrade.
3. Before restarting, reinstall Waybar with the `--no-recommends` flag:
   `sudo zypper in --no-recommends waybar`

## NVIDIA GPU Users

After installation, only a few environment variables are activated by default.

> [!CAUTION]
> Edit and play around with `~/.config/hypr/UserConfigs/ENVariables.conf`. I suggest to edit **one by one** and at least logout, or better, reboot. Sometimes Hyprland may crash or won't let you log in.

If Hyprland doesn't start after making changes, don't panic. If you are stuck in the login manager, press `CTRL + ALT + F2` (or F3) to log in to the TTY and revert the changes. Test your changes by typing `Hyprland` to see if it starts.
