## Método de actualización recomendado para Hyprland-Dots

> **Idiomas:** [English](./Install_&_Update) | [Español](./Install_&_Update.es)

- Vaya al directorio `Hyprland-Dots`. Puede estar en su directorio personal o dentro del directorio de instalación de Hyprland.
- Ejecute `git stash && git pull`. Esto descargará los Dotfiles más recientes de Hyprland.
- Asegúrese de que el script `copy.sh` sea ejecutable: `chmod +x ./copy.sh`
- Ejecute `./copy.sh`. Siga las instrucciones en pantalla para actualizar a la última versión de los dotfiles.

## Clonación e inicio automático de scripts de instalación Distro-Hyprland

> [!CAUTION]
> Si está utilizando FISH SHELL, NO utilice esta función. Clone y ejecute `install.sh` manualmente en su lugar.

> [!NOTE]
> Necesita tener instalado el paquete `curl`.

```bash
sh <(curl -L https://raw.githubusercontent.com/LinuxBeginnings/Hyprland-Dots/main/Distro-Hyprland.sh)
```

Puede utilizar el comando anterior para clonar automáticamente los scripts de instalación de Distro-Hyprland listados a continuación e iniciar `install.sh`.

> [!TIP]
> 🌐 Los Hyprland-Dots comunitarios de KooL utilizan estos scripts de instalación:

- [Fedora-Linux](https://github.com/LinuxBeginnings/Fedora-Hyprland)
- [Arch-Linux](https://github.com/LinuxBeginnings/Arch-Hyprland)
- [NixOS](https://github.com/LinuxBeginnings/NixOS-Hyprland) \* Consulte la nota abajo para actualizar.
- [Debian Trixie, Testing y SID Linux](https://github.com/LinuxBeginnings/Debian-Hyprland) \* Consulte [Notas de Debian](./FAQ_Ubuntu_Debian.es)
- [Ubuntu Linux](https://github.com/LinuxBeginnings/Ubuntu-Hyprland) \* Consulte [Notas de Ubuntu](./FAQ_Ubuntu_Debian.es)

### Actualizar sus KooL Dots usando los scripts Distro-Hyprland anteriores

Después de ejecutar `install.sh` desde los scripts de Distro-Hyprland, no es necesario seleccionar 'Y' a todo nuevamente (excepto a la parte de KooL Hyprland Dots).  
Para componentes como Thunar, Bluetooth, zsh, sddm, etc., los paquetes nuevos se añaden y se instalarán automáticamente.  
Si selecciona 'N' en la parte de KooL Hyprland Dots, sus Dots no se actualizarán.

- Nota: `copy.sh` ahora cuenta con varias opciones:
  - `copy.sh --tty` omite el menú interactivo y ejecuta un menú de texto simple.
  - `copy.sh --express-upgrade` reduce la cantidad de preguntas formuladas:
    - No le preguntará para restaurar configuraciones antiguas.
    - Limpiará automáticamente los directorios de respaldo antiguos.
    - No le pedirá descargar fondos de pantalla ni configurar el fondo de SDDM.
  - Se pueden combinar: `copy.sh --tty --express-upgrade`
  - Ejecute `copy.sh --help` para ver la lista completa de opciones.

- Para usuarios existentes de Ubuntu o Debian, _debe volver a descargar_ y _volver a ejecutar_ los scripts `<distro>-Hyprland` para obtener la versión actualizada de Hyprland y la compatibilidad con los dotfiles actuales.

## Copia automática de dotfiles / configuraciones

### Clonar los dotfiles y usar `copy.sh` para instalar la configuración de Hyprland

Esto se puede utilizar en distribuciones que ya tienen Hyprland instalado pero no cuentan con un instalador de paquetes de Hyprland (por ejemplo, Gentoo).

1. Clone el repositorio de dotfiles de Hyprland usando git.
2. Cambie de directorio: `cd ~/Hyprland-Dots`
3. Ejecute el script `copy.sh`

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Hyprland-Dots.git
cd Hyprland-Dots
chmod +x copy.sh
./copy.sh
```

> [!NOTE]
> Para que el script restaure Waybar correctamente, antes de ejecutar `copy.sh`, debe seleccionar primero sus estilos y configuraciones de Waybar para que los enlaces simbólicos se actualicen.

## NixOS-Hyprland

Consulte [AQUÍ](./Nix_OS.es)

## Actualización de dotfiles

> [!NOTE]
> Asegúrese de revisar los directorios de respaldo creados en `~/.config` y eliminarlos según sea necesario. Hyprland-Dots crea una copia de seguridad cada vez que ejecuta `copy.sh` o los scripts de instalación distro-Hyprland.

Actualmente, para actualizar los dots debe ejecutar la copia automática de dots (ver arriba).  
Después de copiar, cierre e inicie sesión nuevamente y restaure las configuraciones deseadas desde los directorios de respaldo creados en `~/.config/`.

### ¡ADVERTENCIA al restaurar archivos en UserConfigs!

Si tiene su propia configuración en el directorio `UserConfigs`, esos archivos **no serán tocados por el script de actualización** — deberá mantenerlos usted mismo y aplicar manualmente cualquier cambio relevante de las actualizaciones de Hyprland.

### Rama de desarrollo (Development Branch)

La rama de desarrollo se utiliza para PRs, nuevas funciones, etc., para probar antes de fusionar a la rama principal.

> [!NOTE]
> La rama de desarrollo cambia frecuentemente. NO se recomienda para la mayoría de los usuarios.
