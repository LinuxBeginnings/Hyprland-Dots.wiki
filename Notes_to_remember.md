## Distro-Specific Notes

## OpenSUSE Tumbleweed

OpenSUSE may install extra, unneeded packages during upgrades. If you notice Waybar updates, OpenSUSE may also install Sway and Swaybg.

To prevent this:

1. Remove Waybar first: `sudo zypper rm --clean-deps waybar`
2. Run an upgrade.
3. Before restarting, reinstall Waybar with the `--no-recommends` flag:
   `sudo zypper in --no-recommends waybar`
