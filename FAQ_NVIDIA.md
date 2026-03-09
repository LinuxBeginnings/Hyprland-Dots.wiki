# WIP

## notes for nvidia gpu users

Do note that you need to enable or disable some items in ENVariables.conf file located in `~/.config/hypr/UserConfigs/ENVariables.conf`<br>
a guide on wiki - <https://wiki.hyprland.org/Nvidia/>

## Improving performance for Older Nvidia Cards using driver 470

[`SEE HERE`](https://github.com/LinuxBeginnings/Hyprland-Dots/discussions/123#discussion-6035205)

## NVIDIA GPU Users

After installation, only a few environment variables are activated by default.

> [!CAUTION]
> Edit and play around with `~/.config/hypr/UserConfigs/ENVariables.conf`. I suggest to edit **one by one** and at least logout, or better, reboot. Sometimes Hyprland may crash or won't let you log in.

If Hyprland doesn't start after making changes, don't panic. If you are stuck in the login manager, press `CTRL + ALT + F2` (or F3) to log in to the TTY and revert the changes. Test your changes by typing `Hyprland` to see if it starts.
