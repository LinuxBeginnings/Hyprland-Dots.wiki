# En desarrollo (WIP)

> **Idiomas:** [English](./Nix_OS) | [Español](./Nix_OS.es)

Para actualizar sus dots, simplemente agregue los paquetes necesarios en su archivo `packages-fonts.nix` y luego ejecute `copy.sh` como se indicó anteriormente.

# 🗒️ Copia manual (no recomendada para principiantes) ya que podría faltar algún detalle

- Asegúrese de contar con los paquetes necesarios indicados [AQUÍ](./Packages_Required.es)
- Realice una copia de seguridad de sus directorios existentes en `~/.config` (recomendado)
- Copie todos los contenidos de las configuraciones en `~/.config`, sobrescribiendo todo
- Copie el contenido de los fondos de pantalla en `~/Pictures/wallpapers/` (cree el directorio wallpapers si es necesario)
- Dé permisos de ejecución a los scripts de Hyprland:

```bash
chmod +x $HOME/.config/hypr/scripts/*
chmod +x $HOME/.config/hypr/UserScripts/*
```

- Asegúrese de crear los enlaces simbólicos iniciales, de lo contrario algunas aplicaciones no iniciarán:

```bash
ln -sf "$HOME/.config/waybar/configs/<configuración de waybar de su elección>" "$HOME/.config/waybar/config"
ln -sf "$HOME/.config/waybar/style/<estilo de waybar de su elección>" "$HOME/.config/waybar/style.css"
```

- NOTA: para los comandos anteriores, navegue en los directorios de configuraciones y estilos de Waybar y elija el diseño y estilo deseados. Puede enlazar cualquiera de las configuraciones y estilos disponibles.
- Después de eso, inicialice wallust con:

```bash
wallust run ruta/al/fondo_de_pantalla
```

- Cree un enlace simbólico para los temas de rofi en el directorio `.local` (necesario para que los temas de rofi sean detectados por Rofi-Theme-Selector):

```bash
ln -snf ~/.config/rofi/themes/* ~/.local/share/rofi/themes/
```

Cierre sesión y vuelva a iniciar sesión.
