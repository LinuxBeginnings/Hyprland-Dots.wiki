# Notas sobre los Hyprland Dots en Debian y Ubuntu

> **Idiomas:** [English](./FAQ_Ubuntu_Debian) | [Español](./FAQ_Ubuntu_Debian.es)

Anteriormente, Debian y Ubuntu contaban con versiones antiguas de Hyprland. Eso ya no ocurre.

- [`Hyprland-Dots`](https://github.com/LinuxBeginnings/Hyprland-Dots) ahora son totalmente compatibles con Debian y Ubuntu.
- Una actualización reciente a Debian-Hyprland y Ubuntu-Hyprland 24.04 LTS y 25.10 les permite ejecutar la versión actual de Hyprland.
  - Al momento de redactar esto, dicha versión es v0.54.2.

> [!NOTE]
> Para usuarios existentes de Ubuntu o Debian: debe volver a descargar y ejecutar los scripts `<distro>-Hyprland` para obtener la versión actualizada de Hyprland y soporte para los dotfiles actuales.

## Debian

- Debian 13 (Trixie), Testing (Forky) e Unstable (SID) están completamente soportados.
- Hyprland se compila desde el código fuente en Debian.
  - Esto implica un proceso de instalación más extenso.
  - Una versión más reciente de Hyprland podría no compilar en el futuro, especialmente en Trixie.

## Ubuntu

- Ubuntu 24.04 y 25.10 están soportados actualmente.
- La instalación en Ubuntu utiliza un PPA para instalar la versión actual de Hyprland.
- Ubuntu 26.04 cuando sea publicado también tendrá soporte.
  - En ese momento, se retirará el soporte para Ubuntu 25.10.
  - A partir de 26.04 en adelante, solo las versiones LTS de Ubuntu serán probadas.
  - Las versiones intermedias *pueden* funcionar pero no cuentan con soporte oficial.

> [!IMPORTANT]
> Las instalaciones de Ubuntu dependen de un PPA de terceros para la versión actual de Hyprland.
> Si este PPA deja de estar disponible, el soporte de Ubuntu se suspenderá a menos que se encuentre un reemplazo.
> Ubuntu 26.04 actualmente cuenta con Hyprland v0.52.2 en sus repositorios oficiales — esto podría actualizarse en el futuro.
