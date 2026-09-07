## Desinstalación de Hyprland-Dots

> **Idiomas:** [English](./Uninstall) | [Español](./Uninstall.es)

El script `uninstall.sh` proporciona un enfoque seguro y conservador para eliminar KooL Hyprland Dots y las configuraciones asociadas.

## Cómo ejecutar el script de desinstalación

Para desinstalar los Dots y los paquetes relacionados, ejecute el siguiente comando desde la raíz del directorio `Hyprland-Dots`:

```bash
cd ~/Hyprland-Dots
chmod +x ./uninstall.sh
./uninstall.sh
```

Siga las instrucciones en pantalla para seleccionar qué paquetes y configuraciones desea eliminar.

> [!CAUTION]
> El script de desinstalación es conservador y NO eliminará ciertos elementos, tales como:
> - Temas de Zsh y Oh My Zsh.
> - SDDM y su tema.
> - Controladores de NVIDIA o cambios en el cargador de arranque GRUB/Systemd.
> - Repositorio Packman (OpenSUSE).
> - Fondos de pantalla en `~/Pictures/wallpapers`.

Para más información, consulte el README en los [repositorios individuales de cada distribución](https://github.com/LinuxBeginnings).
