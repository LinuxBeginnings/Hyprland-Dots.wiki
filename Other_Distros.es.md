## Otras distribuciones

> **Idiomas:** [English](./Other_Distros) | [Español](./Other_Distros.es)

## Soporte oficial

Actualmente, existe soporte oficial para las siguientes distribuciones:
- **Arch Linux**
- **Debian Trixie/Testing/SID**
- **Fedora**
- **NixOS**
- **OpenSUSE Tumbleweed**
- **Ubuntu**

Consulte los [repositorios individuales](https://github.com/LinuxBeginnings) para ver las instrucciones sobre cómo instalar y actualizar.

## NixOS

El soporte oficial para NixOS se lanzó el **7 de septiembre de 2024**.

> [!TIP]
> Asegúrese de que `services.envfs.enable = true` esté configurado en su archivo `configuration.nix` para que todos los scripts funcionen según lo esperado.
> Si no habilita `envfs`, deberá cambiar todos los shebangs de `#!/bin/bash` a `#!/usr/bin/env bash`.

Si prefiere usar canales inestables (unstable), consulte el repositorio [NixOS-Hyprland](https://github.com/LinuxBeginnings/NixOS-Hyprland) para más detalles.

## Gentoo

La configuración ha sido probada y confirmada funcional en **Gentoo (Systemd)**.

> [!CAUTION]
> Si experimenta problemas con los límites de volumen de `pamixer`, considere instalarlo desde el [código fuente](https://github.com/cdemoulins/pamixer) en lugar de utilizar ciertos overlays.

<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Hyprland-ScreenShots/Gentoo/Gentoo.png" />

## Distribuciones sin Systemd (Void, Artix, etc.)

Aunque no hay planes de soporte oficial en este momento, los Dots deberían funcionar si instala manualmente los paquetes requeridos.
