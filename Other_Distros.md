## Other Distros

> **Languages:** [English](./Other_Distros) | [Español](./Other_Distros.es)

## Official Support

Currently, there is official support for the following distributions:
- **Arch Linux**
- **Debian Trixie/Testing/SID**
- **Fedora**
- **NixOS**
- **OpenSUSE Tumbleweed**
- **Ubuntu**

Check the [individual repositories](https://github.com/LinuxBeginnings) for instructions on how to install and update.

## NixOS

Official support for NixOS was launched on **September 7, 2024**.

> [!TIP]
> Ensure `services.envfs.enable = true` is set in your `configuration.nix` file to ensure all scripts work as expected.
> If you don't enable `envfs`, you must change all shebangs from `#!/bin/bash` to `#!/usr/bin/env bash`.

If you prefer using unstable channels, refer to the [NixOS-Hyprland](https://github.com/LinuxBeginnings/NixOS-Hyprland) repository for more details.

## Gentoo

The configuration has been tested and confirmed to work on **Gentoo (Systemd)**.

> [!CAUTION]
> If you encounter issues with `pamixer` volume limits, consider installing it from [source](https://github.com/cdemoulins/pamixer) instead of using certain overlays.

<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-ScreenShots/Gentoo/Gentoo.png" />

## Non-Systemd Distros (Void, Artix, etc.)

While there are no plans for official support at this moment, the Dots should work if you manually install the required packages.
