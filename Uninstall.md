## Uninstalling Hyprland-Dots

> **Languages:** [English](./Uninstall) | [Español](./Uninstall.es)

The `uninstall.sh` script provides a conservative approach to removing KooL Hyprland Dots and related configuration.

## How to run the uninstall script

To uninstall the Dots and related packages, run the following command from the root of the `Hyprland-Dots` directory:

```bash
cd ~/Hyprland-Dots
chmod +x ./uninstall.sh
./uninstall.sh
```

Follow the on-screen instructions to select which packages and configurations you want to remove.

> [!CAUTION]
> The uninstall script is conservative and will NOT remove certain packages, such as:
> - Zsh and Oh My Zsh themes.
> - SDDM and its theme.
> - NVIDIA drivers or changes to GRUB/Systemd boot loader.
> - Packman Repository (OpenSUSE).
> - Wallpapers in `~/Pictures/wallpapers`.

For more information, please refer to the README in the [individual distro repositories](https://github.com/LinuxBeginnings).
